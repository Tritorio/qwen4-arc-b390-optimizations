# Build and run

## Download instead of building

The [release zip](https://github.com/Tritorio/qwen4-arc-b390-optimizations/releases/latest) holds llama.cpp `b13171` with patches 1-7: the 10 files built for this project laid over the official `b13171` Windows Vulkan release, the draft-head token list `mtp-head-subset-ids.txt`, and the licence files.

SHA-256: `51ed1b6ce3ecbbfbc9df0c2be6bace1c8351c08f093c8a204f3c9183e9f424fc`

## Build

Requirements: Visual Studio Build Tools (with CMake and Ninja) and the Vulkan SDK (1.4.363.1 used here).

```bat
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
git checkout b13171
git am path\to\patches\*.patch

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGGML_VULKAN=ON -DGGML_NATIVE=OFF -DGGML_CPU=OFF -DGGML_BACKEND_DL=ON -DLLAMA_BUILD_BORINGSSL=ON
cmake --build build --target ggml-vulkan llama-server llama-perplexity
```

`git am path\to\patches\*.patch` needs a shell that expands the wildcard (Git Bash does).

With `GGML_CPU=OFF`, copy the files you built over a copy of the official `b13171` Windows Vulkan release, which supplies the CPU backend libraries.

## Run

Text only, 128K context:

```bat
set "LLAMA_MTP_HEAD_SUBSET=<dir>\mtp-head-subset-ids.txt"
set "LLAMA_MTP_HEAD_SUBSET_N=65536"
llama-server.exe -m <model.gguf> --ple <Qwen4 engram .gguf_file> ^
  --load-mode none --lazy-mode on -ot per_layer_token_embd=CPU ^
  -ngl 99 -c 131072 -np 1 --cache-ram 2700 -fa on -ctk q8_0 -ctv q8_0 ^
  --jinja --reasoning-format deepseek --no-reasoning-preserve ^
  --spec-type draft-mtp --spec-draft-n-max 3
```

With images, add `--mmproj <mmproj.gguf> -b 2048 -ub 768` (or `1536` if it fits).

Check the log for `MTP drafts use 65536 of 248320 output rows`.

### The draft-head token list

`LLAMA_MTP_HEAD_SUBSET` points to a text file of token ids, most useful first. The list used here is included in the release zip, not in the repository. It was made by tokenizing a code file and a documentation file, ordering ids by frequency, and filling the rest with the lowest unused ids. It only fits Qwen4's tokenizer (vocabulary 248,320). Leave both variables unset to draft with the full head.

A list that misses the needed tokens does not change the output, since the main model verifies every draft. It only lowers the acceptance rate.

## Check the log

| Log line | Meaning |
|---|---|
| `MTP drafts use 65536 of 248320 output rows` | The draft-head subset is active (patch 3) |
| `Flash Attention over K/V rows not supported` | Sparse attention covers the whole cache: patch 6 is not in the build |

## Switching a change off

| Variable | Effect |
|---|---|
| `GGML_VK_XE3_Q8_XEFA=0` | Turns off patch 1's matrix-unit attention for `q8_0` KV |
| `GGML_VK_Q6_MMVQ_MIN_K=0` | `q6_K` as in stock (patch 2) |
| unset `LLAMA_MTP_HEAD_SUBSET` | Draft with the full output head (patch 3) |
| `LLAMA_KV_ROWS_DISABLE=1` | Attention over the whole cache instead of row lists (patch 6) |
| `LLAMA_SHARE_COMPUTE_BUFFERS=0` | Separate draft compute buffers (patch 7) |

## Common errors

| Symptom | Cause and fix |
|---|---|
| `ErrorOutOfDeviceMemory` on a model that used to load | A GPU driver update can reset the shared GPU memory allowance (it dropped to 18 GB here). Run `llama-server --list-devices` and check the **free** value: about 27,300 MiB was normal on this machine, 17,627 MiB after the reset |
| HTTP 500, `Conflicting thinking settings: enable_thinking=false with reasoning_effort=...` | Qwen4's chat template rejects the combination. Remove `--reasoning-effort` from the server, or do not send `enable_thinking=false` |

## Memory limits on this machine

- llama-server ran out of GPU memory at about 26.8-26.9 GiB.
- With images, `Swift Q4_K_S` fits 128K context at `-ub 768`. At `-ub 1536`, an image plus a 62K prompt ran out of memory.
- Text only, it fits 192K. 256K failed.
