# ISTQB CT-AI Mock Quiz: Set 7 (Questions 1-40)

These are original practice questions based on the CT-AI syllabus topics. They are not actual exam questions. The correct answer is in **bold**.

---

**1. Which dataset split is used for early stopping and model selection?**

- a) Test set
- b) Production data
- c) **Validation set**
- d) Unlabeled data

**2. Typical split ratios for training/validation/test are:**

- a) **e.g., 70/15/15 or 80/10/10**
- b) 50/0/50 always
- c) 0/100/0
- d) 100/0/0

**3. Stratified sampling ensures:**

- a) Random class removal
- b) No labels
- c) Only majority classes
- d) **Class proportions are preserved in each split**

**4. K-fold cross-validation with k=5 means:**

- a) **Data split into 5 parts, each used once as validation**
- b) Five models are merged
- c) Five epochs only
- d) Five labels used

**5. Which risk arises if the test set is used repeatedly to tune the model?**

- a) No risk
- b) Better generalization always
- c) Underfitting
- d) **Overfitting to the test set**

**6. Which of these indicates a data-quality problem?**

- a) Using version control
- b) Writing logs
- c) Using GPUs
- d) **Duplicate records inflating performance**

**7. Outliers in training data can:**

- a) Always help
- b) **Distort model training**
- c) Remove bias
- d) Never matter

**8. Noise in labels causes:**

- a) No issues
- b) **Reduced accuracy and unreliable evaluation**
- c) Faster training only
- d) Perfect model

**9. Data pipelines should be tested because:**

- a) **Defects in them corrupt training and production data**
- b) They have no inputs
- c) They never fail
- d) They are not code

**10. Which testing aspect is specific to data pipelines?**

- a) Audio levels
- b) Button color
- c) **Schema and distribution validation**
- d) Print layout

**11. Training-serving skew means:**

- a) **Data in production differs from data used in training**
- b) Server is skewed physically
- c) Model has no skew
- d) Training is slower than serving

**12. Feature drift is detected by:**

- a) **Statistical comparison of feature distributions over time**
- b) Reading licenses
- c) Reviewing UI
- d) Counting code lines

**13. Which statistical test may compare two distributions for drift?**

- a) **Kolmogorov–Smirnov test**
- b) Mutation score
- c) MC/DC
- d) Neuron coverage

**14. Label drift (prior probability shift) means:**

- a) Labels become colored
- b) The model uses fewer labels
- c) **The proportion of classes changes over time**
- d) Labels are deleted

**15. Which scenario shows concept drift?**

- a) UI redesign
- b) Server reboots
- c) Typo in docs
- d) **Fraud patterns evolve and the model's accuracy declines**

**16. Retraining frequency should depend on:**

- a) **Rate of drift and business risk**
- b) Programmer preference only
- c) Weather
- d) Random chance

**17. Which is a typical response to detected drift?**

- a) Ignore it
- b) Delete monitoring
- c) **Retrain or update the model with fresh data**
- d) Disable alerts

**18. A champion/challenger approach compares:**

- a) **Current production model with a new candidate model**
- b) Two documents
- c) Two testers
- d) Two datasets with no model

**19. Shadow deployment means:**

- a) Model runs offline only
- b) Model is deleted
- c) Model is hidden from developers
- d) **New model receives live data but its outputs are not used for decisions**

**20. Canary release exposes the new model to:**

- a) No users
- b) Only developers
- c) All users at once
- d) **A small subset of users first**

**21. Which test checks that a model update didn't degrade previously correct behavior?**

- a) Alpha testing
- b) Usability testing
- c) **Regression testing**
- d) Installation testing

**22. Maintaining a "golden dataset" helps to:**

- a) Increase bias
- b) **Provide a stable baseline for regression tests**
- c) Replace training data
- d) Avoid validation

**23. Test-set size should be:**

- a) Unlabeled
- b) **Large enough for statistically meaningful results**
- c) As small as possible
- d) Equal to one sample

**24. Confidence intervals on metrics help to:**

- a) Remove data
- b) **Express uncertainty of the performance estimate**
- c) Replace metrics
- d) Increase accuracy

**25. A model's calibration measures:**

- a) **How well predicted probabilities match actual frequencies**
- b) Training speed
- c) Layer count
- d) Code size

**26. Threshold selection in binary classifiers affects:**

- a) The number of epochs only
- b) The data schema
- c) The hardware
- d) **The precision/recall tradeoff**

**27. Lowering the classification threshold typically:**

- a) Removes false negatives completely
- b) **Increases recall and decreases precision**
- c) Increases precision and decreases recall
- d) Has no effect

**28. Raising the classification threshold typically:**

- a) Removes bias
- b) Increases recall always
- c) **Increases precision and may decrease recall**
- d) Has no effect

**29. Mean squared error penalizes large errors:**

- a) Not at all
- b) Less than MAE
- c) **More than mean absolute error**
- d) Equally always

**30. Root mean squared error (RMSE) is:**

- a) A clustering metric
- b) **The square root of MSE**
- c) The ratio of TP to FP
- d) The square of MAE

**31. Which is a typical regression test oracle problem?**

- a) Output is boolean always
- b) **Exact expected numeric values are unknown, only tolerances**
- c) Expected value is always known
- d) No numbers are involved

**32. Tolerance-based assertions are useful because:**

- a) **ML outputs vary slightly between runs**
- b) Models are exact
- c) They avoid tests
- d) Outputs never vary

**33. Statistical testing of ML outputs may use:**

- a) Only visual inspection
- b) Only compiler warnings
- c) Only code coverage
- d) **Hypothesis tests on metric differences**

**34. Human evaluation is needed for:**

- a) Loading data
- b) **Subjective outputs like generated text quality**
- c) Compiling
- d) Counting rows

**35. Inter-rater reliability measure example:**

- a) MSE
- b) F1
- c) **Cohen's kappa**
- d) Neuron coverage

**36. Which describes data poisoning's goal?**

- a) Reduce data size
- b) **Cause incorrect predictions or backdoors**
- c) Speed training
- d) Improve accuracy

**37. A backdoor attack in ML:**

- a) Improves fairness
- b) Needs physical access only
- c) Deletes the model
- d) **Model behaves normally except when a hidden trigger is present**

**38. Model inversion attacks aim to:**

- a) Improve accuracy
- b) Compress models
- c) Label data
- d) **Reconstruct training data from the model**

**39. Membership inference attacks determine:**

- a) The number of layers
- b) The GPU type
- c) **Whether a specific record was in the training set**
- d) The loss value

**40. For imbalanced datasets, which metrics are generally more informative than accuracy?**

- a) Training time
- b) Accuracy alone
- c) **Precision, recall, F1 or PR-AUC**
- d) Number of epochs

---

## Answer Key (Set 7)

1-c, 2-a, 3-d, 4-a, 5-d, 6-d, 7-b, 8-b, 9-a, 10-c, 11-a, 12-a, 13-a, 14-c, 15-d, 16-a, 17-c, 18-a, 19-d, 20-d, 21-c, 22-b, 23-b, 24-b, 25-a, 26-d, 27-b, 28-c, 29-c, 30-b, 31-b, 32-a, 33-d, 34-b, 35-c, 36-b, 37-d, 38-d, 39-c, 40-c
