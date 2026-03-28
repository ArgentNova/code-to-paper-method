# Project / Method Name
[Write the current project name, working title, or tentative method name.]

# Research Task
[One sentence describing the task, e.g., robust watermark detection under image attacks / diffusion-based attribution / retrieval reranking / multimodal alignment / long-context reasoning enhancement.]

# Problem I Want to Solve
[What limitation am I trying to solve? What are the weaknesses of existing methods?]

# Baseline / Reference Method
[If there is a baseline or inherited framework, explain what it is and which parts I keep unchanged.]

# What I Changed
[List the changes in plain language. Even if they feel “engineering-like,” write them down.]
- 
- 
- 

# Core Code Files
- `path/to/model.py`
- `path/to/loss.py`
- `path/to/train.py`
- `path/to/eval.py`
- `path/to/config.yaml`

# Important Classes / Functions
- `ClassOrModuleName.forward`: [What it does]
- `compute_loss`: [What it does]
- `training_step`: [What it does]
- `inference_step`: [What it does]

# Model / Pipeline Flow
[Describe the end-to-end pipeline in natural language.]
Input -> ... -> ... -> Output

# Training Procedure
[How is the method trained?]
- Data:
- Stages:
- Losses:
- Augmentations / attacks:
- Schedule / curriculum:
- Optimizer / training notes (optional):

# Inference / Testing Procedure
[How is the method used at test time?]
- Input:
- Processing:
- Output:
- Comparison / scoring rule (if any):

# Important Signals / Variables
- `variable_name`: [What it represents in your understanding]
- `mask`: [What it constrains or selects]
- `gate`: [What it modulates]
- `prompt` / `condition`: [What role it plays]

# Why I Think This Matters
[Why should this method work better? What intuition or mechanism do I believe in?]

# What I Hope the Paper Emphasizes
[Pick one or more: robustness / discriminability / controllability / generalization / low overhead / inference-time enhancement / modularity / interpretability / compatibility with existing pipelines.]

# Style Preference
[Choose one]
- Conservative academic abstraction
- Balanced paper style
- Strong paper packaging

# Target Venue / Tone (Optional)
[e.g., CVPR / ICCV / NeurIPS / TCSVT / TIP / ACL / EMNLP / systems-paper style]

# Things That Must Not Be Overstated
[List anything that should be described carefully.]
- 
- 
- 

# Output Request
[Example]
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
