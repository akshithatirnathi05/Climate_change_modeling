# Climate Change Modeling

This repository presents a comprehensive analysis of climate change patterns using machine learning and statistical methods, leveraging real-world NASA climate datasets.

## Overview

Global climate change is one of the most pressing challenges of our time. This project aims to:
- Collect and preprocess climate data from NASA and relevant sources.
- Analyze climatic parameters to identify trends, correlations, and anomalies.
- Build, evaluate, and interpret machine learning models which predict climate-related events or help understand key contributing factors.
- Document the methodology, code, analysis, and results for transparency and reproducibility.

## Repository Structure

- **Climate-Change-Modeling_report.docx**  
  A detailed project report outlining the motivation, objectives, data sources, preprocessing steps, exploratory data analysis, modeling approach, results, and conclusions. The report also discusses limitations and future work.

- **climate_nasa.csv**  
  Main data file consisting of climate variables such as temperature, precipitation, wind speed, and atmospheric components collected from NASA databases. Used for all analysis and modeling tasks.

- **climate_change.ipynb**  
  Jupyter Notebook where the core code resides. It demonstrates:
  - Reading and cleaning the dataset
  - Exploratory data analysis (EDA) with visualizations
  - Feature engineering and selection
  - Data scaling and transformation
  - Model building (e.g., classification/regression)
  - Model evaluation (accuracy, confusion matrix, etc.)
  - Interpretation of results

- **likes_count_model.pkl**  
  A serialized machine learning model file. (If present) Used for loading and testing model predictions.

- **climate_env/**  
  (If present) Python virtual environment or supporting scripts.

## Features

- **Data Preprocessing**: Handles missing data, outliers, feature scaling, and categorical variable encoding.
- **EDA**: Uses statistical summaries and charts to reveal data trends and anomalies.
- **Modeling**: Implements machine learning algorithms (such as logistic regression, decision trees, ensemble methods) to predict key climate outcomes.
- **Evaluation**: Provides metrics and visualizations to assess model performance and generalizability.
- **Documentation**: Contains a polished technical report with all steps, findings, and recommendations.

## How to Run

1. Clone this repository:
git clone https://github.com/akshithatirnathi05/Climate_change_modeling.git

2. Open `climate_change.ipynb` in Jupyter Notebook or VS Code.
3. Install required Python libraries. (Example: `pip install pandas numpy scikit-learn matplotlib`)
4. Execute all notebook cells to reproduce analysis and modeling workflow.
5. Refer to `Climate-Change-Modeling_report.docx` for methodology and findings.

## Requirements

- Python 3.7+
- Jupyter Notebook
- pandas, numpy, scikit-learn, matplotlib, seaborn

## Applications

The insights and models from this project can support climate research, policy decisions, and further scientific study of environmental trends.

## Author

Akshitha Tirnathi

---

*For questions, suggestions, or collaboration, please contact via GitHub.*
