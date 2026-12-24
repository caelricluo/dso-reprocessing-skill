---
name: dso-reprocessing
description: Generalized, cross-platform wide-field Deep-Sky Astrophotography (DSO) processing skill and SOP built on standard open toolchains — covering automated toolchain detection/installation (macOS & Linux), safe run-isolated directory hygiene, camera-agnostic native CFA, multi-filter mono FITS/mosaic, and unclipped 32-bit float linear calibration, PSF-safe pre-warp defect masking, physics-weighted single-warp and orientation-verified split-half stacking, non-circular optical/gradient validation, radial LCA alignment, broadband/narrowband/H-alpha color calibration, tiled empirical-PSF Wiener deconvolution, DR-gated radiant HDR and open-shadow-toe GHS/Asinh tone mapping with measured star profiles, post-JPEG-safe C1 gamut knee, bit-exact chunked 16-bit PNG/TIFF ICC exports, and strict non-circular quantitative + 1:1 visual release gates.
---

# Generalized Wide-Field Deep-Sky Astrophotography (DSO) Processing SOP

This skill defines a **camera-agnostic, OS-portable (macOS & Linux), target-adaptive** end-to-end processing workflow for deep-sky astrophotography built on **standard open astrophotography toolchains** — verified across wide-field Milky Way dark nebulae, narrowband emission nebulae (SHO/HOO), broadband + Hα spiral galaxies, and crowded star clusters.

**Top-Level Guiding Principle: Photographic beauty takes priority over dry academic flatness, while NEVER fabricating data.**
- Every dust filament, H II knot, and color transition must originate strictly from real linear photons (zero AI texture hallucinations, zero denoising worms, zero synthetic Gaussian star replacements, zero luminance-painted fake color clouds).
- **Nebulae & Interstellar Dust Are the Visual Hero**: On wide-field emission and dark-nebula scenes, never let an overwhelming wall of bright, dense stars visually bury the nebulae and dust structures. Preserve crisp, dramatic, real linear nebula/dust contrast and remix **reduced, delicate, pinpoint stars** so cloud filaments take center stage.
- Never crush dark nebulae into pitch-black voids, flatten luminous galaxy cores into matte gray, clip bright star cores into flat-topped ceilings, strip sunlit narrowband gold into muddy brick-orange, or sacrifice natural brilliance to chase a single numerical proxy.
- Derive thresholds dynamically from measured data (`FWHM`, `MAD`, dynamic range `DR`, angular scale, post-export clipping, split-half coherence) rather than hard-coding single-dataset magic numbers, and never rely on circular self-validation.

---

## 0. Toolchain Discovery & Installation (macOS / Linux)

Before processing, audit available local tools and install only what the dataset requires. Always isolate Python packages inside a dedicated virtual environment (behind a proxy on macOS, export `HTTP_PROXY`/`HTTPS_PROXY` before `brew`).

### 0.1 Core Toolchain Matrix

| Capability | Recommended Tools | Purpose | Installation (macOS / Linux) |
|---|---|---|---|
| **Registration, Stacking, GHS & SPCC** | **Siril (`siril-cli`)** ≥ 1.3.4 / 1.4 | 2-pass global registration, single-warp `-noclamp` interpolation, physics-weighted stacking, `ght` / `asinh` stretching, offline `platesolve` & `SPCC` | macOS: `brew install --cask siril` (CLI is NOT added to `$PATH`; invoke `/Applications/Siril.app/Contents/MacOS/siril-cli` via an explicit `SIRIL_CLI` variable)<br>Linux: `sudo apt install siril` or Flatpak `org.siril.Siril` |
| **Native RAW / CFA Decoding** | **`LibRaw` (`dcraw_emu`)**, **`exiftool`**, **`dnglab`** | Decode lossless RAWs (CR2/CR3/ARW/RAF/lossless NEF/DNG) directly into native undemosaiced single-plane CFA; `dnglab` converts to lossless mosaic DNG | macOS: `brew install libraw exiftool dnglab`<br>Linux: `sudo apt install libraw-bin libimage-exiftool-perl`; `dnglab` via `cargo install dnglab` or official release |
| **Proprietary Compressed RAW Fallback** | **Adobe DNG Converter** (CLI/GUI) | Batch-convert proprietary vendor high-efficiency RAWs not yet supported by LibRaw (e.g., Nikon HE*/TicoRAW) into 16-bit single-plane mosaic DNG (Linear/Demosaiced OFF, Lossy OFF) | macOS/Windows: install Adobe DNG Converter (`-dng1.4 -u` lossless mosaic CLI); if no headless CLI is available on macOS, fall back to unclipped 32-bit float `CoreImage CIRAWFilter` (`RGBAf`) |
| **Scientific Python Stack** | Isolated `venv`: `numpy`, `scipy`, `astropy`, `opencv-python`, `Pillow`, `tifffile`, `scikit-image`, `rawpy` | Calibration, PSF-safe defect masks, per-frame physics metrics, radial LCA, tiled empirical-PSF Wiener deconvolution, $C^1$ gamut knee, chunked 16-bit PNG & ICC TIFF export (`tifffile`), non-circular audits | macOS: prefer Homebrew Python (`brew install python@3.13` → `/opt/homebrew/bin/python3.13`) over Python.org framework Python to avoid `SSL: CERTIFICATE_VERIFY_FAILED` (or run `Install Certificates.command`).<br>`python3 -m venv ~/.venvs/dso && ~/.venvs/dso/bin/pip install numpy scipy astropy opencv-python Pillow tifffile scikit-image rawpy` |
| **Star Separation & Light Denoising (Optional)** | **StarNet++ v2 CLI** or **Seti Astro Cosmic Clarity (`DarkStar` / `Denoise`)** | Dense-starfield separation and gentle detail-preserving starless denoising | Install architecture-matched binaries into `~/Applications` or `/usr/local/bin`; point Siril preferences to StarNet++ CLI if installed |
| **Offline Astrometry & Color Catalogues** | **Siril local Gaia DR3 XP / NOMAD / astrometry.net indices** | Offline `platesolve` and spectrophotometric color calibration (`SPCC`) | Download local Gaia DR3 XP / astrometry index files per Siril docs and configure paths in Siril |

### 0.2 Strictly Prohibited Practices & Tools
- **Never use Topaz DeNoise AI or generic commercial photo AI denoisers/sharpeners**: they hallucinate scaly leather textures and worms on walking noise and dense faint starfields.
- **Never substitute global black-box AI sharpening for physical PSF inversion**: use tiled empirical-PSF regularized Wiener deconvolution (Section 4) verified on dual noise/FWHM and held-out checks.
- **Never replace bright or saturated star footprints with synthetic circular Gaussians**: preserve measured linear stellar profiles with smooth $C^1$ highlight roll-off, verify `0%` flat-topped identical-triplet ceiling pixels in the saved 16-bit TIFF, and archive explicit binary masks for every localized repair.
- **Never call OpenCV `cv2.inpaint` on `float32` arrays** (produces salt-and-pepper zipper corruption in OpenCV 5.x): bridge thin detector seams in pure `float64` NumPy.
- **Never apply aggressive multi-scale starless LCE (`10–180 px`), heavy bilateral watercolor smoothing, or luminance-anchored CIELAB color painting**: they amplify deterministic star-removal bokeh and fixed-pattern chroma waves into fake blurry camo blotches.

### 0.3 Data Safety, Safe Directory Hygiene & Reproducible Archival
- **Raw originals are strictly read-only**: Never modify source `lights/`, `flats/`, `biases/`, `darks/`, or prior outputs. Write each run to an isolated output folder (`reprocessed_vN/`).
- **Safe Directory Hygiene**: Never recursively clear shared external application directories (such as shared StarNet++/Cosmic Clarity/Siril working folders or system caches). Always use run-unique filenames or isolated per-run temporary folders, and delete ONLY exact files created by the current run.
- **Scratch storage**: Select a fast local disk with **≥ 4× the raw light dataset size** free for per-sub scratch sequences; wipe only the run's own temporary sequence directory once finished.
- **Mandatory `repro/` archive**: Before deleting scratch files, permanently archive compact reproducible assets inside `<output>/repro/`: pre-background 32-bit linear master(s), independent split-half (`Half A/B`) and temporal drift (`Early/Late`) stacks (when raw subframes exist), explicit binary masks for any localized defect/seam/bloom repair, WCS headers (if solved), rejection/weight summaries, full scripts, and quantitative audit JSON.

---

## 1. Stage 1 — Dataset Audit, Defect Policy & Target Preset Selection

1. **Metadata & Acquisition Audit**:
   - Inspect sample light/bias/flat/dark or pre-stacked FITS headers (format, bit depth, compression tag, Bayer phase, `PHOTFLAM`/`EXPTIME`, black/white levels, active crop, shutter duty cycle, frame-to-frame drift). Never guess tracking vs. fixed-tripod status without measuring inter-frame shift against plate scale.
   - Check flats for linear gradients or angular falloff; compare early vs. late drifted frames to separate sensor-locked optical artifacts from sky-locked structures.
   - **Dark Frame Policy**:
     - If ≥ 15–20 temperature/exposure-matched darks exist and dark current/amp glow is significant, build and subtract a standard `MasterDark`.
     - If a low-dark-current CMOS dataset has only **1–3 dark frames**, **never subtract globally** (adds $\sqrt{2}$ read noise); instead combine `dark - bias`, `MasterBias` outliers, and flat dead pixels into a **`~0.1–0.2%` pre-warp cosmetic defect mask**.

2. **Target-Specific Preset Selection** (never force one target's recipe onto another):
   - **Preset A — Wide-Field Milky Way & Dark Nebulae** (Barnard dark nebulae, dense star clouds):
     - Optional Dual-Stack Frequency Splitting (when sub-frame FWHM varies significantly); edge-safe optical flattening (no `r⁴` outer crushing); honest star-dust separation (zero heavy starless LCE, zero painted CIELAB blotches); dense PSF-coherence-gated pinpoint star carpet carving crisp dark-nebula boundaries; gentle open shadow toe.
   - **Preset B — Emission Nebulae (Broadband & Narrowband SHO / HOO)** (e.g., M16, M17, M42, Rosette, Veil):
     - Protect faint extended Hα/O III nebulosity during background extraction; use per-ion normalization + **`maximum-neutral` SCNR (`G > max(R, B)`)** + **PSF-strict bright-star neutralization** (Section 3.4); fuse short-exposure unsaturated cores or DR-gated HDRMT only when `DR > 25–40` (skip HDRMT on moderate-DR emission fronts so sunlit ridges stay luminous).
   - **Preset C — Galaxies & Integrated Flux Nebulae (IFN)** (e.g., M31, M51, M81, M101):
     - Mask outer halos, tidal tails, and IFN before background modeling and verify radial growth-curve monotonicity; use **Average-Spiral-Disk neutral white balance** (especially when NIR `I` is mapped to optical `R`) + neutral sky pedestal + SNR-gated chroma damping (Section 3.2); use restrained, bulge-protected continuum-subtracted Hα injection (Section 3.3); apply conservative DR-gated HDRMT anchored at `p99.65–p99.75` for radiant luminous nuclei.
   - **Preset D — Open/Globular Star Clusters & Photometry**:
     - Preserve linear core photometry and authentic blackbody colors; apply conservative HDR multiscale core resolution; **strictly exclude inpainting from any photometric measurement region**.

---

## 2. Stage 2 — Unclipped Calibration, Multi-Filter Ingestion & Physics-Weighted Stacking

### 2.1 Calibration Ingestion Decision Tree
1. **Path 1 (Preferred — Native Undemosaiced Single-Plane CFA)**:
   - Use for astro-camera FITS/XISF, LibRaw-supported lossless RAWs, or batch-converted 16-bit single-plane mosaic DNGs (verify `PhotometricInterpretation = 32803`, Bayer phase, black/white levels, geometric opcodes, zero duplicated black subtraction).
   - Perform per-plane (`R/G1/G2/B`) bias subtraction and flat division strictly *before* demosaicing or color matrixing (camera color matrix and unequal per-channel flats do not commute).
   - With sufficient sub-pixel dither coverage, benchmark **`1×` CFA Bayer Drizzle** first; only try `1.5×` if per-color phase coverage, split-half coherence, and matched PSFs demonstrably improve.
2. **Path 2 (Fallback for Proprietary Compressed RAWs — Unclipped 32-Bit Linear Float)**:
   - When no headless CFA decoder supports a proprietary RAW compression, decode in **unclipped 32-bit float** (`RGBAf`, disabling tone mapping, gamut mapping, highlight recovery, sharpening, and NR), preserving negative read noise around zero (never clamp to `[0, 1]` integers before bias subtraction).
   - Add a dynamically sized positive pedestal (`~20–100 σ_read`) after calibration so symmetric positive/negative read noise passes unclipped through stacking.
3. **Path 3 (Pre-Calibrated Multi-Filter Mono Masters — `L/R/G/B`, `B/V/I + Hα`, `SHO`, `HOO`)**:
   - **Non-Rectangular Valid Footprint (`valid_mask`)**: Automatically detect exact-zero (`== 0.0`) or `NaN` mosaic borders (e.g., WFPC2 chevron, ACS/WFC3 drizzle boundaries) and exclude exterior pixels from ALL percentiles, background fits, PSF fits, and clipping audits; use **normalized convolution** `G(I * M) / G(M)` for every multi-scale filter so border steps never darken interior structures.
   - **Sub-Pixel Cross-Band Registration**: Measure inter-band shifts via phase correlation and align via a single `Lanczos4 -noclamp` warp before channel combination.
   - **Surgical 1D Thin Detector Seam Healing**: For multi-chip mosaics with straight `1–5 px` low-sensitivity chip gaps persisting `>= 150 px` with flat flanking shoulders, bridge strictly perpendicular across the gap using pure `float64` 1D linear interpolation, and archive the exact binary repair mask in `<output>/repro/`.
   - **Pre-Stacked Validation Fallback**: When raw subframes are unavailable, substitute cross-band structural consistency, wavelet-plane-1 noise ratio (`0.88 <= ratio <= 1.05`), radial growth-curve monotonicity (galaxies), and dual-gated FWHM non-regression (`FWHM_after <= 1.01 * FWHM_before`).

### 2.2 PSF-Safe Defect Masking, Single Warp, Physics-Optimal Stacking & Orientation Guard
1. **PSF-Safe Pre-Warp Cosmetic Defect / Cosmic-Ray Masking**:
   - Replace global-MAD hot-pixel thresholds with **local-adaptive `MAD` + 8-neighbor PSF compactness test** (`brightest_neighbor_rise < 0.20 * spike_height` above local `5×5` median) combined with lone-dark/bias/flat-dead-pixel maps, median-replacing strictly single-pixel defects *before* geometric warping. This crushes walking-noise streaks (`anisotropy < 0.01`) while NEVER eroding sharp stars or resolved galactic star clusters.
2. **Single High-Precision Geometric Warp**:
   - Run 2-pass global registration and **one** `-interp=lanczos4 -noclamp` warp so all output stacks share identical pixel geometry without clamping negative undershoots.
3. **Physics-Optimal Weighting & Mandatory Verification Stacks**:
   - Measure per-frame transparency $T$, background variance $V$, and PSF noise area $A$.
   - Weight diffuse stacks by **$T^2 / V$** and (when dual-stacking) sharp point-source subsets by **$T^2 / (V \cdot A)$**; log effective frame count $N_{\text{eff}}$, pixel support, and rejection maps (`-rejmap`).
   - Generate exact-count (`-filter-incl`, verifying `stacked_n == expected_n`) **even/odd split-half stacks (`Half A / Half B`)** and **temporal drift stacks (`Early / Late`)**, and crop cleanly inside full-support overlap borders.
4. **Orientation & Split-Half Registration Guard (Mandatory Before Any Auxiliary Computation)**:
   - Standard FITS arrays use bottom-up row order whereas display-order images (TIFF/PNG/JPEG) use top-down row order. Whenever loading full-frame auxiliary stacks (`Half A/B`, `Early/Late`) alongside a cropped master, **flip FITS vertically (`[::-1, :]`) *before* applying display-order crop coordinates**.
   - Before computing any split-half Wiener gain map, cross-half noise estimate, or temporal gate, **programmatically assert across multiple well-spaced image patches** that cross-correlation satisfies **`r > 0.85`** AND subpixel phase-correlation displacement satisfies **`< 0.5 px`** between each auxiliary stack and the primary master (fail closed immediately if violated — prevents silent vertical-offset corruption).

---

## 3. Stage 3 — Non-Circular Flat/Gradient Separation, Radial LCA & Target-Accurate Color Calibration

### 3.1 Non-Circular Flat & Gradient Validation (Zero Circular Metrics)
- Avoid aggressive low-smoothing AI BGE on full-frame Milky Way or extended nebulosity; prefer sensor-locked drift superflats (or dither-coupled flat/sky separation) and edge-safe low-order surfaces (`r²_soft`, **never unconstrained `r⁴` that crushes outer dark nebulae**).
- **Never** optimize a correlation metric (e.g., star-density vs. background $r$) and cite that same $r$ as proof. Validate independently via: (1) **withheld dither frames** (`< 0.2%` radial flatness), (2) **synthetic gradient/source injection** (`> 95%` recovery without removing real sky), and (3) **early vs. late sky-coordinate vs. detector-coordinate correlation**.
- **Critical Split-Half Limitation**: Even/odd split-half correlation `r(Half A, Half B)` cancels ONLY independent random noise — it does **NOT** reject fixed-pattern optical chroma waves or deterministic star-removal bokeh! Always cross-check against Early/Late drift and visual 1:1 inspection.

### 3.2 Radial LCA Alignment & Broadband Color Calibration (`Preset A / C / D`)
- Fit radial `R→G` and `B→G` sub-pixel shifts first to eliminate corner blue/red crescents and colored star rims.
- **Broadband White Balance**:
  - Prefer offline `platesolve + Gaia DR3 SPCC` when valid sensor/filter curves exist; otherwise use wide-aperture (`r >= 1.5–1.8 × FWHM`) isolated foreground-star WB cross-checked with `PHOTFLAM`/G2V solar blackbody (`5800 K`) and the **Planckian locus**.
  - **Broadband Galaxies with NIR `I` (`~800–850 nm`, `Preset C`)**: Synthesize optical red via wavelength-balanced `V + I` blending (`~0.50 I + 0.50 V`) and anchor mid-surface-brightness disk pixels (`> 8 σ_sky`, excluding nuclear bulges) onto the **Average Spiral Galaxy neutral white reference** (`R_disk ≈ G_disk ≈ B_disk`). This eliminates dirty peach-brown casts across disks, outer halos, and companion cores.
  - **Neutral Sky Pedestal & SNR-Gated Chroma Damping**: Never hard-clamp background-subtracted channels at `0.0` before computing chromaticity; add a shared positive neutral pedestal (`~6–7 σ_sky`) and smoothly damp chroma to neutral below `3 σ_sky` so dark space remains silky and free of purple/blue noise.
  - Never claim uncalibrated pixel `log(R/B)` as physical $E(B-V)$; heal Lanczos4 negative undershoots and saturated star-core WB overshoots before stretching while keeping measured linear profiles intact and archiving any repair mask.

### 3.3 Restrained, Bulge-Safe Continuum-Subtracted Hα / O III Injection (`RGB + Narrowband`)
- Fit a **2-band asymmetric-IRLS continuum model** ($H_{\text{cont}} = a_V V + a_I I$, down-weighting positive emission outliers so both blue spiral arms and red old-star bulges null cleanly).
- Gate pure emission by BOTH noise (`>= 4 σ_Ha`) AND relative equivalent width (`EW = Ha_pure / H_cont`), raising the EW floor and tapering injection smoothly inside ultra-high-surface-brightness nuclear bulges (`> p98.5`) to prevent fake core red speckles.
- Inject at a **restrained amplitude** (`~40–45%` of broadband `p99.5` flux scale) with a natural **Balmer rose-ruby hue** (`~92% R + 8% B`, zero post-stretch Hα chroma multiplier — avoiding garish neon hot-pink blotches).

### 3.4 Radiant Narrowband SHO / HOO Palette & PSF-Strict Star Neutralization (`Preset B`)
- Normalize each narrowband ion from its darkest valid nebula floor (`p0.3`) to upper ridge (`p99.4`) and apply matched gentle per-ion nonlinear compression before palette mixing so high-floor ions (`[S II]`) never flood the image red.
- Mix with clean `[O III]` separation (e.g., `R = 0.78 S + 0.22 H`, `G = 0.26 S + 0.66 H + 0.16 O`, `B = 0.96 O + 0.04 H`) and apply **ONLY `maximum-neutral` SCNR (`G > max(R, B)`) — NEVER `average-neutral` SCNR (`0.5*(R+B)`)**, which strips Green below Red in warm ionization ridges and degrades sunlit gold into muddy brick-orange!
- **PSF-Strict Bright-Star Neutralization**: Neutralize excess narrowband chroma ONLY inside compact circular PSF-detected bright stars (`SNR >= 13`, peak `> p99`) — NEVER threshold extended bright nebula crests into the star mask (which bleaches golden ridges white).

---

## 4. Stage 4 — Physical PSF Inversion (Tiled Empirical-PSF Wiener Deconvolution)

- Partition the frame into overlapping tiles (`5×3` to `7×5`), measure per-channel isolated-star empirical PSFs `(K_R, K_G, K_B)`, and homogenize elongated/comatic corner PSFs to a clean circular `G_target` with DC gain `= 1.0`, saturated-core Gibbs protection, and anti-ringing noise gating.
- **Strict Dual-Gate Guard**: Accept ONLY if BOTH `0.88 <= bg_noise_ratio <= 1.05` (preventing both noise blow-up and over-smoothing) AND `FWHM_after <= 1.01 * FWHM_before` (plus held-out split-half correlation `r(decA, decB)` improves when orientation-verified subframes exist). On critically or undersampled space-telescope data where either gate fails, skip deconvolution cleanly.

---

## 5. Stage 5 — Honest Photographic Tone Mapping, DR-Gated Radiant HDR & Standards-Compliant Lossless Exports

1. **Decoupled Luminance–Chrominance Stretching (GHS / Asinh Without Chroma Explosion)**:
   - On high-dynamic-range targets (`DR > 20`), stretch luminance ($L$) cleanly (e.g., via Siril `ght` / `ght -human` or decoupled luminance `asinh`) and re-apply controlled linear RGB ratios rather than running aggressive high-$\beta$ linked `arcsinh` directly on RGB (which explodes saturation and corner noise).
   - **DR-Gated Multi-Scale HDR Compression (`HDRMT`)**: Measure `DR = p99.97 / p50`. Apply conservative HDRMT (`strength ~ 0.10–0.16`, `threshold ~ 0.58–0.62`) ONLY when `DR > 25–40` (galaxy nuclei, M42 Trapezium); skip HDRMT on moderate-DR emission fronts (`DR ~ 3–10`) to preserve full backlit brilliance.
   - **Radiant Core Highlight Anchor**: For high-DR galaxies with pinpoint nuclei, anchor upper luminance at `p99.65–p99.75` (letting the smooth $C^1$ knee roll the top `0.25–0.35%` into `[0.90, 0.980]`) so galactic cores glow radiantly (`Y_p99 ~ 0.77–0.84`) instead of looking matte.
2. **Wide-Field Milky Way & Dark-Nebula Balance (`Preset A` — Nebula/Dust Hero Principle)**:
   - Make **real dark-nebula canyons, dust filaments, and glowing star clouds** the visual hero without fabricating noise into blotches:
     - Keep starless layers crisp and free of fake camo artifacts (**ZERO heavy bilateral watercolor blurring, ZERO luminance-anchored CIELAB color painting**, and avoid amplifying unverified low-SNR star-removal bokeh); apply **measured, clean multi-scale dark-structure contrast** (e.g., restrained 4-scale DSE + real-photon filament clarity + genuine regional cold/warm color preservation — never stripping away real galactic color diversity into flat monochrome!).
     - Keep an **open, luminous shadow toe** so real dark-nebula interiors retain rich 3D dust texture rather than crushing to dead black (`Y < 0.03`).
     - **Restrained Star-to-Nebula Remix & Measured Star Profiles**: Reduce star brightness and halo prominence gently (`k_stars` tuned so pinpoint stars shimmer like delicate diamond dust rather than forming a noisy wall that swallows the nebula!), while retaining authentic measured linear star profiles with smooth $C^1$ highlight roll-off (NEVER replacing bright/saturated star footprints with synthetic circular Gaussians and verifying `0%` flat-topped identical-triplet ceiling pixels in 16-bit TIFF), vivid blackbody colors, and resolved cluster cores.
   - On emission/galaxy targets where scale-safe local contrast helps, start SNR-gated local contrast at `sigma >= 4–6 px` (never `2–3 px` noise sharpening).
3. **Target-Aware Highlight Desaturation, Post-JPEG-Safe $C^1$ Gamut Knee & Standards-Compliant Lossless Exports**:
   - **Target-Aware Highlight Roll-Off**: For broadband high-DR galaxies, key highlight chroma roll-off to `max(Y_post_HDR, L_pre_HDR)` starting at `~0.60` (creamy ivory cores); for narrowband emission nebulae, keep `desat_start >= 0.88–0.90` (luminous sunlit gold ridges).
   - **Post-Quantization-Safe $C^1$ Constant-Luminance Hue-Preserving Gamut Knee**: Apply with **`floor = 0.015` and `cap = 0.980`** (or closed-form $C^\infty$ soft-shoulder projection) BEFORE `[0, 1]` quantization so even after **8-bit JPEG Q=95 4:4:4 DCT quantization**, actual saved-file clipping remains strictly **`< 0.05%`** at both black (`0`) and white (`255`).
   - **Bit-Exact 16-Bit `PNG == TIFF` & Zero Decoder Warnings**:
     - Export uncompressed 16-bit RGB TIFF (`tifffile`, Tag `34675`), bit-exact lossless 16-bit RGB PNG using **standard chunked `IDAT` (e.g. 64 KiB chunks)**, and Q=95 4:4:4 JPEG — all embedding a modern **`sRGB IEC61966-2.1`** ICC profile (`ImageCms.createProfile('sRGB')` or clean modern profile).
     - Verify programmatically that `np.array_equal(png_u16, tiff_u16)` is `True` AND that reloading the PNG produces **zero `libpng` / OpenCV decoder warnings** (avoid oversized single-chunk `IDAT` blobs or legacy profiles that trigger `iCCP: known incorrect sRGB profile`).
     - Measure 16-bit TIFF clipping directly from the re-loaded native `uint16` TIFF array (`0` and `65535`) — **never** from rounded 8-bit arrays.

---

## 6. Stage 6 — Non-Circular Quantitative + 1:1 Visual Release Gate

Required deliverables per run: 16-bit TIFF + bit-exact 16-bit PNG + Q=95 JPEG (all ICC-embedded), starless layer (if separated), full-frame comparison sheet, **4–6 aligned true 1:1 crop pairs** (covering core HDR, dark dust/pillars, bright structures, worst corner PSF/ellipticity, bright corner star LCA/crescent, and deepest shadow clipping check), `PROCESSING_REPORT.md`, and `repro/` archive (including explicit binary masks for any localized repair).

**Mandatory Pass Criteria (reject internally and iterate if ANY check fails)**:
- [ ] **Photographic Beauty & Honesty**: Radiant natural dynamic range, balanced target-accurate color (golden-emerald SHO without brick-orange cast; neutral silver-ivory galaxy disks & clean dark space without peach/hot-pink cast; clean dense Milky Way without camo blotches or pitch-black voids), zero fabricated detail, zero synthetic Gaussian star replacements, and **`0%` flat-topped identical-triplet star ceiling pixels** in 16-bit TIFF.
- [ ] **Non-Circular Audits & Orientation Guard**: Auxiliary stacks (`Half A/B`, `Early/Late`) pass vertical-orientation & multi-patch registration guard (`r > 0.85`, shift `< 0.5 px`); split-half `(A - B)/2` empirical noise & walking-noise anisotropy `< 0.01`; early/late sky-drift check; withheld-dither / injected-gradient check (or pre-stacked cross-band / wavelet noise-ratio / growth-curve checks when raw subframes are absent).
- [ ] **Post-Quantization Clipping, Bit-Exact Lossless Parity & ICC**: Measure `< 0.05%` zero (`0`) and white (`255`/`65535`) clipping **directly on the re-loaded native 16-bit TIFF and saved 8-bit JPEG files** (never solely on pre-quantization floats or 8-bit surrogates); confirm bit-exact 16-bit `PNG == TIFF`, **zero `libpng`/OpenCV warnings**, and explicit modern sRGB ICC in TIFF, PNG, and JPEG.
- [ ] **Full-Frame PSF & Artifact Hygiene**: Report matched isolated-star FWHM and ellipticity `1 − b/a` across Center, UL, UR, LL, LR; zero ringing moats, zero corner chromatic crescents, zero visible CCD seams or starless inpaint patches, zero watercolor blur / camo blotches / Topaz worms / RGB confetti.
- [ ] **Safety, Directory Hygiene & Reproducibility**: Originals untouched, shared external application directories untouched (only run-owned temporary files deleted), explicit localized repair masks & `repro/` archive complete.

---

## 7. Stage 7 — Acquisition Feedback Checklist (Hardware Levers Software Cannot Replace)
1. **Lossless RAW / Native FITS**: Disable proprietary lossy/HE* compression in-camera to unlock native undemosaiced CFA calibration and true `1×` Bayer Drizzle.
2. **Duty Cycle & Deliberate Dithering**: Maximize shutter duty cycle and apply multi-pixel dithering to eliminate walking noise and support sub-pixel sampling + drift flat/sky separation.
3. **Tracking, Focus, Tilt & Sky-Limited Sub-Exposures**: Calibrate polar alignment, focus, and corner tilt; extend sub-exposures into the sky-background-limited regime without saturating key cores (2× random-noise SNR requires 4× comparable integration).

---

## 8. Detailed Reference Guides

Load these companion references on demand when executing specialized stages:
- `references/toolchain-setup.md` — Automated environment audit, macOS/Linux installation commands, safe directory hygiene, Homebrew Python SSL fix, chunked 16-bit PNG & ICC TIFF export, and OpenCV 5.x pitfalls.
- `references/presets-and-gates.md` — Target-specific parameter branches (Presets A–D), narrowband SHO / broadband galaxy / Hα continuum-subtraction formulas, and the quantitative non-circular release gate table.
