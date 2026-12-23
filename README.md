# `dso-reprocessing` — Generalized Wide-Field Deep-Sky Astrophotography Skill

A camera-agnostic, OS-portable (**macOS & Linux**), target-adaptive AI agent skill and Standard Operating Procedure (SOP) for end-to-end **Deep-Sky Astrophotography (DSO)** reconstruction and processing.

Built from first-principles astronomical physics and validated out-of-distribution (OOD) against official **NASA / ESA / NOIRLab Hubble Heritage** reference releases as well as ground-based wide-field Milky Way datasets.

---

## Core Philosophy

> **Photographic beauty takes priority over dry academic flatness — while NEVER fabricating data.**

1. **Strict Photon Honesty**: Every dust filament, H II knot, and color gradient originates strictly from real linear photons (zero Topaz worms, zero black-box AI texture hallucinations, zero luminance-painted fake color clouds).
2. **Nebulae & Interstellar Dust Are the Visual Hero**: On wide-field emission and dark-nebula scenes, never allow an overwhelming wall of bright stars to bury the cloud structure. Sculpt real linear dust/nebula contrast cleanly and remix restrained, crisp, pinpoint stars.
3. **Open Luminous Shadow Toe & Radiant Cores**: Never crush dark nebulae into pitch-black voids, flatten luminous galaxy nuclei into matte gray, or strip sunlit narrowband gold into muddy brick-orange.
4. **Non-Circular Scientific Rigor**: Replace circular self-validation with independent equal-half split-stacks, early/late sky-drift correlation, withheld-dither and synthetic-gradient recovery, full-frame 5-zone PSF/ellipticity measurements, and **post-quantization** `< 0.05%` JPEG/TIFF clipping audits with embedded sRGB ICC profiles.

---

## What This Skill Covers

| Stage | Scope | Key Techniques |
|---|---|---|
| **0. Toolchain Setup** | macOS & Linux auto-detection and installation | `Siril` (`siril-cli`), `LibRaw`/`exiftool`/`dnglab`, Adobe DNG Converter / unclipped 32-bit float fallback, isolated Python `venv` (`numpy`, `scipy`, `astropy`, `opencv-python`, `Pillow`, `tifffile`, `scikit-image`, `rawpy`, optional `torch`), offline Gaia DR3 SPCC catalogues |
| **1. Audit & Target Presets** | Camera/format inspection & target branching | **Preset A** Milky Way & dark nebulae · **Preset B** narrowband SHO/HOO & broadband emission nebulae · **Preset C** broadband/BVI+Hα galaxies & IFN · **Preset D** open/globular star clusters & photometry |
| **2. Linear Calibration & Stacking** | Native CFA, mono multi-filter/mosaic, or unclipped 32-bit float | Per-plane CFA calibration + `1×` Bayer Drizzle · non-rectangular mosaic `valid_mask` + pure `float64` 1D CCD seam bridging · PSF-safe local defect masking (never eroding star clusters) · single `Lanczos4 -noclamp` warp · $T^2/V$ & $T^2/(VA)$ weighting + `Half A/B` & `Early/Late` stacks |
| **3. Flat, LCA & Color Calibration** | Non-circular gradient separation & accurate color | Withheld-dither / synthetic-gradient / sky-drift validation · radial LCA alignment · `SPCC` / `PHOTFLAM` / **Average-Spiral-Disk** neutral WB · 2-band asymmetric-IRLS bulge-safe Hα injection · **`maximum-neutral` SCNR** + PSF-strict narrowband star neutralization |
| **4. Physical PSF Inversion** | Zero-hallucination optical sharpening & separation | **Option A**: Overlapping tiled empirical-PSF regularized Wiener deconvolution (dual-gated on noise & FWHM) · **Option B**: 100% pure-algorithm, zero-AI **`ASTRA-INV`** joint physical inverse engine (Embedded-LCA Eigen-PSF + `S ≥ 0` Cauchy-IRLS + Starlet/Huber-TV + Tomographic Flat + Cross-Half Risk) |
| **5. Tone Mapping & Gamut** | HDR detail, open shadow toe & zero clipping | Decoupled luminance–chrominance stretching · DR-gated radiant `HDRMT` · target-aware highlight desaturation · **post-JPEG-safe $C^1$/$C^\infty$ constant-luminance gamut knee (`floor=0.015, cap=0.980`)** · explicit `sRGB IEC61966-2.1` ICC in TIFF (Tag `34675`), PNG & JPEG |
| **6. Non-Circular Release Gate** | Mandatory quantitative + 1:1 visual sign-off | Post-JPEG `< 0.05%` clipping, ICC verification, Center + 4-corner FWHM & ellipticity, 4–6 aligned 1:1 crop audits, full `<output>/repro/` linear master & script archival |

---

## Installation

### Option 1: Install via `skills` CLI (Recommended)

```bash
npx skills add caelricluo/dso-reprocessing-skill
```

### Option 2: Manual Installation (Antigravity / Claude Code / Codex / Orca)

```bash
git clone https://github.com/caelricluo/dso-reprocessing-skill.git ~/.agents/skills/dso-reprocessing

# Symlink to your agent's skill directory as needed:
mkdir -p ~/.gemini/config/skills ~/.claude/skills ~/.codex/skills
ln -sfn ~/.agents/skills/dso-reprocessing ~/.gemini/config/skills/dso-reprocessing
ln -sfn ~/.agents/skills/dso-reprocessing ~/.claude/skills/dso-reprocessing
ln -sfn ~/.agents/skills/dso-reprocessing ~/.codex/skills/dso-reprocessing
```

---

## Quick Toolchain Setup

See [`references/toolchain-setup.md`](references/toolchain-setup.md) for full details and troubleshooting.

**macOS (Homebrew)**:
```bash
brew install --cask siril
brew install libraw exiftool dnglab python@3.13
/opt/homebrew/bin/python3.13 -m venv ~/.venvs/dso
~/.venvs/dso/bin/pip install numpy scipy astropy opencv-python Pillow tifffile scikit-image rawpy
# Optional GPU acceleration for ASTRA-INV:
~/.venvs/dso/bin/pip install torch
```

**Linux (Debian / Ubuntu)**:
```bash
sudo apt update && sudo apt install -y siril libraw-bin libimage-exiftool-perl python3-venv
python3 -m venv ~/.venvs/dso
~/.venvs/dso/bin/pip install numpy scipy astropy opencv-python Pillow tifffile scikit-image rawpy
```

---

## Empirical Validation Highlights

1. **Out-of-Distribution (OOD) Public Hubble Benchmarks (Zero Target-Specific Tuning, Zero Reference Histogram Matching)**:
   - **HST WFPC2 M17 Omega Nebula (Narrowband SHO — Preset B)** vs. Official NOIRLab/NASA-ESA Composite:
     - Radiant gold & emerald-cyan color balance (`mean RGB [0.520, 0.507, 0.363]` vs. Official Ref `[0.523, 0.491, 0.365]`).
     - Post-JPEG clipping **`0.027%` low / `0.005%` high** (**45×** less highlight clipping than Official Ref `0.145% / 0.226%`), seamless 1D CCD chip-seam healing, explicit sRGB ICC.
   - **HST ACS M51 Whirlpool Galaxy (Broadband BVI + Hα — Preset C)** vs. Official NASA/ESA Hubble Heritage Release (`STScI-2005-12`):
     - Neutral spiral-arm & clean-space color (`mean RGB [0.275, 0.269, 0.271]`), radiant nucleus (`Y_p99 = 0.779` vs. Ref `0.774`), delicate 1:1 matched ruby-rose H II knots.
     - **`+29%` sharper inner spiral dust-lane local contrast** (`0.0442` vs. Ref `0.0343`) with **`0.000%` zero clipping / `0.017%` highlight clipping**.
2. **100% Pure-Algorithm `ASTRA-INV` Engine (Zero Black-Box AI)**:
   - **Synthetic Ground-Truth Proof**: **`+5.04 dB`** linear PSNR over classical RL (`39.28 dB` vs. `34.24 dB`, SSIM `0.9968`), **7.0×** lower photometric flux error (`5.25%`, bias `+0.55%`), **4.55×** lower non-axisymmetric flat RMSE via dither tomography (`0.0153` vs. `0.0698`), and `0.00 dB` cross-half auto-calibration oracle gap.
   - **Real Wide-Field Milky Way Proof**: **`-37.3%` / `-45.8%`** out-of-sample cross-half MSE vs. raw (`-57.5%` / `-63.1%` vs. RL), **3.4×** tighter injected-star flux error (`6.36%`, crowded binary F1 `0.958`), **-30% tighter FWHM** and **-44% lower severe corner-coma ellipticity** (`0.174` vs. `0.313`), **2.3× less ringing**, and `0.0000%` 8/16-bit clipping.

---

## Repository Structure

```text
.
├── SKILL.md                             # Main agent skill & end-to-end DSO SOP
├── README.md                            # Overview, installation, validation & architecture
├── LICENSE                              # MIT License
└── references/
    ├── toolchain-setup.md               # macOS / Linux installation & library pitfalls
    ├── astra-inv-methodology.md         # Mathematical spec for zero-AI ASTRA-INV inverse engine
    └── presets-and-gates.md             # Target Presets A–D, color formulas & release gate table
```

---

## License

MIT License — see [`LICENSE`](LICENSE).
