# BeamWeft 公开物理精度验证基准与脱敏算例仓库

**[English README](./README.md)** · **[官网首页](https://beamweft.com/)** · **[免费 4 合 1 在线计算器](https://beamweft.com/tools/)** · **[独立验证白皮书](https://beamweft.com/benchmarks/)** · **[AI MCP 工具箱](https://beamweft.com/skills/beamweft-agent-toolkit/)**

> **仓库声明（无源码公开验证仓库）**  
> 本仓库**不含任何闭源商业引擎源码或二进制程序**，仅公开 **BeamWeft v1.9.1 / AI 工具箱 v0.3.0**（出品方：**Tundrak**）的**独立数值守恒与精度对拍台账**、**纯 Python 零依赖复核脚本**、**200 DPI 暗底/论文白底双版实算图**，以及 **5 套完全脱敏、可直接打开的 `.beamweft` 公开示例工程**。

---

## BeamWeft 简介

**BeamWeft** 是由 **Tundrak** 开发的确定性、100% 本地离线激光与光学系统全链路仿真平台，底层内置 **64 项双精度物理求解器**（**42 个 Cython 原生编译模块**），同时提供：
1. **Windows x64 桌面工作台（v1.9.1）**：曜石暗 / 陶瓷亮双主题、多段全链路 `SystemChain` 光学画布、1D/2D 实时热稳区扫参、论文白底 SVG / 2× PNG / BOM / HTML 一键导出。
2. **AI Agent 工具箱（v0.3.0，13 项对称 MCP / CLI 工具）**：一行命令接入 Antigravity、Codex、Claude Code、WorkBuddy、TRAE、DeepSeek Harness，让大模型调用本地确定性物理求解器而非靠猜公式，并与桌面端共用可编辑 `.beamweft` 工程文件双向互通。

---

## 核心独立数值验证基准（2,043 项自动化测试全绿）

42 个原生编译模块已在 Windows x64 的 **CPython 3.11.15 / 3.12.13 / 3.13.13 / 3.14.3** 四个版本下分别复算 41 项物理标量，与纯源码参考实现的最大归一化偏差 **`≤ 7.54 × 10⁻¹⁵`**。

| 物理域 / 基准项 | 独立参照或守恒定律 | 实测精度 / 最大残差 |
| :--- | :--- | :--- |
| **近轴 ABCD 谐振腔**（驻波/环形/厚透镜/GRIN/布儒斯特） | 开源 [`reZonator2`](https://github.com/orion-project/rezonator2/blob/aa7e52725da5826eddd1891aee2e308e9390ba3e/calc/rezonator.py) 独立参考 + 解析解 | **`≤ 8.0 × 10⁻¹⁶`** |
| **三波混频 DFG / OPA**（540 nm 泵浦 + 850 nm 信号） | Manley–Rowe 光子通量守恒定律 | **`5.06 × 10⁻¹⁶`** |
| **Treacy 平行光栅对 GDD**（830 nm, 120 mm, 1250 线/mm, Littrow） | Treacy (1969) 解析式（`-303,828.651 fs²`） | **`7.77 × 10⁻¹⁶`** |
| **连续腔内倍频（CW Intracavity SHG）** | 饱和增益减线性损耗与生成谐波功率平衡 | **`4.16 × 10⁻¹⁶ W`** |
| **单谐振纳秒 OPO**（1 mJ, `R_s = 0.75`） | 泵浦 + 信号 + 闲频总能量守恒 | **`5.11 × 10⁻¹⁵`** |
| **多层介质膜传递矩阵（TMM）** | 独立开源 `tmm` 库 + `R + T = 1` | **`< 1.0 × 10⁻¹³`** |
| **Gires–Tournois 标准具 GDD**（829 nm） | 复反射系数对角频率二阶解析导数 | **`8.48 × 10⁻¹⁰`** |
| **Nd:YAG + Cr⁴⁺:YAG 被动调 Q**（32.547 kHz, 245.034 µJ, 18.731 ns） | 极限环单周期能量收支闭合 | **`1.44 × 10⁻⁹`** |
| **GNLSE 一阶 sech 孤子**（传播 1 个色散长度 `L_D`） | 解析孤子脉形与能量守恒 | **`7.27 × 10⁻⁷`**（能量漂移 `2.31 × 10⁻¹⁴`） |
| **38 W 端泵光热固定点 & M² 收敛**（平凹/凹平/V 形折叠） | 光热闭环迭代 + LG 横模基阶加密（`< 0.5%` 判据） | **`0.482%` / `0.394%` / `0.183%`**（强截断硬孔径诚实拒报未收敛） |
| **实测实验室 HeNe 光斑留出验证**（12 训练 / 4 留出站位） | 相机 `D4σ/2` 实测光斑半径 | **`7.12 µm` (T) / `8.51 µm` (S)** RMS |
| **实测剑桥傅里叶面衍射台架** | 留出强度分布相关系数 | **`0.9407`** |

---

## 一行命令独立复核（纯 Python 标准库，无需安装 BeamWeft）

```bash
git clone https://github.com/Hewei603/beamweft-benchmarks.git
cd beamweft-benchmarks
python scripts/verify_public_benchmarks.py
```

脚本将零依赖独立复算本仓库中的：
1. `examples/01-gaussian-focusing-baseline/` 复 `q` 参数薄透镜聚焦精度（`< 1e-15`）；
2. `830 nm` Littrow 平行 Treacy 光栅对解析 GDD（`< 1e-14`）；
3. `KGW 901 cm⁻¹` 一阶 Stokes 精确波长与 `355 nm` 三倍频 1:1 光子配比；
4. 全部 5 套 `.beamweft` 公开工程包的 SHA-256 完整性、2D 网格收敛标志与零二进制/零隐私合规检查。

---

## 仓库目录与脱敏算例

- [`benchmarks/summary.json`](./benchmarks/summary.json) & [`benchmarks/physical_conservation_ledger.json`](./benchmarks/physical_conservation_ledger.json)：机读物理基准台账
- [`benchmarks/software_comparison.md`](./benchmarks/software_comparison.md)：BeamWeft 与 reZonator2 / LASCAD / SNLO / RP Resonator / Zemax 客观工程边界对比
- [`examples/`](./examples/README.md)：5 套脱敏公开 `.beamweft` 工程包（高斯基准、1064 nm 折叠热腔、KGW 1176.82 nm 拉曼、800 nm 飞秒光栅 CPA、266 nm 深紫外四倍频级联）
- [`figures/`](./figures/)：8 张 200 DPI 暗色/论文白底双版真引擎实算图

---

## 诚实边界与联系方式

- BeamWeft 聚焦激光谐振腔、热腔、主被动调 Q、脉冲放大、非线性变频/拉曼、超快 CPA、介质膜 TMM 与标量 2D 衍射；**不替代** Zemax/CODE V 的大视场成像镜头公差优化与非序列杂散光 CAD，**不替代** LASCAD/COMSOL 的三维机械热应力有限元（FEA），也**不直接控制真实激光硬件**。
- **免费 4 合 1 在线光学计算器（免登录）**：[https://beamweft.com/tools/](https://beamweft.com/tools/)
- **官方下载（Windows 桌面版 + AI 工具箱 v1.9.1）**：[GitHub Release v1.9.1](https://github.com/Hewei603/BeamWeft-website/releases/tag/v1.9.1)
- **商务、技术支持与短期免费体验证（Tundrak）**：`contact@beamweft.com` · 官网企业微信扫码 [https://beamweft.com/#purchase](https://beamweft.com/#purchase)
