# Chapter 5 – ML Functional Performance Metrics (120 min)

> **AI-specific keywords:** accuracy, area under curve (AUC), confusion matrix, F1-score, inter-cluster metrics, intra-cluster metrics, mean square error (MSE), ML benchmark suites, ML functional performance metrics, precision, recall, receiver operating characteristic (ROC) curve, regression model, R-squared, silhouette coefficient
> **Testing keywords:** none

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-5.1.1 | K3 | Calculate the ML functional performance metrics from a given set of confusion matrix data |
| AI-5.2.1 | K2 | Contrast and compare the concepts behind the ML functional performance metrics for classification, regression and clustering |
| AI-5.3.1 | K2 | Summarize the limitations of using ML functional performance metrics to determine the quality of the ML system |
| AI-5.4.1 | K4 | Select appropriate ML functional performance metrics and/or their values for a given ML model and scenario |
| HO-5.4.1 | H2 | Evaluate the created ML model using selected ML functional performance metrics |
| AI-5.5.1 | K2 | Explain the use of benchmark suites in the context of ML |

---

## 5.1 Confusion Matrix

A classification model rarely predicts everything correctly. A **confusion matrix** records four outcomes (it may be drawn differently, but always yields these four values):

|  | **Actual Positive** | **Actual Negative** |

|---|---|---|
| **Predicted Positive** | **True Positive (TP)** | **False Positive (FP)** |
| **Predicted Negative** | **False Negative (FN)** | **True Negative (TN)** |

### Metrics from the confusion matrix

| Metric | Formula | Meaning |

|---|---|---|
| **Accuracy** | (TP + TN) / (TP + TN + FP + FN) × 100% | **Percentage of all correct classifications** |
| **Precision** | TP / (TP + FP) × 100% | Proportion of **predicted positives that are correct**; how sure you can be about **positive predictions** |
| **Recall** (a.k.a. **sensitivity**) | TP / (TP + FN) × 100% | Proportion of **actual positives predicted correctly**; how sure you can be about **not missing any positives** |
| **F1-score** | 2 × (Precision × Recall) / (Precision + Recall) | **Harmonic mean** of precision and recall; value **between 0 and 1**. Close to 1 → **false data has little influence**. Low → model is **poor at detecting positives** |

### Worked example

TP = 40, FP = 10, FN = 20, TN = 30 (total 100)

- Accuracy = (40 + 30) / 100 = **70%**
- Precision = 40 / (40 + 10) = **80%**
- Recall = 40 / (40 + 20) = **66.7%**
- F1 = 2 × (0.8 × 0.667) / (0.8 + 0.667) ≈ **0.727**

> **Memory tip:** Precision looks at the **row** "predicted positive" (TP vs FP). Recall looks at the **column** "actual positive" (TP vs FN).

## 5.2 Additional Metrics for Classification, Regression and Clustering

### Supervised classification

| Metric | Meaning |

|---|---|
| **ROC curve** (receiver operating characteristic) | Graph showing the ability of a **binary classifier** as its **discrimination threshold** varies. Named from **military radars**. Plots **TPR (= recall) on the y-axis** against **FPR on the x-axis**; **FPR = FP / (TN + FP)** |
| **AUC** (area under curve) | Area under the ROC curve; the **degree of separability** of a classifier (how well it distinguishes classes). **Higher AUC = better predictions** |

### Supervised regression (how well the regression line fits actual points)

| Metric | Meaning |

|---|---|
| **MSE** (mean square error) | **Average of squared differences** between actual and predicted values. Always **positive**; **closer to zero = better**. Squaring ensures **positive and negative errors don't cancel** |
| **R-squared** (coefficient of determination) | How well the regression model **fits the dependent variables** |

### Unsupervised clustering (distances between clusters and closeness within a cluster)

| Metric | Meaning |

|---|---|
| **Intra-cluster metrics** | **Similarity of data points within** a cluster |
| **Inter-cluster metrics** | **Similarity of data points in different** clusters |
| **Silhouette coefficient** (silhouette score) | Between **-1 and +1**, based on average inter- and intra-cluster distances. **+1** = clusters well separated; **0** = random clustering; **-1** = clusters wrongly assigned |

## 5.3 Limitations of ML Functional Performance Metrics

- They measure **only the model's functionality** (accuracy, precision, recall, MSE, AUC, silhouette…). They do **not** measure **non-functional characteristics**, such as those in **ISO 25010** (e.g., **performance efficiency**) or those in Chapter 2 (e.g., **explainability, flexibility, autonomy**).
- The syllabus says "**ML functional** performance metrics" to avoid confusion with **performance efficiency** metrics.
- Other constraints:
  1. For **supervised learning**, metrics are computed from **labeled data**, so they depend on **correct labelling** (4.5).
  2. The measurement data may **not be representative** (e.g., **biased**), so the metrics depend on that data (2.4).
  3. Metrics apply **only to the ML model**, not to other components (e.g., the **data pipeline**).
  4. Most metrics can only be measured **with tool support**.

## 5.4 Selecting ML Functional Performance Metrics

- You **cannot normally maximize all** confusion-matrix metrics at once. Choose the metrics that fit the **expected use** as **acceptance criteria**:
  - To **minimize false positives → high precision**.
  - To **minimize false negatives → high recall**.

| Metric | When suitable | Notes / example |

|---|---|---|
| **Accuracy** | Datasets are **symmetric** (FP and FN counts and costs are **similar**) | **Poor choice if one class dominates** → consider **F1-score** |
| **Precision** | **Cost of false positives is high** and confidence in positives must be high | **Spam filter** (spam = positive): marking real emails as spam is unacceptable. **Not good alone** when a **very large percentage of cases are positive** |
| **Recall** | **Positives must not be missed** | **Cancer detection**: missing a true positive (saying "no cancer") is unacceptable |
| **F1-score** | **Imbalanced classes** and **precision and recall are of similar importance** | – |

Other metrics by problem type:

- **AUC of ROC** → supervised **classification**
- **MSE, R-squared** → supervised **regression**
- **Inter-/intra-cluster metrics, silhouette coefficient** → unsupervised **clustering**

### 5.4.1 Hands-On Exercise (H2)

Using the classification model from the previous exercise, **calculate and display accuracy, precision, recall and F1-score**, using the **library functions** of the development framework where possible.

## 5.5 Benchmark Suites for ML

- New datasets, algorithms, models and hardware appear regularly, making it hard to judge their **relative efficacy**.
- **Industry-standard ML benchmark suites** give **objective comparisons**. They cover many application areas and provide tools to evaluate **hardware platforms, software frameworks and cloud platforms** for AI/ML performance.
- Measures include **training time** (e.g., how fast a framework trains a model on a defined dataset to a target quality such as **75% accuracy**) and **inference time** (how fast a trained model performs inference).

| Suite | Provider / notes |

|---|---|
| **MLCommons** | **Not-for-profit formed in 2020**, previously named **ML Perf**; benchmarks for **software frameworks, AI-specific processors and ML cloud platforms** |
| **DAWNBench** | ML benchmark suite from **Stanford University** |
| **MLMark** | Measures **performance and accuracy of embedded inference**; from the **Embedded Microprocessor Benchmark Consortium** |
