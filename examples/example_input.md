# Project / Method Name
Adaptive Inversion Control for Robust Watermark Attribution

# Research Task
Robust attribution of diffusion-generated images under post-processing attacks.

# Problem I Want to Solve
Existing inversion-based watermark attribution methods are often fragile under post-processing attacks such as JPEG compression, blur, rotation, crop, and noise. In addition, some methods rely too heavily on the original text condition, which makes attribution performance unstable when the prompt is unknown at test time.

# Baseline / Reference Method
The baseline is an inversion-based diffusion watermark method that compares transformed latent-frequency patterns after forward and inverse diffusion. It already contains a watermark injection process and a masked comparison rule in the Fourier domain.

# What I Changed
- I added an extra learnable signal `z_inv` that is only used during inversion-time detection.
- I inject this signal into the UNet during the inversion-related forward process.
- I use a gate-like mechanism so the additional signal does not completely override the original denoising path.
- I keep the original watermark pattern and masked frequency comparison, but I change the training objective to make watermarked and non-watermarked images more separable.
- I train the method in multiple stages: clean images first, then single attacks, then mixed attacks.
- At test time, I use an empty or null prompt to mimic the realistic case where the original generation prompt is unavailable.

# Core Code Files
- `src/pipeline/inverse_pipeline.py`
- `src/models/unet_with_inversion_control.py`
- `src/losses/attribution_loss.py`
- `src/train/train_zinv.py`
- `src/eval/eval_robustness.py`

# Important Classes / Functions
- `InversableStableDiffusionPipeline.forward_diffusion_with_zinv`: performs forward diffusion while injecting `z_inv`
- `UNetWithInversionControl.forward`: fuses the base latent condition and the inversion-specific auxiliary signal
- `compute_attribution_loss`: computes distances between masked spectral responses for watermarked and non-watermarked samples
- `train_one_stage`: trains the model under one attack stage
- `evaluate_under_attacks`: tests attribution performance under multiple perturbations

# Model / Pipeline Flow
Input image -> VAE encode -> inversion / forward diffusion with `z_inv` -> obtain transformed latent response -> masked Fourier comparison against target watermark statistics -> compute score

# Training Procedure
- Data: generated image pairs with and without watermark
- Stages:
  1. clean images
  2. single-attack images
  3. mixed-attack images
- Losses:
  - watermarked samples should stay close to target watermark response
  - non-watermarked samples should move away from the target watermark response
  - optional consistency term for stable inversion response
- Augmentations / attacks:
  - JPEG compression
  - Gaussian blur
  - rotation
  - crop
  - noise
  - color jitter
- Schedule / curriculum:
  progressively increase attack difficulty over stages

# Inference / Testing Procedure
- Input: image to be attributed
- Processing:
  - VAE encode image
  - run inversion-related forward diffusion with `z_inv`
  - use null prompt condition
  - compare masked frequency response with target watermark signature
- Output:
  - attribution score or detection decision

# Important Signals / Variables
- `z_inv`: an inversion-specific control signal meant to help attribution at detection time
- `mask`: a frequency-domain mask selecting the informative positions
- `gate`: a control coefficient for blending the auxiliary signal into the UNet path
- `null_prompt`: used to avoid reliance on the original text prompt

# Why I Think This Matters
I think the method helps because the extra inversion-specific signal can guide the inversion process toward more discriminative latent responses, while the gate mechanism prevents the auxiliary signal from destabilizing the original denoising trajectory. The staged training also seems useful for improving robustness under attack.

# What I Hope the Paper Emphasizes
- robustness
- attribution-oriented discriminability
- prompt-independent inference
- compatibility with inversion-based watermark frameworks

# Style Preference
Strong paper packaging

# Target Venue / Tone (Optional)
CVPR / TCSVT style

# Things That Must Not Be Overstated
- I do not yet have a theoretical proof.
- The method may still be best described as an enhancement over an existing inversion-based watermarking framework.
- The gate mechanism is lightweight and should not be exaggerated as a fully new architecture.

# Output Request
Please generate:
1. Method positioning
2. Core problem
3. Method overview
4. Component breakdown with paper-friendly names
5. Objective/loss description
6. Training and inference procedure
7. Baseline comparison
8. 3 versions of contributions
9. A polished Method section draft
10. A risk check
