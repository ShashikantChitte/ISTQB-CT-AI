# Chapter 4 – ML: Data (230 min)

> **AI-specific keywords:** annotation, augmentation, classification model, data labelling, data preparation, ML training data, supervised learning, test dataset, validation dataset
> **Testing keywords:** none

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-4.1.1 | K2 | Describe the activities and challenges related to data preparation |
| HO-4.1.1 | H2 | Perform data preparation in support of the creation of an ML model |
| AI-4.2.1 | K2 | Contrast the use of training, validation and test datasets in developing an ML model |
| HO-4.2.1 | H2 | Identify training and test datasets and create an ML model |
| AI-4.3.1 | K2 | Describe typical dataset quality issues |
| AI-4.4.1 | K2 | Recognize how poor data quality can cause problems with the resultant ML model |
| AI-4.5.1 | K1 | Recall the different approaches to labelling data for supervised learning |
| AI-4.5.2 | K1 | Recall reasons for data in datasets being mislabeled |

---

## 4.1 Data Preparation as Part of the ML Workflow

- Data preparation uses on average **43%** of ML workflow effort, probably the **most resource-intensive** activity. **Model selection and building uses only 17%**.
- It is part of the **data pipeline**, which takes **raw data** and outputs data usable **both to train** a model **and for prediction** by a trained model.

### Data preparation = acquisition + pre-processing + feature engineering (+ EDA in parallel)

#### A. Data acquisition

| Activity | Meaning | Example |

|---|---|---|
| **Identification** | Identify the **types of data** for training and prediction | Self-driving car: **radar, video, LiDAR** |
| **Gathering** | Identify the **source** and **means of collecting** data | **IMF** as a source of financial data, plus the channels to submit data into the system |
| **Labelling** | See 4.5 | – |

Data may be **numerical, categorical, image, tabular, text, time-series, sensor, geospatial, video, audio**.

#### B. Data pre-processing

| Activity | Meaning |

|---|---|
| **Cleaning** | **Remove or correct** incorrect data, duplicates, outliers. **Data imputation** replaces **missing values** with estimates (e.g., **mean, median, mode**). May also **remove/anonymize personal information** |
| **Transformation** | **Change the format** of data: split an address string into parts, drop a random-identifier field, convert **categorical → numerical**, change image formats. For numerical data, **scaling** gives the **same range**. **Standardization** rescales data to **mean 0 and standard deviation 1**. **Normalization** gives a **range between 0 and 1** |
| **Augmentation** | **Increase the number of samples**. Can also add **adversarial examples** to training data → **robustness against adversarial attacks** (see 9.1) |
| **Sampling** | Select **part of the total dataset** so patterns in the larger set can still be observed; typically to **reduce cost and time** to create the model |

> ⚠️ All pre-processing carries a risk of **changing useful valid data** or **adding invalid data**.

#### C. Feature engineering

| Activity | Meaning | Benefits |

|---|---|---|
| **Feature selection** | A **feature** = attribute/property in the data. Select features **most likely to contribute** to training and prediction; often **remove features expected to have no effect** | Removes noise → **shorter training, prevents overfitting (3.5.1), higher accuracy, more generalizable models** |
| **Feature extraction** | **Derive informative, non-redundant features** from existing ones | Smaller dataset → model of **equivalent accuracy more cheaply and quickly** |

#### D. Exploratory Data Analysis (EDA)

Done **in parallel**: **data analysis** to discover trends + **data visualization** (plotting trends).

#### Order and automation

- Activities are shown in logical order, but projects may **re-order or use a subset**.
- Some steps (e.g., identifying the data source) happen **once** and can be **manual**.
- Others are part of the **operational data pipeline**, work on **live data**, and **should be automated**.

### 4.1.1 Challenges in Data Preparation

- Need **knowledge** of the **application domain**, the **data and its properties**, and **data preparation techniques**.
- Difficulty getting **high-quality data from multiple sources**.
- Difficulty **automating** the pipeline and making production pipeline **scalable** with reasonable **performance efficiency** (e.g., time per data item).
- **Costs** of data preparation.
- **Insufficient priority** given to checking for **defects introduced into the pipeline** during preparation.
- Introduction of **sample bias** (see 2.4).

### 4.1.2 Hands-On Exercise (H2)

For raw data, perform the applicable data preparation steps to produce a dataset for a **supervised-learning classification model**. This is the first step of the ML model used in later exercises. Students get language-specific **libraries, ML frameworks, tools and a development environment**.

## 4.2 Training, Validation and Test Datasets

Three **equivalent** datasets (randomly selected from one initial dataset) are logically required:

| Dataset | Used for |

|---|---|
| **Training dataset** | **Training** the model |
| **Validation dataset** | **Evaluating and then tuning** the model |
| **Test dataset** (a.k.a. **holdout dataset**) | **Testing the tuned model** |

- If unlimited data were available, amounts would depend on the **algorithm** and **resources** (RAM, disk, compute, network bandwidth, time).
- In practice, **training and validation sets often come from one combined dataset**; the **test set is kept separate and never used in training**, so test results **truly reflect model quality**.
- **No optimal split ratio**; typical guidelines range from **60:20:20 to 80:10:10** (training:validation:test).
- Splitting is usually **random**, **unless the dataset is small** or the split risks **not being representative** of operational data.
- **Limited data?** Combine training + validation (keep test separate) and create **multiple split combinations** (e.g., 80% train / 20% validation), randomly assigned. Train/validate/tune on each split to create **multiple tuned models**; overall performance = **average across all runs**. Methods: **split-test, bootstrap, K-fold cross validation, leave-one-out cross validation**.

### 4.2.1 Hands-On Exercise (H2)

Split prepared data into training, validation and test sets; train and test a **supervised classification model**; **explain the difference between evaluating/tuning and testing** by comparing accuracy on the validation and test sets.

## 4.3 Dataset Quality Issues

| Quality aspect | Description |

|---|---|
| **Wrong data** | Captured incorrectly (e.g., **faulty sensor**) or entered incorrectly (e.g., **copy-paste errors**) |
| **Incomplete data** | **Missing values** (empty field, missing time interval). Causes: **security issues, hardware issues, human error** |
| **Mislabeled data** | Several reasons (see 4.5.2) |
| **Insufficient data** | Not enough for the algorithm to recognize patterns (minimum varies by algorithm) |
| **Data not pre-processed** | Should be **clean, consistently formatted, no unwanted outliers** (see 4.1) |
| **Obsolete data** | Should be **as current as possible** (e.g., financial data from years ago → inaccurate results) |
| **Unbalanced data** | From **inappropriate bias** (race, gender, ethnicity), **poor sensor placement** (e.g., facial recognition cameras at ceiling height), **variability in dataset availability**, **differing motivations of data suppliers** |
| **Unfair data** | Fairness is **subjective** but often identifiable. E.g., to support diversity data may be **positively biased towards minorities/disadvantaged groups**: may be considered **fair but not balanced** |
| **Duplicate data** | Repeated records **unduly influence** the model |
| **Irrelevant data** | May **adversely influence results** and **waste resources** |
| **Privacy issues** | Must respect **data privacy laws** (e.g., **GDPR** in the EU) |
| **Security issues** | **Fraudulent or misleading data deliberately inserted** into training data → inaccurate model |

## 4.4 Data Quality and Its Effect on the ML Model

Model quality is **highly dependent on dataset quality**. Poor data → **flawed models and flawed predictions**. Three defect categories:

| Category | Caused by | Example |

|---|---|---|
| **Reduced accuracy** | Data that is **wrong, incomplete, mislabeled, insufficient, obsolete, irrelevant, or not pre-processed** | House-price model trained with little/no data on **detached houses with conservatories** → inaccurate predictions for that type |
| **Biased model** | Data that is **incomplete, unbalanced, unfair, lacking diversity, or duplicated** | Disease-prediction data gathered from **one gender only** (bad unless the model is only used for that gender) |
| **Compromised model** | **Data privacy and security** restrictions/issues | Privacy issues create vulnerabilities so attackers can **reverse engineer** information from the model → **leakage of personal information** |

## 4.5 Data Labelling for Supervised Learning

- **Data labelling** = **enriching unlabeled (or poorly labeled) data by adding labels** so it suits supervised learning.
- **Resource-intensive**: on average **25%** of the time on ML projects.
- Simplest form: put images/text files into **folders by class** (e.g., positive vs negative product reviews).
- **Annotation** = labelling objects in images, e.g., drawing **rectangles** around them. More complex: **3D objects**, **bounding boxes around irregular objects**.
- Labelling and annotation are typically **tool-supported**.

### 4.5.1 Approaches to Data Labelling

| Approach | Description |

|---|---|
| **Internal** | Done by **developers, testers or a dedicated team** within the organization |
| **Outsourced** | Done by an **external specialist organization** |
| **Crowdsourced** | Done by a **large group of individuals**. Quality is hard to manage, so **several annotators label the same data** and a decision is made on the final label |
| **AI-Assisted** | AI tools **recognize/annotate or cluster** data; a **human confirms or supplements** (e.g., adjusts a bounding box) → **two-step process** |
| **Hybrid** | A **combination** (e.g., crowdsourcing managed by an external organization with **AI-based crowd-management tools**) |

A **pre-labeled dataset** (e.g., public datasets from **Kaggle**) can be reused to avoid labelling altogether.

### 4.5.2 Mislabeled Data – Reasons

Supervised learning **assumes correct labels**, but it is rare for every item to be correct. Causes:

1. **Random errors** (e.g., pressing the wrong button)
2. **Systemic errors** (wrong instructions or poor training of labelers)
3. **Deliberate errors** by **malicious annotators**
4. **Translation errors** (correct label in one language mislabeled in another)
5. **Subjective judgements** where the choice is open to interpretation → **conflicting labels**
6. **Lack of domain knowledge**
7. **Complex classification tasks** produce more errors
8. **Defects in labelling tools**
9. **ML-based labelling is probabilistic** → some incorrect labels
