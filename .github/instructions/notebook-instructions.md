---
applyTo: "**/*.ipynb"
---

# Jupyter Notebook Instructions

## Cell Organization
- One logical operation per code cell (max 30 lines)
- Use markdown cells between code cells to explain approach
- Structure notebooks with clear sections using markdown headers (##, ###)
- Separate data loading → EDA → preprocessing → modeling → evaluation

## Output and Display
- **Emoji usage encouraged** for section markers and status indicators
  - 📊 Data loading and exploration
  - 🔍 Investigation and debugging  
  - ✅ Successful validation or test
  - ⚠️ Warning or attention needed
  - 🚀 Training or deployment
- Display DataFrame samples with `.head()` after transformations
- Use `display()` for multiple outputs in one cell
- Clear outputs before committing to version control (except key results)

## Visualization Standards
- Set matplotlib style at notebook start: `plt.style.use('seaborn-v0_8')`
- Always label axes and add titles
- Use `fig, ax = plt.subplots()` pattern for plots
- Set figure size explicitly: `figsize=(10, 6)`
- Close figures after display to prevent memory leaks: `plt.close()`

## Code Quality in Notebooks
- Still include type hints in function definitions
- Extract reusable logic into `/src` modules; import into notebook
- Use `%%time` magic for performance profiling
- Add markdown comments explaining WHY, not WHAT
- Keep global state minimal; prefer function parameters

## Data Handling
- Load data once at the top; avoid reloading in multiple cells
- Use `df.copy()` before transformations to preserve original
- Display shape after each major transformation: `print(f"Shape: {df.shape}")`
- Check for nulls explicitly: `df.isnull().sum()`

## Common Patterns
```python
# Data loading with feedback
print("Loading data...")
df = pd.read_csv("data.csv")
print(f"✅ Loaded {len(df)} rows, {len(df.columns)} columns")

# Quick exploration template
print("Dataset overview:")
display(df.info())
display(df.describe())
print(f"\\n⚠️ Missing values:\\n{df.isnull().sum()[df.isnull().sum() > 0]}")

# Visualization with context
fig, ax = plt.subplots(figsize=(10, 6))
df['column'].hist(bins=50, ax=ax)
ax.set_title("Distribution of Column")
ax.set_xlabel("Value")
plt.tight_layout()
plt.show()
plt.close()
```

## Experimentation
- Document failed approaches in markdown cells (prevents repeated mistakes)
- Tag experimental cells with "🔬 Experiment:" prefix
- Keep successful approaches; comment out failures with context
- Track hyperparameters in a cell at notebook start

## Before Committing
- Run "Restart Kernel and Run All" to verify reproducibility
- Clear unnecessary outputs (except key plots/tables)
- Check that all imports are at the top
- Verify no hardcoded paths (use config or environment variables)