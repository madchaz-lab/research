# Local model bake-off — preliminary results

**Status: preliminary (2026-12-04).** What follows is the
load/serving matrix only: which candidate models load and serve on
the lab's dual-GTX 1080 Ti test nodes (11 GiB per card) under the
standing rule that every layer stays resident on the GPUs — a model
that needs CPU offload to fit is a fail here, by design. The scored
benchmark runs (a shared task set, fresh per-model memory banks,
one constant extraction model) have **not started for any arm**;
nothing below is a quality ranking.

## Loads and serves

| Candidate | Result |
|---|---|
| Glimmer-30B (baseline, the incumbent) | Serves at 131,072 context, f16 KV |
| Qwen3.8-27B, Q4_K_M | Serves (81,920 context, f16 KV) |
| Swift-1.5, Q4_K_M | Serves; file integrity verified by a live switch test |
| Qwen3-8B / Qwen3-14B | Serve (switch-chain test) |
| Glimmer + comb1 adapter | Serves; a narration-behavior question about the adapter is noted and not yet isolated |
| Qwen4-35B-A3B, Q3_K_M | Serves at 98,304 context — see its own study in this repository |

## Loads only in a reduced envelope

| Candidate | Result |
|---|---|
| Qwen3.8-27B + OpenCode adapter | Loads at 40,960 context; out of memory at 81,920 |
| Qwen3.8-27B + SuperAdapter | Fails at 81,920 (KV out of memory); a 40,960 probe is planned, not yet run |

## Does not load

| Candidate | Result |
|---|---|
| Inkling | Fails at load at any context: a single ~13 GB allocation against an 11 GiB card. Ruled out |
| Caveling | Ruled out with Inkling (same base) |

## Not yet tested

- ISTA GSQ-RCO IQ3_S — not downloaded
- DaisyRose-27B — not downloaded
- Qwen Concept 27B — not downloaded
- Looped Qwen — no adapter file exists to test

The full report, with the scored results and the raw data, replaces
this page when the study concludes.
