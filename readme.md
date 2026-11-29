English | [简体中文](readme.zh-CN.md)

# Unofficial llama.cpp Build with Vulkan for macOS x64

Forked from [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan).

Prebuilt binaries are published to
[Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases).

- Daily builds based on the latest llama.cpp tag to enable vulkan for macOS x64

- **This fork builds on a self-hosted Intel macOS runner** instead of the GitHub-hosted
  `macos-15-intel` image, which will be retired in August 2027
  (https://github.com/actions/runner-images/issues/13045)

## CPU compatibility

Builds inherit llama.cpp's default `GGML_NATIVE=ON`, so each artifact is tuned for
the CPU of the machine that produced it — not for one fixed model. Today that
machine is a Mac Pro 2019 (Xeon W-3223, AVX-512), so current artifacts require
AVX-512 and will crash with an illegal instruction on older Intel Macs.

To target a wider range of Intel Macs, add `-DGGML_NATIVE=OFF` (portable baseline)
or `-DGGML_CPU_ALL_VARIANTS=ON` (several CPU variants compiled in, picked at
runtime; noticeably slower to build) to the workflow's cmake arguments.

## Self-hosted runner requirements

The workflow assumes the following are already installed on the runner:

- macOS 15 on Intel, with Xcode Command Line Tools

- Homebrew packages:
  `cmake libomp vulkan-headers glslang molten-vk shaderc vulkan-tools`, plus `gh`
  (used to resolve the latest llama.cpp tag)

- A BoringSSL clone at `~/boringssl`

  Keeping a local copy avoids re-downloading BoringSSL on every build. The workflow
  points `FETCHCONTENT_SOURCE_DIR_BORINGSSL` at it and pins the clone to the
  `BORINGSSL_VERSION` declared in `vendor/cpp-httplib/CMakeLists.txt`, fetching the
  tag only when upstream has moved on.
