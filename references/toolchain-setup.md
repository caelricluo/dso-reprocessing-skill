# Toolchain Setup & Troubleshooting Guide (macOS & Linux)

This guide covers automated detection, installation, and platform caveats for all tools referenced in `SKILL.md`. Always verify what is already installed before adding packages.

---

## 1. Quick Environment Audit

```bash
# Check Siril CLI
command -v siril-cli || ls -l /Applications/Siril.app/Contents/MacOS/siril-cli 2>/dev/null

# Check native RAW / metadata tools
for tool in dcraw_emu exiftool dnglab; do
  printf "%-12s: %s\n" "$tool" "$(command -v "$tool" || echo 'not installed')"
done

# Check Python environment
which python3 && python3 --version
```

---

## 2. Core Tool Installation

### 2.1 Siril (`siril-cli` ≥ 1.3.4 / 1.4)
- **macOS (Homebrew)**:
  ```bash
  brew install --cask siril
  ```
  > **macOS PATH caveat**: `brew install --cask siril` does **not** add `siril-cli` to `$PATH`. Define an explicit variable in scripts:
  > ```bash
  > export SIRIL_CLI="${SIRIL_CLI:-/Applications/Siril.app/Contents/MacOS/siril-cli}"
  > ```
- **Linux (Debian / Ubuntu)**:
  ```bash
  sudo apt update && sudo apt install -y siril
  ```
- **Linux (Flatpak)**:
  ```bash
  flatpak install flathub org.siril.Siril
  ```

### 2.2 Native RAW / CFA Decoders & Metadata
- **macOS (Homebrew)**:
  ```bash
  brew install libraw exiftool dnglab
  ```
- **Linux (Debian / Ubuntu)**:
  ```bash
  sudo apt install -y libraw-bin libimage-exiftool-perl
  # Optional: dnglab via cargo or official GitHub release binary
  cargo install dnglab
  ```
- **Proprietary Compressed RAWs (e.g., Nikon HE*/TicoRAW)**:
  - Install **Adobe DNG Converter** (macOS/Windows) for lossless single-plane mosaic DNG batch conversion (`-dng1.4 -u`, keeping *Linear/Demosaiced* OFF and *Lossy Compression* OFF).
  - Always verify converted DNGs before calibrating: `PhotometricInterpretation = 32803` (CFA), expected Bayer phase (`RGGB`/`BGGR`), exact black/white levels, active crop origin, and zero duplicated black-level subtraction.
  - **macOS fallback**: When no headless CFA decoder supports a proprietary format, use macOS `CoreImage CIRAWFilter` in **unclipped 32-bit float (`CIFormat.RGBAf`)** with tone mapping, boost, gamut mapping, highlight recovery, sharpening, and noise reduction disabled — preserving negative read noise around zero before bias subtraction.

### 2.3 Isolated Scientific Python Stack
Never install into system Python. Use a dedicated virtual environment:

- **macOS caveat (`SSL: CERTIFICATE_VERIFY_FAILED`)**: The default Python.org macOS framework installer fails `pip install` with SSL errors unless `Install Certificates.command` was run. Prefer Homebrew Python:
  ```bash
  brew install python@3.13
  /opt/homebrew/bin/python3.13 -m venv ~/.venvs/dso
  ```
- **Linux**:
  ```bash
  python3 -m venv ~/.venvs/dso
  ```
- **Install required packages** (including `tifffile`, which is required because `Pillow` cannot write uncompressed 16-bit RGB TIFF with Tag `34675` ICC profiles):
  ```bash
  ~/.venvs/dso/bin/pip install --upgrade pip
  ~/.venvs/dso/bin/pip install \
    numpy scipy astropy opencv-python Pillow tifffile scikit-image rawpy
  ```
- **Optional GPU acceleration for `ASTRA-INV`**:
  ```bash
  # Apple Silicon (MPS) or CUDA GPU
  ~/.venvs/dso/bin/pip install torch
  ```

### 2.4 Optional Star-Separation & Denoising Tools
- **StarNet++ v2 CLI**: Download the architecture-matched binary and configure its path in Siril preferences (recommended when available for dense starfields).
- **Seti Astro Cosmic Clarity (`DarkStar` / `Denoise`)**: Download from the official release page and place binaries in `~/Applications` or `/usr/local/bin`. Note that all neural star-removal steps are **optional** and can be fully replaced by the 100% pure-algorithm `ASTRA-INV` engine (`references/astra-inv-methodology.md`).

### 2.5 Offline Astrometry & SPCC Catalogues
For offline `platesolve` and Spectrophotometric Color Calibration (`SPCC`):
- Download Siril's local **Gaia DR3 XP** spectrophotometric catalogue and/or local **astrometry.net** index files, then register their directories in Siril's preferences.

---

## 3. Known Platform & Library Pitfalls

1. **OpenCV 5.x `cv2.inpaint` on `float32` arrays**: Calling `cv2.inpaint` on `float32` images can produce salt-and-pepper zipper corruption. Always implement thin 1D detector-seam bridging in pure `float64` NumPy.
2. **Proxy environments on macOS**: If Homebrew or `pip` sits behind a local HTTP/SOCKS proxy, export `HTTP_PROXY` and `HTTPS_PROXY` in the shell before installing.
3. **Writing 16-bit ICC-tagged TIFFs**: Always write uncompressed 16-bit RGB TIFF via `tifffile.imwrite(..., extratags=[(34675, 'B', len(icc_bytes), icc_bytes, False)])` and verify the embedded profile afterward (e.g., `sips -g profile` on macOS or `PIL.Image.open(...).info.get("icc_profile")` cross-platform).
4. **Prohibited tools**: Do **not** run Topaz DeNoise AI or generic commercial photo AI sharpeners/denoisers on astrophotography frames — they hallucinate scaly leather patterns and worms on walking noise and dense faint starfields.
