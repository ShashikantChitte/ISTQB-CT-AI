# Chapter 3 – Machine Learning (ML) Overview (145 min)

> **AI-specific keywords:** association, classification, clustering, data preparation, ML algorithm, ML framework, ML functional performance criteria, ML model, ML training data, ML workflow, model evaluation, model tuning, outlier, overfitting, regression, reinforcement learning, supervised learning, underfitting, unsupervised learning
> **Testing keywords:** none

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-3.1.1 | K2 | Describe classification and regression as part of supervised learning |
| AI-3.1.2 | K2 | Describe clustering and association as part of unsupervised learning |
| AI-3.1.3 | K2 | Describe reinforcement learning |
| AI-3.2.1 | K2 | Summarize the workflow used to create an ML system |
| AI-3.3.1 | K3 | Given a project scenario, identify an appropriate form of ML (classification, regression, clustering, association or reinforcement learning) |
| AI-3.4.1 | K2 | Explain the factors involved in the selection of ML algorithms |
| AI-3.5.1 | K2 | Summarize the concepts of underfitting and overfitting |
| HO-3.5.1 | H0 | Demonstrate underfitting and overfitting |

---

## 3.1 Forms of ML

ML algorithms are categorized as **supervised**, **unsupervised** and **reinforcement** learning.

### 3.1.1 Supervised Learning

- Algorithm builds the model from **labeled data** during training. Labeled data = **pairs of inputs and labels** (e.g., an image of a dog + label "dog"). The algorithm infers the **relationship between inputs and output labels**.
- **Testing phase:** a new set of **unseen data** is applied to the trained model to predict the output.
- Model is **deployed once output accuracy is satisfactory**.

| Problem type | Description | Examples |

|---|---|---|
| **Classification** | Input is classified into **one of a few pre-defined classes** | Face recognition, object detection in images |
| **Regression** | Model predicts a **numeric output** | Predicting a person's age from habits; predicting future stock prices |

> ⚠️ "Regression" in ML ≠ "regression" in other ISTQB® syllabi (software changes causing change-related defects).

### 3.1.2 Unsupervised Learning

- Algorithm builds the model from **unlabeled data**; it **infers patterns** in the input data and **assigns inputs to classes based on commonalities**.
- **Testing phase:** trained model is applied to unseen data to predict which classes inputs belong to. Deployed when accuracy is satisfactory.

| Problem type | Description | Examples |

|---|---|---|
| **Clustering** | Identify **similarities** in data points so they can be **grouped** by common characteristics | Categorizing customer types for marketing |
| **Association** | Identify **interesting relationships/dependencies among data attributes** | Product recommendations from shopping behavior |

### 3.1.3 Reinforcement Learning

- The system (an **"intelligent agent"**) learns by **interacting with the environment iteratively**, i.e., **from experience**.
- **Does not use training data.**
- Agent is **rewarded** for correct decisions and **penalized** for incorrect ones.
- Key challenges: **setting up the environment**, **choosing the right strategy** for the agent, **designing a reward function**.
- Applications: **robotics, autonomous vehicles, chatbots**.

## 3.2 ML Workflow

Logical sequence (Figure 1 in the syllabus):

```text
Understand Objectives → Select Framework → Select & Build Algorithm → Prepare & Test Data
   → [ Model generation & test:  Train → Evaluate → Tune → Test ]
   → Deploy → Use → Monitor & Tune
```

**Train + Evaluate + Tune = model generation.** The steps are **iterative** in practice (e.g., after evaluation you often return to training, sometimes to data preparation).

| Step | What happens |

|---|---|
| **Understand the Objectives** | Purpose of the model is **agreed with stakeholders** (aligned to business priorities). **Acceptance criteria** (including **ML functional performance metrics**, Ch. 5) are defined |
| **Select a Framework** | Choose an AI development framework based on **objectives, acceptance criteria, business priorities** (see 1.5) |
| **Select & Build the Algorithm** | Choose algorithm by **objectives, acceptance criteria, available data** (3.4). May be **hand-coded** but often taken from a **library**. **Compiled** to prepare for training if required |
| **Prepare & Test Data** | **Data preparation** (4.1) = **data acquisition, data pre-processing, feature engineering**; **EDA** may run alongside. Data must be **representative of operational data**. Pre-gathered datasets (e.g., **Kaggle**) can be used for initial training; otherwise raw data needs pre-processing and feature engineering. **Test the data and automated data-preparation steps** (see 7.2.1) |
| **Train the Model** | Algorithm uses **training data**. Some algorithms (e.g., neural networks) read the data several times; **each pass = an epoch**. **Model hyperparameters** define the **model structure** (e.g., number of layers, decision-tree depth). **Algorithm hyperparameters** control the **training** (e.g., number of epochs) |
| **Evaluate the Model** | Evaluate against agreed **ML functional performance metrics** using the **validation dataset**; results used to **tune**. Should resemble a **controlled scientific experiment with clear documentation**. Typically **several models** (random forest, SVM, neural network…) are trained and the **best** chosen |
| **Tune the Model** | Adjust settings to fit data and improve performance via **hyperparameter tuning**: change the training activity (e.g., **number of training steps**, **amount of training data**) or the model attributes (e.g., **number of neurons**, **tree depth**) |
| **Test the Model** | Test against an **independent test dataset** to confirm acceptance criteria (see 7.2.2). Compare test results with evaluation results; if **significantly lower**, **a different model may be needed**. Also **non-functional tests**: **time to train**, **time and resources to give a prediction**. Usually done by data engineer/scientist, but testers with domain knowledge and resources can too |
| **Deploy the Model** | Tuned model is **re-engineered for deployment** with its resources incl. the **data pipeline**, normally via the framework. Targets: **embedded systems** or the **cloud** (accessed via **web API**) |
| **Use the Model** | Model is part of a larger AI-based system. Either **scheduled batch predictions** at set intervals or **real-time on request** |
| **Monitor and Tune** | The model may **drift** from intended performance (see 2.3, 7.6). **Regularly evaluate against acceptance criteria**. Update settings or **re-train with new data**. A new model can be compared with the existing one using **A/B testing** (9.4) |

**Integration note:** Figure 1 does **not** include integrating the ML model with **non-ML parts** (e.g., a **data pipeline** that cleans/modifies data before the model in vision applications). ML models are not deployed in isolation; when part of a larger system, **integration, system and acceptance test levels** apply (see 7.2).

## 3.3 Selecting a Form of ML

Guidelines:

- Sufficient **training and test data** must be available.
- Supervised learning needs **properly labeled data**.
- **Output label exists → may be supervised learning.**
  - Output **discrete/categorical → classification.**
  - Output **numeric/continuous → regression.**
- **No output provided → may be unsupervised learning.**
  - **Grouping similar data → clustering.**
  - **Finding co-occurring items → association.**
- **Interaction with the environment** → **reinforcement learning**.
- **Multiple states with decisions at each state** → reinforcement learning may apply.

| Scenario | Form |

|---|---|
| Spam / not spam (labels) | Classification |
| Predict house price | Regression |
| Group customers with no labels | Clustering |
| "People who buy X also buy Y" | Association |
| Robot learning through rewards | Reinforcement |

## 3.4 Factors in ML Algorithm Selection

No definitive approach exists; algorithm, model settings and hyperparameters are chosen from a mix of:

1. **Required functionality** (e.g., classification vs predicting a discrete value)
2. **Required quality characteristics:**
   - **Accuracy** (some models are more accurate but slower)
   - **Memory constraints** (e.g., embedded systems)
   - **Speed of training (and retraining)**
   - **Speed of prediction** (e.g., real-time systems)
   - **Transparency, interpretability, explainability** requirements
3. **Type of data** available (e.g., some models work only with image data)
4. **Amount of data** (some models **overfit** more with limited data)
5. **Number of features** in the input data (affects speed and accuracy)
6. **Expected number of classes for clustering** (some models are unsuitable for more than one class)
7. **Previous experience**
8. **Trial and error**

## 3.5 Overfitting and Underfitting

| | Overfitting | Underfitting |
|---|---|---|
| **Definition** | Model fits **too closely** to the data points and **fails to generalize** | Model is **not sophisticated enough** to fit patterns in training data; too simplistic |
| **Behavior** | Works **very well on training data** but **struggles with new data** | Poor predictions on **both new data and data very similar to training data** |
| **Causes** | Fitting **every data point including noise/outliers**; **insufficient training data** | Training set **lacks features** reflecting important input–output relationships; wrong algorithm for the data (e.g., **linear model for non-linear data**) |

### 3.5.3 Hands-On Exercise (H0): Demonstrate Overfitting and Underfitting

- **Overfitting:** use a dataset with **very little data**.
- **Underfitting:** use a dataset with **poor feature correlations**.
