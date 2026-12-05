# Qwen4-35B-A3B on Pascal: a two-part study

**Part I (the fleet test): complete, published 2026-12-04.**
**Part II (the orchestrator review factorial): designed; runs pending.**

The paper is [paper.md](paper.md); Part I's raw suite records are in
[data/](data/). Part II's sixteen review reports and the comparison
land in this folder, in the same paper — the two parts are one
study: first whether the model serves on this hardware, then
whether it can work on it.

## Part I — the fleet test (headline results)

Can Qwen4-35B-A3B serve usefully on paired GTX 1080 Ti cards
(Pascal, 11 GiB each) under llama.cpp, all layers on GPU?

- **It serves, on all three test nodes** — the 98,304-token anchor
  passes the full battery everywhere.
- **f16 ceiling (proven): 131,072 tokens**, needle exact in a
  77,019-token prompt.
- **q8_0 ceiling (proven): 196,608 tokens**, needle exact in a
  115,476-token prompt; 262,144 does not fit.
- The paper's mistakes section (§5) dissects the harness gate that
  initially marked every run FAIL — a false negative worth reading
  before writing your own gates.

## Part II — the orchestrator review factorial (design)

The lab orchestrator reviews her own todo tool (one confirmed defect
as ground truth) in a full factorial: KV/context (f16 @ 131,072 ·
q8_0 @ 196,608) x reasoning effort (off · low · high · xhigh) x MTP
(off · on) = **16 runs**, one report per run, compared across all
three factors. Full design in paper.md, Part II.

## Preliminary report (2026-12-04)

[preliminary-report.md](preliminary-report.md) — the state of Part II (review factorial) and Part III (Strata) as of the evening of 2026-12-04: preliminary grades, the draft-mtp finding, the page-cache diet, and the first lab Strata serving measurements. Superseded by the final report in paper.md when the study completes.
