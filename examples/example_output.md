# 1. Method Positioning
This method can be positioned as a robustness-oriented enhancement to inversion-based diffusion watermark attribution. Rather than redesigning the full watermarking pipeline, it augments the inversion-time attribution stage with an additional controllable signal and a staged optimization strategy, aiming to improve discriminability under realistic post-processing perturbations while reducing reliance on the original text condition.

# 2. Core Problem
The core problem is that existing inversion-based attribution pipelines often suffer from two coupled limitations: (1) their recovered latent responses become unstable under image degradations and geometric distortions, and (2) their attribution behavior may remain partially entangled with the generation prompt, which weakens test-time reliability when the prompt is unavailable. As a result, masked latent-frequency comparison alone may be insufficient to preserve robust separation between watermarked and non-watermarked samples under attack.

# 3. Method Overview
A defensible paper-style framing is to describe the method as an inversion-conditioned attribution framework built on top of a baseline diffusion watermark pipeline. The framework preserves the original watermark injection and masked spectral comparison design, while introducing an inversion-specific auxiliary control signal to modulate the inversion-related denoising trajectory. This auxiliary signal is incorporated through a lightweight gated pathway so that the model can enhance attribution-oriented discriminability without fully disrupting the original diffusion prior. In addition, the training procedure adopts a staged robustness-oriented curriculum that gradually exposes the model to increasingly difficult perturbations, thereby improving stability under diverse attacks.

# 4. Component Breakdown
## 4.1 Inversion-Time Auxiliary Signal
- Engineering name: `z_inv`
- Paper-style name: inversion-specific latent control
- Function in code: a learnable auxiliary signal injected during inversion-related forward diffusion
- Method-level interpretation: a dedicated attribution-oriented conditioning variable that biases the inversion trajectory toward more discriminative latent responses
- Why it matters: it provides a prompt-independent control channel for strengthening separation between watermarked and non-watermarked samples

## 4.2 Gated Fusion Mechanism
- Engineering name: `gate`
- Paper-style name: gated inversion guidance module
- Function in code: blends the auxiliary control into the UNet path without replacing the original pathway
- Method-level interpretation: a lightweight modulation mechanism that preserves the base denoising structure while selectively amplifying attribution-relevant signals
- Why it matters: it reduces the risk that the auxiliary signal destabilizes the original inversion dynamics

## 4.3 Frequency-Domain Masked Comparison
- Engineering name: `mask`
- Paper-style name: masked spectral alignment
- Function in code: restricts comparison to predefined informative positions in the transformed latent-frequency space
- Method-level interpretation: a structured subspace comparison mechanism for focusing attribution on watermark-sensitive regions
- Why it matters: it suppresses irrelevant variation and concentrates the decision rule on discriminative response patterns

## 4.4 Multi-Stage Robustness Training
- Engineering name: staged attack training
- Paper-style name: staged robustness-oriented curriculum
- Function in code: trains the model progressively on clean, single-attack, and mixed-attack samples
- Method-level interpretation: a curriculum-based optimization strategy that gradually improves attribution stability under increasing perturbation complexity
- Why it matters: it aligns training difficulty with robustness objectives instead of treating all attack conditions as equally easy from the start

# 5. Objective / Loss Design
The objective can be described as a composite attribution loss operating in the masked transformed latent space. The primary optimization goal is to pull watermarked samples toward a target watermark-consistent response while pushing non-watermarked samples away from that target response, thereby directly optimizing attribution-oriented separability. If an additional consistency term is present, it can be framed as an auxiliary regularization objective that stabilizes inversion-time responses across samples or perturbation conditions. Overall, the loss balances watermark consistency for positive samples, discriminative separation from negative samples, and optional inversion stability.

A semi-formal paper-style description would be:
- for watermarked samples, minimize the masked response distance to the target watermark signature;
- for non-watermarked samples, maximize or margin-separate the same masked response distance;
- optionally regularize inversion behavior to prevent unstable auxiliary conditioning.

# 6. Training Procedure
Training uses paired watermarked and non-watermarked images generated under a common backbone pipeline. The optimization proceeds in stages. The first stage learns a stable attribution-oriented control signal under clean conditions, allowing the auxiliary pathway to align with the baseline inversion dynamics. The second stage introduces individual perturbations such as JPEG compression, blur, rotation, crop, or additive noise, encouraging the model to retain separability under isolated distortions. The final stage exposes the model to mixed perturbations, which serves as a harder robustness regime and improves generalization to practical attack combinations. Throughout training, the model preserves the original watermark representation and masked comparison rule, while optimizing the new inversion-specific control components.

# 7. Inference / Testing Procedure
At test time, the input image is first encoded into the latent space through the VAE encoder. The latent representation is then processed by the inversion-related forward diffusion pipeline conditioned on the inversion-specific latent control. To mimic realistic attribution settings where the original text prompt may be unavailable, the inference process uses a null or empty prompt condition. The resulting transformed latent response is compared with the target watermark signature under the masked spectral alignment rule, producing an attribution score or a binary decision.

# 8. Comparison to Baseline
- Inherited from baseline:
  - the original diffusion watermark injection mechanism
  - the inversion-based attribution pipeline
  - the masked frequency-domain comparison rule
- Newly introduced in this work:
  - an inversion-specific latent control signal
  - a gated modulation pathway for injecting the auxiliary signal
  - a robustness-oriented staged training strategy
  - a more explicitly discriminative attribution objective
- Practical effect of the difference:
  the method shifts the baseline from passive inversion-based comparison toward controlled, attribution-oriented inversion enhancement under realistic perturbations.

# 9. Contribution Framing
## Version A: Conservative
- We enhance an existing inversion-based diffusion watermark attribution framework with an inversion-specific auxiliary control signal for more stable test-time attribution.
- We introduce a lightweight gated modulation mechanism that incorporates the auxiliary signal without discarding the original denoising pathway.
- We adopt a staged attack-aware training strategy to improve attribution robustness under common post-processing perturbations.

## Version B: Balanced
- We propose an inversion-conditioned attribution framework that strengthens the discriminability of watermark responses in diffusion-based attribution pipelines.
- We design an inversion-specific latent control mechanism, together with a gated guidance pathway, to modulate inversion dynamics in a prompt-independent manner.
- We formulate a discriminative masked-space optimization objective and combine it with staged robustness-oriented training to improve attribution stability under diverse attacks.

## Version C: Strong Packaging
- We present a unified robustness-oriented attribution framework that converts inversion-based watermark detection from passive latent comparison into actively controlled discriminative inversion.
- We introduce an inversion-specific latent control signal and a gated inversion guidance module that enhance attribution-oriented feature separation while preserving the base diffusion prior.
- We develop a staged robustness curriculum over progressively harder perturbation regimes, enabling the framework to maintain attribution reliability under practical post-processing distortions.

# 10. Polished Method Section
## 3.1 Overview
We build upon an inversion-based diffusion watermark attribution pipeline and develop an enhanced attribution framework that explicitly improves robustness and prompt-independent discriminability at test time. The central idea is to augment the inversion stage with a dedicated auxiliary control signal, denoted as inversion-specific latent control, which is injected into the denoising process through a lightweight gated modulation pathway. This design preserves the original watermarking formulation while enabling the model to produce more attribution-sensitive latent responses under realistic perturbations.

## 3.2 Inversion-Specific Latent Control
Conventional inversion-based attribution largely relies on the latent dynamics induced by the pretrained diffusion backbone and, in some cases, the original generation prompt. However, such a setup can be fragile when the prompt is unavailable or when the image has undergone severe post-processing. To address this limitation, we introduce an inversion-specific latent control signal that is used only during attribution-time inversion. Instead of modifying the watermark representation itself, this signal acts as an auxiliary conditioning variable that biases the inversion trajectory toward responses that are more informative for watermark attribution.

## 3.3 Gated Inversion Guidance
Directly injecting an auxiliary signal into the inversion backbone may destabilize the original denoising dynamics. We therefore adopt a gated inversion guidance design, in which the auxiliary control interacts with the base pathway through a lightweight modulation coefficient rather than a full replacement. This mechanism allows the model to selectively enhance attribution-relevant responses while preserving compatibility with the baseline inversion framework.

## 3.4 Masked Spectral Alignment Objective
To compute attribution scores, we retain the baseline masked comparison protocol in the transformed latent-frequency space. Let the transformed response of an input image under inversion-conditioned processing be denoted by a latent spectral representation. A predefined mask selects watermark-sensitive positions, and attribution is performed by comparing the masked response against a target watermark signature. During training, we optimize a composite objective that reduces the masked response distance for watermarked samples while increasing or margin-separating the same distance for non-watermarked samples. When included, an auxiliary consistency term regularizes inversion stability under perturbation.

## 3.5 Staged Robustness-Oriented Optimization
Robust attribution is unlikely to emerge from clean-only optimization. We therefore adopt a staged training strategy. The model is first optimized on clean samples to establish a stable attribution-oriented inversion behavior. It is then exposed to single perturbation regimes, such as compression, blur, crop, or rotation, to improve robustness under isolated attacks. Finally, mixed perturbation training is introduced to better reflect practical distortions. This curriculum progressively aligns the auxiliary control mechanism with increasingly challenging test conditions.

## 3.6 Inference
At inference time, the input image is encoded into the latent space and processed by the inversion-related forward diffusion pipeline conditioned on the inversion-specific latent control. To avoid dependence on the original text prompt, we use a null prompt condition during attribution. The resulting masked latent spectral response is finally compared with the target watermark signature to yield an attribution score.

# 11. Risk Check
- The strongest safe claim is that this is a robustness-oriented enhancement to an inversion-based attribution framework, not necessarily a fully independent watermarking paradigm.
- If the gate is lightweight, it should not be oversold as a major architectural innovation.
- If the loss is mainly a distance-separation reformulation, its novelty should be phrased as attribution-oriented optimization rather than a fundamentally new objective theory.
- Strong claims such as “prompt-independent attribution” should ideally be supported by explicit experiments showing reliable performance under null-prompt inference.
- Claims about robustness under mixed attacks should be backed by ablations comparing clean-only, single-attack, and staged mixed-attack training.
