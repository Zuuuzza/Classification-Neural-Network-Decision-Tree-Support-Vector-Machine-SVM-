# Classification-Neural-Network-Decision-Tree-Support-Vector-Machine-SVM-

This project focuses on building and comparing machine learning models for detecting phishing websites.

## Models

The following classifiers were implemented:

- Neural Network
- Decision Tree
- Support Vector Machine (SVM)

## Data Preparation

- Dataset split: 60% training, 20% validation, 20% test
- Labels converted from {-1, 1} to {0, 1}
- Custom feature scaling applied
- Feature selection based on correlation:
  - Removed weakly correlated features (|r| < 0.10)
  - Removed redundant features (|r| > 0.85)
- Final feature set: 12, 21, 23, 24, 25, 26, 29

## Results

### Neural Network
- Initial test accuracy: ~0.956
- After random search: ~0.958

### Decision Tree
- Initial test accuracy: ~0.953
- After tuning: **~0.965 (best model)**

### SVM
- Custom implementation performed poorly (~0.56 accuracy)
- Sklearn SVM achieved ~0.936 validation accuracy

