# code-to-paper-method

A skill for turning code implementations, training pipelines, configurations, and author notes into a paper-style **Method** section.

## Overview

This skill helps convert engineering artifacts into academic method descriptions. It is designed for cases where you already have code, functions, training scripts, configs, or inference pipelines and want to rewrite them as a more formal Method section for an ML/CV/NLP paper.

It focuses on faithful abstraction rather than line-by-line code narration. It can help with academic module naming, contribution framing, and Method drafting without fabricating modules, experiments, theoretical claims, or results.

## When to Use

Use this skill when:

- You already have code, functions, training scripts, configs, or inference procedures.
- You want to rewrite an engineering implementation into a more academic method description.
- You want more paper-friendly module names, contribution framing, and a Method draft.
- You do not want to invent modules, experiments, or theoretical conclusions.

## What This Skill Does

Given code and explanatory notes, this skill will:

- Reconstruct the actual implementation flow.
- Distinguish method design from ordinary engineering details.
- Extract the problem–mechanism–effect chain.
- Rename engineering-oriented components with more paper-friendly names.
- Organize the narrative into framework / components / objective / training / inference.
- Produce Method-section text in the style of ML/CV/NLP papers.
- Flag strong claims that are not sufficiently supported by the current evidence.

## Working Principles

- Rely only on the provided code and descriptions.
- Do not fabricate modules, experiments, theory, or results.
- Use stronger paper-style packaging by default, but do not cross the line into unsupported claims.
- Focus on method abstraction rather than line-by-line code restatement.
- Actively check whether any claims are too strong.

## Default Output

If no specific format is requested, the skill usually outputs:

1. Method Positioning
2. Core Problem
3. Method Overview
4. Component Breakdown
5. Objective / Loss Design
6. Training Procedure
7. Inference / Testing Procedure
8. Comparison to Baseline
9. Contribution Framing
10. Polished Method Section
11. Risk Check

## Recommended Input Format

It is recommended to provide information in the following structure:

```md
# Project / Method Name
Method name

# Research Task
The task you want to solve

# Problem I Want to Solve
Limitations of existing methods

# Baseline / Reference Method
Your baseline

# What I Changed
Which mechanisms you changed

# Core Code Files
Key code files

# Important Classes / Functions
Key classes and functions

# Model / Pipeline Flow
Overall pipeline

# Training Procedure
Training method, loss, stages, attacks, or augmentations

# Inference / Testing Procedure
How the method is run at test time

# Important Signals / Variables
Meaning of key variables

# Why I Think This Matters
Why you believe the method is effective

# What I Hope the Paper Emphasizes
What you want the paper to emphasize

# Style Preference
For example: Strong paper packaging

# Things That Must Not Be Overstated
Points that must not be exaggerated

# Output Request
What output you want
```

## Typical Usage

### 1. Read code and write the Method section

```md
Please write the Method section of my paper based on these files:
- src/pipeline/inverse_pipeline.py
- src/models/unet_with_inversion_control.py
- src/losses/attribution_loss.py
- src/train/train_zinv.py

Goal: Make it read like a CVPR Method section, but do not overstate novelty.
```

### 2. Strong code-to-paper packaging

```md
I have already implemented the method. Help me package the engineering logic into a paper-style method.

Emphasize: robustness, prompt-independent inference, and compatibility with the baseline.
Do not fabricate experiments or theory.
```

### 3. Module naming and contributions only

```md
Below are my core modules. Please:
1. Rename them in a paper-friendly way
2. Write 3 versions of the contributions
3. Flag claims that may be too strong
```

## Output Style

- Academic paper-style writing
- More formal than a typical technical description by default
- Stronger paper-style packaging than a conservative explanation by default
- Does not inflate ordinary engineering details into novel method contributions

## Working Modes

### Conservative Academic Abstraction

More faithful to the implementation. Suitable for early drafts.

### Enhanced Paper Packaging

Stronger paper-style packaging, naming, and contribution framing.

The default mode is **Enhanced Paper Packaging**.

## What It Will Not Do

- Fabricate non-existent modules
- Fabricate experimental results
- Fabricate theoretical proofs
- Present standard components as novel contributions
- Make strong claims unsupported by the code

## Examples

See:

- `examples/example_input.md`
- `examples/example_output.md`
