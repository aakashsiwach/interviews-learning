# Latency & Performance Optimization

[← GenAI Production index](README.md)

## 47. How do you reduce Time-To-First-Token (TTFT) and increase tokens per second (TPS)?

**TTFT (latency to start):**
- **Prompt / prefix caching (KV cache reuse)** for shared system prompts and context.
- Shorter prompts: fewer, reranked chunks.
- **FlashAttention** for faster prefill.
- Smaller or faster models for simple tasks; deploy close to users.
- Streaming to the client.

**TPS / throughput:**
- **Continuous (in-flight) batching**, as in vLLM and TGI.
- **PagedAttention** for efficient KV-cache memory, so more concurrent requests fit.
- **Quantization** (INT8/INT4, FP8) for less memory and faster decode.
- **Speculative decoding** for faster per-request decode.
- Tensor parallelism across GPUs.

Using a hosted API? Then your levers are prompt caching, model choice, shorter outputs, parallel calls, and streaming.

## 48. What is Speculative Decoding, and when is it most effective?

- A **small, fast draft model** proposes the next *k* tokens; the **large target model verifies them in one forward pass** and accepts the longest correct prefix (then adds its own next token).
- The output distribution is **identical** to the large model's, so there's no quality loss, only speed (often 2–3x).
- **Most effective** when the text is **predictable** (code, structured output, boilerplate, summarizing or extracting from context), giving a high acceptance rate, and at **low concurrency / batch size**, where the GPU has spare compute. At high batch sizes the gains shrink.
- Variants: Medusa heads, EAGLE, n-gram / prompt lookup decoding.

## 49. How does KV caching improve latency, and what are its memory implications?

- In autoregressive decoding, each new token needs attention over all previous tokens. The **KV cache stores the key/value tensors** from previous tokens so they aren't recomputed every step, which turns per-token cost from re-processing the whole sequence into processing one token.
- **Memory**: the cache grows **linearly with sequence length × batch size × layers × heads × head dim**. For long contexts and many concurrent users it can exceed the model weights and becomes the main limit on concurrency.
- **Mitigations**:
  - **MQA / GQA** (multi-query / grouped-query attention): share K/V heads, shrinking the cache by a large factor.
  - **PagedAttention** (vLLM): allocate the cache in pages, avoiding fragmentation and enabling sharing.
  - KV-cache quantization (FP8/INT8), sliding-window attention, offloading, and prefix sharing across requests.
