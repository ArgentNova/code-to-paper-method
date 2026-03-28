# Contribution Statement Template

Generate 3 versions of contribution statements in the style of:

> Our contributions are summarized as follows:

## Version A: Conservative
Requirements:
- Faithful and technically restrained
- Avoid overclaiming novelty
- Suitable for early drafts or code-supported summaries only
- 3 to 4 bullet points

## Version B: Balanced
Requirements:
- Academically polished
- Appropriate for most conference or journal submissions
- Highlights motivation, mechanism, and practical value
- 3 to 4 bullet points

## Version C: Strong Packaging
Requirements:
- More ambitious and higher-level in presentation
- Still grounded in the implementation
- Emphasize framework design, robustness, controllability, or generality when supported
- 3 to 4 bullet points

## Additional Constraints
- Do not invent experimental results.
- Do not claim theoretical guarantees unless they are actually supported.
- Do not present inherited baseline components as novel contributions.
- Prefer “we introduce / we propose / we design / we formulate / we develop” only when the code and explanation support that language.
- If the method mostly improves training or inference behavior rather than architecture, phrase contributions around optimization, conditioning, alignment, or robustness strategy.

## Preferred Contribution Patterns
Use one or more of the following patterns when appropriate:

### Pattern 1: Framework Contribution
We propose a unified framework that...

### Pattern 2: Mechanism Contribution
We introduce a dedicated module / signal / objective that...

### Pattern 3: Optimization Contribution
We develop a training strategy / curriculum / regularization scheme that...

### Pattern 4: Practical Contribution
We show that the proposed design provides a practical path toward...

### Pattern 5: Compatibility Contribution
The proposed method is compatible with existing pipelines and can be integrated with...

## Output Format
### Version A: Conservative
- ...
- ...
- ...

### Version B: Balanced
- ...
- ...
- ...

### Version C: Strong Packaging
- ...
- ...
- ...
