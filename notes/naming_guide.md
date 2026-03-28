# Naming Guide for Code-to-Paper Method Abstraction

This guide helps convert engineering-style variable names, module names, and training descriptions into more paper-friendly expressions.

The goal is not to make the writing vague.
The goal is to make it sound like a method section rather than a code walkthrough.

---

# 1. Core Rule

Always keep two views of a component:
- **engineering name**: the real name used in code
- **paper-style name**: the abstract name used in the paper

Recommended pattern:
- Engineering name: `z_inv`
- Paper-style name: **inversion-specific latent control**

This keeps the paper grounded while improving presentation.

---

# 2. Naming Patterns

## 2.1 Branch / Extra Path
When code adds a side branch, parallel stream, or additional pathway, prefer:
- auxiliary branch
- auxiliary pathway
- dedicated pathway
- side branch
- modulation branch
- guidance branch

Examples:
- `extra_branch` -> auxiliary guidance branch
- `control_path` -> dedicated control pathway
- `side_net` -> auxiliary feature pathway

## 2.2 Vector / Embedding / Extra Input
When code introduces an extra vector, prompt-like input, latent token, or embedding, prefer:
- conditioning signal
- auxiliary control signal
- latent control variable
- task-specific conditioning embedding
- modulation token

Examples:
- `z_inv` -> inversion-specific latent control
- `extra_embed` -> auxiliary conditioning embedding
- `control_vec` -> latent modulation signal

## 2.3 Gate / Weight / Blending Coefficient
When code uses a scalar, gate, or learnable blending mechanism, prefer:
- gating mechanism
- modulation coefficient
- adaptive fusion factor
- gated guidance module
- selective control gate

Examples:
- `gate` -> gated modulation coefficient
- `alpha_blend` -> adaptive fusion factor
- `control_weight` -> guidance weighting parameter

## 2.4 Mask / Selection / Region Constraint
When code restricts comparison to specific indices, channels, regions, or frequencies, prefer:
- structured masking mechanism
- selective alignment mask
- constrained comparison region
- informative-region selector
- masked subspace alignment

Examples:
- `mask` -> masked spectral alignment constraint
- `freq_mask` -> informative frequency selector
- `roi_idx` -> structured comparison region

## 2.5 Loss / Objective Terms
When code adds losses or penalties, prefer:
- objective
- regularization term
- consistency constraint
- discriminative supervision
- separation objective
- alignment objective
- robustness regularization

Examples:
- `aux_loss` -> auxiliary consistency regularization
- `sep_loss` -> discriminative separation objective
- `wm_loss` -> watermark-consistency objective
- `neg_loss` -> negative-sample repulsion term

## 2.6 Training Recipe / Stages
When code trains in phases or with harder data over time, prefer:
- staged optimization
- curriculum training
- robustness-oriented curriculum
- progressive training strategy
- attack-aware optimization schedule

Examples:
- `stage1_clean_stage2_attack` -> staged robustness-oriented curriculum
- `hard_case_finetune` -> hard-regime refinement stage

## 2.7 Test-Time Behavior
When code performs special test-time handling, prefer:
- inference-time adaptation
- test-time conditioning
- attribution-time modulation
- deployment-time refinement

Examples:
- `test_with_null_prompt` -> prompt-independent inference protocol
- `score_refine_at_test` -> inference-time score refinement

---

# 3. Packaging Rules

## Rule A: From Action to Mechanism
Instead of writing what the code literally does, write what mechanism it implements.

- "add another input" -> "introduce an auxiliary conditioning mechanism"
- "compare several indices" -> "perform selective subspace alignment"
- "run train in three steps" -> "adopt a staged curriculum"

## Rule B: From Heuristic to Structured Design
If the implementation is systematic enough, frame it as a design choice.

- "we manually choose these positions" -> "we constrain the comparison to watermark-sensitive regions"
- "we only use null prompt" -> "we adopt a prompt-independent inference protocol"

## Rule C: From Plumbing to Support Detail
Do not over-name ordinary code plumbing.

Examples of things that usually should stay implementation-level:
- file loading
- dataloader wrappers
- logging hooks
- basic scheduler setup
- standard optimizer initialization

Only promote them if they materially support a method claim.

---

# 4. Common Upgrade Patterns

## 4.1 Diffusion / Generative Modeling
- `prompt` -> textual condition / semantic condition
- `null_prompt` -> prompt-free condition / prompt-independent condition
- `noise_pred` -> denoising prediction
- `latent` -> latent representation
- `forward_diffusion` -> forward denoising trajectory simulation / forward diffusion process
- `inverse_step` -> inversion step / reverse diffusion inversion step

## 4.2 Watermark / Attribution / Detection
- `wm_pattern` -> watermark signature / target watermark representation
- `score` -> attribution score / watermark-consistency score
- `detect` -> attribution decision / watermark presence decision
- `distance_to_wm` -> watermark-response discrepancy

## 4.3 Robustness / Attacks
- `jpeg_aug` -> compression perturbation
- `crop_aug` -> geometric truncation perturbation
- `blur_aug` -> low-pass degradation
- `mixed_attack` -> composite perturbation regime

---

# 5. Safer High-Level Verbs

Prefer these verbs when supported by the implementation:
- propose
- introduce
- design
- formulate
- develop
- instantiate
- incorporate
- impose
- regularize
- enhance
- modulate
- align
- decouple
- stabilize

Use more cautiously:
- solve
- guarantee
- theoretically prove
- fundamentally transform
- universally generalize

---

# 6. Examples

## Example 1
Engineering phrasing:
> We add `z_inv` to the UNet and multiply it by a gate.

Paper-style phrasing:
> We introduce an inversion-specific latent control signal and inject it into the denoising backbone through a lightweight gated modulation pathway.

## Example 2
Engineering phrasing:
> We compare FFT values only on masked positions.

Paper-style phrasing:
> We perform masked spectral alignment over watermark-sensitive frequency locations to suppress irrelevant variation and preserve attribution-focused comparison.

## Example 3
Engineering phrasing:
> We first train on clean data and then train on attacked data.

Paper-style phrasing:
> We adopt a staged robustness-oriented curriculum that progressively exposes the model to increasingly challenging perturbation regimes.

---

# 7. Final Reminder

Good paper naming should do three things at once:
1. remain faithful to the code
2. reveal the mechanism
3. improve the perceived coherence of the method

If a name sounds grand but hides the mechanism, it is too vague.
If a name is literal but ugly, it is too code-like.
Aim for technically meaningful abstraction.
