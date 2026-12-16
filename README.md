# Faster Qwen4 35B-A3B on Intel Arc B390 (llama.cpp, Vulkan)

Patches, settings and measurements for running Qwen4 35B-A3B on a Panther Lake laptop iGPU with llama.cpp's Vulkan backend.

**About this project.** I am not a programmer. I used Claude (Anthropic's AI) to see whether any optimization was possible for this laptop, since the main optimizations are for Mac, NVIDIA and AMD hardware. The patches made for this project were written with Claude, and I have not reviewed the code as a developer would. Treat them as experimental, and corrections from people who know this code are welcome.

This is work on one laptop with a small number of test prompts, not a general benchmark. The patches are not submitted upstream by this project.

## Update, 2026-12-16: the latest official release

llama.cpp `v1.2.0` (build `b13368`) **already reads long prompts as fast as this patched build**, without any of these patches: 479 against 482 t/s for a 62K-token document. **For reading speed, you no longer need this project.** The gain comes from the K/V row lists ([#34421](https://github.com/ggml-org/llama.cpp/pull/34421), patch 6 here), now part of llama.cpp.

**Writing is still faster with the patched build**, by about 9-12%. In writing speed the new release is close to the old stock build, except on short code (51.7 against 46.1 t/s).

Tested on Swift Q4_K_S only, one run each. Figures and method: [BENCHMARKS.md](BENCHMARKS.md#newer-official-release-b13368-v120-2026-12-16).

![Stock, patched and newer official builds](charts/later-patches.svg)

The rest of this page compares against the older stock build `b13132`.

![Original setup against the optimized setup](charts/start-vs-optimized.svg)

## Results

64K context, vision off, `-ub 512`. Original setup: official build `b13132`, 2 MTP drafts, `--load-mode mmap`. Optimized: `b13171` with patches 1-7, 3 drafts, `--load-mode none`.

| | Swift Q4_K_S, original | Swift, optimized | UD-Q4_K_M, original | UD-Q4_K_M, optimized |
|---|---|---|---|---|
| Model load | 70.0 s | 13.3 s | 73.1 s | 13.9 s |
| Read a 62K-token document | 244 t/s | 485 t/s | 244 t/s | 481 t/s |
| Time to first token | 255 s | 128 s | 255 s | 129 s |
| Prose after the document | 33.5 t/s | 36.5 t/s | 32.0 t/s | 34.5 t/s |
| Code after the document | 41.3 t/s | 46.8 t/s | 37.4 t/s | 42.2 t/s |
| Prose, short prompt | 41.0 t/s | 40.8 t/s | 35.9 t/s | 36.7 t/s |
| Code, short prompt | 46.1 t/s | 56.1 t/s | 42.1 t/s | 53.5 t/s |
| Peak GPU memory | 22.83 GiB | 23.17 GiB | 23.72 GiB | 24.15 GiB |

Most rows are one run each. The "after the document" rows compare both setups on the same driver and day. The other rows compare runs made on two driver versions, see [Test conditions](BENCHMARKS.md#test-conditions).

**Not all of this is bit-identical.** Two changes alter the numerics. Read [Quality](BENCHMARKS.md#quality) before using them.

## Documentation

| Document | Contents |
|---|---|
| [BUILD.md](BUILD.md) | Building, running, checking the log, common errors, memory limits |
| [PATCHES.md](PATCHES.md) | Each patch and setting, why it is there, switches, what did not help |
| [BENCHMARKS.md](BENCHMARKS.md) | Test method, all results, quality checks, limits |

```
patches/   7 patches on top of llama.cpp b13171
data/      raw results (JSON lines)
charts/    the two SVG charts
```

## Hardware and software

| | |
|---|---|
| CPU / GPU | Intel Core Ultra X7 358H, Arc B390 iGPU (Xe3, 12 Xe cores, shares system RAM) |
| RAM | 32 GB LPDDR5X at 9600 MT/s (31.5 GiB usable by Windows, 27.4 GiB shared with the GPU) |
| OS | Windows 11 |
| GPU driver | 32.0.101.9033 (until 2026-12-15), 32.0.101.9261 (from 2026-12-16) |
| Display | 2560×1440 (QHD) at 60 Hz, on a 4K-capable monitor |
| Base | llama.cpp tag `b13171` (commit `88405c1`), Vulkan |
| Models | Qwen4 35B-A3B fine-tune "Swift" `Q4_K_S`, and Unsloth `UD-Q4_K_M` / `UD-IQ4_XS` |

### Memory bandwidth

| | GB/s | Share of theoretical |
|---|---|---|
| Theoretical peak (LPDDR5X 9600 MT/s, 128-bit) | 153.6 | 100% |
| Practical maximum (Intel VTune DRAM probe) | 134-137 | 87-89% |
| GPU reading large buffers (own Vulkan test) | 113-114 | 74% |
| Average while generating code (VTune, DRAM total) | 82.8 | 54% |
| Average while generating prose (VTune, GPU reads) | 75.4 | 49% |

Measured 2026-12-13 and 14 on driver 32.0.101.9033; the two generation figures are with patches 1-3 (62 t/s code, 43.5 t/s prose). The two averages count different things, so they are not directly comparable.

**Display setting matters.** The iGPU and the screen share the same memory, so a higher resolution or refresh rate uses more memory bandwidth and can lower model speed. All tests here ran at QHD and 60 Hz.

Calculated bandwidth for sending the picture to the screen (width × height × 4 bytes per pixel × refresh rate), with its share of the 153.6 GB/s theoretical peak (9600 MT/s on a 128-bit bus):

| Resolution | 60 Hz | 120 Hz | 240 Hz |
|---|---|---|---|
| QHD (2560×1440) | 0.88 GB/s (0.6%) | 1.77 GB/s (1.2%) | 3.54 GB/s (2.3%) |
| 4K (3840×2160) | 1.99 GB/s (1.3%) | 3.98 GB/s (2.6%) | 7.96 GB/s (5.2%) |

These are estimates for one uncompressed 8-bit or 10-bit image. Window composition adds traffic when the screen content changes, and framebuffer compression or panel self-refresh can reduce it. HDR with 16-bit floating point uses twice as much. The effect on model speed was not measured.

## Ready-compiled download

A Windows x64 Vulkan build with all 7 patches is on the [Releases page](https://github.com/Tritorio/qwen4-arc-b390-optimizations/releases/latest), so you do not need to compile anything. Unzip it and follow [Run](BUILD.md#run). It is unofficial, unsigned and tested on this one machine only.

## Quick start

1. Build llama.cpp with the patches ([BUILD.md](BUILD.md#build)).
2. Run `llama-server` with the flags in [BUILD.md](BUILD.md#run).
3. Check the log lines listed in [BUILD.md](BUILD.md#check-the-log).

## License

The patches modify [llama.cpp](https://github.com/ggml-org/llama.cpp), which is MIT licensed. See [LICENSE](LICENSE). Patches 4-7 are other people's upstream work and keep their authors.
