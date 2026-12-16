# Benchmarks

Hardware is listed in the [README](README.md). All runs have vision off. Settings differ between sections, so **do not compare numbers across sections**.

Run-to-run noise on repeated runs: up to about 3% for writing speed, about 0.3% for long-prompt reading.

## Test conditions

| Results | Date | GPU driver |
|---|---|---|
| Patch 1, draft head, UD-IQ4_XS | 2026-12-13 and 14 | 32.0.101.9033 |
| Patched builds: step table, chat session, quality checks | 2026-12-15 | 32.0.101.9033 |
| Stock row of the step table | 2026-12-16 | 32.0.101.9261 |
| Writing speed after the 62K prompt (all builds) | 2026-12-16 | 32.0.101.9261 |

So the step table and every chart panel except the two "after the 62K prompt" ones compare stock on the newer driver with patched builds on the older one. The writing-speed runs also read the document and loaded the model, all builds on 9261, and give the same picture: stock took 2.1-2.2x as long to read it as patches 1-7 (276-287 s against 130-131 s), and 4.7-5.3x as long to load. Those runs used the chat API and read more slowly on stock than the step-table run, so their times are not mixed into the tables below. The patched builds have not been rerun on 9261 with the step-table method.

## Method

Every run starts its own `llama-server`, text only (no `--mmproj`, default batch sizes), at temperature 0 with MTP on.

**Short prompts** (512 tokens each, `ignore_eos`, `/completion`):

- Prose: `Write a detailed essay about the history of bridges, from ancient stone arches to modern suspension bridges.`
- Code: `Write a Python module that implements an LRU cache class with get, put and delete methods, type hints, docstrings and a set of unit tests using unittest.`

**Long document:** the document followed by `In three sentences, what is this text about?` (`/completion`). Gives reading speed and time to first token.

**Writing speed after the document** (chat API, thinking off, each answer cut at 256 tokens, one conversation so the document stays cached). `--reasoning-effort` was removed from the server command for this test, because the chat template rejects it together with thinking off.

1. Prose: `Write a long, detailed essay of at least 900 words explaining what this text is about, section by section, for a reader who has never used the software.`
2. Code: `Write a complete Python client module for the server described in the text: streaming and non-streaming chat, retries, timeouts, a command-line interface and unit tests. Reply with code only.`
3. Prose: `Now write a long, detailed guide of at least 900 words advising a newcomer how to choose a hardware backend and tune performance, based on the text.`
4. Code: `Write a complete Bash script that downloads, builds, starts and benchmarks the server described in the text, with option parsing and error handling. Reply with code only.`

**Peak GPU memory:** the Windows "GPU Process Memory" counters (shared plus dedicated), sampled every 2 s.

## At a glance

![Original setup against the optimized setup](charts/start-vs-optimized.svg)

![Stock build against the patched builds](charts/later-patches.svg)

## Upstream changes, one step at a time (2026-12-15)

64K context, no `--mmproj`, default batch sizes (`-ub 512`), draft head 65,536, 3 drafts, temperature 0. Each run: load, 512 tokens of prose and of code, then a 62,169-token document. Raw data: [data/steps.jsonl](data/steps.jsonl).

"Stock" is the official `b13132` release with the original settings (2 MTP drafts, `--load-mode mmap`), measured a day later on a newer driver (2026-12-16, one run) with the same prompts, context and batch sizes. Raw data: [data/stock.jsonl](data/stock.jsonl).

"Fork" is patches 1-3. "Combined" is patches 1-7, the build in use.

| Model | Build | Load s | Peak GPU GiB | Prose t/s | Code t/s | 62K read t/s | First token s |
|---|---|---|---|---|---|---|---|
| Swift Q4_K_S | Stock | 70.0 | 22.83 | 41.0 | 46.1 | 244 | 255.3 |
| Swift Q4_K_S | Fork, run 1 | 19.6 | 23.21 | 39.8 | 57.5 | 438 | 141.9 |
| Swift Q4_K_S | Fork, run 2 | 13.9 | 23.21 | 40.3 | 59.1 | 439 | 141.7 |
| Swift Q4_K_S | Combined | 13.3 | 23.17 | 40.8 | 56.1 | 485 | 128.3 |
| Qwen4 UD-Q4_K_M | Stock | 73.1 | 23.72 | 35.9 | 42.1 | 244 | 255.2 |
| Qwen4 UD-Q4_K_M | Fork, run 1 | 14.4 | 24.18 | 38.0 | 54.8 | 432 | 144.0 |
| Qwen4 UD-Q4_K_M | Fork, run 2 | 14.4 | 24.18 | 37.6 | 54.2 | 433 | 143.6 |
| Qwen4 UD-Q4_K_M | Combined | 13.9 | 24.15 | 36.7 | 53.5 | 481 | 129.3 |

Against stock, the current build reads the long prompt 2.0x faster and writes code 22-27% faster. Short prose is about the same, and peak memory is about 0.4 GiB higher.

The read gain over the fork build comes from the K/V row lists: with `LLAMA_KV_ROWS_DISABLE=1`, reading returns to the old speed.

The `doc_gen` figure in these raw files comes from a single answer, so it is not used: it depends heavily on what that answer happens to be. Writing speed after the document was measured separately, below.

## Writing speed after the 62K prompt (2026-12-16)

After reading the document, each build wrote 2 prose and 2 code answers of 256 tokens. 64K context, temperature 0, MTP on, thinking off. One run per build. Raw data: [data/after-document.jsonl](data/after-document.jsonl).

| Model | Build | Prose t/s | Code t/s |
|---|---|---|---|
| Swift Q4_K_S | Stock | 33.5 | 41.3 |
| Swift Q4_K_S | Fork | 36.2 | 44.0 |
| Swift Q4_K_S | Combined | 36.5 | 46.8 |
| Qwen4 UD-Q4_K_M | Stock | 32.0 | 37.4 |
| Qwen4 UD-Q4_K_M | Fork | 33.7 | 43.8 |
| Qwen4 UD-Q4_K_M | Combined | 34.5 | 42.2 |

Against stock, the current build writes prose 8-9% faster and code about 13% faster. The builds wrote different text, so small differences between them are within what the text alone can change.

## Newer official release: b13368 (v1.2.0), 2026-12-16

Swift Q4_K_S, the current Swift settings, driver 32.0.101.9261, one run each. It includes the changes of patches 4-7, but not patches 1-3, so the draft-head list is not used.

| | Stock b13132 | Patches 1-7 | Official b13368 |
|---|---|---|---|
| Read the 62K document | 244 t/s | 482 t/s | 479 t/s |
| Prose after the document | 33.5 t/s | 36.5 t/s | 33.3 t/s |
| Code after the document | 41.3 t/s | 46.8 t/s | 41.8 t/s |
| Prose, short prompt | 41.0 t/s | 43.1-43.9 t/s | 39.3 t/s |
| Code, short prompt | 46.1 t/s | 55.9-56.8 t/s | 51.7 t/s |

The newer release reads as fast as the patched build. The patched build writes about 9-12% faster. The short-prompt and reading figures of the patched build here were measured again on 9261, on the same day as b13368.

**Patch 1 is no longer needed for reading speed when the K/V row lists are on** (62K read on the patched build, driver 9261):

| | Row lists on | Row lists off (`LLAMA_KV_ROWS_DISABLE=1`) |
|---|---|---|
| Patch 1 on | 482 t/s | not measured on 9261 |
| Patch 1 off (`GGML_VK_XE3_Q8_XEFA=0`) | 488 t/s | 247 t/s |

## Three-turn chat session (2026-12-15)

A closer test of real use. A 62K-token first prompt, then two follow-ups, through the chat API with thinking on (effort `xhigh` for Swift, `high` for Q4_K_M), MTP on, temperature 0. Raw data: [data/session.jsonl](data/session.jsonl).

| Model | Build | Session s | First read s | Writing t/s | Drafts accepted |
|---|---|---|---|---|---|
| Swift | Fork | 199.4 | 143.8 | 42.2 | 65.8% |
| Swift | Combined | 179.6 (-9.9%) | 130.8 | 43.8 | 69.6% |
| Q4_K_M | Fork | 203.9 | 145.6 | 41.5 | 67.8% |
| Q4_K_M | Combined | 184.9 (-9.3%) | 131.8 | 41.6 | 68.1% |

One run each. The two builds wrote different text of different length.

## First pass: UD-IQ4_XS at 128K (2026-12-14)

Original setup against patches 1-3, 3 drafts, `--load-mode none`. 128K context, `-ub 1536`, temperature 0. Short prompts: average of 2 runs; the rest 1 run.

| | Original | Patches 1-3 |
|---|---|---|
| Load time | 54.8 s | 14.2 s |
| Prose, 512 tokens | 37.1 t/s | 40.4 t/s |
| Code, 512 tokens | 48.7 t/s | 62.3 t/s |
| Read a 62K-token document | 222 t/s, 280 s to first token | 486 t/s, 128 s |
| Writing after that read (64 tokens, weak evidence) | 32.3 t/s | 36.4 t/s |
| Peak GPU memory | 23.58 GiB | 24.01 GiB |

## Draft head size and draft count (2026-12-14)

`UD-IQ4_XS`, patches 1-3, temperature 0, average of 2 runs, in t/s.

| Head rows, drafts | Short prose | Short code | Prose at 16K | Code at 16K |
|---|---|---|---|---|
| Full head, 2 | 37.8 | 51.1 | 42.6 | 38.1 |
| 65,536, 2 | 42.0 | 56.8 | 46.8 | 41.1 |
| 65,536, 3 | 40.3 | 64.7 | 52.2 | 43.3 |

Full head and 65,536 rows produced identical text. 2 and 3 drafts also produced identical text.

## Matrix-unit attention for q8_0 KV (patch 1, 2026-12-13)

62,174-token prompt, 2 drafts, `q8_0` KV, same DLL with the path on and off.

| | On | Off | `f16` KV, official build |
|---|---|---|---|
| Prompt t/s | 452 / 472 | 212 / 212 | 435 / 450 |
| Generation t/s | 33.9 / 34.6 | 36.6 / 36.9 | 37.9 / 39.3 |
| Drafts accepted | 137/234 | 146/218 | 155/200 |
| GPU memory | 22.25 GiB | 22.25 GiB | 23.03 GiB |

The lower generation speed with the path on came with a lower draft acceptance on this prompt. One prompt is not enough to say whether that is chance.

## Quality

### Which changes keep the output identical

| Change | Result |
|---|---|
| `q6_K` rule (patch 2) | Identical text |
| Draft head subset (patch 3) | Identical text |
| Scheduler (#34398) | Identical text |
| `xe_fa` for `q8_0` KV (patch 1) | **Different by construction** (another order of additions) |
| K/V row lists (#34421) | **Different**: attention covers selected rows instead of the whole cache |

With row lists disabled, the combined build matches the fork build in the probability check (mean KL about 0).

### K/V row lists: combined build against the fork build

| Model | Test | Mean KL divergence | Same top token |
|---|---|---|---|
| Swift | 4K tokens, `llama-perplexity` | 0.0236 | 95.7% |
| Swift | 62K context, through the server, 512 positions | 0.0232 | 95.3% |
| Q4_K_M | 4K tokens | 0.0243 | 95.7% |
| Q4_K_M | 62K context | 0.0062 | 99.2% |

For scale:

| Comparison | Mean KL | Same top token |
|---|---|---|
| Fork build, `xe_fa` against the stock attention shader (Swift, 4K) | 0.0245 | 95.6% |
| Fork build against itself, batched against token by token (Swift, 62K) | 0.056 | 93.8% |
| Fork build against itself, batched against token by token (Q4_K_M, 62K) | 0.0061 | 99.4% |

Perplexity at 4K rose by about 0.2% (Swift) and about 0.4% (Q4_K_M). These are corrected for a 0.14% offset seen between two runs with identical probabilities; the test's error is about ±0.2%. A very small quality cost cannot be ruled out.

### What these checks do not show

- Which attention shader is more accurate. A comparison against an `f16` reference with cooperative matrices off could not rank them: every variant sat about 0.037 KL from it.
- Task quality. These are probability checks on a single text per test.

Raw data: [data/kl-4k.jsonl](data/kl-4k.jsonl), [data/kl-62k.jsonl](data/kl-62k.jsonl). The 4K file holds the Swift run of the row-list change only; the other 4K figures come from run logs that are not included.

## Test inputs

The long document is a private text file of 62K tokens (SHA-256 starts `aecf4ddcdea8fa5f`) and is not included. To repeat the tests, use any text of similar length. Absolute numbers will differ.
