# Target-Specific Presets, Color Recipes & Release Gate Reference

Use this reference alongside `SKILL.md` to select the correct branch for each deep-sky target class and enforce strictly non-circular release gates.

---

## 1. Target Presets

### Preset A — Wide-Field Milky Way & Dark Nebulae
- **Calibration**: Native CFA + `1×` Bayer Drizzle preferred; unclipped 32-bit float fallback with dynamic positive pedestal (`~20–100 σ_read`). Pre-warp cosmetic defect mask (`~0.1–0.2%`) crushes walking noise (`anisotropy < 0.01`).
- **Stacking**: Optional Dual-Stack Frequency Splitting when sub-frame FWHM spread is large (`T²/V` diffuse + `T²/(V·A)` sharpest stellar subset) on a single `Lanczos4 -noclamp` warp. Verify `Half A/B` and `Early/Late` orientation (flip FITS vertically before display-order cropping) and multi-patch alignment (`r > 0.85`, shift `< 0.5 px`) before computing any split-half Wiener gain or temporal gate.
- **Background**: Sensor-locked drift superflat + edge-safe soft surface (`r²_soft`); **never** unconstrained `r⁴` terms that darken outer dark nebulae; **never** aggressive low-smoothing AI BGE.
- **Tone & Balance (Nebula/Dust Hero Principle)**:
  - Open luminous shadow toe (`Y ≈ 0.06–0.16` in dark-dust bodies, dipping to `0.035–0.055` only in tiny opaque Bok-globule pits — zero pitch-black voids).
  - Clean, macro-scale (`σ >= 35–45 px`) dark-structure sculpting only — **zero** `10–30 px` starless LCE, **zero** bilateral watercolor blur, **zero** luminance-anchored CIELAB color painting.
  - Restrained pinpoint star remix (PSF-coherence-gated deconvolved stars) so stars shimmer like delicate diamond dust rather than burying the clouds; preserve measured linear star profiles with smooth $C^1$ highlight roll-off (**never** replace bright/saturated stars with synthetic circular Gaussians; verify `0%` flat-topped ceiling pixels in 16-bit TIFF); protect dense open-cluster cores with HDR multiscale compression.

### Preset B — Emission Nebulae (Broadband & Narrowband SHO / HOO)
- **Footprint & Seams**: Track exact-zero/NaN mosaic masks (`valid_mask`) and use normalized convolution `G(I*M)/G(M)`; bridge thin straight CCD seams in pure `float64` 1D interpolation and archive the exact binary repair mask.
- **Per-Ion Narrowband Normalization**: Normalize each ion (`[S II]`, `Hα`, `[O III]`) from valid nebula floor (`p0.3`) to bright ridge (`p99.4`) with matched gentle nonlinear compression before mixing so high-floor ions never flood the frame red.
- **Palette & SCNR**:
  - Balanced SHO mix (e.g., `R = 0.78 S + 0.22 H`, `G = 0.26 S + 0.66 H + 0.16 O`, `B = 0.96 O + 0.04 H`).
  - Apply **ONLY `maximum-neutral` SCNR (`G > max(R, B)`)** — **NEVER** `average-neutral` SCNR (`0.5*(R+B)`), which strips Hα-Green below Red on warm ionization fronts and degrades sunlit gold into muddy brick-orange.
- **PSF-Strict Star Neutralization**: Neutralize excess narrowband chroma **only** inside compact circular PSF-detected bright stars (`SNR >= 13`, peak `> p99`), never thresholding extended bright nebula ridges.
- **DR-Gated HDR**: Skip HDRMT on moderate-DR emission fronts (`DR ~ 3–10`); trigger conservative HDRMT only when `DR > 25–40` (e.g., M42 Trapezium) or fuse short-exposure unsaturated core frames. Keep highlight `desat_start >= 0.88–0.90` so sunlit ionization crests retain golden chroma.

### Preset C — Galaxies & Integrated Flux Nebulae (IFN)
- **Background Masking**: Mask outer galaxy halos, tidal tails, and IFN prior to background subtraction; verify radial growth-curve monotonicity.
- **Broadband White Balance (with NIR `I` Handling)**:
  - When NIR `I` (`~800–850 nm`) is mapped to optical `R` (`~650 nm`), blend `R_opt ≈ 0.50 I + 0.50 V`.
  - Anchor mid-surface-brightness disk pixels (`> 8 σ_sky`, excluding nuclear bulges) to the **Average Spiral Galaxy neutral white reference** (`R_disk ≈ G_disk ≈ B_disk`), cross-checked with `PHOTFLAM` / field stars.
  - Add a shared positive neutral sky pedestal (`~6–7 σ_sky`) and apply SNR-gated chroma damping below `3 σ_sky` so dark space stays silky and cast-free.
- **Restrained Bulge-Safe Continuum-Subtracted Hα Injection**:
  - Fit a 2-band asymmetric-IRLS continuum model ($H_{\text{cont}} = a_V V + a_I I$) so both blue spiral arms and red old-star bulges null cleanly.
  - Gate pure Hα by BOTH noise (`>= 4 σ_Ha`) and relative equivalent width (`EW = Ha_pure / H_cont`), tapering smoothly inside nuclear bulges (`> p98.5`).
  - Inject at restrained amplitude (`~40–45%` of broadband `p99.5`) with natural Balmer rose-ruby hue (`~92% R + 8% B`, no extra post-stretch Hα chroma multiplier).
- **Radiant High-Key HDR Core**: When `DR > 25–40`, apply conservative HDRMT (`strength ~ 0.10–0.16`, `threshold ~ 0.58–0.62`), anchor upper luminance at `p99.65–p99.75` (`Y_p99 ~ 0.77–0.84`), and key highlight desaturation to `max(Y_post_HDR, L_pre_HDR)` above `~0.60` so dusty galactic cores roll naturally into luminous creamy ivory.

### Preset D — Open/Globular Star Clusters & Photometry
- Preserve linear photometry and authentic blackbody star colors; use conservative HDR core compression; **strictly prohibit inpainting** and synthetic star replacement inside photometric measurement apertures.

---

## 2. Mandatory Non-Circular Release Gate Checklist

| Gate | Exact Measurement | Pass Threshold |
|---|---|---|
| **Orientation & Split-Half Guard** | Flip FITS vertically before display-order cropping; check multi-patch correlation & subpixel shift between master and `Half A/B`, `Early/Late` | `r > 0.85` AND subpixel displacement `< 0.5 px` across all checked patches before any Wiener/temporal calculation |
| **Post-Export Clipping & Star Ceilings** | Measure directly on **re-loaded native 16-bit TIFF (`uint16`) and final quantized 8-bit JPEG** (`valid_mask`, never rounded 8-bit surrogates for TIFF) | `0` pixels `< 0.05%` AND `255`/`65535` `< 0.05%` (target `0.000%` in 16-bit); **`0%` flat-topped identical-triplet ceiling pixels** in 16-bit star cores |
| **Lossless Export Parity & Color Management** | Verify 16-bit `PNG == TIFF` bit-exact equality, chunked `IDAT` (64 KiB) reload with `libpng`/OpenCV, and ICC tag inspection (`sips -g profile` / Pillow `icc_profile`) | `np.array_equal(png_u16, tiff_u16)` is `True`; **zero `libpng`/OpenCV warnings**; modern `sRGB IEC61966-2.1` present in TIFF (Tag `34675`), PNG, and JPEG |
| **Non-Circular Noise & Drift** | Split-half `(A - B)/2` noise & walking anisotropy; Early vs. Late sky-coord correlation; withheld dither / injected gradient | Anisotropy `< 0.01`; gradient recovery `> 95%`; sky-drift `r` clearly exceeds detector-shift `r` |
| **Pre-Stacked Fallback** *(if no raw subframes)* | Cross-band structural consistency, wavelet-plane-1 noise ratio, radial growth curve | `0.88 <= bg_noise_ratio <= 1.05`; monotone growth curve; `FWHM_after <= 1.01 * FWHM_before` |
| **Full-Frame PSF & Corners** | Elliptical Gaussian fits on isolated stars across Center, UL, UR, LL, LR | Improved/maintained FWHM & ellipticity `1 - b/a`, zero ringing moats, zero corner chromatic crescents |
| **1:1 Visual Hygiene (4–6 Crops)** | Direct inspection of core HDR, dark dust/pillars, bright ridges, worst corner, bright star LCA, deepest shadow | Zero pitch-black voids, zero pale silver veil, zero camo blotches, zero synthetic Gaussian star replacements, zero CCD seams/inpaint patches, zero Topaz worms |
| **Reproducibility, Masks & Directory Hygiene** | File tree, repair-mask archive & scratch check | Originals untouched; shared external app directories untouched (only run-owned scratch files deleted); `<output>/repro/` + localized repair masks archived |
