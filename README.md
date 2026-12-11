# BeamWeft Public Physics Verification Benchmarks & Examples

[![Website](https://img.shields.io/badge/Website-beamweft.com-c7fc63?style=flat-square&logoColor=black)](https://beamweft.com/)
[![Free Calculators](https://img.shields.io/badge/Free_Online_Tools-4--in--1_Calculators-5eead4?style=flat-square)](https://beamweft.com/tools/)
[![Agent Toolkit](https://img.shields.io/badge/MCP_Server-13_Tools_%7C_64_Solvers-1f2937?style=flat-square)](https://beamweft.com/skills/beamweft-agent-toolkit/?lang=en)
[![Release](https://img.shields.io/badge/Release-v1.9.1_%2F_Toolkit_0.3.0-blue?style=flat-square)](https://github.com/Hewei603/BeamWeft-website/releases/tag/v1.9.1)
[![License: MIT (Benchmarks)](https://img.shields.io/badge/Benchmarks_License-MIT-green?style=flat-square)](./LICENSE)

**[中文版 README (Chinese)](./README.zh-CN.md)** · **[Official Homepage](https://beamweft.com/)** · **[Free Online Calculators](https://beamweft.com/tools/)** · **[Verification Whitepaper](https://beamweft.com/benchmarks/)** · **[MCP Agent Toolkit (EN)](https://beamweft.com/skills/beamweft-agent-toolkit/?lang=en)**

> **Repository Scope (Source-Free Public Verification Repository)**  
> This repository contains **zero proprietary engine source code or compiled binaries**. It publishes the **independent numerical verification ledger**, **pure-Python analytical cross-check scripts**, **200 DPI dark & paper-light solver figures**, and **5 desensitized `.beamweft` example archives** for **BeamWeft v1.9.1 / Agent Toolkit v0.3.0** (by **Tundrak**).

---

## What is BeamWeft?

**BeamWeft** is a deterministic, 100% local offline laser & optical system simulation platform (**Windows x64 Desktop Workbench** + **13-tool stdio MCP / CLI Agent Toolkit**) powered by **64 double-precision physics solvers** compiled across **42 native Cython modules**.

It unifies workflows that normally force laser engineers and optics researchers to stitch together five separate tools:
- **Resonators & Paraxial Optics (14)**: standing-wave & ring ABCD eigenmodes, oblique-mirror & Brewster astigmatism, misalignment closed orbits, Hermite–Gaussian modes, fiber coupling, multi-port networks.
- **Thermo-Optics & Laser Dynamics (15)**: self-consistent end-pumped thermo-optical fixed points, 1D/2D thermal stability scans, active & passive (`Cr:YAG`) Q-switching, Frantz–Nodvik pulse amplification.
- **Nonlinear Frequency Conversion & Raman (11)**: SHG, SFG, THG (`1064→532→355 nm` LBO), DFG/OPA, nanosecond OPO, `KGW` stimulated Raman scattering (`901 cm⁻¹`), 2D spatial walkoff & diffraction, real monoclinic point-group-2 tensor projection for `BiBO`.
- **Wave Optics, TMM Coatings & Ultrafast (10)**: multi-layer dielectric Transfer-Matrix Method (s/p reflectance, transmittance, phase, GD/GDD/TOD), 2D scalar Fresnel FFT diffraction, Treacy parallel grating CPA, split-step Fourier GNLSE ultrashort pulses, LIDT surface fluence audit.
- **Experimental Fitting & Multi-Stage Full Chains (14)**: ISO 11146 `M²` caustic fitting, camera `D4σ` beam moments, Findlay–Clay / Caird loss regressions, and end-to-end `SystemChain` multi-stage compilation exporting editable `.beamweft` archives shared identically between GUI and AI coding agents (Claude Code, Codex, Antigravity, WorkBuddy, TRAE, DeepSeek Harness).

---

## Independent Verification Highlights (`v1.9.1` · 2,043 Tests Passed)

All native modules (`42` compiled `.pyd` binaries across CPython `3.11.15`, `3.12.13`, `3.13.13`, and `3.14.3`) were cross-checked on `41` physical scalars against pure-source reference execution with a maximum normalized deviation of **`7.54 × 10⁻¹⁵`**.

| Verification Domain | Independent Reference / Conservation Law | Measured Accuracy / Residual |
| :--- | :--- | :--- |
| **Paraxial ABCD Resonators** *(standing-wave, ring, thick lens, GRIN, Brewster)* | Independent open-source [`reZonator2`](https://github.com/orion-project/rezonator2/blob/aa7e52725da5826eddd1891aee2e308e9390ba3e/calc/rezonator.py) oracle + analytical solutions | **`≤ 8.0 × 10⁻¹⁶`** max normalized deviation |
| **Three-Wave Mixing DFG / OPA** *(540 nm pump + 850 nm signal)* | Exact Manley–Rowe photon-flux conservation | **`5.06 × 10⁻¹⁶`** max relative residual |
| **Treacy Parallel Grating Pair GDD** *(830 nm, 120 mm, 1250 line/mm, Littrow)* | Closed-form Treacy (1969) analytical GDD (`-303,828.651 fs²`) | **`7.77 × 10⁻¹⁶`** relative error |
| **CW Intracavity SHG Equilibrium** | Saturated gain minus linear loss & generated harmonic power | **`4.16 × 10⁻¹⁶ W`** power-balance residual |
| **Singly Resonant Nanosecond OPO** *(1 mJ, `R_s = 0.75`)* | Total pump + signal + idler energy balance | **`5.11 × 10⁻¹⁵`** relative residual |
| **Thin-Film Multi-Layer TMM** *(e.g. 21-layer Ta₂O₅/SiO₂)* | Independent open-source Python `tmm` library + `R + T = 1` | **`< 1.0 × 10⁻¹³`** |
| **Gires–Tournois Etalon GDD** *(829 nm)* | Analytical 2nd angular-frequency derivative (`-128.979459437 fs²`) | **`8.48 × 10⁻¹⁰`** relative error |
| **Passive `Cr⁴⁺:YAG` Q-Switching** *(32.547 kHz, 245.034 µJ, 18.731 ns)* | Single-cycle limit-cycle energy conservation | **`1.44 × 10⁻⁹`** relative residual |
| **GNLSE 1st-Order `sech` Soliton** *(1 dispersion length `L_D`)* | Exact analytical soliton pulse profile & energy balance | **`7.27 × 10⁻⁷`** profile error (`2.31 × 10⁻¹⁴` energy drift) |
| **38 W End-Pumped Thermal Fixed Point & `M²`** *(plano-concave, concave-plano, V-folded)* | Self-consistent photo-thermal iteration + LG basis refinement (`< 0.5%` criterion) | **`0.482%` / `0.394%` / `0.183%`** *(hard-edge truncation explicitly preserved as `unconverged`)* |
| **Measured Lab HeNe Caustic** *(12 training / 4 holdout stations)* | Experimental camera `D4σ/2` radii at unseen axial stations | **`7.12 µm` (T) / `8.51 µm` (S)** RMS error |
| **Measured Cambridge Diffraction Holdout** | Experimental Fourier-plane diffraction pattern | **`0.9407`** correlation |

Machine-readable JSON ledgers: [`benchmarks/summary.json`](./benchmarks/summary.json) · [`benchmarks/physical_conservation_ledger.json`](./benchmarks/physical_conservation_ledger.json) · [`benchmarks/software_comparison.md`](./benchmarks/software_comparison.md).

---

## Quick Independent Check (Zero Dependencies, Python 3.9+)

Anyone can independently run [`scripts/verify_public_benchmarks.py`](./scripts/verify_public_benchmarks.py) using only the Python standard library (no BeamWeft binary required) to verify the complex-`q` ABCD Gaussian lens baseline (`< 1e-15`), Treacy Littrow GDD (`< 1e-14`), KGW `901 cm⁻¹` Stokes kinematics, 355 nm THG photon-ratio math, and SHA-256 / grid-convergence / hygiene checks across all 5 `.beamweft` archives:

```bash
git clone https://github.com/Hewei603/beamweft-benchmarks.git
cd beamweft-benchmarks
python scripts/verify_public_benchmarks.py
```

---

## Real Solver Full-Chain Figures (200 DPI Dark & Paper-Light Exports)

Every figure in [`figures/`](./figures/) is rendered directly from BeamWeft's deterministic solvers (zero manual Photoshop/Origin stitching), available in both **Obsidian Dark** (slides/workbench) and **Paper Light** (journal/thesis) variants:

### 1. `1064 → 532 → 354.67 nm` LBO-I + LBO-II UV THG with 2D Spatial Walkoff
*4-stage public benchmark: `733.9 µJ · 44.33 kW peak · w = 146.1 µm` resolving asymmetric walkoff spot elongation.*
| Obsidian Dark | Paper Light (Publication-Ready) |
| :---: | :---: |
| ![355nm THG Dark](./figures/thg-355-overview-dark.png) | ![355nm THG Light](./figures/thg-355-overview-light.png) |

### 2. `1030 nm` Yb:YAG 14° Folded Thermal Cavity Astigmatic Stability (`f_th = 80–500 mm`)
*Quantifies the `110–137 mm` astigmatic half-stable rollover band (`m_T` destabilizes at `137 mm`, `m_S` at `110 mm`).*
| Obsidian Dark | Paper Light (Publication-Ready) |
| :---: | :---: |
| ![Thermal Cavity Dark](./figures/thermal-cavity-stability-dark.png) | ![Thermal Cavity Light](./figures/thermal-cavity-stability-light.png) |

### 3. `1064 → 1176.82 nm` KGW (`901 cm⁻¹`) Stimulated Raman & `800 nm` Femtosecond Grating CPA
| KGW Raman Gain-Guided Cleanup (`~46 µm` waist) | 800 nm 5-Stage Grating CPA (`120 fs → 2.31 ps → 121 fs`) |
| :---: | :---: |
| ![KGW Raman Dark](./figures/kgw-raman-overview-dark.png) | ![Grating CPA Light](./figures/grating-cpa-overview-light.png) |

---

## Honest Engineering & Physical Boundaries

Scientific credibility requires stating what a tool **refuses to fake** and **does not replace**:
1. **No fake `M²` on ideal hard-edge apertures**: When a hard-edged circular aperture strongly truncates a beam, the infinite-domain angular second moment mathematically diverges. BeamWeft preserves `unconverged` status and its basis-refinement history rather than silently returning an artifact-dependent number.
2. **Real crystal point-group symmetry**: Monoclinic point-group-2 crystals such as **BiBO** project nonlinear tensors strictly along true crystal vs. dielectric principal axes rather than orthorhombic shortcuts.
3. **Clear software scope**: BeamWeft does **not** replace **Zemax OpticStudio / CODE V** for wide-FOV imaging lens aberration/tolerance optimization or non-sequential stray-light CAD, does **not** replace **LASCAD / COMSOL** for 3D mechanical thermal-stress FEA, and never directly controls live laser hardware. See [`benchmarks/software_comparison.md`](./benchmarks/software_comparison.md) for a neutral comparison.

---

## Try BeamWeft & Free Tools

- **Free Zero-Login 4-in-1 Browser Calculators** *(Gaussian lens focusing SVG, two-mirror `g₁g₂` stability, Treacy grating GDD/TOD, nonlinear/Raman wavelengths)*: [https://beamweft.com/tools/](https://beamweft.com/tools/)
- **BeamWeft Agent Toolkit (`v0.3.0`, 13 MCP/CLI Tools — English Setup Page)**: [https://beamweft.com/skills/beamweft-agent-toolkit/?lang=en](https://beamweft.com/skills/beamweft-agent-toolkit/?lang=en)
- **Official Windows x64 Desktop Workbench & Toolkit Downloads (`v1.9.1` + `SHA256SUMS.txt`)**: [GitHub Release v1.9.1](https://github.com/Hewei603/BeamWeft-website/releases/tag/v1.9.1)
- **LLM / AI Technical Reference**: [https://beamweft.com/llms-full.txt](https://beamweft.com/llms-full.txt)
- **Contact & Short-Term Free Trial (Tundrak)**: `contact@beamweft.com` · [https://beamweft.com/#purchase](https://beamweft.com/#purchase)
