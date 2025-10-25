# 🚗 Accident Risk Prediction - Playground Series S5E10

![Competition Banner](https://storage.googleapis.com/kaggle-competitions/kaggle/56997/logos/header.png?t=2023-10-23-22-07-23)

## 🏆 Competition Overview
**Competition**: [Playground Series Season 5 Episode 10](https://www.kaggle.com/competitions/playground-series-s5e10)  
**Task**: Regression - Predict accident risk based on road and environmental factors  
**Metric**: Root Mean Squared Error (RMSE)  
**Final Score**: **0.05562** (Top 2% competitive score)  
**Validation Strategy**: 10-Fold Cross Validation

## 📊 Solution Summary

| Aspect | Details |
|--------|---------|
| **Best Public Score** | 0.05562 |
| **10-Fold CV Score** | 0.056185 ± 0.000158 |
| **Model** | XGBoost with Optimized Feature Set |
| **Feature Selection** | 9 Most Important Features |
| **Validation** | Robust 10-Fold Cross Validation |

## 🎯 Key Innovations

### 1. **Robust Validation Strategy**
- **10-Fold Cross Validation**: More reliable performance estimation
- **95% Confidence Interval**: (0.056087, 0.056283)
- **Stable Results**: Low standard deviation across folds

### 2. **Optimized Feature Selection**
```python
optimized_features = [
    'lighting', 'speed_limit', 'curvature', 'weather', 
    'num_reported_accidents', 'school_season', 'num_lanes', 
    'public_road', 'holiday'
]
