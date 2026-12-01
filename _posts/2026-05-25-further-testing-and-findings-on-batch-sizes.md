---
layout: post
title: "Further testing and findings on batch sizes"
date: 2026-05-25 10:00:00 +0100
categories: [AI, LLM, technical]
---

**TL;DR:** Batch sizes depend on hardware, use case, and model. Benchmark your specific setup — defaults may be leaving context on the table.

From what I've gathered, **smaller** batch sizes *might* be beneficial in these cases: discrete GPUs, memory constraints, and optimizing for context. **Higher** batch sizes *might* be necessary for unified-memory devices, multi-user setups, and when memory isn't a concern. Throughput seems unaffected — or at least within the margin of error.

*See the sources section for more details.*

For my specific hardware (a 5950X with 64 GB, a 5070 Ti + a 3060 12 GB on PCIe 3 x1), the sweet spot seems to be around `b = 128, ub = 512` and `b = 256, ub = 128`, which yields around a +30% real-world increase in context size with no loss in throughput for Gemma 4 31B. With a Nemotron 4B BF16 model — which fits on a single GPU — the results are slightly different, but lower batch sizes still perform better: `b = 256–1024, ub = 256`.

## Sources and further reading

1. **NVIDIA TensorRT** — [performance optimization docs](https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/optimization.html)

   > On NVIDIA Ada Lovelace or later GPUs, decreasing the batch size can improve the throughput significantly if the smaller batch sizes help the GPU cache the input/output values in the L2 cache.

2. **MLX** — [unified memory usage](https://ml-explore.github.io/mlx/build/html/usage/unified_memory.html)

   > Higher batch sizes might be needed to correctly dispatch work to the GPU. The first matmul operation is a good fit for the GPU since it's more compute dense; the second sequence of operations is a better fit for the CPU, since they are very small and would probably be overhead-bound on the GPU.

   ```python
   a = mx.random.uniform(shape=(4096, 512))
   b = mx.random.uniform(shape=(512, 4))
   ```

3. **Microsoft** — [arXiv:2412.03594 — token batching](https://arxiv.org/pdf/2412.03594)

   > The target of the token-batching is to enlarge the number of tokens in the batch under the constraint of GPU memory size. Thus there are two main factors that matter for the token-batching procedure: whether the number of tokens is large enough in the batch to saturate the GPU, indicating the current status of the token-batch; and whether the remaining memory is enough to accommodate more prefill chunks, indicating if the status can be improved.

   It also references a [vLLM discussion](https://github.com/vllm-project/vllm/issues/6801).

4. **SYCL** — [batched kernels](https://hal.science/hal-05015978/document)

   > There are still incentives to limit allocations in shmem/lds or registers. First because there is a limit to the size of these memories. In addition, the larger the allocations per work-group or work-item, the fewer threads can fit in parallel in the physical memory of a single GPU streaming multiprocessor / compute unit (SM/CU). This limits GPU occupancy and has an impact on performance.

5. **llama.cpp** — [discussion #21112](https://github.com/ggml-org/llama.cpp/discussions/21112#discussioncomment-17085599)

---

<p style="text-align:center">∎</p>
