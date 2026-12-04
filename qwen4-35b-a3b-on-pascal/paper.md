# Qwen4-35B-A3B on Pascal: a two-part study

## Part I — the fleet test

Date: 2026-12-04. Operator: Muse (Muse), directed by Frank (madchaz).
Status: FINAL — the test completed 2026-12-04; all figures below are
from the suite records (published alongside the paper as raw data).
Publication intent (Frank, 2026-12-04): a research paper in the
lab's research repository (madchaz-lab/research), published
regardless of the results, with this report as its source document —
**including the test's own mistakes in full, so others can avoid
them.** Scope note (Frank, 2026-12-04): the
same day's lab incidents — a host driver/library mismatch left by OS
updates, a Ceph gate parser bug in the reboot tooling, local-image
placement defects — were lab issues that happened around the test,
not part of the test; they are recorded in the lab's own logs and
runbooks and are deliberately out of this report's scope.

## 1. Question

Can Qwen4-35B-A3B (released 2026-12-03) serve usefully on a fleet of
GTX 1080 Ti cards (Pascal, 11 GiB each, paired per node) under
llama.cpp, at full-precision (f16) KV cache, and how much context does
that buy? Secondary: is a q8_0 KV cache a viable trade for more context?

Standing constraints: the lab's 999 pin (all layers resident on GPU or
fail loudly — no CPU expert offload), flash-attn on, one slot per node.

## 2. Apparatus

- Nodes: db01 (Ryzen 7 5800X3D, ~32 GiB RAM), db03 (Ryzen 3 1200,
  ~24 GiB), db04 (Ryzen 7 1700, ~16 GiB); each 2x GTX 1080 Ti 11 GiB,
  driver 580.196.07. db02 excluded (dedicated to Hindsight).
- Engine: llama.cpp v1.1.1 (commit 1579b025, build b1-1579b02), built
  in-cluster for this test; production fleet pin is b1-db503b8.
- Model: Chungulus Qwen4-35B-A3B-GGUF, Q3_K_M (3 shards, sha256
  7a3c362b… / 6357a538… / 5928b7e8…), PLE table as a separate shard
  (ple-Qwen4-35B-A3B-Q4_0.gguf, 11,520,258,208 B, sha256 6e1baed7…),
  loaded with `--shard` and the PLE tensor anchored to CPU
  (`-ot per_layer_token_embd=CPU`) unless a run says otherwise.
- Method: a scripted suite renders each node's production deployment
  manifest with the new binary + model, applies it, waits for serving,
  then exercises the endpoint: sanity reply, a 256-token decode sample,
  a needle retrieval at ~72% context fill (~57,765 prompt tokens at
  the 98,304 rung, needle at ~50% depth), per-card VRAM. Ladder:
  98,304 → 131,072 → 262,144 → 393,216 → 524,288, stopping at the
  first failing rung; anchor failure rolls back to the prior model.

## 3. Results so far

| run | node | config | served | needle @57,765 tok | decode cold / warm (tok/s) | VRAM/card | gate |
|---|---|---|---|---|---|---|---|
| suite run 2 | db01 | 98,304 f16, CPU anchor | 121 s | PASS (KITE-96-DB01) | 3.38 / — | 9,891 / 9,427 MiB | FAIL (v1 sanity, see §5.2) |
| probe | db01 | 98,304 f16, PLE mmap | 121 s | PASS | 3.39 / 14.21 | 10,029 / 9,629 MiB | FAIL (v1 sanity) |
| suite | db03 | 98,304 f16, CPU anchor | 152 s | PASS (KITE-96-DB03) | 4.27 / — | (record) | FAIL (v1 sanity) |
| suite | db04 | 98,304 f16, CPU anchor | 182 s | PASS (KITE-96-DB04) | 3.63 / — | 9,891 / 9,435 MiB | FAIL (v1 sanity) |
| re-test | db01 | 98,304 f16, battery v2 | 121 s | PASS (KITE-96-DB01) | 2.42 / 9.62 | 9,891 / 9,427 MiB | **PASS** |
| re-test | db03 | 98,304 f16, battery v2 | 249 s | PASS (KITE-96-DB03) | 2.00 / 9.61 | 9,891 / 9,427 MiB | **PASS** |
| re-test | db04 | 98,304 f16, battery v2 | 296 s | PASS (KITE-96-DB04) | 2.03 / 4.54 | 9,891 / 9,435 MiB | **PASS** |
| probe | db01 | 131,072 f16, battery v2 | served | answer truncated (see §4) | 2.67 / 10.22 | 10,353 / 9,889 MiB | needle FAIL (v2) |
| probe | db01 | 262,144 q8_0 KV, battery v2 | — | — | — | — | DOES NOT SERVE |
| probe | db01 | 131,072 f16, battery v2.1 | 121 s | **PASS** (needle exact, 77,019 prompt tokens) | 3.93 / 13.68 | 10,353 / 9,889 MiB | **PASS** |
| probe | db01 | 196,608 q8_0 KV, battery v2.1 | 137 s | **PASS** (needle exact, 115,476 prompt tokens) | 3.32 / 13.57 | 10,553 / 10,081 MiB | **PASS** |

(The v2-round decode figures were measured with all three nodes
loading and exercising concurrently; the solo runs above are the
cleaner rate measurements.)

Findings established so far:

- **The model serves on Pascal.** On both completed nodes it loaded
  under the 999 pin, fit in ~10 GiB/card at 98K context, and answered
  a needle planted at ~50% depth in a 57,765-token prompt, exactly,
  every time.
- **PLE placement does not matter here.** The mmap variant reproduced
  the CPU-anchored run almost digit for digit (cold decode 3.39 vs
  3.38 tok/s). The anchor is still required to avoid the single
  ~16 GiB allocation at load; it is not a runtime brake.
- **There is a ~4x first-request penalty after a load.** First decode
  sample ~3.4 tok/s; the warm follow-up ran 14.21 tok/s decode and
  15.26 prefill on short prompts. The warm decode figure matches the
  only other published 1080 Ti measurement for this model (14.1 tok/s
  prose, Strata, 262K context) — two engines, same card, same rate.
- **Context economics:** only 10 of 40 layers cache KV (20 KiB/token
  at f16, verified against the model config). Extrapolation from the
  measured footprint: 131,072 f16 ≈ 10.5 GiB/card (to be measured);
  262,144 needs q8_0 KV (≈10.6 KiB/token → ~10.2–10.5 GiB/card, to be
  measured). The model's native 1M window is not reachable in this
  configuration: f16 KV alone at 1M is 20 GiB.

## 4. The sanity anomaly — resolved: a false negative

Every v1 run returned an EMPTY first chat completion ("Reply with
exactly: SWITCH_OK", max_tokens=64, first chat call after load) while
the needle chat call — same endpoint, same response parsing — answered
correctly. Battery v2 captured the raw response, and the mechanism is
now proven, not suspected (db01 re-test, 2026-12-04):

- At 64 tokens: content empty, `finish_reason = "length"`, and the
  reasoning channel shows the model mid-thought — *"The user asked me
  to reply with exactly "SWITCH_OK". That's a simple instruction. I
  should just reply with that. But wa—"* — cut off by the cap before
  any content existed.
- At 512 tokens: the same reasoning completes, content is exactly
  `SWITCH_OK`, `finish_reason = "stop"`.

Qwen4 thinks before it answers; the v1 gate's 64-token, content-only
check was guaranteed to read that as silence. Under battery v2 the
anchor rung **passes every criterion on all three nodes** (db03 and
db04 re-tests completed with the identical signature: 64-token cut at
"length", 512-token answer exact, needle retrieved). The v1 fleet
verdict is superseded: **the anchor configuration passes, 3/3.**

The same defect bit the needle once more at the 131,072 rung: the
model returned "KITE-128-DB0" for "KITE-128-DB01" — the code found,
the final character lost to the needle call's own 64-token cap.
Battery v2.1 gives the needle the same 512-token budget (criterion
unchanged: exact match) and the rung is being re-probed. Separately,
262,144 with q8_0 KV **does not serve** on db01: llama.cpp's fit
check aborts ("failed to fit params to free device memory …
n_gpu_layers already set by user to 999") — the same failure family
as the Inkling load failure, at the fit stage. A 196,608 q8_0 probe
is queued to find the q8 ceiling.

## 5. Mistakes we made (the full list, on purpose)

### 5.1 Run 1's crash-loop was the harness, and we nearly read it as a model failure
The first db01 run (morning) failed at the anchor with a crash-loop:
the outgoing pod still held VRAM while the Qwen4 pod tried to load.
The suite's early-exit labelled it a rung failure. (The run was
interrupted by unrelated lab maintenance and re-run cleanly later;
only the harness lesson is the test's.) Lesson: a switch test must
distinguish "the model failed" from "the switch mechanics failed";
drain/VRAM-release needs to be a precondition the harness verifies,
not an assumption.

### 5.2 The v1 sanity gate produced a false negative on every run
The gate read only `message.content` of the first chat call after a
load, capped at 64 tokens. A thinking-first model can spend that
budget before any content exists; a first-request effect can do the
same. Three rungs were marked FAIL on that one field while every
substantive criterion (serving, needle, decode, VRAM) passed. Fix
(battery v2): warm the endpoint before gating; run the sanity at 64
and 512 tokens; record the raw response (content, reasoning_content,
finish_reason); accept the marker from either channel. Resolution:
the v2 re-test on db01 passes, with the raw 64-token response in the
record showing the model cut off mid-thought (`finish_reason =
"length"`) — the false negative is proven, mechanism and all (§4).
Lesson: a gate must not be stricter than the thing it measures, and
a checker that records only its own verdict destroys the evidence
needed to audit it.

### 5.3 The PLE-anchor hypothesis was wrong, and is recorded as such
The first interpretation of the 3.4 tok/s decode blamed the
CPU-anchored PLE table (a per-token gather through the CPU). The mmap
A/B disproved it: identical numbers. The actual phenomenon was the
cold/warm split (§3). Lesson: name hypotheses as hypotheses in the
record; the A/B is the finding, not the suspicion.

## 6. Conclusions

- **Qwen4-35B-A3B serves on GTX 1080 Ti pairs under llama.cpp
  v1.1.1, all layers on GPU, on every node tested.** The 98,304
  anchor passes the full battery (serving, exact needle retrieval at
  ~58K tokens, decode, VRAM) on db01, db03, and db04.
- **f16 ceiling (proven): 131,072** — serves at 10,353/9,889 MiB per
  card, needle exact at ~77K tokens. (262,144 f16 was not probed:
  q8_0 at 262,144 already aborts on the fit check and f16 needs
  strictly more KV.)
- **q8_0 ceiling (proven): 196,608** — serves at 10,553/10,081 MiB,
  needle exact in a 115,476-token prompt; 262,144 q8_0 does not fit.
  The q8 trade buys ~65K more usable context for a KV precision cut,
  and the retrieval at that depth is exact — the extra headroom is
  real, not decorative.
- Warm decode on short prompts is ~14 tok/s solo (~9.6–13.7 under
  parallel load); every load shows a ~4x first-request penalty,
  which any seat configuration must budget for (warm the endpoint).
- The model's native 1M window remains out of reach in this
  configuration, as the arithmetic said it would be.

## 7. Publication

This report is published as the paper in madchaz-lab/research
(qwen4-pascal-fleet-test/), with the raw suite records alongside it
in data/. The test's switches were exercised directly by the
operator; the corresponding board records are the lab orchestrator's
hygiene on her return (she is paused for the test's duration).


## Part II — the orchestrator review factorial (16 runs)

Status: designed 2026-12-04; runs pending. Results land in this
paper, in full, whatever they show.

Part I established that the model serves. Part II asks whether it
can *work*: the lab orchestrator (Kurisu) reviews her own todo tool —
a real codebase with at least one confirmed defect (a missing
null-model guard in the model-switch path) as ground truth — under a
full factorial of the seat configurations Part I proved out:

| Factor | Levels |
|---|---|
| KV cache / context | f16 @ 131,072 (node A) · q8_0 @ 196,608 (node B) |
| Reasoning effort (chat-template) | off · low · high · xhigh |
| MTP speculative decoding | off · on |

2 x 4 x 2 = **16 runs**, one review report per run, each seat with a
compaction ceiling fitted to its context (75%: 98,304 and 147,456 —
not the lab's standard 90K). All other orchestrator work stays
paused for the test's duration. The operator (Muse) compares the
sixteen reports across all three factors: coverage, accuracy against
the store, depth — and whether the known defect is found, and how it
is characterized, in each cell.

Setup verifications owed before the runs: that opencode passes
`chat_template_kwargs` (the effort dial) through to llama.cpp, and
that MTP engages on this build for this architecture. Either failing
is a result, and will be reported as one.


## References and acknowledgements

- **@nwada1994** - the only other published GTX 1080 Ti measurements
  we know of: Gyro-M at 262,144 context on a single GTX 1080 Ti in
  Strata's low-RAM mode (prose 14.1, code 16.0 tok/s, needle
  correct), reported in Niko1221/Strata issues
  [#6585](https://github.com/Niko1221/Strata/issues/6585) and
  [#6769](https://github.com/Niko1221/Strata/issues/6769). Their
  numbers were this study's one outside cross-check, and our warm
  decode (~14 tok/s, Part I) landed on theirs - two engines, two
  machines, one Pascal rate. Thank you for publishing careful
  measurements on this hardware; this paper exists in that same
  spirit.
