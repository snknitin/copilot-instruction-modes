---
applyTo: "**/models/**, **/training/**, **/ml_*.py, **/train_*.py"
---

# Machine Learning & Data Science Instructions

## Model Training Standards

### Reproducibility (Critical)
```python
# Always set seeds at script start
import random
import numpy as np
import torch

def set_all_seeds(seed: int = 42) -> None:
    """Set seeds for reproducible experiments."""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False

set_all_seeds(42)
```

### Configuration Management
```python
# Use Hydra or similar for experiment configs
from omegaconf import DictConfig
import hydra

@hydra.main(config_path="configs", config_name="train", version_base=None)
def main(cfg: DictConfig) -> None:
    """Train model with hydra configuration."""
    model = build_model(cfg.model)
    train(model, cfg.training)
```

### Logging and Checkpointing
```python
import logging
from pathlib import Path

logger = logging.getLogger(__name__)

# Log key metrics every epoch
logger.info(
    f"Epoch {epoch}/{total_epochs} | "
    f"Train Loss: {train_loss:.4f} | "
    f"Val Loss: {val_loss:.4f} | "
    f"Val Acc: {val_acc:.2%}"
)

# Save checkpoints with versioning
checkpoint_path = Path(f"checkpoints/model_epoch_{epoch}_acc_{val_acc:.4f}.pt")
torch.save({
    'epoch': epoch,
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'loss': val_loss,
}, checkpoint_path)
```

## Data Processing Patterns

### DataFrame Operations (Vectorized)
```python
# ❌ NEVER: Row-wise iteration
for idx, row in df.iterrows():
    df.at[idx, 'result'] = complex_calc(row['a'], row['b'])

# ✅ ALWAYS: Vectorized operations
df['result'] = df.apply(lambda row: complex_calc(row['a'], row['b']), axis=1)

# ✅ EVEN BETTER: Pure vectorization when possible
df['result'] = df['a'] * 2 + np.log(df['b'])

# For groupby aggregations
df.groupby('category')['value'].agg(['mean', 'std', 'count'])
```

### Memory Optimization
```python
# Check DataFrame memory usage
logger.info(f"DataFrame memory: {df.memory_usage(deep=True).sum() / 1024**2:.2f} MB")

# Downcast numeric types
df['int_col'] = pd.to_numeric(df['int_col'], downcast='integer')
df['float_col'] = pd.to_numeric(df['float_col'], downcast='float')

# Use categories for low-cardinality strings
df['category_col'] = df['category_col'].astype('category')

# Process large files in chunks
chunk_size = 10000
for chunk in pd.read_csv('large_file.csv', chunksize=chunk_size):
    process(chunk)
```

### Data Validation
```python
# Add assertions at pipeline boundaries
def preprocess_data(df: pd.DataFrame) -> pd.DataFrame:
    """Preprocess features with validation.
    
    Args:
        df: Raw data with columns ['feature1', 'feature2', 'target'].
    
    Returns:
        Processed DataFrame.
    """
    # Input validation
    required_cols = ['feature1', 'feature2', 'target']
    assert all(c in df.columns for c in required_cols), \
        f"Missing columns. Expected {required_cols}, got {list(df.columns)}"
    
    assert not df.empty, "Empty DataFrame"
    assert df['target'].dtype in [np.int64, np.int32], "Target must be integer"
    
    # Processing
    df_clean = df.dropna(subset=['feature1', 'feature2'])
    
    # Output validation
    assert len(df_clean) > 0, "All rows dropped during preprocessing"
    logger.info(f"Preprocessed {len(df_clean)}/{len(df)} rows")
    
    return df_clean
```

## Model Development Patterns

### Model Evaluation
```python
from sklearn.metrics import classification_report, confusion_matrix
import matplotlib.pyplot as plt
import seaborn as sns

def evaluate_model(
    model: BaseEstimator,
    X_test: np.ndarray,
    y_test: np.ndarray,
    class_names: List[str]
) -> Dict[str, float]:
    """Comprehensive model evaluation.
    
    Returns:
        Dictionary of evaluation metrics.
    """
    y_pred = model.predict(X_test)
    
    # Classification report
    report = classification_report(y_test, y_pred, target_names=class_names)
    logger.info(f"Classification Report:\\n{report}")
    
    # Confusion matrix visualization
    cm = confusion_matrix(y_test, y_pred)
    plt.figure(figsize=(8, 6))
    sns.heatmap(cm, annot=True, fmt='d', cmap='Blues', 
                xticklabels=class_names, yticklabels=class_names)
    plt.title('Confusion Matrix')
    plt.ylabel('True Label')
    plt.xlabel('Predicted Label')
    plt.savefig('confusion_matrix.png', dpi=150, bbox_inches='tight')
    plt.close()
    
    # Return metrics dict
    from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
    return {
        'accuracy': accuracy_score(y_test, y_pred),
        'precision': precision_score(y_test, y_pred, average='weighted'),
        'recall': recall_score(y_test, y_pred, average='weighted'),
        'f1': f1_score(y_test, y_pred, average='weighted')
    }
```

### Cross-Validation
```python
from sklearn.model_selection import cross_val_score, StratifiedKFold

def cross_validate_model(
    model: BaseEstimator,
    X: np.ndarray,
    y: np.ndarray,
    cv: int = 5
) -> None:
    """Perform stratified k-fold cross-validation."""
    skf = StratifiedKFold(n_splits=cv, shuffle=True, random_state=42)
    
    scores = cross_val_score(model, X, y, cv=skf, scoring='f1_weighted')
    
    logger.info(f"Cross-validation F1 scores: {scores}")
    logger.info(f"Mean F1: {scores.mean():.4f} (+/- {scores.std() * 2:.4f})")
```

### Hyperparameter Tuning
```python
from sklearn.model_selection import GridSearchCV

def tune_hyperparameters(
    model: BaseEstimator,
    param_grid: Dict[str, List],
    X_train: np.ndarray,
    y_train: np.ndarray
) -> BaseEstimator:
    """Grid search with cross-validation.
    
    Args:
        model: Estimator to tune.
        param_grid: Parameter grid for search.
        X_train: Training features.
        y_train: Training labels.
        
    Returns:
        Best estimator found.
    """
    grid_search = GridSearchCV(
        model,
        param_grid,
        cv=5,
        scoring='f1_weighted',
        n_jobs=-1,
        verbose=1
    )
    
    grid_search.fit(X_train, y_train)
    
    logger.info(f"Best parameters: {grid_search.best_params_}")
    logger.info(f"Best cross-validation score: {grid_search.best_score_:.4f}")
    
    return grid_search.best_estimator_
```

## Deep Learning Patterns (PyTorch)

### Training Loop Template
```python
def train_epoch(
    model: torch.nn.Module,
    dataloader: torch.utils.data.DataLoader,
    criterion: torch.nn.Module,
    optimizer: torch.optim.Optimizer,
    device: torch.device
) -> float:
    """Train for one epoch.
    
    Returns:
        Average training loss.
    """
    model.train()
    total_loss = 0.0
    
    for batch_idx, (data, target) in enumerate(dataloader):
        data, target = data.to(device), target.to(device)
        
        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, target)
        loss.backward()
        optimizer.step()
        
        total_loss += loss.item()
        
        # Log progress every 100 batches
        if batch_idx % 100 == 0:
            logger.info(
                f"Batch {batch_idx}/{len(dataloader)} | "
                f"Loss: {loss.item():.4f}"
            )
    
    return total_loss / len(dataloader)


def validate(
    model: torch.nn.Module,
    dataloader: torch.utils.data.DataLoader,
    criterion: torch.nn.Module,
    device: torch.device
) -> Tuple[float, float]:
    """Validate model.
    
    Returns:
        Tuple of (average loss, accuracy).
    """
    model.eval()
    total_loss = 0.0
    correct = 0
    total = 0
    
    with torch.no_grad():
        for data, target in dataloader:
            data, target = data.to(device), target.to(device)
            output = model(data)
            loss = criterion(output, target)
            
            total_loss += loss.item()
            
            _, predicted = torch.max(output.data, 1)
            total += target.size(0)
            correct += (predicted == target).sum().item()
    
    avg_loss = total_loss / len(dataloader)
    accuracy = correct / total
    
    return avg_loss, accuracy
```

### Model Architecture Best Practices
```python
import torch.nn as nn

class MyModel(nn.Module):
    """Custom neural network model.
    
    Args:
        input_dim: Input feature dimension.
        hidden_dim: Hidden layer dimension.
        output_dim: Output dimension (number of classes).
        dropout: Dropout rate for regularization.
    """
    
    def __init__(
        self,
        input_dim: int,
        hidden_dim: int = 128,
        output_dim: int = 10,
        dropout: float = 0.5
    ):
        super().__init__()
        
        self.fc1 = nn.Linear(input_dim, hidden_dim)
        self.bn1 = nn.BatchNorm1d(hidden_dim)
        self.dropout1 = nn.Dropout(dropout)
        
        self.fc2 = nn.Linear(hidden_dim, hidden_dim // 2)
        self.bn2 = nn.BatchNorm1d(hidden_dim // 2)
        self.dropout2 = nn.Dropout(dropout)
        
        self.fc3 = nn.Linear(hidden_dim // 2, output_dim)
        
        self.relu = nn.ReLU()
        
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """Forward pass.
        
        Args:
            x: Input tensor of shape (batch_size, input_dim).
            
        Returns:
            Output tensor of shape (batch_size, output_dim).
        """
        x = self.fc1(x)
        x = self.bn1(x)
        x = self.relu(x)
        x = self.dropout1(x)
        
        x = self.fc2(x)
        x = self.bn2(x)
        x = self.relu(x)
        x = self.dropout2(x)
        
        x = self.fc3(x)
        return x
```

## Feature Engineering

### Temporal Features
```python
def extract_datetime_features(df: pd.DataFrame, date_col: str) -> pd.DataFrame:
    """Extract features from datetime column.
    
    Args:
        df: DataFrame with datetime column.
        date_col: Name of datetime column.
        
    Returns:
        DataFrame with additional temporal features.
    """
    df = df.copy()
    df[date_col] = pd.to_datetime(df[date_col])
    
    # Extract components
    df['year'] = df[date_col].dt.year
    df['month'] = df[date_col].dt.month
    df['day'] = df[date_col].dt.day
    df['dayofweek'] = df[date_col].dt.dayofweek
    df['quarter'] = df[date_col].dt.quarter
    df['is_weekend'] = df['dayofweek'].isin([5, 6]).astype(int)
    
    # Cyclical encoding for periodic features
    df['month_sin'] = np.sin(2 * np.pi * df['month'] / 12)
    df['month_cos'] = np.cos(2 * np.pi * df['month'] / 12)
    df['dayofweek_sin'] = np.sin(2 * np.pi * df['dayofweek'] / 7)
    df['dayofweek_cos'] = np.cos(2 * np.pi * df['dayofweek'] / 7)
    
    return df
```

### Categorical Encoding
```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

def encode_categoricals(
    df: pd.DataFrame,
    categorical_cols: List[str],
    method: str = 'label'
) -> pd.DataFrame:
    """Encode categorical variables.
    
    Args:
        df: Input DataFrame.
        categorical_cols: List of categorical column names.
        method: Encoding method ('label' or 'onehot').
        
    Returns:
        DataFrame with encoded categories.
    """
    df = df.copy()
    
    if method == 'label':
        # Label encoding for ordinal or high-cardinality features
        for col in categorical_cols:
            le = LabelEncoder()
            df[col] = le.fit_transform(df[col].astype(str))
            
    elif method == 'onehot':
        # One-hot encoding for low-cardinality nominal features
        df = pd.get_dummies(df, columns=categorical_cols, drop_first=True)
    
    return df
```

## Experiment Tracking

### MLflow Integration
```python
import mlflow

def train_with_mlflow(config: DictConfig) -> None:
    """Train model with MLflow tracking."""
    
    with mlflow.start_run(run_name=config.experiment_name):
        # Log parameters
        mlflow.log_params(config.model)
        mlflow.log_params(config.training)
        
        # Train model
        model = build_model(config.model)
        metrics = train(model, config.training)
        
        # Log metrics
        mlflow.log_metrics(metrics)
        
        # Log model
        mlflow.sklearn.log_model(model, "model")
        
        # Log artifacts
        mlflow.log_artifact("config.yaml")
        mlflow.log_artifact("plots/confusion_matrix.png")
```

## Common Anti-Patterns

### ❌ Avoid
```python
# Data leakage: Fitting on entire dataset before split
scaler.fit(X)
X_train, X_test = train_test_split(X, y)

# No validation of data shapes
output = model(input_data)

# Ignoring class imbalance
model.fit(X_train, y_train)

# Overfitting indicators ignored
# Train acc: 99%, Val acc: 65%
```

### ✅ Correct Approach
```python
# Fit only on training data
X_train, X_test, y_train, y_test = train_test_split(X, y, stratify=y)
scaler.fit(X_train)
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Validate shapes
assert X_train.shape[1] == X_test.shape[1], "Feature dimension mismatch"

# Handle class imbalance
from sklearn.utils.class_weight import compute_class_weight
class_weights = compute_class_weight('balanced', classes=np.unique(y_train), y=y_train)

# Monitor overfitting
if train_acc - val_acc > 0.15:
    logger.warning("High train-val gap suggests overfitting. Consider regularization.")
```