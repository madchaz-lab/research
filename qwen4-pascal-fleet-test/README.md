# Qwen4-35B-A3B on GTX 1080 Ti (Pascal) — fleet test

**Status: complete (2026-12-04).** The paper is [paper.md](paper.md);
the raw suite records are in [data/](data/).

## The question

Can Qwen4-35B-A3B (released 2026-12-03) serve usefully on
previous-decade consumer GPUs — paired GTX 1080 Ti cards (Pascal,
11 GiB each) — under llama.cpp, with a full-precision (f16) KV cache,
and how much context does that buy? A secondary question asks whether
a q8_0 KV cache is a viable trade for more context.

Standing constraint: every layer resident on the GPUs or the load
fails loudly — no CPU expert offload — because the point is to learn
what the cards themselves can hold.

## Headline results

- **It serves, on all three test nodes.** The 98,304-token anchor
  configuration passes the full battery (serving, exact needle
  retrieval, decode, VRAM) on every node.
- **f16 ceiling (proven): 131,072 tokens** — needle exact in a
  77,019-token prompt, 10,353/9,889 MiB per card.
- **q8_0 ceiling (proven): 196,608 tokens** — needle exact in a
  115,476-token prompt, 10,553/10,081 MiB per card; 262,144 does not
  fit. The q8 trade buys ~65K more *usable* context.
- Warm decode ~14 tok/s on short prompts, with a ~4x first-request
  penalty after every load.
- The first version of the test harness marked every run FAIL on a
  defective sanity gate — a false negative, proven and dissected in
  the paper's mistakes section (§5.2), which is the section we'd
  most like other people to read before writing their own gates.
