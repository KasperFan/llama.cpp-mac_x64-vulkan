English | [简体中文](readme.zh-CN.md)

# Unofficial llama.cpp Build with Vulkan for macOS x64

Based on [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)
for the original CI workflow, with builds moved to a self-hosted runner. The
llama.cpp sources it builds are
[MIT licensed](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE).

Prebuilt binaries are published to
[Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases).
Longer guides live in the [wiki](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/wiki).

- Daily builds based on the latest llama.cpp tag to enable vulkan for macOS x64

- **This fork builds on a self-hosted Intel macOS runner** instead of the GitHub-hosted
  `macos-15-intel` image, which will be retired in August 2027
  (https://github.com/actions/runner-images/issues/13045)

Three artifacts per tag:

- `llama-<tag>-bin-macos-x64-vulkan.zip` — built daily with `GGML_NATIVE=ON`, tuned for
  the build machine's CPU (see [CPU compatibility](#cpu-compatibility))

- `llama-<tag>-bin-macos-x64-vulkan-multiarch.zip` — built on demand by the
  **Build llama.cpp with Vulkan on macOS x64 (multiarch)** workflow; ships the CPU backend for every x86
  microarchitecture and picks the best one at runtime, so it runs on any Intel Mac

- `llama-<tag>-bin-macos-x64-metal-vulkan.zip` — built on demand by the
  **Build llama.cpp with Metal + Vulkan on macOS x64** workflow; one binary that contains both
  backends (see [Metal vs Vulkan](#metal-vs-vulkan-in-one-binary))

## Metal vs Vulkan in one binary

The `metal-vulkan` artifact contains both backends in a single binary. Pick one per run:

| Backend | Flag | Notes |
|---|---|---|
| Vulkan | `--device Vulkan0` | Recommended on Intel Macs; fastest prompt processing |
| Metal | `--device MTL0 --load-mode none` | `--load-mode none` is required: the default `mmap` is ~12x slower on AMD dGPUs |

```bash
./llama-cli --list-devices                                  # MTL0, Vulkan0, Vulkan1, BLAS
./llama-cli -m model.gguf --device Vulkan0 -p "..." -n 64
./llama-cli -m model.gguf --device MTL0 --load-mode none -p "..." -n 64
```

Without `--device`, llama.cpp picks the first device, which is Metal. Measured on the
build machine (Mac Pro 2019, Radeon VII, 16 GB) with DeepSeek-R1-7B Q4_K_M, prompt 128 /
generation 16: Vulkan 332 / 44 t/s, Metal 58 / 41 t/s with `--load-mode none`, and Metal
4.8 / 3.5 t/s with the default `mmap`.

## CPU compatibility

Builds inherit llama.cpp's default `GGML_NATIVE=ON`, so the daily artifact is tuned for
the CPU of the machine that produced it — not for one fixed model. Today that machine is
a Mac Pro 2019 (Xeon W-3223, AVX-512), so the daily artifact requires AVX-512 and will
crash with an illegal instruction on older Intel Macs.

If you need a build that runs everywhere, use the multiarch artifact instead. On the
build machine the two were measured at the same speed for GPU-offloaded inference, while
multiarch was ~2.6x faster than a plain baseline build for CPU-only inference.

## Self-hosted runner requirements

The workflow assumes the following are already installed on the runner:

- macOS 15 on Intel, with Xcode Command Line Tools

- Homebrew packages:
  `cmake libomp vulkan-headers glslang molten-vk shaderc vulkan-tools`, plus `gh`
  (used to resolve the latest llama.cpp tag); `libomp` is keg-only, so builds must pass
  `-DOpenMP_ROOT="$(brew --prefix libomp)"`

- A BoringSSL clone at `~/boringssl`

  Keeping a local copy avoids re-downloading BoringSSL on every build. The workflow
  points `FETCHCONTENT_SOURCE_DIR_BORINGSSL` at it and pins the clone to the
  `BORINGSSL_VERSION` declared in `vendor/cpp-httplib/CMakeLists.txt`, fetching the
  tag only when upstream has moved on.

## Building on Intel macOS

Homebrew dropped Intel support in 7.0.0 (September 2026), so a plain `brew install`
no longer finds prebuilt binaries on an Intel Mac. See
[Homebrew on Intel](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/wiki/Homebrew-on-Intel-en) for a setup that
pins Homebrew and the formula snapshot back to a working state.
