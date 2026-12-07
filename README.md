# Machine Learning Practicals

Machine Learning lab experiments in Python, as Jupyter notebooks with saved outputs.

## Experiments

| # | Notebook | Topic | Data |
|---|---|---|---|
| 0 | [ML_Expt0](ML_Expt0.ipynb) | Exploratory data analysis and visualization | Formula 1 drivers |
| 1 | [ML_Expt1](ML_Expt1.ipynb) | Linear regression from scratch (least squares, gradient descent) | Small sample, salary data |
| 2 | [ML_Expt2](ML_Expt2.ipynb) | Logistic regression from scratch and with scikit-learn | User purchase data |
| 3 | [ML_Expt3](ML_Expt3.ipynb) | Decision trees (ID3 from scratch and scikit-learn) | Infection data, Iris |
| 4 | [ML_Expt4](ML_Expt4.ipynb) | Linear, binomial and multi-class logistic regression | Heart failure records, student performance |
| 5 | [ML_Expt5](ML_Expt5.ipynb) | Ensemble learning: bagging, random forest, boosting, voting, stacking | Breast cancer, diabetes |
| 6 | [ML_Expt6](ML_Expt6.ipynb) | Support vector machines: SVC kernels and SVR | Breast cancer, make_moons, MNIST, real estate |
| 7 | [ML_Expt7](ML_Expt7.ipynb) | Bayesian networks (burglary alarm) | Defined in the notebook |
| 8 | [ML_Expt8](ML_Expt8.ipynb) | K-Means clustering: elbow, silhouette, Davies-Bouldin | Synthetic blobs, wine quality |

Extra: [linearregression.ipynb](linearregression.ipynb), a simple linear regression walkthrough.

## Getting started

```bash
git clone https://github.com/SDP42/ml-practicals.git
cd ml-practicals
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks from the repository folder so they can find the CSV files.

## Data

Most datasets are included. The exceptions:

- **MNIST (Experiment 6)** is too large to include. Download [MNIST in CSV](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv), remove the header row from both files, and save the first 20,000 training rows as `mnist_train_small.csv` and the test rows as `mnist_test.csv`.
- **Real estate (Experiment 6, SVR section)** needs `real_estate.csv`, which is not available here, so those cells have no saved output.
- **Wine quality (Experiment 8)** is downloaded by the notebook through `kagglehub`.

### Sources

- [Formula 1 drivers](https://www.kaggle.com/datasets/dubradave/formula-1-drivers-dataset)
- [Heart failure clinical records](https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data)
- [Students performance in exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
- [Red and white wine quality](https://www.kaggle.com/datasets/ehsanesmaeili/red-and-white-wine-quality-merged)
- [Infection data](https://conceptsinml.blogspot.com/2022/02/decision-trees-id3-algorithm.html)
