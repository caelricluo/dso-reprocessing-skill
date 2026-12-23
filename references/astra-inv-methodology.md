# `ASTRA-INV`: Zero-AI Joint Physical Inverse Methodology for Deep-Sky Reconstruction

`ASTRA-INV` is a **100% pure mathematical, zero-neural-network** reconstruction engine designed as an advanced alternative to black-box neural star removal (`DarkStar` / `StarNet++`) and ad-hoc post-hoc sharpening. It solves calibration, spatially-varying PSF deconvolution, lateral chromatic aberration (LCA) inversion, and flux-conserving star–diffuse separation directly in linear photon space.

---

## 1. Forward Physical Observation Model

Every calibrated linear RGB image $\mathbf{Y} \in \mathbb{R}^{3 \times H \times W}$ obeys:
$$\mathbf{Y}_c(\mathbf{x}) = \big(\mathcal{H}_{\text{SV},c}\,\mathbf{S}_c\big)(\mathbf{x}) + \mathbf{D}_c(\mathbf{x}) + \mathbf{B}_c(\mathbf{x}) + \boldsymbol{\varepsilon}_c(\mathbf{x}), \qquad c \in \{R, G, B\}$$
where:
- $\mathbf{S} \ge \mathbf{0}$ is the non-negative sparse stellar impulse field (point sources prior to optical coma/astigmatism and LCA),
- $\mathbf{D}$ is the multi-scale continuous diffuse medium (nebulae, dust clouds, galaxy disks, Bok globules),
- $\mathbf{B}$ is the smooth optical vignetting / skyglow surface, and
- $\boldsymbol{\varepsilon}$ is heteroscedastic shot + read noise.

---

## 2. Four First-Principles Pillars

### Pillar 1A — Empirical Spatially-Varying RGB Eigen-PSF Field with Embedded LCA
1. Partition the frame into a `5 × 7` spatial grid and extract empirical `K × K` (e.g., `27 × 27`) RGB PSF stamps from isolated unsaturated stars.
2. Align **all three channels $(R, G, B)$ using the exact same sub-pixel $G$-channel Fourier phase ramp**. This preserves local **Lateral Chromatic Aberration (LCA)** natively as exact sub-pixel centroid offsets inside the $R$ and $B$ empirical PSFs — inverting LCA simultaneously with coma/astigmatism without resampling or blurring the diffuse background.
3. Compress the tile PSFs per channel via SVD into $R = 8$ eigen-PSFs $\{\psi_{c,r}\}_{r=1}^R$ (typically capturing `> 99.6%` PSF energy), interpolate coefficient maps $a_{c,r}(\mathbf{x})$ bicubically, and normalize pointwise so $\sum_{r=1}^R a_{c,r}(\mathbf{x}) \sum_{\boldsymbol{\tau}} \psi_{c,r}(\boldsymbol{\tau}) \equiv 1$ (exact pointwise flux conservation).
4. Forward operator and exact linear adjoint (unit-verify $|\langle \mathcal{H}_{\text{SV}}\mathbf{x}, \mathbf{y} \rangle - \langle \mathbf{x}, \mathcal{H}_{\text{SV}}^*\mathbf{y} \rangle| / (\|\mathcal{H}_{\text{SV}}\mathbf{x}\|_2 \|\mathbf{y}\|_2) < 10^{-7}$):
   $$\big(\mathcal{H}_{\text{SV}}\mathbf{S}\big)_c = \sum_{r=1}^R \psi_{c,r} * \big(a_{c,r} \odot \mathbf{S}_c\big), \qquad \big(\mathcal{H}_{\text{SV}}^*\mathbf{U}\big)_c = \sum_{r=1}^R a_{c,r} \odot \big(\widetilde{\psi}_{c,r} * \mathbf{U}_c\big)$$

### Pillar 1B — Joint Morphological Inverse Solver (`S ≥ 0`, Cauchy-IRLS, Starlet + Opponent-Chroma Huber-TV)
Solve jointly in linear photon space via proximal gradient / FISTA (GPU-accelerated via PyTorch MPS/CUDA or SciPy FFT; **zero learned weights or neural layers**):
$$\min_{\mathbf{S} \ge \mathbf{0},\,\mathbf{D}} \; \frac{1}{2}\big\|\mathbf{W}^{1/2}\big(\mathcal{H}_{\text{SV}}(\mathbf{S}) + \mathbf{D} - (\mathbf{Y} - \mathbf{B})\big)\big\|_2^2 + \lambda_S \sum_{\mathbf{x}} w^{(t)}(\mathbf{x}) \|\mathbf{S}(\mathbf{x})\|_2 + \lambda_D\,\Phi_{\text{Starlet+HTV}}(\mathbf{D})$$

- **Non-Negative Joint-RGB Group-Sparse Proximal Operator (`S ≥ 0`)**:
  $$\operatorname{prox}_{\tau \|\cdot\|_2 + \mathbb{I}_{\ge 0}}(\mathbf{v}) = \max\!\left(0,\, 1 - \frac{\tau}{\|\mathbf{v}_+\|_2}\right)\mathbf{v}_+, \qquad \mathbf{v}_+ = \max(\mathbf{v}, \mathbf{0})$$
  Enforcing $\mathbf{S} \ge \mathbf{0}$ mathematically forbids negative deconvolution ringing moats around stars, while joint-RGB $\ell_{2,1}$ coupling shares star support across channels without chromatic micro-ringing.
- **Cauchy Iteratively Reweighted $\ell_{2,1}$ (IRLS)**: Over 3 outer rounds, $w^{(t+1)}(\mathbf{x}) = \epsilon_c^2 / (\|\mathbf{S}^{(t)}(\mathbf{x})\|_2^2 + \epsilon_c^2) \in [0.03, 1]$, driving sparsity bias toward zero on true stars and eliminating $\ell_1$ flux shrinkage.
- **Undecimated $B_3$-Spline Starlet + Opponent-Chroma Huber-TV on $\mathbf{D}$**:
  $$\Phi_{\text{Starlet+HTV}}(\mathbf{D}) = \frac{\beta_1}{2}\|w_1(\mathbf{D})\|_2^2 + \frac{\beta_2}{2}\|w_2(\mathbf{D})\|_2^2 + \beta_3 \tau^2 \sum_{\mathbf{x}}\!\left(\sqrt{1 + \frac{w_3(\mathbf{D})^2}{\tau^2}} - 1\right) + \alpha_{\text{TV}}\,\operatorname{HTV}_\delta(\mathbf{D}) + \alpha_{\text{chroma}}\,\operatorname{HTV}_{0.8\delta}(\mathbf{D}_R-\mathbf{D}_G, \mathbf{D}_B-\mathbf{D}_G)$$
  Fine starlet scales $w_1, w_2$ block point-source leakage into $\mathbf{D}$; Huber-capped $w_3$ and isotropic Huber-TV preserve crisp dark-nebula boundaries and Bok globules; opponent-chroma Huber-TV suppresses uncorrelated color blotches without blurring luminance edges.
- **Bright-Star-Restricted Undershoot Masking**: Set $W = 0$ strictly on saturated cores and Lanczos4 negative ringing trenches immediately adjacent to bright stars (`> 18σ`) while keeping dark Bok globules at $W = 1$.
- **Diffraction-Round Reprojection**: Reproject $\mathbf{S}$ onto a uniform circular unit-sum Gaussian target PSF ($\sigma_0 \approx 0.78\text{–}0.95\text{ px}$):
  $$\mathbf{I}_{\text{recon}} = G_{\sigma_0} * \mathbf{S} + \mathbf{D}$$
  with optional reduced star gain $k_{\text{stars}} \in [0.55, 0.95]$ when sculpting nebulae/dark dust as the visual hero.

### Pillar 2 — Dither-Coupled Tomographic Flat-Field & Sky Disentanglement
Across dithered exposures $t = 1, \dots, T$, a detector-fixed optical flat $g(\mathbf{u})$ and sky scene $I(\mathbf{x})$ separate in log-intensity space without assuming radial symmetry:
$$\log Y_t(\mathbf{u}) \approx \log I(\mathbf{u} + \boldsymbol{\delta}_t) + \log g(\mathbf{u}), \qquad \sum_{\mathbf{u}} \log g(\mathbf{u}) = 0$$
Alternating weighted least squares recovers arbitrary tilted, elliptical, or asymmetric flat-field errors while preserving 100% of asymmetric sky nebulae.

### Pillar 3 — Unsupervised Cross-Half Forward-Model Risk Auto-Calibration
Given independent equal-half stacks $\mathbf{Y}_A, \mathbf{Y}_B$ ($\mathbb{E}[\boldsymbol{\varepsilon}_A \boldsymbol{\varepsilon}_B] = 0$), minimizing out-of-sample cross-half prediction risk:
$$\mathcal{R}(\lambda_S, \lambda_D) = \mathbb{E}\Big[\big\|\hat{\mathbf{Y}}_{\lambda}(\mathbf{Y}_A) - \mathbf{Y}_B\big\|_2^2\Big] = \mathbb{E}\Big[\big\|\hat{\mathbf{Y}}_{\lambda}(\mathbf{Y}_A) - \boldsymbol{\mu}\big\|_2^2\Big] + \sigma_B^2$$
provides an exact unbiased Stein/Noise2Noise estimator of true ground-truth risk for zero-ground-truth hyperparameter calibration and non-circular validation.

### Pillar 4 — Closed-Form $C^\infty$ Constant-Luminance Gamut Projection
Decompose linear RGB as $\mathbf{C} = L'\mathbf{1} + \Delta\mathbf{C}$ ($\mathbf{w}^T\Delta\mathbf{C} \equiv 0$). Along the constant-luminance, constant-hue ray $\mathbf{C}(t) = L'\mathbf{1} + t\,\Delta\mathbf{C}$ inside $[c_{\text{lo}}, c_{\text{hi}}]^3$, let $t_{\max}$ be the exact boundary distance and apply:
$$t_{\text{safe}} = \frac{s_{\text{chroma}}}{\big(1 + (s_{\text{chroma}}/t_{\max})^p\big)^{1/p}} < t_{\max}, \qquad \mathbf{C}_{\text{lin}} = L'\mathbf{1} + t_{\text{safe}}\,\Delta\mathbf{C}$$
This guarantees machine-precision luminance conservation, exact hue invariance, and `0.000%` shadow/highlight clipping across 8-bit and 16-bit exports.
