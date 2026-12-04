# Qwen4-35B-A3B on GTX 1080 Ti (Pascal) — fleet test

**Status: in progress (2026-12-04).** The paper and the raw suite
records land in this folder when the runs conclude.

## The question

Can Qwen4-35B-A3B (released 2026-12-03) serve usefully on
previous-decade consumer GPUs — paired GTX 1080 Ti cards (Pascal,
11 GiB each) — under llama.cpp, with a full-precision (f16) KV cache,
and how much context does that buy? A secondary question asks whether
a q8_0 KV cache is a viable trade for more context.

Standing constraint: every layer resident on the GPUs or the load
fails loudly — no CPU expert offload — because the point is to learn
what the cards themselves can hold.

## Apparatus (summary)

- Three dual-1080 Ti nodes (two CPU generations), llama.cpp v1.1.1
  built in-lab for the test, Q3_K_M quantization of the model with
  its per-layer embedding table anchored to CPU.
- A scripted suite exercises each node identically: serving check, a
  decode sample, and a needle retrieval at ~72% context fill, up a
  context ladder from 98,304 tokens.

The full method, the per-node results, and the mistakes section are
in the paper itself when it lands.
