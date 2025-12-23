---
applyTo: "**/*.py"
excludeAgent: "code-review"
---

# Python Module Instructions

## Style and Structure
- Follow PEP 8 strictly; 4-space indentation, 100-char line limit
- CamelCase for classes, snake_case for functions/variables, UPPER_CASE for constants
- Group imports: stdlib → third-party → local (separated by blank lines)
- One class or related functions per file; max 500 lines per file

## Type Hints (Required)
```python
# Always include for function signatures
def process_data(
    df: pd.DataFrame,
    column: str,
    threshold: float = 0.5
) -> pd.DataFrame:
    """Process DataFrame column based on threshold."""
    pass

# Use TypeVar for generic types
from typing import TypeVar, List
T = TypeVar('T')

# Type dict/list contents when possible  
def get_mapping() -> Dict[str, List[int]]:
    pass
```

## Docstrings (Google Style - Required)
```python
def train_model(
    X: np.ndarray,
    y: np.ndarray,
    config: Dict[str, Any]
) -> Tuple[BaseEstimator, float]:
    """Train machine learning model with cross-validation.
    
    Args:
        X: Feature matrix of shape (n_samples, n_features).
        y: Target vector of shape (n_samples,).
        config: Training configuration with keys 'model_type', 'cv_folds'.
        
    Returns:
        Tuple of (trained model, cross-validation score).
        
    Raises:
        ValueError: If X and y have mismatched dimensions.
        KeyError: If required config keys are missing.
        
    Example:
        >>> X = np.random.rand(100, 10)
        >>> y = np.random.randint(0, 2, 100)
        >>> model, score = train_model(X, y, {'model_type': 'rf', 'cv_folds': 5})
    """
    pass
```

## Error Handling
```python
# Specific exceptions with context
try:
    data = pd.read_csv(filepath)
except FileNotFoundError:
    raise FileNotFoundError(f"Data file not found: {filepath}")
except pd.errors.EmptyDataError:
    raise ValueError(f"Empty data file: {filepath}")

# Input validation at function entry
def compute_metric(predictions: np.ndarray, targets: np.ndarray) -> float:
    if len(predictions) != len(targets):
        raise ValueError(
            f"Mismatched lengths: predictions={len(predictions)}, "
            f"targets={len(targets)}"
        )
    if not np.all(np.isfinite(predictions)):
        raise ValueError("Predictions contain NaN or Inf values")
    # ... rest of logic
```

## Data Science Patterns

### Vectorization (Critical)
```python
# ❌ AVOID: Loops for element-wise operations
result = []
for val in arr:
    result.append(val * 2 + 1)

# ✅ PREFER: Vectorized operations  
result = arr * 2 + 1

# ❌ AVOID: DataFrame iteration
for idx, row in df.iterrows():
    df.at[idx, 'new_col'] = row['col1'] + row['col2']

# ✅ PREFER: Vectorized column operations
df['new_col'] = df['col1'] + df['col2']

# ✅ ALSO GOOD: Apply for complex operations
df['new_col'] = df.apply(lambda row: complex_function(row['col1'], row['col2']), axis=1)
```

### Type Hints for DataFrames
```python
# Document expected DataFrame structure in docstrings
def preprocess_features(df: pd.DataFrame) -> pd.DataFrame:
    """Preprocess feature DataFrame.
    
    Args:
        df: DataFrame with required columns ['feature1', 'feature2', 'target'].
            Columns must have dtypes: feature1 (float), feature2 (int), target (int).
    
    Returns:
        DataFrame with additional 'scaled_feature1' and 'encoded_feature2' columns.
    """
    required_cols = ['feature1', 'feature2', 'target']
    assert all(col in df.columns for col in required_cols), \
        f"Missing required columns. Expected: {required_cols}"
    # ... processing
```

### Reproducibility
```python
# Set seeds at module level for reproducible randomness
import numpy as np
import torch
import random

def set_seed(seed: int = 42) -> None:
    """Set random seeds for reproducibility."""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    if torch.cuda.is_available():
        torch.cuda.manual_seed_all(seed)
```

## Logging (Not Print Statements)
```python
import logging

logger = logging.getLogger(__name__)

# Use appropriate log levels
logger.debug("Detailed diagnostic information")
logger.info("Training started with 1000 samples")  # Normal operation
logger.warning("Learning rate too high, may cause instability")  # Potential issue
logger.error("Failed to load checkpoint", exc_info=True)  # Error with traceback

# Include context in log messages
logger.info(f"Epoch {epoch}/{total_epochs}, Loss: {loss:.4f}, Acc: {acc:.2%}")
```

## Constants and Configuration
```python
# Define constants at module top
DEFAULT_BATCH_SIZE: int = 32
MAX_SEQUENCE_LENGTH: int = 512
MODEL_CHECKPOINT_DIR: Path = Path("checkpoints/")

# ❌ AVOID: Magic numbers in code
if epoch > 100 and lr > 0.001:
    pass

# ✅ PREFER: Named constants
MAX_EPOCHS: int = 100
MIN_LEARNING_RATE: float = 0.001
if epoch > MAX_EPOCHS and lr > MIN_LEARNING_RATE:
    pass
```

## Testing Hooks
```python
# Design functions to be easily testable
def load_data(filepath: Path) -> pd.DataFrame:
    """Load data with validation."""
    if not filepath.exists():
        raise FileNotFoundError(f"File not found: {filepath}")
    
    df = pd.read_csv(filepath)
    
    # Self-validation
    assert not df.empty, "Loaded DataFrame is empty"
    assert df.isnull().sum().sum() < len(df) * 0.5, "More than 50% missing values"
    
    return df
```

## File Handling
```python
from pathlib import Path

# ✅ PREFER: pathlib for cross-platform compatibility
data_dir = Path("data/raw")
filepath = data_dir / "train.csv"

# Use context managers for file operations
with open(filepath, 'r') as f:
    data = f.read()
```

## When to Add Comments
- Complex algorithms: Explain the approach and cite sources
- Non-obvious optimizations: Why this way is better
- Workarounds: Why the standard approach doesn't work
- Business logic: Domain-specific constraints or rules

```python
# Calculate weighted F1 score to account for class imbalance
# Standard F1 underestimates performance on minority class
weighted_f1 = f1_score(y_true, y_pred, average='weighted')
```

## Anti-Patterns
- ❌ `from module import *`
- ❌ Bare `except:` clauses  
- ❌ Mutable default arguments: `def func(items=[])`
- ❌ Global variables modified in functions
- ❌ Deep nesting (>3 levels); refactor to early returns