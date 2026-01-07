# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains a collection of GitHub Copilot custom instruction templates designed for data science and machine learning projects. These instructions guide Copilot's behavior across different file types and contexts to ensure consistent, high-quality code generation.

## Repository Structure

```
.github/
├── copilot-instructions.md          # Main Copilot instructions template
├── COPILOT-SETUP-GUIDE.md          # Setup and usage guide
└── instructions/                    # File-specific instruction templates
    ├── ml-data-science-instructions.md    # For ML/training code
    ├── notebook-instructions.md           # For Jupyter notebooks
    └── python-core-instructions.md        # For Python scripts
```

## Key Concepts

### Instruction Hierarchy
The repository demonstrates GitHub Copilot's instruction precedence (highest to lowest):
1. User's chat prompt
2. Selected code context
3. Path-specific `.instructions.md` files (via `applyTo` patterns)
4. Repository-level `.github/copilot-instructions.md`
5. Personal user settings
6. Copilot's default behavior

### File-Specific Instructions
Instruction files in `.github/instructions/` use YAML frontmatter to target specific file patterns:
- `applyTo: "**/*.ipynb"` - Targets Jupyter notebooks
- `applyTo: "**/*.py"` - Targets Python scripts
- `applyTo: "**/models/**, **/training/**"` - Targets ML training code

## Core Instruction Principles

### Incremental Edits Philosophy
All instruction templates emphasize **minimal, targeted edits** over full file rewrites:
- Provide line-specific changes with explicit ranges
- Show minimal diffs with 2 lines of context
- Break refactoring into multiple small, independent edits
- Use line number references in prompts

### Code Generation Standards

**Python Core Requirements:**
- PEP 8 compliant, 100-character line limit
- Type hints required for all function signatures
- Google-style docstrings for functions and classes
- Prefer f-strings over concatenation or `.format()`
- Functions under 50 lines

**Data Science Specific:**
- Vectorization over loops (numpy/pandas operations)
- Reproducible random seeds (`np.random.seed(42)`, `torch.manual_seed(42)`)
- Log shape changes during transformations
- Data validation assertions at pipeline entry points
- Memory-efficient processing (generators, chunking, downcasting)

**Jupyter Notebooks:**
- Emoji usage allowed for progress indicators (✅ ❌ ⚠️ 📊 🔍)
- One concept per cell (max 30 lines per code cell)
- Markdown headers for logical sections
- Display DataFrame samples with `.head()` after transformations
- Clear outputs before committing (except key results)

## Testing and Development

### Testing Standards
- pytest with >80% test coverage target
- Minimum 3 test cases: expected, edge, failure
- Parameterized tests for multiple input scenarios
- Mock external API calls and file I/O
- Tests in `/tests` directory mirroring source structure

### Build and Quality Commands
```bash
# Setup
pip install -r requirements.txt

# Run tests
pytest tests/ -v --cov=src

# Code quality
black src/ tests/
flake8 src/ tests/ --max-line-length=100
mypy src/ --strict

# Run training (example)
python -m src.training.train config=base_config
```

## Architecture Patterns

### Standard Project Structure
Templates assume this directory layout:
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
└── scripts/           # Standalone scripts
```

### Configuration Management
- Use Hydra for experiment configurations
- OmegaConf for lightweight configurations
- Validate configs at runtime with pydantic
- Keep configs DRY with defaults and overrides

### Experiment Tracking
- MLflow for experiment tracking
- Weights & Biases (wandb) integration
- Log parameters, metrics, and artifacts
- Version checkpoints with meaningful names

## Critical Anti-Patterns to Avoid

- Rewriting entire files for minor changes
- Loops where vectorization is possible
- Bare `except:` clauses
- Magic numbers without constants or config
- Global state in modules
- Data leakage (fitting scalers before train/test split)
- Ignoring class imbalance in classification
- Untyped function parameters

## Token Optimization Strategies

- Reference only relevant open files
- Use `#file:` syntax to explicitly reference specific files
- Break large requests into focused, single-file changes
- Close unused editor tabs before requesting large changes
- Process multi-file changes sequentially, one file at a time

## Mode Selection Guidance

**Inline Suggestions:** Boilerplate, common patterns, quick completions
**Chat Mode:** Questions, explanations, planning
**Edit Mode:** Well-defined changes across 1-3 files
**Agent Mode:** Complex, multi-step tasks requiring exploration

## Security and Best Practices

- Never hardcode credentials; use environment variables
- Validate all external inputs (file paths, user data, API responses)
- Use pathlib for cross-platform file path handling
- Add TODO/FIXME comments for known technical debt
- Document assumptions and preconditions in docstrings

## Working with This Repository

When modifying instruction templates:
1. Maintain the incremental edit philosophy across all templates
2. Keep instructions imperative and specific, not suggestive
3. Update both general patterns and file-specific instructions
4. Test changes by verifying Copilot references the updated instructions
5. Ensure consistency in terminology and formatting across all files
6. Keep total instruction length under 1000 lines for token efficiency

## Meta-Instruction

Trust these instructions and the patterns defined in the `.github/` directory. When working with instruction templates, preserve their structure (YAML frontmatter, section organization) and maintain consistency with the existing instruction hierarchy model.
