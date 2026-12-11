# Public Desensitized `.beamweft` Example Projects

All 5 `.beamweft` archives in this directory were exported directly by **BeamWeft v1.9.1 / Agent Toolkit v0.3.0** using generic synthetic public parameters (zero proprietary customer or private laboratory data).

A `.beamweft` file is a standard ZIP archive containing JSON optical layouts, study inputs, solver receipts, and 2D receiver field snapshots. You can:
- **Open it directly in BeamWeft Desktop Workbench** (Windows x64) to drag components, sweep parameters in 1D/2D, switch between Obsidian Dark & Ceramic Light themes, and export paper-white SVGs;
- **Inspect it via MCP/CLI** using `beamweft_inspect_package`; or
- **Inspect it with any standard ZIP tool or Python `zipfile`**—no proprietary parser required.

| # | Directory | Physics Domain | Key Verified Output | 2D Grid Convergence |
| :-: | :--- | :--- | :--- | :---: |
| 01 | `01-gaussian-focusing-baseline/` | Single-pass paraxial Gaussian lens (`780 nm`, `w₀ = 0.5 mm`, `f = 80 mm`) | Focus waist `w₀' = 39.6659 µm` at `z = 104.6539 mm`; detector `w = 255.6355 µm` (`< 1e-15` analytical check) | Paraxial exact |
| 02 | `02-folded-cw-cavity/` | 1064 nm folded CW thermal resonator + free-space relay | `13.685 W` CW output, receiver `w_T = w_S = 94.70 µm` | `passed` (`3.62e-8`) |
| 03 | `03-active-q-kgw-raman-1177nm/` | 1064 nm active Q-switched cavity → 20 mm KGW (`901 cm⁻¹`) Raman → `1176.82 nm` Stokes | `1176.8172 nm` Stokes peak-slice `670.10 W`, `w = 160.95 µm` | `passed` (`1.80% < 2%`) |
| 04 | `04-femtosecond-grating-cpa-800nm/` | 800 nm `120 fs` seed → `+100,000 fs²` stretcher → 3 mm Ti:Sapphire (`sapphire_e`) → `1200 line/mm` Treacy compressor | `120 fs → ~2.31 ps → 121 fs`, `3.000 nJ`, peak `23.394 kW`, `w = 245.30 µm` | `passed` (`2.40e-8`) |
| 05 | `05-uv-cascade-266nm/` | 4-wavelength `1064 → 532 → 355 → 266 nm` BBO UV cascade with walkoff & spectator dispersion | `266.0 nm` receiver `w_T = 200.33 µm`, `w_S = 151.28 µm` (walkoff ellipticity resolved) | `passed` (`6.01e-9`) |

Verify SHA-256 integrity and analytical cross-checks across all examples with:

```bash
python scripts/verify_public_benchmarks.py
```
