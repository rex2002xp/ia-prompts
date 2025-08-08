# Python Machine Learning Project Context

## 📋 Project Overview
**Project Type**: Machine Learning / Data Science Project  
**Primary Purpose**: [Model development, data analysis, prediction system, etc.]  
**Business Objective**: [Business problem being solved]  
**Stakeholders**: [Data team, product team, business users]  
**Project Stage**: [Research, development, production, maintenance]

## 🛠️ Tech Stack
**Python Version**: [3.8+, 3.9, 3.10, etc.]  
**ML Framework**: [Scikit-learn, TensorFlow, PyTorch, etc.]  
**Data Processing**: [Pandas, NumPy, Polars, Dask]  
**Visualization**: [Matplotlib, Seaborn, Plotly, Streamlit]  
**Environment**: [Conda, Poetry, pip, virtual environments]

### Key Dependencies
```python
# requirements.txt or pyproject.toml key packages
pandas==version
numpy==version
scikit-learn==version
matplotlib==version
jupyter==version
# Add key ML/data dependencies
```

## 🏗️ Project Structure
```
project-root/
├── data/
│   ├── raw/                # Original, immutable data
│   ├── processed/          # Cleaned, transformed data
│   └── external/           # Third-party data sources
├── notebooks/
│   ├── exploratory/        # EDA and initial analysis
│   ├── modeling/           # Model development notebooks
│   └── reports/            # Final analysis and reports
├── src/
│   ├── data/              # Data loading and processing
│   ├── features/          # Feature engineering
│   ├── models/            # Model training and evaluation
│   └── visualization/      # Plotting and visualization
├── models/                # Trained model artifacts
├── reports/               # Generated analysis reports
└── tests/                 # Unit tests for code modules
```

## 📊 Data Sources & Pipeline
**Primary Data Source**: [Database, API, files, etc.]  
**Data Volume**: [Size, number of records, update frequency]  
**Data Format**: [CSV, JSON, Parquet, database tables]  
**Data Quality**: [Completeness, accuracy, consistency issues]

### Data Pipeline
1. **Data Ingestion**: [How data is collected/loaded]
2. **Data Cleaning**: [Missing values, outliers, validation]
3. **Feature Engineering**: [Transformations, new features]
4. **Data Splitting**: [Train/validation/test strategy]

### Key Datasets
- `raw_data.csv`: [Description, source, update frequency]
- `processed_features.parquet`: [Engineered features]
- `training_set.csv`: [Final training data]
- [Add relevant datasets]

## 🎯 Machine Learning Problem
**Problem Type**: [Classification, regression, clustering, etc.]  
**Target Variable**: [What you're predicting/analyzing]  
**Success Metrics**: [Accuracy, F1, RMSE, business metrics]  
**Baseline Performance**: [Current system, simple model results]

### Features
**Input Features**: [List key features used in models]  
**Feature Types**: [Numerical, categorical, text, images]  
**Feature Engineering**: [Scaling, encoding, transformations]  
**Feature Selection**: [Methods used, selected features]

### Model Performance
**Current Best Model**: [Algorithm, performance metrics]  
**Model Comparison**: [Different algorithms tested]  
**Cross-Validation**: [Strategy, results]  
**Hyperparameter Tuning**: [Grid search, random search, etc.]

## 🧪 Experimentation & Development
**Experiment Tracking**: [MLflow, Weights & Biases, TensorBoard]  
**Model Versioning**: [DVC, MLflow, Git LFS]  
**Reproducibility**: [Random seeds, environment locks]  
**Documentation**: [Experiment logs, model cards]

### Development Workflow
```bash
# Typical development commands
python -m src.data.load_data        # Data loading
python -m src.features.build        # Feature engineering
python -m src.models.train          # Model training
python -m src.models.evaluate       # Model evaluation
```

### Jupyter Notebooks
- `01_exploratory_analysis.ipynb`: Initial data exploration
- `02_feature_engineering.ipynb`: Feature development
- `03_model_development.ipynb`: Model training and tuning
- `04_model_evaluation.ipynb`: Final model assessment
- [Add key notebooks]

## 📈 Model Evaluation & Validation
**Evaluation Strategy**: [Holdout, cross-validation, time-series split]  
**Metrics Used**: [Primary and secondary metrics]  
**Model Interpretability**: [Feature importance, SHAP, LIME]  
**Bias Testing**: [Fairness metrics, subgroup analysis]

### Performance Benchmarks
- **Training Accuracy**: [Current performance]
- **Validation Accuracy**: [Cross-validation results]
- **Test Set Performance**: [Final holdout results]
- **Business Metrics**: [Revenue impact, user engagement, etc.]

## 🚀 Deployment & Production
**Deployment Platform**: [AWS SageMaker, Azure ML, Google Cloud ML]  
**Model Serving**: [REST API, batch processing, real-time]  
**Infrastructure**: [Docker, Kubernetes, serverless]  
**Monitoring**: [Model drift, performance monitoring]

### Production Pipeline
1. **Data Preprocessing**: [Real-time/batch feature engineering]
2. **Model Inference**: [Prediction generation]
3. **Post-processing**: [Output formatting, business rules]
4. **Monitoring**: [Drift detection, performance tracking]

### Environment Variables
```env
DATA_SOURCE_URL=
MODEL_REGISTRY_PATH=
MLFLOW_TRACKING_URI=
# Add production environment variables
```

## 🔍 Data Analysis & Insights
**Key Findings**: [Important patterns, correlations, insights]  
**Data Quality Issues**: [Missing data, outliers, biases]  
**Feature Importance**: [Most predictive features]  
**Model Limitations**: [Known weaknesses, edge cases]

### Business Impact
**Expected Value**: [ROI, cost savings, efficiency gains]  
**Use Cases**: [How the model will be used]  
**Success Criteria**: [Business metrics for success]  
**Risk Assessment**: [Potential negative impacts]

## ⚠️ Known Issues & Limitations
**Data Limitations**: [Sampling bias, data quality issues]  
**Model Limitations**: [Performance gaps, edge cases]  
**Technical Debt**: [Code refactoring needs, optimization]  
**Ethical Considerations**: [Bias, fairness, privacy concerns]

## 🔧 Development Environment
**IDE/Editor**: [Jupyter, VS Code, PyCharm]  
**Version Control**: [Git workflow, branching strategy]  
**Code Quality**: [Linting, formatting, type hints]  
**Testing**: [Unit tests, data validation tests]

### Environment Setup
```bash
# Environment setup commands
conda create -n ml-project python=3.9
conda activate ml-project
pip install -r requirements.txt
jupyter lab  # Start development environment
```

## 📊 Visualization & Reporting
**Dashboard Tools**: [Streamlit, Dash, Tableau]  
**Report Generation**: [Automated reports, notebooks]  
**Stakeholder Updates**: [Regular reporting schedule]  
**Interactive Tools**: [Web apps, visualization interfaces]

### Key Visualizations
- Data distribution plots
- Feature correlation heatmaps
- Model performance curves
- Feature importance charts
- Business impact dashboards

## 🤝 Team & Collaboration
**Data Scientists**: [Team members, specializations]  
**ML Engineers**: [Production, infrastructure focus]  
**Domain Experts**: [Business knowledge, validation]  
**Stakeholders**: [Business users, decision makers]

### Communication
**Regular Meetings**: [Standup, review schedule]  
**Documentation**: [Shared notebooks, wikis]  
**Code Review**: [Peer review process]  
**Knowledge Sharing**: [Team presentations, documentation]

## 📖 Additional Resources
**Data Dictionary**: [Feature definitions, data sources]  
**Literature Review**: [Academic papers, industry benchmarks]  
**Similar Projects**: [Internal references, case studies]  
**External Resources**: [APIs, datasets, tools]

### Learning Resources
- [Relevant courses, tutorials]
- [Domain-specific knowledge bases]
- [Technical documentation]
- [Industry best practices]

---
**Last Updated**: 08/08/2025  
**Project Version**: [Version number]  
**Maintained by**: [Data team, project lead]