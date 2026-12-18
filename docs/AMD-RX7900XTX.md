# AMD Radeon RX 7900 XTX / Vulkan 修复记录

日期：2026-12-17
上游版本：Spirula Studio v2026.12.15
测试平台：Windows x64，AMD Radeon RX 7900 XTX，Vulkan 后端

## 结论

- 默认 BA 改为 **`df + cg`**：
  - `src/sfm/map/Mapper.h`：
    - `ba_real = "df"`
    - `ba_real_coarse = "df"`
    - `ba_solver = "cg"`
- GUI 的“位姿计算”默认即走 GPU（`df + cg`）；“BA on CPU” 复选框仍可手动覆盖。
- 官方 CLI `spirula sfm ba --real` 的默认值保持 `double` 不变；手动跑基准时请显式传 `--real df --solver cg`。
- `cmake/SsSlang.cmake` 将 `SS_SLANG_VERSION` 固定为 `2026.12.1`，用于匹配本机构建环境，也避免 Windows 上版本不一致时在 configure 阶段联网下载大包。

## 问题现象

在使用普通文件夹数据集（共享相机内参）时：

- 默认参数下 GPU 位姿计算极慢，或长时间没有进展，日志中可见 CPU BA 的痕迹。
- 某一轮全局 BA 可能超过 Windows TDR 看门狗时限，出现 `VK_ERROR_DEVICE_LOST`，随后自动回退 CPU。
- 大共享内参模型上，`DF + dense` 可复现 `VK_ERROR_DEVICE_LOST`。

## 根因

- 官方 DF（double-float，用一对 fp32 近似双精度）在共享内参场景使用稠密 Schur 路径。
- 该路径需要大量 64 位 CAS 原子加；在共享内参的高并发累加下争用严重，单次提交很慢。
- `--solver auto` 会针对问题规模选择 `dense`，正好落入该路径。
- CG（共轭梯度）是矩阵无关的隐式 Schur 迭代解法，不构造/分解稠密舒尔补，因此在共享内参下既快又稳定。

## 改动

| 文件 | 原始值 | 修改后 |
|---|---|---|
| `src/sfm/map/Mapper.h` | `ba_solver = "auto"` | `ba_solver = "cg"` |
| `src/sfm/map/Mapper.h` | `ba_real = "double"` | `ba_real = "df"` |
| `src/sfm/map/Mapper.h` | `ba_real_coarse = "double"` | `ba_real_coarse = "df"` |
| `cmake/SsSlang.cmake` | 非 macOS 固定 `2026.12.0.1` | 统一固定 `2026.12.1` |

编译相关源码相对官方仅这两个文件不同，补丁见 `patches/0001-amd-vulkan-default-df-cg.patch`；其余差异为 README、文档、补丁和移除上游 CI workflow。

## 实测数据

RX 7900 XTX，CG 20 次迭代：

| 数据 | CPU | float | df |
|---|---:|---:|---:|
| 30 图共享内参小模型 | 0.080 s 总 | 0.105 s solve | 0.108 s solve / 0.561 s 总 |
| 250 万点 / 776 万观测（30 图复制 ×100） | 2.37 s 预处理 + 3.26 s solve = 5.63 s | 2.76 s 总（solve 0.183 s） | 3.04 s 总（solve 0.419 s，约 7.8 倍快于 CPU solve） |
| BAL 1778，逐图内参，pair-schur | 4.47 s 总 | 2.73 s 总 | 2.76 s 总（首次运行另计约 23.9 s shader 编译） |

- df 最终代价与 CPU 相差约 2 ppm。
- 小模型上 DF 初始化开销存在，CPU 反而更快；优势出现在大规模/共享内参数据上，并且关键收益是**不卡死、不触发 DEVICE_LOST、不回退 CPU**。
- 大共享内参模型上 `DF + dense` 可复现 `VK_ERROR_DEVICE_LOST`，因此默认求解器必须是 `cg`。

## 端到端验证

- `spirula sfm map --help` 默认值：

```text
--ba-real {float|double|df|cpu}         [df]
--ba-real-coarse {float|double|df|cpu}  [df]
--ba-solver {auto|dense|cg}             [cg]
```

- 一套 19,978 张薄棱镜鱼眼图像数据集完成 SfM：
  - 19,978 / 19,978 张注册（两个相机各 9,989 张）
  - 10,373,896 个三维点
  - 平均重投影误差 1.032 px，中位 0.834 px
  - 无 CPU 回退、无 `VK_ERROR_DEVICE_LOST`
- 注意：这次相机模型已正确选择 `thin-prism-fisheye`。如果镜头模型与素材不匹配（例如 180° 双鱼眼误用 `opencv`），位姿仍会出错，这不是 GPU BA 的问题。

## 构建

```bat
build_develop.bat -DSS_BACKEND=vulkan -DSS_BUILD_GUI=ON -DSS_SFM_REALS="float;double;df"
```

- 建议源码位于纯 ASCII/英文路径；含中文的路径可能导致 Ninja 找不到规则输出。
- `SS_SLANG_VERSION` 固定为 `2026.12.1`；可通过 `-DSS_SLANGC=<path>` 指定本地同版本 `slangc`，否则 CMake 会查找/下载。
- 构建产物通常为 `build_vulkan\spirula.exe`。

## 已知范围

- 仅在 Windows + RX 7900 XTX + Vulkan 上完成端到端验证。
- 修改的是 `sfm map`/`sfm auto` 的默认选项；显式命令行参数与 GUI 的 CPU 覆盖仍有效。
- 没有修改训练、渲染或镜头模型识别逻辑。
