# ISTQB CT-AI Mock Quiz: Set 3 (Questions 1-40)

These are original practice questions based on the CT-AI syllabus topics. They are not actual exam questions. The correct answer is in **bold**.

---

**1. Which dataset aspect refers to some feature values or labels being absent?**

- a) Overfitted data
- b) Biased data
- c) **Incomplete data**
- d) Duplicated model

**2. Which activity handles missing values, outliers and duplicates?**

- a) Hyperparameter tuning
- b) **Data pre-processing (cleaning)**
- c) Test oracle design
- d) Model deployment

**3. Feature engineering involves:**

- a) Compiling the code
- b) Writing user manuals
- c) Selecting test tools
- d) **Selecting or creating features that improve model performance**

**4. Normalization/standardization of features is done to:**

- a) **Bring features to comparable scales**
- b) Encrypt features
- c) Add labels
- d) Delete features

**5. Which technique addresses class imbalance by duplicating minority-class samples?**

- a) Cross-compilation
- b) Undersampling the minority
- c) Feature deletion
- d) **Oversampling**

**6. SMOTE is used to:**

- a) **Create synthetic minority-class samples**
- b) Encrypt datasets
- c) Delete majority-class data
- d) Label unlabeled data

**7. A dataset with 99% negative and 1% positive samples is:**

- a) Augmented
- b) **Imbalanced**
- c) Normalized
- d) Balanced

**8. Which data-quality issue arises when test data is not independent from training data?**

- a) Concept drift
- b) **Contamination/leakage**
- c) Hardware failure
- d) Missing values

**9. Which is a common way to label data?**

- a) Code review
- b) Compiler directives
- c) **Manual annotation by humans**
- d) Load balancing

**10. Crowdsourced labeling often suffers from:**

- a) Perfect consistency
- b) **Inconsistent label quality between annotators**
- c) No cost
- d) No need for review

**11. Inter-annotator agreement is used to:**

- a) **Assess consistency of labeling among annotators**
- b) Measure CPU load
- c) Measure code coverage
- d) Choose a framework

**12. Which of the following is a possible cause of bias in training data?**

- a) **Underrepresentation of a group**
- b) Writing comments
- c) Using a GPU
- d) Using version control

**13. Which activity is part of data acquisition?**

- a) **Collecting data from sources such as sensors, databases or public datasets**
- b) Retiring the model
- c) Tuning the learning rate
- d) Evaluating F1

**14. Which is an example of "irrelevant data" problem?**

- a) Too many testers
- b) Slow network
- c) Missing labels
- d) **Features unrelated to the prediction target**

**15. Why is it important to review the dataset with domain experts?**

- a) To speed up compilation
- b) To avoid using a test set
- c) To remove the need for validation
- d) **To detect unrepresentative or wrongly labeled data**

**16. Dataset versioning is important because:**

- a) It removes bias automatically
- b) **Model results depend on exact data used for training and testing**
- c) It replaces source code control
- d) Data never changes

**17. Exploratory data analysis (EDA) helps testers to:**

- a) **Understand data distributions and spot anomalies**
- b) Replace test cases
- c) Compile code
- d) Deploy models

**18. Which statement about test data for ML is TRUE?**

- a) It must have no labels
- b) It should be tiny and random always
- c) It can be the same as training data
- d) **It must represent expected real-world usage**

**19. A confusion matrix shows:**

- a) The code structure
- b) The hyperparameters
- c) The neurons per layer
- d) **Counts of TP, FP, TN and FN**

**20. If TP=40, FP=10, precision is:**

- a) **0.80**
- b) 0.40
- c) 0.25
- d) 0.50

**21. If TP=30, FN=10, recall is:**

- a) 0.30
- b) 0.25
- c) **0.75**
- d) 0.33

**22. If TP=50, TN=30, FP=10, FN=10, accuracy is:**

- a) 0.60
- b) **0.80**
- c) 0.50
- d) 0.90

**23. Specificity is calculated as:**

- a) TP / (TP + FP)
- b) **TN / (TN + FP)**
- c) TP / (TP + FN)
- d) FN / (TP + FN)

**24. The false positive rate equals:**

- a) TP / (TP + FN)
- b) TN / (TN + FP)
- c) **FP / (FP + TN)**
- d) FN / (FN + TP)

**25. A high-precision, low-recall classifier:**

- a) Has perfect accuracy
- b) Has no true positives
- c) **Makes few false positives but misses many real positives**
- d) Makes many false positives

**26. For a spam filter where flagging legitimate email is very costly, prioritize:**

- a) **Precision**
- b) Data size
- c) Recall
- d) Training speed

**27. The ROC curve plots:**

- a) **True positive rate against false positive rate**
- b) Neurons against layers
- c) Accuracy against time
- d) Precision against loss

**28. AUC (area under ROC) closer to 1 indicates:**

- a) Worse model
- b) Data leakage only
- c) Underfitting only
- d) **Better discrimination between classes**

**29. Mean absolute error (MAE) is:**

- a) The harmonic mean of precision and recall
- b) The ratio of TP to FP
- c) **The average of absolute differences between predictions and actual values**
- d) A clustering metric only

**30. R-squared (R²) indicates:**

- a) The recall
- b) The number of clusters
- c) **How much variance of the target the regression model explains**
- d) The activation value

**31. Which metric is appropriate for evaluating a k-means clustering without labels?**

- a) Precision
- b) F1-score
- c) **Silhouette coefficient**
- d) Recall

**32. Which is a limitation of relying on a single metric?**

- a) It is always sufficient
- b) **It may hide weaknesses in other aspects of performance**
- c) It is always unbiased
- d) It speeds up testing

**33. Benchmark suites for AI are used to:**

- a) Replace all testing
- b) **Compare model performance on standard datasets and tasks**
- c) Create models
- d) Encrypt data

**34. Why should ML performance be measured on data the model has not seen?**

- a) To increase training accuracy
- b) To avoid labeling
- c) **To estimate generalization to real-world data**
- d) To reduce hyperparameters

**35. Which statement about 100% training accuracy is TRUE?**

- a) **It may indicate overfitting**
- b) It means no bias
- c) It guarantees good test performance
- d) It always means a perfect model

**36. An F1-score of 1.0 means:**

- a) No predictions made
- b) **Precision and recall are both perfect**
- c) Only recall is perfect
- d) Accuracy is zero

**37. For multi-class problems, a confusion matrix is:**

- a) Not possible
- b) Always 2×2
- c) **Extended to N×N classes**
- d) Replaced by MSE

**38. Which metric combination is typically reported for a binary classifier?**

- a) Silhouette only
- b) Neuron coverage only
- c) MSE and R² only
- d) **Precision, recall, F1, accuracy**

**39. A model has accuracy 95% on an imbalanced dataset with 95% majority class. What may be concluded?**

- a) The model has no false negatives
- b) The model is excellent
- c) The model is underfitting
- d) **The model may be no better than always predicting the majority class**

**40. Acceptance of an ML model should consider:**

- a) Only code size
- b) Only the developer's opinion
- c) Only training accuracy
- d) **Business-driven thresholds for relevant metrics**

---

## Answer Key (Set 3)

1-c, 2-b, 3-d, 4-a, 5-d, 6-a, 7-b, 8-b, 9-c, 10-b, 11-a, 12-a, 13-a, 14-d, 15-d, 16-b, 17-a, 18-d, 19-d, 20-a, 21-c, 22-b, 23-b, 24-c, 25-c, 26-a, 27-a, 28-d, 29-c, 30-c, 31-c, 32-b, 33-b, 34-c, 35-a, 36-b, 37-c, 38-d, 39-d, 40-d
