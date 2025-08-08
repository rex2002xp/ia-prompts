# Contexto de Proyecto Python Machine Learning

## 📋 Información General del Proyecto
**Tipo de Proyecto**: Proyecto de Machine Learning / Data Science  
**Propósito Principal**: [Desarrollo de modelos, análisis de datos, sistema de predicción, etc.]  
**Objetivo de Negocio**: [Problema de negocio que se resuelve]  
**Stakeholders**: [Equipo de datos, equipo de producto, usuarios de negocio]  
**Etapa del Proyecto**: [Investigación, desarrollo, producción, mantenimiento]

## 🛠️ Stack Tecnológico
**Versión de Python**: [3.8+, 3.9, 3.10, etc.]  
**Framework ML**: [Scikit-learn, TensorFlow, PyTorch, etc.]  
**Procesamiento de Datos**: [Pandas, NumPy, Polars, Dask]  
**Visualización**: [Matplotlib, Seaborn, Plotly, Streamlit]  
**Entorno**: [Conda, Poetry, pip, entornos virtuales]

### Dependencias Principales
```python
# requirements.txt o pyproject.toml - paquetes clave
pandas==versión
numpy==versión
scikit-learn==versión
matplotlib==versión
jupyter==versión
# Agregar dependencias clave de ML/datos
```

## 🏗️ Estructura del Proyecto
```
project-root/
├── data/
│   ├── raw/                # Datos originales, inmutables
│   ├── processed/          # Datos limpiados, transformados
│   └── external/           # Fuentes de datos de terceros
├── notebooks/
│   ├── exploratory/        # EDA y análisis inicial
│   ├── modeling/           # Notebooks de desarrollo de modelos
│   └── reports/            # Análisis final y reportes
├── src/
│   ├── data/              # Carga y procesamiento de datos
│   ├── features/          # Feature engineering
│   ├── models/            # Entrenamiento y evaluación de modelos
│   └── visualization/      # Gráficos y visualización
├── models/                # Artefactos de modelos entrenados
├── reports/               # Reportes de análisis generados
└── tests/                 # Tests unitarios para módulos de código
```

## 📊 Fuentes de Datos y Pipeline
**Fuente Principal de Datos**: [Base de datos, API, archivos, etc.]  
**Volumen de Datos**: [Tamaño, número de registros, frecuencia de actualización]  
**Formato de Datos**: [CSV, JSON, Parquet, tablas de base de datos]  
**Calidad de Datos**: [Completitud, precisión, problemas de consistencia]

### Pipeline de Datos
1. **Ingesta de Datos**: [Cómo se recolectan/cargan los datos]
2. **Limpieza de Datos**: [Valores faltantes, outliers, validación]
3. **Feature Engineering**: [Transformaciones, nuevas características]
4. **División de Datos**: [Estrategia de train/validación/test]

### Datasets Principales
- `raw_data.csv`: [Descripción, fuente, frecuencia de actualización]
- `processed_features.parquet`: [Características procesadas]
- `training_set.csv`: [Datos finales de entrenamiento]
- [Agregar datasets relevantes]

## 🎯 Problema de Machine Learning
**Tipo de Problema**: [Clasificación, regresión, clustering, etc.]  
**Variable Objetivo**: [Qué se está prediciendo/analizando]  
**Métricas de Éxito**: [Accuracy, F1, RMSE, métricas de negocio]  
**Performance de Línea Base**: [Sistema actual, resultados de modelo simple]

### Características
**Features de Entrada**: [Lista de características clave usadas en modelos]  
**Tipos de Features**: [Numéricas, categóricas, texto, imágenes]  
**Feature Engineering**: [Escalado, codificación, transformaciones]  
**Selección de Features**: [Métodos usados, features seleccionadas]

### Performance del Modelo
**Mejor Modelo Actual**: [Algoritmo, métricas de performance]  
**Comparación de Modelos**: [Diferentes algoritmos probados]  
**Validación Cruzada**: [Estrategia, resultados]  
**Ajuste de Hiperparámetros**: [Grid search, random search, etc.]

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

### Recursos de Aprendizaje
- [Cursos relevantes, tutoriales]
- [Bases de conocimiento específicas del dominio]
- [Documentación técnica]
- [Mejores prácticas de la industria]

---
**Última Actualización**: 08/08/2025  
**Versión del Proyecto**: [Número de versión]  
**Mantenido por**: [Equipo de datos, líder del proyecto]