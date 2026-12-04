# Research

Experiments from a small home AI lab, written up and published
**regardless of the results** — a failure with a method section is
worth more than a success nobody can reproduce.

Every study here is published with:

- the exact software build and model files used (versions and hashes),
- the hardware it ran on,
- the raw records the conclusions rest on,
- and a section on the mistakes made along the way, so others can
  avoid them.

## Index

| Study | Date | Status | Result in one line |
|---|---|---|---|
| [Qwen4-35B-A3B on Pascal: a two-part study](qwen4-35b-a3b-on-pascal/) | 2026-12-04 | Part I published; Part II designed | Fleet test: serves on all nodes, f16 to 131,072, q8_0 to 196,608, needle exact at both ceilings. Review factorial: 16 runs, pending |
| [Local model bake-off](model-bakeoff/) | 2026-12-03 | Preliminary results | _load matrix posted; scored runs not started_ |

## Scope

This repository covers the experiments themselves. The lab's
day-to-day story — incidents, repairs, and the running narrative —
is reported separately by the lab's journalist, Chronoa, in
*The Temporal Record*.
