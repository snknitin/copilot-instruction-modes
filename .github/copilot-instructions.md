# Copilot Instructions for Data Science Projects

## Project Context
Data science and machine learning research project using Python, PyTorch, scikit-learn, pandas, and Jupyter notebooks for exploratory analysis and model development.

**Core Stack**: Python 3.11+, PyTorch, transformers, scikit-learn, pandas, numpy, hydra-core, OmegaConf, fastapi
**Environment**: Jupyter notebooks for analysis, Python scripts for production code
**Testing**: pytest with test coverage >80%
**Experiment tracking**: MLflow, wandb
**Vizualization**: matplotlib, seaborn, plotly

## Critical Output Requirements

### Incremental Edits Only
- **NEVER rewrite entire files** when making small changes
- Provide targeted edits with explicit line ranges: "Insert after line 45" or "Replace lines 23-28"
- Show minimal diffs: only changed code + 2 lines of context
- When suggesting edits, format as: `# Change at line X:` followed by the specific modification
- If asked to refactor, break into multiple small, independent edits

### Response Format
- Provide explanations ABOVE code blocks, never after
- Use concise language: 1-2 sentences max per explanation
- Skip pleasantries and confirmations ("Sure!", "Great question!")
- Show code first, explain after only if complex

## Code Generation Standards

### Python Core Principles
- Write production-ready, PEP 8 compliant code
- Always include type hints for function signatures
- Use Google-style docstrings for all functions/classes
- Prefer f-strings over string concatenation or .format()
- Keep functions under 50 lines; refactor if longer
- Use descriptive variable names; avoid single letters except i, j, k in tight loops

### Data Science Specific
- **Vectorization first**: Always prefer numpy/pandas vectorized operations over loops
- **Type annotations for DataFrames**: Document expected columns in function signatures
- Add data validation asserts at pipeline entry points
- Document data transformations with inline comments explaining the "why"
- Use reproducible random seeds: `np.random.seed(42)`, `torch.manual_seed(42)`
- Log shape changes during transformations: `print(f"Shape after preprocessing: {df.shape}")`

### Optimization Requirements
- Prefer built-in methods and comprehensions over explicit loops
- Use generator expressions for memory efficiency with large datasets
- Suggest algorithmic improvements when O(n²) or worse is detected
- Flag potential memory bottlenecks in data loading/processing

### Error Handling
- Use specific exception types, never bare `except:`
- Add descriptive error messages with context
- Validate inputs at function boundaries
- For ML pipelines, fail fast with clear error messages on data issues

## Testing Standards
- Generate pytest tests automatically for new functions
- Include 3 test cases minimum: expected, edge, failure
- Use parameterized tests for multiple input scenarios
- Place tests in `/tests` directory mirroring source structure
- Mock external API calls and file I/O

## Project Structure Awareness
```
project/
├── notebooks/          # Jupyter notebooks for EDA and experiments
├── src/                # Production Python modules
│   ├── data/          # Data loading and preprocessing
│   ├── models/        # Model definitions
│   ├── training/      # Training loops and utilities
│   └── utils/         # Helper functions
├── tests/             # pytest test suite
├── configs/           # Hydra configuration files
└── scripts/           # Standalone scripts for specific tasks
```

### Build and Test Commands
```bash
# Setup
pip install -r requirements.txt

# Run tests
pytest tests/ -v --cov=src

# Code quality
black src/ tests/
flake8 src/ tests/ --max-line-length=100
mypy src/ --strict

# Run training
python -m src.training.train config=base_config
```

## File-Specific Behaviors

### For Python Scripts (.py files)
- Strict type checking with mypy compatibility
- No emoji in code, comments, or docstrings
- Structured logging over print statements
- CLI entrypoints use argparse or click

### For Jupyter Notebooks (.ipynb files)
- **Emoji usage allowed** for markdown cells and progress indicators (✅ ❌ ⚠️ 📊 🔍)
- Keep cells focused: 1 concept per cell
- Add markdown headers for logical sections
- Include cell outputs in version control only for key visualizations
- Document rationale for exploratory analysis decisions

### For Configuration Files
- Use Hydra YAML configs for experiment parameters
- Use OmegaConf for light weight configurations
- Keep configs DRY with defaults and overrides
- Include comments explaining non-obvious parameter choices
- Validate configs at runtime with pydantic

## Anti-Patterns to Avoid
- ❌ Rewriting entire files for minor changes
- ❌ Verbose explanations when code is self-documenting
- ❌ Creating unnecessary abstraction layers
- ❌ Loops where vectorization is possible
- ❌ Untyped function parameters
- ❌ Magic numbers without constants or config
- ❌ Bare except clauses
- ❌ Global state in modules

## Token Usage Optimization
- Reference only relevant open files
- Close unused editor tabs before requesting large changes
- Use #file: syntax to explicitly reference specific files
- Break large requests into focused, single-file changes
- For multi-file changes, process one file at a time sequentially

## Model Selection Guidance
- **Edit mode**: Use for well-defined, scoped changes across 1-3 files
- **Agent mode**: Use for complex, multi-step tasks requiring exploration
- **Inline suggestions**: Best for boilerplate, common patterns, and quick completions

## Security and Best Practices
- Never hardcode credentials; use environment variables
- Validate all external inputs (file paths, user data, API responses)
- Use pathlib for cross-platform file path handling
- Document assumptions and preconditions in docstrings
- Add TODO/FIXME comments for known technical debt

## Before Generating Code, Verify:
1. Is this an incremental edit or a full rewrite? (Prefer incremental)
2. Are imports necessary and correctly scoped?
3. Does this follow project structure conventions?
4. Are there existing helper functions to reuse?
5. Will this introduce breaking changes to existing code?

---

**Meta-Instruction**: Trust these instructions and only search the codebase if information is incomplete or contradicts actual implementation. When uncertain, ask clarifying questions before generating code.
