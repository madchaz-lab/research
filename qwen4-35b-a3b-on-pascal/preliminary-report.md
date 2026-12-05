# Qwen4-35B-A3B on Pascal — preliminary report (Parts II and III)

**Status: PRELIMINARY, 2026-12-04 (late evening).** This report
covers work still in flight. At the time of writing, two of the
eight MTP-off factorial cells are still running (one re-run on a
corrected harness, one control run), all grades are preliminary,
and the Part III head-to-head has not been run. Numbers below are
measured and recorded; conclusions are provisional and will be
superseded by the final report in `paper.md`.

Hardware shorthand used below: three dual-GTX-1080-Ti nodes —
a ~31 GB Zen 3 node ("node-31"), a ~24 GB 4-core Zen 1 node
("node-24"), and a ~16 GB Zen 1 node ("node-16"). The inference
fleet's fourth node runs the lab's memory service and is never
a test seat.

## Part II — the review factorial (llama.cpp side)

Design: Qwen4-35B-A3B reviews the lab's todo/orchestration tool
(source + reconciler + docs) for defects, report only. Factors:
KV/context configuration (A = f16 at 131,072; B = q8_0 at
196,608) x reasoning effort (off / low / high / xhigh) x MTP
(off / on), 16 cells, one report per cell, driven by a thin
constant agent harness over the serving API. A confirmed real
defect (a missing null-model guard in the tool's model-switch
verb) serves as the grading needle.

### State at writing

- Config A, MTP-off: **complete, 4/4 reports landed.**
- Config B, MTP-off: 3/4 landed (off, low, high). xhigh is
  running on the corrected harness (see "harness artifact").
- A control re-run of B/high under the corrected harness is
  running; it decides how much of that cell's failure was
  artifact.
- The 8 MTP-on cells will not run on llama.cpp. They are
  replaced by the MTP finding below.

### Preliminary grading (5 reports graded in detail)

- **The needle has been found by 0 of 5 factorial reports.**
  An interactive reference session (same model, different
  serving stack, with an operator in the loop — not a 17th
  cell) found it, which is how it is confirmed real.
- Two reports independently converged on one real defect (a
  dispatch-head asymmetry in the scheduler's read path) —
  the highest-confidence finding so far.
- Failure modes observed: a hallucinated crash claim in the
  most-called function of the tool (effort off); the same
  mid-tier claim pasted eight times as eight findings (low);
  two "critical" security claims that fail verification
  against the code (high, config A); and, in the largest
  report (12 steps, ~1.02M cumulative prompt tokens, high,
  config B), **fabricated citations** — quoted "evidence"
  from line numbers beyond the files' actual lengths, in a
  292K-character report that merged three drafts of itself.
- Pattern so far: more compute bought volume and confidence,
  not accuracy. Evidence discipline degraded as working
  context grew past roughly 90–150K tokens. The control run
  will separate model behavior from harness artifact.

### Harness artifact (methods disclosure)

The original harness appended each full assistant message —
prose included — to the resent history, so multi-step runs
re-read their own draft text; the B/high report merged three
drafts this way. The harness was fixed mid-study (interim
assistant content is stripped when a message carries tool
calls; the tool trajectory is unchanged), the fix is the
harness for all remaining cells, and the B/high control re-run
quantifies the artifact. The original harness is preserved.

### MTP on llama.cpp — closed as a finding

- The Chungulus GGUF set contains **no MTP head**: a tensor
  census of all shards shows blocks 0–39 only, zero MTP/nextn
  tensors. `--spec-type draft-mtp` cannot work with this set.
- Unsloth UD-Q3_K_XL (which carries the head) **does not fit**
  a dual-1080 Ti seat at 131,072 f16 with draft-mtp: context
  creation aborts on a CUDA buffer allocation.
- Unsloth UD-IQ3_XXS fits (9,823 MiB/card, draft-mtp live,
  sanity pass) — but under the first full-size review request
  the server **segfaulted**; after reload, a controlled probe
  generated ~1,150 tokens in 900 s (**~1.3 tok/s**, vs 4.54
  warm MTP-off on the same seat). On llama.cpp v1.1.1 /
  Pascal, draft-mtp is both unstable under load and ~3.5x
  slower than MTP-off when it survives.
- Ruling: the MTP factor is answered on Strata (Part III),
  where the same model's MTP demonstrably works (below).

### The page-cache diet (a serving constraint, measured)

On node-16 (~16 GB RAM), the 11.5 GB CPU-anchored PLE table
plus ~17 GB of mmap'd model shards exceed page cache; the
server major-faulted ~48/s and its GPU graph went sawtooth.
Evicting the shard files' pages from page cache after load
(the table file explicitly kept) — the "cache diet" — took
node major faults to ~0 in the sample window. A controlled
re-run of the Part I anchor rung on node-16, pre- vs post-diet:
serve 296 s -> 214 s; controlled decode sample 2.03 -> 5.54
tok/s; needle still passes. The 31 GB node also thrashes
(less; other tenants share its cache); the 24 GB node measures
clean. The diet is applied on every Qwen4 seat after every
load for the remainder of the study, and node-16 is treated
as a second-class Qwen4 seat: standard cells only, never the
hardest settings.

## Part III — Strata (preliminary)

Engine: Strata v0.2.26 (released 2026-12-04), engine
strata-q4-lite 0.1.74, the official CUDA 12 build whose
metadata lists sm_60/sm_61 — Pascal-native as shipped, no
source build. Model: the same Unsloth UD-IQ3_XXS set.

### Smoke test and RAM tuning (node-16)

First generation required a documented prep chain (tensor
split to a 40-block trunk, pack, neutral expert profile).
Coherent output, exit 0; single-GPU generate: 9.62 tok/s
decode. RAM tuning: the engine's resident expert copy
(6.43 GiB page-locked) is eliminated by `--mmap-experts
--resident-budget-gib 0` — peak RSS 11.48 -> 2.59 GiB, at the
cost of decode (4.39 tok/s) and of speculation (verify rounds
become disk-bound). The PLE table under `--ple-io direct`
never enters RAM, as designed. A small resident budget is
the recommended middle for serving (deployed below at 2 GiB).

### The live server (node-16, dual-GPU layer split)

The engine's layer split across both cards is the correct
serve shape on this build. Identical verification request
(1,896-token prompt, 500 max tokens, temp 0.7) through the
real serve stack:

| shape | prompt tok/s | decode tok/s | engine RSS | swap |
|---|---|---|---|---|
| single GPU | 34.9 | 18.6 | 11.6 GiB | ~1 GiB (zram) |
| **layer split [0,1]** | **345.7** | **62.2** | **4.95 GiB** | **0** |

VRAM ~9.6/9.75 GiB per card; context 131,072; KV int8;
MTP on (`--spec 4`, drafts from the model's own nextn block).
In subsequent real agent traffic the server has sustained
65–72 tok/s decode, with its conversation cache reusing
~40.7K of a 41K-token prompt on a follow-up request. It is
wired into the lab's Prometheus/Grafana monitoring (the
server natively exposes vLLM-style metrics, including
spec-decode counters; observed draft acceptance ~50–56%).

One hardware note: this node's first card sits behind a
marginal connector — 11,412 correctable PCIe AER errors this
boot, and the engine's own hardware report shows that card's
host link negotiated at PCIe gen1 x1 (its peer runs gen3
x16). The split nonetheless delivered the numbers above,
with that card as stage 0.

### What Part III still owes

The formal head-to-head: the best llama.cpp candidate from
Parts I–II vs this Strata configuration, same workload, same
quant class where the formats allow, run under the study's
review methodology with a live test environment. The serving
result above is a preliminary datapoint, not the comparison.

## Mistakes and disclosures (this phase, so far)

Per the study's full-transparency rule, the test's own errors
to date: the harness loop artifact (above, with control run);
a chain script that did not gate later cells on a model
switch's success (the affected cells failed cleanly on a dead
endpoint; no bogus reports were produced); a wrong filename
on a copied model shard that cost one fit attempt; and a
load-in-progress misread as a failed load, which cost one
pod. Lab-infrastructure incidents are out of this paper's
scope by the director's ruling and are recorded in the lab's
own logs.

## Acknowledgements

Thanks to @nwada1994, whose published GTX 1080 Ti
measurements (Niko1221/Strata issues #6585 and #6769) remain
this study's one outside cross-check — and whose engine is
the one now serving on node-16.
