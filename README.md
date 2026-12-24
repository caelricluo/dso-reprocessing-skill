# `dso-reprocessing` — Generalized Wide-Field Deep-Sky Astrophotography Skill

A camera-agnostic, OS-portable (**macOS & Linux**), target-adaptive AI agent skill and Standard Operating Procedure (SOP) for end-to-end **Deep-Sky Astrophotography (DSO)** reconstruction and processing using **100% standard open astrophotography toolchains**.

Built from first-principles astronomical physics and validated out-of-distribution (OOD) against official **NASA / ESA / NOIRLab Hubble Heritage** reference releases as well as ground-based wide-field Milky Way datasets.

---

## Core Philosophy

> **Photographic beauty takes priority over dry academic flatness — while NEVER fabricating data.**

1. **Strict Photon Honesty**: Every dust filament, H II knot, and color gradient originates strictly from real linear photons (zero Topaz worms, zero black-box AI texture hallucinations, zero synthetic Gaussian star replacements, zero luminance-painted fake color clouds).
2. **Nebulae & Interstellar Dust Are the Visual Hero**: On wide-field emission and dark-nebula scenes, never allow an overwhelming wall of bright stars to bury the cloud structure. Sculpt real linear dust/nebula contrast cleanly and remix restrained, crisp, pinpoint stars.
3. **Open Luminous Shadow Toe & Radiant Cores**: Never crush dark nebulae into pitch-black voids, flatten luminous galaxy nuclei into matte gray, clip bright star cores into flat-topped ceilings, or strip sunlit narrowband gold into muddy brick-orange.
4. **Non-Circular Scientific Rigor**: Replace circular self-validation with independent equal-half split-stacks (verified for orientation & subpixel alignment before any computation), early/late sky-drift correlation, withheld-dither and synthetic-gradient recovery, full-frame 5-zone PSF/ellipticity measurements, and **post-quantization** `< 0.05%` native 16-bit TIFF & 8-bit JPEG clipping audits with standards-compliant chunked 16-bit PNGs and embedded sRGB ICC profiles.

---

## What This Skill Covers

| Stage | Scope | Key Techniques |
|---|---|---|
| **0. Toolchain Setup** | macOS & Linux auto-detection and installation | `Siril` (`siril-cli`), `LibRaw`/`exiftool`/`dnglab`, Adobe DNG Converter / unclipped 32-bit float fallback, isolated Python `venv` (`numpy`, `scipy`, `astropy`, `opencv-python`, `Pillow`, `tifffile`, `scikit-image`, `rawpy`), offline Gaia DR3 SPCC catalogues, safe run-isolated directory hygiene |
| **1. Audit & Target Presets** | Camera/format inspection & target branching | **Preset A** Milky Way & dark nebulae · **Preset B** narrowband SHO/HOO & broadband emission nebulae · **Preset C** broadband/BVI+Hα galaxies & IFN · **Preset D** open/globular star clusters & photometry |
| **2. Linear Calibration & Stacking** | Native CFA, mono multi-filter/mosaic, or unclipped 32-bit float | Per-plane CFA calibration + `1×` Bayer Drizzle · non-rectangular mosaic `valid_mask` + pure `float64` 1D CCD seam bridging · PSF-safe local defect masking (never eroding star clusters) · single `Lanczos4 -noclamp` warp · $T^2/V$ & $T^2/(VA)$ weighting + orientation-verified `Half A/B` & `Early/Late` stacks |
| **3. Flat, LCA & Color Calibration** | Non-circular gradient separation & accurate color | Withheld-dither / synthetic-gradient / sky-drift validation · radial LCA alignment · `SPCC` / `PHOTFLAM` / **Average-Spiral-Disk** neutral WB · 2-band asymmetric-IRLS bulge-safe Hα injection · **`maximum-neutral` SCNR** + PSF-strict narrowband star neutralization |
| **4. Physical PSF Inversion** | Zero-hallucination optical sharpening | Overlapping tiled empirical-PSF regularized Wiener deconvolution (dual-gated on background noise ratio & FWHM, plus split-half coherence when raw subframes exist) |
| **5. Tone Mapping & Gamut** | HDR detail, open shadow toe & zero clipping | Decoupled luminance–chrominance stretching · Siril GHS / Asinh · DR-gated radiant `HDRMT` · target-aware highlight desaturation · measured linear star cores with smooth $C^1$ roll-off (zero synthetic star replacement or flat-topped ceilings) · **post-JPEG-safe $C^1$/$C^\infty$ constant-luminance gamut knee (`floor=0.015, cap=0.980`)** · bit-exact 16-bit `PNG == TIFF` (64 KiB chunked `IDAT`, zero `libpng`/OpenCV warnings) with explicit `sRGB IEC61966-2.1` ICC |
| **6. Non-Circular Release Gate** | Mandatory quantitative + 1:1 visual sign-off | Direct native 16-bit TIFF & 8-bit JPEG `< 0.05%` clipping (plus `0%` flat-topped star ceilings), ICC & decoder-warning verification, Center + 4-corner FWHM & ellipticity, 4–6 aligned 1:1 crop audits, full `<output>/repro/` linear master, repair mask & script archival |

---

## Installation

### Option 1: Install via `skills` CLI (Recommended)

```bash
npx skills add caelricluo/dso-reprocessing-skill
```

### Option 2: Manual Installation (Antigravity / Codex / Orca / Compatible Agents)

```bash
git clone https://github.com/caelricluo/dso-reprocessing-skill.git ~/.agents/skills/dso-reprocessing

# Symlink to your agent's skill directory as needed:
mkdir -p ~/.gemini/config/skills ~/.codex/skills
ln -sfn ~/.agents/skills/dso-reprocessing ~/.gemini/config/skills/dso-reprocessing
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
```

**Linux (Debian / Ubuntu)**:
```bash
sudo apt update && sudo apt install -y siril libraw-bin libimage-exiftool-perl python3-venv
python3 -m venv ~/.venvs/dso
~/.venvs/dso/bin/pip install numpy scipy astropy opencv-python Pillow tifffile scikit-image rawpy
```

---

## Empirical Validation Highlights

**Out-of-Distribution (OOD) Public Hubble Benchmarks (100% Standard Open Toolchain, Zero Target-Specific Tuning, Zero Reference Histogram Matching)**:
- **HST WFPC2 M17 Omega Nebula (Narrowband SHO — Preset B)** vs. Official NOIRLab/NASA-ESA Composite:
  - Radiant gold & emerald-cyan color balance (`mean RGB [0.520, 0.507, 0.363]` vs. Official Ref `[0.523, 0.491, 0.365]`).
  - Post-JPEG clipping **`0.027%` low / `0.005%` high** (**45×** less highlight clipping than Official Ref `0.145% / 0.226%`), seamless 1D CCD chip-seam healing, explicit sRGB ICC.
- **HST ACS M51 Whirlpool Galaxy (Broadband BVI + Hα — Preset C)** vs. Official NASA/ESA Hubble Heritage Release (`STScI-2005-12`):
  - Neutral spiral-arm & clean-space color (`mean RGB [0.275, 0.269, 0.271]`), radiant nucleus (`Y_p99 = 0.779` vs. Ref `0.774`), delicate 1:1 matched ruby-rose H II knots.
  - **`+29%` sharper inner spiral dust-lane local contrast** (`0.0442` vs. Ref `0.0343`) with **`0.000%` zero clipping / `0.017%` highlight clipping**.

---

## Repository Structure

```text
.
├── SKILL.md                             # Main agent skill & end-to-end standard open-toolchain DSO SOP
├── README.md                            # Overview, installation, validation & architecture
├── LICENSE                              # MIT + NO CLAUDE License (MITNC-1.0)
└── references/
    ├── toolchain-setup.md               # macOS / Linux installation, directory hygiene & export pitfalls
    └── presets-and-gates.md             # Target Presets A–D, color formulas & release gate table
```

---

## License

**MIT + NO CLAUDE License (`MITNC-1.0`, `LicenseRef-MITNC-1.0`, source-available; see [`LICENSE`](LICENSE)).**
