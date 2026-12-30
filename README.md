# Foxos-dxvk

Vulkan-based implementation of D3D8, 9, 10 and 11 for Linux / Wine.
基于 Vulkan 的 D3D8/9/10/11 实现，用于 Linux / Wine。

Upstream: https://github.com/doitsujin/dxvk

## 预构建包

本批资料日期：2026-12-31。Release：[dxvk-packages](https://github.com/Foxos-v2/Foxos-dxvk/releases/tag/dxvk-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [dxvk-0.40.1.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-0.40.1.tar.gz) | 0.40.1 | 7,495,574 | `ee21d7c8a717732949f9388f7af9df0cdd9e34d61908491d619f667d98424991` |
| [dxvk-0.96.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-0.96.tar.gz) | 0.96 | 4,695,323 | `e2a5dcf5f7881fe0cfafbe3cb77b4d579b71caec2e51f62f73fe736ff2b245b0` |
| [dxvk-1.5.5.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-1.5.5.tar.gz) | 1.5.5 | 7,542,793 | `9c013ffe0f34a72bbe3ba800680777c532dbf184b13fd426168e46075e7dee56` |
| [dxvk-1.6.1.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-1.6.1.tar.gz) | 1.6.1 | 7,504,031 | `ce63f20952245d227736eb5230d61a674e4810580175a156238a0bcf7e1cded7` |
| [dxvk-1.10.3.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-1.10.3.tar.gz) | 1.10.3 | 8,288,924 | `0aab99e1f4c8e7db4d6aacc6f6c2873bd832d7a4d7efbd93fab11badcb36c7b2` |
| [dxvk-1.11.0.99.tar.xz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-1.11.0.99.tar.xz) | 1.11.0.99 | 3,328,388 | `57fccacb795b405aa67e46cc4966bc03002127baa9a613d0fc8be85e3a9049ce` |
| [dxvk-1.12.0.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-1.12.0.tar.gz) | 1.12.0 | 9,982,425 | `cff3701ab19ea5f2980a0c7ad8f5ecd6ccbdb00977e806d1ce4b079c5889d37a` |
| [dxvk-2.2.116-dev.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-2.2.116-dev.tar.gz) | 2.2.116-dev | 7,903,333 | `b4ab27e26cc6004ff610cd2bc980471910f7dd2c9909b190977963746b3c26b7` |
| [dxvk-2.3.1.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-2.3.1.tar.gz) | 2.3.1 | 7,760,591 | `1691e1002085c3e0d05b1cabaf0115eb804019294dc5d18807f0d23094cb521b` |
| [dxvk-2.6.1-HDR-async.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-2.6.1-HDR-async.tar.gz) | 2.6.1-HDR-async | 10,149,667 | `938518edf07cad6a6199c8aa2e2f35a655b63e53bd9221ae5100bf4612dc103f` |
| [dxvk-2.6.2-HDR-v0.3.3.tar.gz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-2.6.2-HDR-v0.3.3.tar.gz) | 2.6.2-HDR-v0.3.3 | 10,182,792 | `7f20ec752944c93603d65517966c7d117be46adc9c41946900c85a80d40d974d` |
| [dxvk-2.7.tar.xz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-2.7.tar.xz) | 2.7 | 4,406,944 | `60dd027aa2acdcc8339c34b1f8e0a26a2ae98247936ebf923139ea4291a4a78d` |
| [dxvk-3.2.1.tar.xz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-3.2.1.tar.xz) | 3.2.1 | 7,169,564 | `bbefa59902f7238925d38ca30b2ee6948863e8a876275e3b2de174a647516260` |
| [dxvk-3.2.1-mod-gplasync.tar.xz](https://github.com/Foxos-v2/Foxos-dxvk/releases/download/dxvk-packages/dxvk-3.2.1-mod-gplasync.tar.xz) | 3.2.1-mod-gplasync | 7,224,496 | `57e7207b9ebc501a8137d725a5096d923eb07aab3efddb5ab8aab748bf6df953` |

## 包结构

以下按包内文件集合分组；同一组内的包具有相同的目录/文件结构。

| 适用版本 | 目录与文件 |
| --- | --- |
| 1.11.0.99, 2.6.1-HDR-async, 2.6.2-HDR-v0.3.3, 2.7, 3.2.1-mod-gplasync, 3.2.1 | 根目录: `system32`, `syswow64`  
`system32`: `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `dxgi.dll`  
`syswow64`: `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `dxgi.dll` |
| 0.40.1, 1.10.3, 1.5.5, 1.6.1 | 根目录: `system32`, `syswow64`  
`system32`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d9.dll`, `dxgi.dll`  
`syswow64`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d9.dll`, `dxgi.dll` |
| 0.96 | 根目录: `system32`, `syswow64`  
`system32`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `dxgi.dll`  
`syswow64`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `dxgi.dll` |
| 1.12.0 | 根目录: `system32`, `syswow64`  
`system32`: `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`  
`syswow64`: `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll` |
| 2.2.116-dev, 2.3.1 | 根目录: `system32`, `syswow64`  
`system32`: `d3d10core.dll`, `d3d11.dll`, `d3d9.dll`, `dxgi.dll`  
`syswow64`: `d3d10core.dll`, `d3d11.dll`, `d3d9.dll`, `dxgi.dll` |

## 上游与后续更新

上游：https://github.com/doitsujin/dxvk。

核心上游为 `doitsujin/dxvk`。HDR / GPLAsync 等包是衍生变体，后续需要跟踪对应的补丁/构建源。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
