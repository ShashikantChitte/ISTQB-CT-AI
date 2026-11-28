# Quiz 5 – ML Functional Performance Metrics

**68 multiple-choice questions.** The correct answer is highlighted in **bold**.

---

**Q1. A confusion matrix always generates values for which four situations?**

- A. **TP, TN, FP and FN** ✅
- B. Precision, recall, F1 and AUC
- C. TP, TN, AUC and MSE
- D. Train, test, tune and deploy

**Q2. A True Positive (TP) is when the model predicts:**

- A. Negative and the actual value is negative
- B. **Positive and the actual value is positive** ✅
- C. Positive and the actual value is negative
- D. Negative and the actual value is positive

**Q3. A False Positive (FP) is when the model predicts:**

- A. Positive and actual is positive
- B. Negative but the actual value is positive
- C. **Positive but the actual value is negative** ✅
- D. Negative and actual is negative

**Q4. A False Negative (FN) is when the model predicts:**

- A. Positive but actual is negative
- B. Negative and actual is negative
- C. **Negative but the actual value is positive** ✅
- D. Positive and actual is positive

**Q5. Which formula is accuracy?**

- A. TP / (TP + FN)
- B. FP / (TN + FP)
- C. TP / (TP + FP)
- D. **(TP + TN) / (TP + TN + FP + FN)** ✅

**Q6. Which formula is precision?**

- A. FP / (TN + FP)
- B. **TP / (TP + FP)** ✅
- C. TP / (TP + FN)
- D. (TP + TN) / total

**Q7. Which formula is recall?**

- A. TP / (TP + FP)
- B. TN / (TN + FP)
- C. **TP / (TP + FN)** ✅
- D. (TP + TN) / total

**Q8. Another name for recall is:**

- A. Specificity
- B. **Sensitivity** ✅
- C. Accuracy
- D. Precision

**Q9. F1-score is the:**

- A. Sum of TP and TN
- B. Arithmetic mean of accuracy and recall
- C. **Harmonic mean of precision and recall** ✅
- D. Ratio of FP to FN

**Q10. F1-score has a value between:**

- A. -1 and +1
- B. **Zero and one** ✅
- C. One and ten
- D. Zero and 100 only

**Q11. A low F1-score suggests the model is:**

- A. **Poor at detecting positives** ✅
- B. Excellent overall
- C. Perfectly balanced
- D. Free of false data

**Q12. Precision measures:**

- A. **How sure one can be about positive predictions** ✅
- B. The area under the ROC curve
- C. How sure one can be about not missing positives
- D. The percentage of all correct classifications

**Q13. Recall measures:**

- A. **How sure one can be about not missing any positives** ✅
- B. The harmonic mean
- C. How sure one can be about positive predictions
- D. The cluster separation

**Q14. Given TP=40, FP=10, FN=20, TN=30, what is the accuracy?**

- A. 80%
- B. **70%** ✅
- C. 50%
- D. 60%

**Q15. Given TP=40, FP=10, FN=20, TN=30, what is the precision?**

- A. 50%
- B. 66.7%
- C. 70%
- D. **80%** ✅

**Q16. Given TP=40, FP=10, FN=20, TN=30, what is the recall (approx.)?**

- A. **66.7%** ✅
- B. 80%
- C. 75%
- D. 70%

**Q17. Given TP=50, FP=0, FN=50, TN=0, what is the recall?**

- A. **50%** ✅
- B. 75%
- C. 0%
- D. 100%

**Q18. Given TP=90, TN=0, FP=5, FN=5, what is the accuracy?**

- A. 100%
- B. 50%
- C. **90%** ✅
- D. 95%

**Q19. Given TP=30, FP=30, FN=0, TN=40, what is the precision?**

- A. 100%
- B. 30%
- C. **50%** ✅
- D. 70%

**Q20. Given TP=30, FP=30, FN=0, TN=40, what is the recall?**

- A. 30%
- B. 70%
- C. **100%** ✅
- D. 50%

**Q21. Given TP=20, FP=5, FN=5, TN=70, what is the accuracy?**

- A. 75%
- B. 80%
- C. 95%
- D. **90%** ✅

**Q22. Given TP=20, FP=5, FN=5, TN=70, precision equals:**

- A. 20%
- B. 90%
- C. **80%** ✅
- D. 25%

**Q23. If precision = recall = 0.8, F1-score equals:**

- A. 0.4
- B. 1.6
- C. **0.8** ✅
- D. 0.64

**Q24. If precision = 1.0 and recall = 0, the F1-score is:**

- A. **0** ✅
- B. 0.5
- C. Undefined and equal to 1
- D. 1

**Q25. The ROC curve plots:**

- A. **True positive rate against false positive rate** ✅
- B. MSE against R-squared
- C. Precision against accuracy
- D. Recall against F1

**Q26. On the ROC curve, which axis is the TPR?**

- A. Neither axis
- B. The z axis
- C. The x axis
- D. **The y axis** ✅

**Q27. False positive rate (FPR) equals:**

- A. FP / (TP + FP)
- B. FN / (TP + FN)
- C. **FP / (TN + FP)** ✅
- D. TP / (TP + FN)

**Q28. The true positive rate (TPR) is also known as:**

- A. FPR
- B. **Recall** ✅
- C. Precision
- D. Accuracy

**Q29. The ROC method was originally developed for:**

- A. Spam filters
- B. **Military radars** ✅
- C. Search engines
- D. Medical imaging

**Q30. The ROC curve illustrates a binary classifier's ability as its:**

- A. Number of epochs varies
- B. Training time varies
- C. **Discrimination threshold is varied** ✅
- D. Cluster count varies

**Q31. AUC represents:**

- A. The total of FP and FN
- B. Average squared error
- C. Cluster closeness
- D. **The degree of separability of a classifier** ✅

**Q32. A higher AUC means:**

- A. More clusters
- B. Worse predictions
- C. **Better predictions by the model** ✅
- D. More overfitting

**Q33. MSE is used for:**

- A. Classification
- B. Clustering
- C. Reinforcement learning
- D. **Supervised regression** ✅

**Q34. MSE is:**

- A. **The average of squared differences between actual and predicted values** ✅
- B. The area under the ROC curve
- C. The silhouette distance
- D. The harmonic mean of precision and recall

**Q35. An MSE value closer to zero suggests:**

- A. A worse regression model
- B. More false positives
- C. A clustering failure
- D. **A better regression model** ✅

**Q36. Why does MSE square the differences?**

- A. **So positive and negative errors do not cancel each other out** ✅
- B. To speed up training
- C. To make the values negative
- D. To normalize data

**Q37. R-squared is also known as:**

- A. **The coefficient of determination** ✅
- B. The silhouette score
- C. The harmonic mean
- D. The discrimination threshold

**Q38. R-squared measures:**

- A. **How well the regression model fits the dependent variables** ✅
- B. Training time
- C. Classifier threshold
- D. Cluster separation

**Q39. Intra-cluster metrics measure:**

- A. Training speed
- B. Classifier accuracy
- C. **Similarity of data points within a cluster** ✅
- D. Similarity of data points in different clusters

**Q40. Inter-cluster metrics measure:**

- A. Recall
- B. **Similarity of data points in different clusters** ✅
- C. Regression error
- D. Similarity within a cluster

**Q41. The silhouette coefficient ranges between:**

- A. -100 and 100
- B. **-1 and +1** ✅
- C. 0 and 1
- D. 0 and 100

**Q42. A silhouette score of +1 means:**

- A. No clusters exist
- B. Clusters are wrongly assigned
- C. Random clustering
- D. **Clusters are well-separated** ✅

**Q43. A silhouette score of zero implies:**

- A. Perfect accuracy
- B. Wrongly assigned clusters
- C. **Random clustering** ✅
- D. Well-separated clusters

**Q44. A silhouette score of -1 means:**

- A. **Clusters are wrongly assigned** ✅
- B. Perfect clustering
- C. Clusters are well-separated
- D. Random clustering

**Q45. Which metric is used for unsupervised clustering?**

- A. F1-score
- B. **Silhouette coefficient** ✅
- C. MSE
- D. AUC

**Q46. ML functional performance metrics do NOT measure:**

- A. **Non-functional characteristics such as performance efficiency** ✅
- B. Precision
- C. Accuracy
- D. Recall

**Q47. The standard that defines non-functional quality characteristics mentioned in this chapter is:**

- A. ISO 26262
- B. GDPR
- C. ISO/PAS 21448
- D. **ISO 25010** ✅

**Q48. Why does the syllabus add 'ML functional' to 'performance metrics'?**

- A. **To avoid confusion with performance efficiency metrics** ✅
- B. To make metrics more accurate
- C. To replace accuracy
- D. To refer only to hardware

**Q49. Supervised ML metrics depend on:**

- A. The GPU used
- B. The SLA
- C. The programming language
- D. **Correct labelling of data** ✅

**Q50. A limitation of metrics is that the measurement data may be:**

- A. Too fast
- B. **Not representative, e.g., biased** ✅
- C. Too clean always
- D. Always perfect

**Q51. ML functional performance metrics apply only to:**

- A. The data pipeline only
- B. The whole system
- C. **The ML model, not other components such as the data pipeline** ✅
- D. The GUI only

**Q52. Most ML functional performance metrics can only be measured:**

- A. **With tool support** ✅
- B. Without any data
- C. Manually by hand
- D. Only by users

**Q53. To minimize false positives, which metric should be high?**

- A. **Precision** ✅
- B. Recall
- C. R-squared
- D. MSE

**Q54. To minimize false negatives, which metric should be high?**

- A. Silhouette
- B. MSE
- C. Precision
- D. **Recall** ✅

**Q55. Accuracy is likely a good metric when:**

- A. FN costs are far higher than FP costs
- B. Classes are heavily imbalanced
- C. One class dominates
- D. **Datasets are symmetric and FP and FN costs are similar** ✅

**Q56. When one class dominates, which metric should be considered instead of accuracy?**

- A. R-squared
- B. **F1-score** ✅
- C. MSE
- D. Silhouette

**Q57. For a spam filter where spam is positive, which metric is most important?**

- A. **Precision** ✅
- B. Recall
- C. Silhouette
- D. MSE

**Q58. For cancer detection, which metric is most critical?**

- A. Precision
- B. **Recall** ✅
- C. Accuracy only
- D. MSE

**Q59. Precision alone is unlikely to be a good choice when:**

- A. The data is small
- B. **A very large percentage of cases are positive** ✅
- C. The model is a regression
- D. Cases are rare

**Q60. F1-score is most useful when:**

- A. **Classes are imbalanced and precision and recall are of similar importance** ✅
- B. The problem is regression
- C. Only recall matters
- D. Only precision matters

**Q61. For a self-driving car that must never miss a pedestrian (pedestrian = positive), choose:**

- A. High precision only
- B. Low recall
- C. **High recall** ✅
- D. High MSE

**Q62. Which metrics suit a regression model?**

- A. **MSE and R-squared** ✅
- B. AUC and ROC
- C. Precision and recall
- D. Silhouette and intra-cluster

**Q63. ML benchmark suites are used to:**

- A. Label data
- B. **Provide objective comparisons of hardware, frameworks and cloud platforms for ML** ✅
- C. Define SLAs
- D. Replace test data

**Q64. Benchmark suites can measure:**

- A. Only GDPR compliance
- B. Only model size
- C. Only labelling cost
- D. **Training times and inference times** ✅

**Q65. MLCommons was formed in 2020 and was previously named:**

- A. **ML Perf** ✅
- B. MLMark
- C. TensorFuzz
- D. DAWNBench

**Q66. DAWNBench comes from:**

- A. Google
- B. **Stanford University** ✅
- C. Amazon
- D. MIT

**Q67. MLMark measures:**

- A. Bias
- B. Data labelling quality
- C. **Performance and accuracy of embedded inference** ✅
- D. Cloud training only

**Q68. MLMark was created by:**

- A. **The Embedded Microprocessor Benchmark Consortium** ✅
- B. IEEE
- C. Google
- D. Stanford University
