[English](readme.md) | 简体中文

# 非官方 llama.cpp macOS x64 Vulkan 构建

基于 [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)
的 CI workflow 修改而来，构建改为在自建 runner 上执行。所构建的 llama.cpp 本体为
[MIT 许可](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)。

构建产物发布在 [Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases)。
更长的指南放在 [wiki](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/wiki/Home-zh)。

- 每日基于 llama.cpp 最新 tag 构建，为 macOS x64 启用 Vulkan 后端

- **本 fork 使用自建的 Intel macOS runner 构建**，而不是 GitHub 托管的
  `macos-15-intel` 镜像（该镜像将于 2027 年 8 月退役，
  见 https://github.com/actions/runner-images/issues/13045）

每个 tag 下有两种产物：

- `llama-<tag>-bin-macos-x64-vulkan.zip` —— 每日自动构建，使用 `GGML_NATIVE=ON`，
  针对构建机的 CPU 调优（见下方「CPU 兼容性」）

- `llama-<tag>-bin-macos-x64-vulkan-multiarch.zip` —— 通过
  **Build multiarch (all CPU variants)** workflow 手动构建；包含所有 x86 微架构的
  CPU 后端，运行时自动选择最优的一个，因此可在任何 Intel Mac 上运行

## CPU 兼容性

构建沿用 llama.cpp 的默认设置 `GGML_NATIVE=ON`，因此每日产物是针对**构建机上那颗 CPU**
调优的，而不是针对某个固定型号。目前构建机是 Mac Pro 2019（Xeon W-3223，支持 AVX-512），
所以每日产物需要 AVX-512，在更老的 Intel Mac 上会因非法指令崩溃。

如果需要一份到处都能跑的构建，请改用 multiarch 产物。在构建机上实测：两者在 GPU 推理下
速度相同，而 multiarch 在纯 CPU 推理下比基线构建快约 **2.6 倍**。

## 自建 runner 要求

workflow 假定 runner 上已安装以下内容：

- Intel 平台的 macOS 15，以及 Xcode Command Line Tools

- Homebrew 包：`cmake libomp vulkan-headers glslang molten-vk shaderc vulkan-tools`，
  以及 `gh`（用于查询 llama.cpp 最新 tag）

- `~/boringssl` 下的 BoringSSL 副本

  保留本地副本可以避免每次构建都重新下载 BoringSSL。workflow 通过
  `FETCHCONTENT_SOURCE_DIR_BORINGSSL` 指向该副本，并把它钉在
  `vendor/cpp-httplib/CMakeLists.txt` 中声明的 `BORINGSSL_VERSION` 上，
  仅当上游版本变化时才拉取新 tag。

## 在 Intel macOS 上构建

Homebrew 7.0.0（2026 年 9 月）起不再支持 Intel，普通 `brew install` 已经找不到预编译包。
配置方法见 [Homebrew on Intel](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/wiki/Homebrew-on-Intel)，
其中把 Homebrew 版本和 formula 快照固定回可用状态。
