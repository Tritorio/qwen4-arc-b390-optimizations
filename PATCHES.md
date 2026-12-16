# Patches and settings

Apply the patches in order on llama.cpp `b13171`. Patches 1-3 were written for this project with Claude. Patches 4-7 are upstream pull requests, cherry-picked; see each patch header for authors and details.

**Note, 2026-12-16.** Patch 1 is no longer needed for reading speed when the K/V row lists (patch 6) are on: with `GGML_VK_XE3_Q8_XEFA=0` the 62K read measured 488 t/s, against 482 t/s with patch 1 on. With row lists also off it fell to 247 t/s. Either change alone gives the speed, and the gains do not add up. Since patch 1 changes the output, you may prefer to switch it off (tested on Swift only). The figures for patch 1 below are from before patch 6 was added. Patches 2 and 3 are not in `b13368`; patches 4-7 are.

## What changed

### Fork patches

| Patch | Change | Measured effect | Same output? | Switch |
|---|---|---|---|---|
| 1 | Prompt batches with a `q8_0` KV cache use the Xe matrix-unit attention shader (`xe_fa`) on the f16 scratch copy Vulkan already makes | 64K-token read 212 → 452-472 t/s at the same memory | **No** | `GGML_VK_XE3_Q8_XEFA=0` turns it off |
| 2 | `q6_K` uses the int8 matrix-vector path only for `k >= 1024` | Generation +1.5% | Yes | `GGML_VK_Q6_MMVQ_MIN_K` (default 1024, `0` = stock) |
| 3 | MTP drafting computes only a 65,536-row subset of the output head; the main model still verifies every draft | Generation about +8-11% | Yes | `LLAMA_MTP_HEAD_SUBSET=<id file>`, `LLAMA_MTP_HEAD_SUBSET_N=65536` |

Patch 1 also adds test cases to `test-backend-ops` and some tuning variables used during the work (`GGML_VK_RM_STDQ`, `GGML_VK_RM_KQ`, `GGML_VK_DMMV_WG`, `GGML_VK_XE3_FA_DEBUG`).

### Upstream changes cherry-picked onto the fork

These are other people's work, already in upstream llama.cpp or on its master branch.

| Patch | Upstream PR | Author | Why | Effect here |
|---|---|---|---|---|
| 4 | [#34398](https://github.com/ggml-org/llama.cpp/pull/34398) scheduler grows in place | Pascal | Low-risk update | Output identical, speed unchanged |
| 5 | [#34371](https://github.com/ggml-org/llama.cpp/pull/34371) dequant+transpose path for KV | Animesh Pathak | Needed by patch 6 | - |
| 6 | [#34421](https://github.com/ggml-org/llama.cpp/pull/34421) Vulkan `top_k_rows` | Jeff Bolz | Without it, the log says `Flash Attention over K/V rows not supported` and sparse attention covers the whole cache | 62K read +11%. **Output differs** |
| 7 | [#34202](https://github.com/ggml-org/llama.cpp/pull/34202) draft context shares compute buffers | Aman Gupta | Saves memory | About 0.15 GiB saved at `-ub 512` |

### Settings (no code change)

| Setting | Effect |
|---|---|
| `--load-mode none` | Load without mmap: about 55 s → 14-17 s, and no double-counted memory |
| `--spec-draft-n-max 3` (was 2) | Faster on code and long context, slightly slower on short prose. See the [table](BENCHMARKS.md#draft-head-size-and-draft-count-2026-12-14) |
| `-ctk q8_0 -ctv q8_0` | Fits 128K context in memory |
| `-ot per_layer_token_embd=CPU` with `--ple <engram file>` | Keeps the n-gram table on the CPU side |
| No `--mmproj`, `-ub 512` when images are not needed | One answer after a 62K prompt wrote at 56.1 t/s against 42.2 t/s at `-ub 1536` (one comparison, cause unknown) |

## Why each change

The starting point for all of them: the iGPU shares system RAM, so memory is tight and memory bandwidth limits speed.

**Patch 1, `xe_fa` for `q8_0` KV.** An `f16` cache read a 64K prompt fast but did not leave room for 128K context. A `q8_0` cache fit, but its reading speed was less than half (212 against 435-450 t/s). Vulkan already makes an `f16` scratch copy of `q8_0` K/V for prompt batches, yet did not run the matrix-unit shader on it. Using that shader gets the speed back at the `q8_0` memory size.

**Patch 2, `q6_K` path only for large matrices.** Profiling showed one small `q6_K` matrix (8192x256) running slowly on the int8 path: 2.16 ms per token, against 1.73 ms on the other path. Large matrices such as the output head stay on the int8 path.

**Patch 3, draft-head subset.** The output head is one of the larger costs of every pass, and MTP drafting ran all 248,320 rows of it just to guess the next tokens. Most likely tokens are in a much smaller set. 65,536 rows shrink the draft head from 398 MiB to 105 MiB. A wrong or missing guess costs a little speed, never output, because the main model checks it with the full head.

**Patch 4, scheduler grows in place.** Taken in the same upstream update as a low-risk change. It gave no speed gain here.

**Patch 5, dequant+transpose path.** Not wanted for itself: patch 6 builds on it.

**Patch 6, Vulkan `top_k_rows`.** Qwen4 has sparse-attention layers meant to look only at the most relevant parts of the cache. Vulkan lacked the operation that picks those rows, so the model attended over the whole cache. With it, long prompts read faster. The output differs because the computation now follows the sparse design.

**Patch 7, shared draft buffers.** The drafting context reserved its own compute buffers. Sharing the main model's buffers frees memory, though only about 0.15 GiB at the batch size measured.

**`--load-mode none`.** With the default memory mapping, loading was slow and the model was counted twice in memory, which matters when the GPU uses system RAM.

**3 drafts instead of 2.** With patch 3 each draft pass is cheaper, so guessing one token further pays off where guesses are usually right (code, long context). On short prose they are often wrong, and it costs a little.

**`q8_0` KV cache.** It is what makes 128K context fit.

**N-gram table on the CPU (`--ple`, `-ot`).** The table is large and is only looked up, not computed with, so it does not need GPU memory.

**Smaller batches without images.** The large `-ub` is only there for image tokens. Without images, the default used less memory (22.5 against 24.0 GiB). It also wrote faster after a long prompt in one comparison of single answers, which is weak evidence because writing speed depends a lot on the answer text.

## What did not help

| Tried | Result |
|---|---|
| SYCL backend | Read long prompts 2-3.4x faster than stock Vulkan but generated more slowly, and its output varied from run to run. Dropped |
| DFlash2 drafter instead of MTP | About 3% slower on average, even with an attention tap added |
| 16K or 32K draft head, 4 drafts | Within noise |
| `-ub 4096` | Slower |
| `f16` KV cache | Fast reading, but 128K left 0.03 GiB free |
| Matrix-vector workgroup sizes | Within ±3% |
| Upstream `RMS_NORM_MUL_ROPE` fusion (`2fff9e6`) | Changed the output with no real gain; left out |
| This fork for Gemma 4, Ornith 1.5, Qwen 3.5 | No net gain: Ornith and Qwen 3.5 read prompts 14-31% more slowly |

## Open items

- Why `-ub` changes writing speed after a long prompt.
- Let the `xe_fa` shader also serve the K/V row-list path, which currently skips it.
- Re-measure on a newer Intel driver.
- Coverage of the row-selection case with `q8_0` attention in `test-backend-ops`.

