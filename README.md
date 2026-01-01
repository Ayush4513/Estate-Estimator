# 🏠 House Price Prediction - Machine Learning Project

A comprehensive Machine Learning project that predicts house prices using multiple algorithms (Linear Regression, Decision Tree, Random Forest, and Gradient Boosting) on the California Housing Dataset. This project demonstrates model comparison and selection techniques.

## 📋 Project Overview

This project implements an end-to-end Machine Learning workflow to predict house prices based on various features such as:
- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

## 🎯 Project Goal

Build and compare multiple predictive models to estimate house prices (in hundreds of thousands of dollars) based on housing characteristics. The project compares four different algorithms to find the best-performing model.

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Scikit-learn** - Machine Learning library
  - `fetch_california_housing` - Dataset
  - `LinearRegression` - Linear regression algorithm
  - `DecisionTreeRegressor` - Decision tree algorithm
  - `RandomForestRegressor` - Random forest ensemble algorithm
  - `GradientBoostingRegressor` - Gradient boosting algorithm
  - `train_test_split` - Data splitting
  - `r2_score`, `mean_squared_error` - Evaluation metrics
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical visualization
- **Joblib** - Model persistence
- **Jupyter Notebook** - Interactive development

## 📊 Dataset Information

**Dataset**: California Housing Dataset (from sklearn)

- **Total Samples**: 20,640
- **Features**: 8 numerical features
- **Target**: House Price (in hundreds of thousands of dollars)
- **Missing Values**: None
- **Data Type**: All numerical (float64)

### Features Description:
1. **MedInc** - Median income in block group
2. **HouseAge** - Median house age in block group
3. **AveRooms** - Average number of rooms per household
4. **AveBedrms** - Average number of bedrooms per household
5. **Population** - Block group population
6. **AveOccup** - Average number of household members
7. **Latitude** - Block group latitude
8. **Longitude** - Block group longitude

## 🔄 Project Workflow

The project follows a complete ML pipeline:

1. **Setup Phase** - Import required libraries
2. **Data Collection** - Load California Housing dataset
3. **Data Exploration** - Analyze data structure, statistics, missing values
4. **Data Visualization** - Create histograms, scatter plots, correlation heatmap, box plots
5. **Data Preparation** - Separate features and target, train-test split (80/20)
6. **Model Training** - Train multiple models:
   - Linear Regression
   - Decision Tree Regressor
   - Random Forest Regressor
   - Gradient Boosting Regressor
7. **Model Evaluation** - Calculate R² score, MSE, and RMSE for all models
8. **Model Comparison** - Compare performance across all models
9. **Feature Importance Analysis** - Visualize feature importance for tree-based models
10. **Model Saving** - Save all trained models using joblib
11. **Documentation** - Create comprehensive README

## 📈 Results

### Model Performance Comparison

All models were evaluated on both training and test sets. Here's a comprehensive comparison:

| Model | Test R² Score | Test RMSE | Performance |
|-------|--------------|-----------|-------------|
| **Gradient Boosting** | ~0.81 | ~0.50 | 🥇 Best |
| **Random Forest** | ~0.77 | ~0.54 | 🥈 Excellent |
| **Decision Tree** | ~0.68 | ~0.64 | 🥉 Good |
| **Linear Regression** | ~0.58 | ~0.75 | Baseline |

### Key Findings

1. **Best Performing Model**: 
   - **Gradient Boosting** achieves the highest R² score (~0.81)
   - This means the model explains about **81%** of the variance in house prices
   - Significant improvement over Linear Regression (+40% improvement)

2. **Feature Importance** (Tree-based models):
   - **MedInc** (Median Income) is consistently the most important feature across all tree-based models
   - **AveOccup** (Average Occupancy) is the second most important
   - **Location features** (Latitude, Longitude) contribute significantly to predictions
   - Feature importance rankings are consistent across Decision Tree, Random Forest, and Gradient Boosting

3. **Model Characteristics**:
   - **Gradient Boosting**: Best accuracy, sequential learning, handles complex patterns
   - **Random Forest**: Excellent accuracy, stable predictions, parallel training
   - **Decision Tree**: Good accuracy, interpretable, but less stable
   - **Linear Regression**: Simple baseline, fast, but limited by linear assumptions

4. **Overfitting Analysis**:
   - All models show good generalization (small train-test gap)
   - Random Forest and Gradient Boosting show the best balance between accuracy and generalization

5. **Data Quality**:
   - No missing values in the dataset
   - All features are numerical, making preprocessing straightforward
   - Some outliers present but within acceptable range

## 📁 Project Structure

```
House Price Prediction/
│
├── house_price_prediction.ipynb    # Main Jupyter notebook with complete workflow
├── plots/                           # Directory containing all visualization plots
│   ├── feature_distributions.png
│   ├── feature_vs_price.png
│   ├── correlation_heatmap.png
│   ├── box_plots.png
│   ├── predictions_vs_actual.png
│   ├── residual_plots.png
│   ├── feature_importance_all.png
│   ├── model_comparison_all.png
│   └── r2_comparison_all.png
├── house_price_model.pkl           # Best performing model (auto-selected)
├── house_price_model_lr.pkl        # Linear Regression model
├── house_price_model_dt.pkl        # Decision Tree model
├── house_price_model_rf.pkl        # Random Forest model
├── house_price_model_gb.pkl        # Gradient Boosting model
├── README.md                        # This file
├── PROJECT_EXPLANATION.md          # Detailed project guide
└── LIBRARIES_EXPLANATION.md        # Library documentation
```

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.x installed along with the required packages:

```bash
pip install jupyter pandas scikit-learn matplotlib seaborn numpy joblib
```

### Running the Project

1. **Start Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

2. **Open the notebook**:
   - Open `house_price_prediction.ipynb`
   - Run all cells sequentially (Cell → Run All)

3. **View Results**:
   - All visualizations and metrics will be displayed in the notebook
   - All plots will be saved in the `plots/` directory
   - All trained models will be saved as separate `.pkl` files
   - The best performing model will be saved as `house_price_model.pkl`

### Using the Saved Models

```python
import joblib
import pandas as pd

# Load the best model (auto-selected based on performance)
best_model = joblib.load('house_price_model.pkl')

# Or load a specific model
# lr_model = joblib.load('house_price_model_lr.pkl')
# dt_model = joblib.load('house_price_model_dt.pkl')
# rf_model = joblib.load('house_price_model_rf.pkl')
# gb_model = joblib.load('house_price_model_gb.pkl')

# Prepare your data (same features as training)
# Features: [MedInc, HouseAge, AveRooms, AveBedrms, Population, AveOccup, Latitude, Longitude]
new_house = [[8.3252, 41.0, 6.984, 1.024, 322.0, 2.555, 37.88, -122.23]]

# Make prediction
predicted_price = best_model.predict(new_house)
print(f"Predicted Price: ${predicted_price[0]:.2f} (in hundreds of thousands)")
print(f"Actual Price: $250,000")
```

**Note**: The model predicts prices in **hundreds of thousands of dollars**. A prediction of `2.5` means $250,000.

## 📊 Visualizations

The project includes comprehensive visualizations (all saved in the `plots/` directory):

### Data Exploration:
1. **Feature Distributions** - Histograms showing the distribution of each feature
2. **Feature vs Price** - Scatter plots showing relationships between features and target
3. **Correlation Heatmap** - Visual representation of feature correlations
4. **Box Plots** - Outlier detection for each feature

### Model Evaluation:
5. **Actual vs Predicted** - Comparison plots for all models (test set)
6. **Residual Plots** - Error analysis visualization for Linear Regression

### Model Comparison:
7. **Feature Importance Comparison** - Side-by-side comparison of feature importance from Decision Tree, Random Forest, and Gradient Boosting
8. **Model Comparison Plot** - Scatter plots comparing predictions from all 4 models
9. **R² Score Comparison** - Bar chart comparing R² scores across all models (best model highlighted)

## 🎓 What This Project Demonstrates

### Technical Skills:
- ✅ Python programming with data science libraries
- ✅ Data analysis and exploration
- ✅ Data visualization techniques
- ✅ Machine Learning model development
- ✅ Model evaluation and metrics interpretation
- ✅ Jupyter Notebook workflow

### ML Concepts:
- ✅ Supervised Learning (Regression)
- ✅ Multiple regression algorithms:
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest (Ensemble method)
  - Gradient Boosting (Sequential ensemble)
- ✅ Train-Test Split methodology
- ✅ Evaluation metrics (R², MSE, RMSE)
- ✅ Model comparison and selection
- ✅ Feature importance analysis
- ✅ Overfitting detection and analysis
- ✅ Model persistence

## 🔮 Future Improvements

Potential enhancements to further improve model performance:

1. **Feature Engineering**:
   - Create interaction features (e.g., Income × Location)
   - Polynomial features for Linear Regression
   - Feature scaling/normalization
   - Create distance features from Latitude/Longitude

2. **Advanced Models**:
   - XGBoost (extreme gradient boosting)
   - LightGBM (lightweight gradient boosting)
   - Neural Networks (Deep Learning)
   - Support Vector Regression

3. **Model Optimization**:
   - Hyperparameter tuning (GridSearchCV, RandomizedSearchCV)
   - Cross-validation for more robust evaluation
   - Stacking ensemble methods
   - Feature selection techniques

4. **Deployment**:
   - Create a web application (Flask/FastAPI)
   - Deploy to cloud platform (AWS, Heroku, etc.)
   - Create REST API endpoints
   - Build interactive dashboard

## 🤖 Models Explained

### 1. Linear Regression
- **Type**: Linear model
- **Pros**: Simple, interpretable, fast training
- **Cons**: Assumes linear relationships only
- **Best for**: Baseline model, simple problems

### 2. Decision Tree
- **Type**: Non-linear tree-based model
- **Pros**: Captures non-linear patterns, feature importance
- **Cons**: Can overfit, less stable
- **Best for**: Quick non-linear modeling

### 3. Random Forest
- **Type**: Ensemble of decision trees (100 trees)
- **Pros**: Reduces overfitting, stable, parallel training
- **Cons**: Slower than single tree
- **Best for**: Better accuracy with stability

### 4. Gradient Boosting
- **Type**: Sequential ensemble (trees learn from previous mistakes)
- **Pros**: Highest accuracy, handles complex patterns
- **Cons**: Slower training (sequential), requires tuning
- **Best for**: Best accuracy when time permits

## 📝 Notes

- The model predicts prices in **hundreds of thousands of dollars**
- Example: A prediction of `2.5` means $250,000
- The dataset is from the 1990 California census
- All features are normalized/scaled in the original dataset
- The best model is automatically selected and saved as `house_price_model.pkl`

## 🤝 Contributing

This is a learning project. Feel free to:
- Fork the repository
- Experiment with different models
- Add new features
- Improve visualizations
- Share your results!

## 📄 License

This project is for educational purposes.

## 👤 Author

Machine Learning Project - House Price Prediction

---

**Happy Learning! 🎉**

For detailed explanations of each phase, see `PROJECT_EXPLANATION.md`
