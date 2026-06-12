# AI Model Evaluation System

A production-ready system for evaluating LLM responses with structured rubrics, error classification, analytics, and visualizations.

## 📊 Features

- 100+ test cases covering 5 error types
- Error distribution analysis
- Score correlation heatmaps
- Automated visualization reports

## 🏗️ Project Structure

ai-evaluation-system/
├── data/ # Dataset (git ignored)
├── notebooks/ # Jupyter notebooks
│ ├── 01_data_exploration.ipynb
│ └── 02_error_analysis.ipynb
├── reports/figures/ # Generated charts
└── README.md


## 🚀 How to Run

1. Clone the repository
2. Place your `evaluation_dataset.csv` in `data/raw/`
3. Run Jupyter notebooks in order

## 📈 Sample Outputs

![Error Distribution](reports/figures/error_distribution.png)
![Score by Error Type](reports/figures/score_by_error_type.png)

## 📄 License

MIT © A.H.M. Nazmul Hasan