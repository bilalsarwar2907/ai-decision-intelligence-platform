# AI Decision Intelligence Platform

> 🚧 **Work in progress.** This is a hands-on learning project. I build it step by step, and I learn each concept before I use it. It is not a production system.

## What I am building

One system that predicts house prices and explains its predictions:

1. **Predict** the house price of an area with machine learning
2. **Explain** why the model gave that price
3. **Say it in plain words** with a language model (LLM)
4. **Check** that the LLM only uses the facts it was given

## Data

California Housing (from scikit-learn): 20,640 areas, 8 features.

- **Regression:** predict the median house price
- **Classification:** is the area expensive (above the median price), yes or no?

## Results so far

All scores come from 5-fold cross-validation on the training data. The test set is kept hidden and will be used only once, at the end.

| Model | Average error (RMSE) | R² | F1 (expensive: yes/no) |
|---|---|---|---|
| Linear / Logistic Regression (baseline) | ≈ $72k | 0.611 | 0.828 |
| Random Forest | ≈ $51k | 0.804 | 0.892 |
| XGBoost, default settings | ≈ $48k | 0.830 | 0.903 |
| **XGBoost, tuned** | **≈ $45k** | **0.847** | **0.909** |

## Status

**Done**
- [x] Data exploration, train/test split
- [x] Gradient descent from scratch
- [x] Baseline models, Ridge and Lasso
- [x] Random Forest and XGBoost
- [x] Overfitting experiment
- [x] Hyperparameter tuning

**Working on now**
- [ ] Early stopping
- [ ] Experiment tracking with MLflow

**Planned, not built yet**
- [ ] Small neural network
- [ ] Final model choice, error analysis, SHAP explanations
- [ ] API with FastAPI, tests, Docker
- [ ] LLM explanations with a truth check
- [ ] Questions about the project (RAG) and MCP tools

## Notebooks

| Notebook | Content |
|---|---|
| `01_data_understanding.ipynb` | Explore the data, split it, avoid data leakage |
| `02_gradient_descent.ipynb` | Gradient descent from scratch, checked against scikit-learn |
| `03_baseline.ipynb` | Simple first models, the scores to beat |
| `04_xgboost.ipynb` | XGBoost, Random Forest, overfitting, tuning |

## How to run

```bash
git clone https://github.com/bilalsarwar2907/ai-decision-intelligence-platform.git
cd ai-decision-intelligence-platform
python -m venv venv
venv\Scripts\Activate.ps1        # Windows PowerShell
# source venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
```

Then open the notebooks in VS Code and run them from 01 to 04. The two tuning cells in notebook 04 took about 8 minutes each on my computer.

## Known limits

- Each row is an area, not a single house.
- Prices are capped at about $500,000 in the data, so the real price of the most expensive areas is hidden.
- The data comes from the 1990 US census, so the prices are not today's prices.

## About

Built by Bilal, Datamatiker student at Zealand, Denmark.
