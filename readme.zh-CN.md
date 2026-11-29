[English](readme.md) | 简体中文

# 非官方 llama.cpp macOS x64 Vulkan 构建

Fork 自 [1zilc/llama.cpp-mac_x64-vulkan](https://github.com/1zilc/llama.cpp-mac_x64-vulkan)。

构建产物发布在 [Releases](https://github.com/KasperFan/llama.cpp-mac_x64-vulkan/releases)。

- 每日基于 llama.cpp 最新 tag 构建，为 macOS x64 启用 Vulkan 后端

- **本 fork 使用自建的 Intel macOS runner 构建**，而不是 GitHub 托管的
  `macos-15-intel` 镜像（该镜像将于 2027 年 8 月退役，
  见 https://github.com/actions/runner-images/issues/13045）

## CPU 兼容性

构建沿用 llama.cpp 的默认设置 `GGML_NATIVE=ON`，因此每个产物都是针对**构建机上那颗 CPU**
调优的，而不是针对某个固定型号。目前构建机是 Mac Pro 2019（Xeon W-3223，支持 AVX-512），
所以当前产物需要 AVX-512，在更老的 Intel Mac 上会因非法指令崩溃。

若要让产物兼容更多 Intel 机型，可在 workflow 的 cmake 参数中加入
`-DGGML_NATIVE=OFF`（通用基线）或 `-DGGML_CPU_ALL_VARIANTS=ON`
（编译多套 CPU 变体，运行时自动选择；构建时间明显更长）。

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
