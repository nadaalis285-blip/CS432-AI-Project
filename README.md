# CS432 AI Project: Predicting the Overall Impact of Social Media on Students

A machine learning project that predicts whether a student's social media use has a **Beneficial**, **Neutral**, or **Negative** overall impact (`Overall_Impact`), using sleep, stress, mental health, and usage habits.

## Team

| Member | Name | Role |
|---|---|---|
| Member 1 | Milaf Fahad Alajlan | Exploratory Data Analysis (EDA), GitHub repository, final notebook |
| Member 2 | Retaj | Data preprocessing and ethical use of data |
| Member 3 | Nada | Model A: Decision Tree |
| Member 4 | Nourah ALmutairi | Model B: SVM, ethics in AI |
| Member 5 | Sarah | Model C: KNN, model comparison, conclusion |

## Dataset

- **Name:** *Impact of Social Media on Life* (Kaggle, uploaded by harishyadav0506)
- **Size:** 4,500 student records, 16 columns
- **Target:** `Overall_Impact` (Beneficial 81.8%, Neutral 14.5%, Negative 3.7%). The target is imbalanced, so models are compared using macro F1-score, not accuracy alone.

## Repository files

| File | Description |
|---|---|
| `01_eda.ipynb` | EDA: target balance, distributions, boxplots, correlation heatmap |
| `02_preprocessing.ipynb` | Cleaning, encoding, 80/20 stratified split (`random_state=42`), scaling |
| `03_decision_tree.ipynb` | Decision Tree with GridSearchCV and feature importance |
| `04_svm.ipynb` | SVM (linear and RBF kernels) with GridSearchCV and fairness check by gender |
| `05_knn.ipynb` | KNN with GridSearchCV, then comparison of all three models |
| `final_notebook.ipynb` | All five notebooks merged in order |
| `Social_media_impact_on_life.csv` | Raw dataset |
| `train.csv`, `test.csv` | Preprocessed training (3,600 rows) and testing (900 rows) sets |
| `results_*.csv`, `final_models_comparison.csv` | Saved model results |
| `*.png` | Confusion matrices, feature importance, K selection, and model comparison plots |

## How to run

1. Open `final_notebook.ipynb` in **Google Colab** (or Jupyter).
2. Choose **Runtime > Run all**. Every notebook reads its data directly from this GitHub repository, so no manual upload is needed.
3. To run the parts separately, run the notebooks in order: `01` → `02` → `03` → `04` → `05`.

**Required libraries:** pandas, NumPy, Matplotlib, seaborn, scikit-learn.

## Results (test set)

| Model | Accuracy | Macro F1 |
|---|---|---|
| SVM (RBF, C=10) | 0.9744 | 0.9475 |
| Decision Tree | 0.9700 | 0.9359 |
| KNN (K=11) | 0.9467 | 0.8806 |

## Tools

Python, Jupyter Notebooks (Google Colab), scikit-learn, and GitHub for version control.
