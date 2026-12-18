# 炫影工坊 Spirula Studio — AMD Vulkan 修复版

基于官方 **Spirula Studio v2026.12.15**（[harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio)）的 AMD GPU 修复分支。

本分支修复了 **AMD Radeon RX 7900 XTX（Vulkan）** 上 SfM 全局平差（BA，即“位姿计算”）默认走 GPU 时容易极慢、卡死或触发 `VK_ERROR_DEVICE_LOST` 并回退 CPU 的问题。

- 原作者仓库：[harry7557558/spirula-studio](https://github.com/harry7557558/spirula-studio)
- 原版下载页（本分支的修改基线）：[spirula-studio Releases](https://github.com/harry7557558/spirula-studio/releases)

> 状态：已在 Windows + AMD Radeon RX 7900 XTX + Vulkan 上验证 SfM 全流程。其他 AMD 型号/驱动未逐一测试，欢迎反馈。

## 下载

- 预编译 Windows x64 Vulkan 版：`SpirulaStudio-2026.12.15-AMD-Vulkan-win64.zip`（见本仓库 **Releases** 页面）。
- 这是 Vulkan 构建，不需要 CUDA；需要系统安装支持 Vulkan 的显卡驱动。
- 解压后直接运行 `spirula.exe`。

## 改了什么

相对官方 v2026.12.15，编译相关改动只有两个文件；另外新增了本 README、AMD 修复文档和补丁，将官方 README 保留为 `README-upstream.md`，并移除了上游 CI workflow（避免在 fork 上误触发大规模 CI）。

1. `src/sfm/map/Mapper.h`
   - `ba_real = "df"`（原 `"double"`）
   - `ba_real_coarse = "df"`（原 `"double"`）
   - `ba_solver = "cg"`（原 `"auto"`）
2. `cmake/SsSlang.cmake`
   - 将 `SS_SLANG_VERSION` 统一固定为 `2026.12.1`（原非 macOS 为 `2026.12.0.1`）。

完整补丁见 [`patches/0001-amd-vulkan-default-df-cg.patch`](patches/0001-amd-vulkan-default-df-cg.patch)。

### 为什么这样改

- 普通文件夹数据集的相机通常共享内参。官方 DF（双精度拆成 float 对）在共享内参下走稠密 Schur 路径，需要大量 64 位 CAS 原子加；原子争用会使单次提交极慢，严重时超过 Windows TDR 看门狗，触发 `VK_ERROR_DEVICE_LOST`，随后自动回退 CPU。
- `--solver auto` 会给这类问题规模选择稠密解法，正好触发上述路径。
- `cg` 是矩阵无关的隐式 Schur 迭代解法，不依赖稠密矩阵分解，在共享内参模型上更快且稳定。
- 大模型上 DF 最终代价与 CPU 仅相差约 2 ppm，但 solve 快得多。

## 使用

### GUI

1. 启动 `spirula.exe`。
2. 默认即为 GPU BA（`df + cg`），无需额外设置。
3. 如确实需要强制 CPU，可在界面勾选 “BA on CPU”；代价是速度变慢。

### 命令行

自动建图默认已使用 `df + cg`：

```bat
spirula sfm map ...
```

手动运行 BA 时：

```bat
spirula sfm ba <INPUT> <OUTPUT> --real df --solver cg
```

说明：

- `spirula sfm ba --real` 的默认值保持官方的 `double`，未改动。
- 这是默认值的修改；`--ba-real`、`--ba-real-coarse`、`--ba-solver` 仍可显式覆盖。
- 如果“位姿看起来不对”是因为镜头模型选错（例如 180° 双鱼眼却用了 `opencv`），GPU BA 修复不会自动修正镜头模型；请在数据集页选择匹配的相机/镜头模型（例如薄棱镜鱼眼 `thin-prism-fisheye`）。

## 从源码构建（Windows + VS + Vulkan）

要求：Visual Studio C++ 构建工具、CMake、Ninja、Vulkan SDK。建议把源码放在**纯英文路径**下（Ninja 在含中文的源码路径可能找不到规则引用的文件）。

```bat
git clone https://github.com/lovepeacht/Spirula-Studio-v2026.12.15-AMD-Vulkan-.git spirula-studio-amd
cd spirula-studio-amd
build_develop.bat -DSS_BACKEND=vulkan -DSS_BUILD_GUI=ON -DSS_SFM_REALS="float;double;df"
```

构建产物通常在 `build_vulkan\spirula.exe`。

- Slang 编译器固定为 `2026.12.1`；CMake 会查找 `PATH` 中匹配的 `slangc`，不匹配时自动下载，也可用 `-DSS_SLANGC=<路径>` 指定。
- 更详细的技术记录、实测数据与验证方法见 [`docs/AMD-RX7900XTX.md`](docs/AMD-RX7900XTX.md)。

## 验证摘要

- `spirula sfm map --help` 显示默认值为 `--ba-real [df]`、`--ba-real-coarse [df]`、`--ba-solver [cg]`。
- 一套 19,978 张薄棱镜鱼眼图像的数据集在 RX 7900 XTX 上完成 SfM：19,978 / 19,978 张注册，10,373,896 个点，平均重投影误差 1.032 px、中位 0.834 px；日志无 CPU 回退，无 `VK_ERROR_DEVICE_LOST`。
- 代表性基准（RX 7900 XTX，CG 20 次迭代）：
  - 250 万点 / 776 万观测：CPU 5.63 s；DF 总 3.04 s（solve 0.419 s，约 7.8 倍快于 CPU solve 的 3.26 s）；float 总 2.76 s。
  - BAL 1778（逐图内参，pair-schur）：CPU 4.47 s；DF 2.76 s（不含首次运行约 23.9 s 的 shader 编译）；float 2.73 s。
  - 30 图共享内参小模型：CPU 0.080 s；DF 总约 0.561 s。小模型上 DF 初始化开销存在，优势在大规模数据上更明显。

## 目录结构

- `src/`、`cmake/`、`tools/`、`viewer/` 等：官方 v2026.12.15 源码（含上述两处修改）。
- `README-upstream.md`：官方原始 README，构建依赖与功能说明以其为准。
- `docs/AMD-RX7900XTX.md`：本修复的详细技术记录。
- `patches/`：相对官方 v2026.12.15 的补丁。
- `LICENSE`、`LICENSES/`：GPLv3 及第三方许可证文本。

## 许可证与致谢

本项目沿用上游 **GPLv3** 许可证，版权归 Spirula Studio 原作者及贡献者所有；本仓库仅包含针对 AMD Vulkan 默认 BA 配置的修改与说明。详见 `LICENSE` 和 `LICENSES/`。
