# Changelog

## 2026-12-04 (preliminary report)

- Qwen4 study: **preliminary report published** for Parts II and III — factorial state (A complete; B at 3/4 plus a control run), preliminary grades (needle 0/5, fabricated citations in the largest report), the harness loop artifact and its mid-study fix, the draft-mtp finding (no MTP head in the Chungulus set; IQ3_XXS segfault and ~1.3 tok/s on llama.cpp), the page-cache diet measurements, and the first Strata serving results on Pascal (dual-GPU layer split: 62.2 tok/s decode, 345.7 tok/s prompt, 4.95 GiB RSS on the 16 GB node).

## 2026-12-04 (acknowledgement)

- Qwen4 study: references and acknowledgements added to the paper -
  @nwada1994's published GTX 1080 Ti measurements (Niko1221/Strata
  issues #6585 and #6769), this study's one outside cross-check,
  credited with thanks, at the lab director's direction.


## 2026-12-04 (restructure)

- The Qwen4 paper gets its own folder under a proper name —
  `qwen4-35b-a3b-on-pascal/` — and becomes a two-part study: Part I
  is the fleet test (published earlier today); Part II is the
  orchestrator review factorial (16 runs: KV/context x reasoning
  effort x MTP), designed today, whose results land in the same
  paper. It all goes together.

## 2026-12-04 (later)

- Qwen4-35B-A3B on GTX 1080 Ti (Pascal) fleet test: **published** —
  paper.md plus the raw suite records in data/. Final results: the
  98,304 anchor passes on all three nodes; f16 proven to 131,072
  tokens; q8_0 proven to 196,608; 262,144 q8_0 does not fit. The
  paper includes the full account of the v1 harness gate's false
  negative and its correction.

## 2026-12-04

- Repository created for the lab's research, so studies live in one
  discoverable place instead of inside the toolbox repository. Named
  `research` to keep it distinct from the lab's newspaper.
- Qwen4-35B-A3B on GTX 1080 Ti (Pascal) fleet test: study folder
  opened; the experiment is in progress, the report and raw records
  land when it concludes.
- Model bake-off: preliminary results posted — the load/serving
  matrix from the 2026-12-03 switch test. Scored benchmark runs have
  not started.
