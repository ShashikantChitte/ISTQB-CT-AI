# Quiz 4 – ML – Data

**65 multiple-choice questions.** The correct answer is highlighted in **bold**.

---

**Q1. On average, data preparation uses what share of ML workflow effort?**

- A. 17%
- B. 25%
- C. **43%** ✅
- D. 60%

**Q2. On average, model selection and building uses what share of ML workflow effort?**

- A. 25%
- B. **17%** ✅
- C. 50%
- D. 43%

**Q3. The data pipeline:**

- A. **Takes raw data and outputs data usable for both training and prediction** ✅
- B. Only labels data
- C. Only deploys models
- D. Only trains models

**Q4. Which are the main data preparation activities?**

- A. Training, validation and testing
- B. Labelling, tuning and deployment
- C. Deploy, use and monitor
- D. **Data acquisition, data pre-processing and feature engineering** ✅

**Q5. Identifying the need for radar, video and LiDAR data for a self-driving car is part of:**

- A. Gathering
- B. Cleaning
- C. Augmentation
- D. **Identification** ✅

**Q6. Identifying the IMF as a source of financial data is part of:**

- A. Sampling
- B. Transformation
- C. **Gathering** ✅
- D. Identification

**Q7. Which is NOT a form of acquired data listed in the syllabus?**

- A. **Source code** ✅
- B. Audio
- C. Time-series
- D. Geospatial

**Q8. Data imputation is used to:**

- A. Add labels
- B. Remove duplicate rows
- C. Split data into datasets
- D. **Replace missing values with estimated values such as mean, median or mode** ✅

**Q9. Cleaning may include:**

- A. Selecting a framework
- B. Deploying the model
- C. Creating new features
- D. **Removing or anonymizing personal information** ✅

**Q10. Converting categorical data into numerical data is an example of:**

- A. Sampling
- B. **Transformation** ✅
- C. Labelling
- D. Augmentation

**Q11. Standardization rescales data to have:**

- A. Duplicates removed
- B. Only integer values
- C. **A mean of zero and a standard deviation of one** ✅
- D. A range between zero and one

**Q12. Normalization ensures data has:**

- A. No missing values
- B. **A range between zero and one** ✅
- C. A mean of zero and deviation of one
- D. No outliers

**Q13. Augmentation is used to:**

- A. **Increase the number of samples in a dataset** ✅
- B. Label data
- C. Remove features
- D. Reduce the number of samples

**Q14. Augmentation can also help:**

- A. **Provide robustness against adversarial attacks by including adversarial examples** ✅
- B. Speed up deployment
- C. Remove privacy risks
- D. Reduce label errors

**Q15. Sampling is typically done to:**

- A. Increase the dataset size
- B. Remove all outliers
- C. **Reduce the cost and time needed to create the ML model** ✅
- D. Add new features

**Q16. All pre-processing carries the risk of:**

- A. Making models faster always
- B. Removing all bias
- C. **Changing useful valid data or adding invalid data** ✅
- D. Guaranteeing accuracy

**Q17. A feature is:**

- A. A model hyperparameter
- B. A label
- C. **An attribute or property reflected in the data** ✅
- D. A test case

**Q18. Feature selection can:**

- A. Cause underfitting always
- B. Remove the need for data
- C. Increase training time
- D. **Reduce training times, prevent overfitting and increase accuracy** ✅

**Q19. Feature extraction involves:**

- A. Removing duplicate records
- B. **Deriving informative, non-redundant features from existing features** ✅
- C. Splitting datasets
- D. Labelling images

**Q20. Feature extraction typically results in a dataset that is:**

- A. Less accurate always
- B. Larger
- C. **Smaller, allowing an equally accurate model more cheaply** ✅
- D. Unlabeled

**Q21. Exploratory data analysis (EDA) involves:**

- A. **Discovering trends in data and visualizing them** ✅
- B. Deploying the model
- C. Writing SLAs
- D. Labelling data

**Q22. Which data preparation steps should be automated?**

- A. All one-off manual tasks
- B. **Those that are part of the operational pipeline and work on live data** ✅
- C. Identification of the data source
- D. None of them

**Q23. Which step may be done once and manually?**

- A. Live transformation
- B. **Identification of the data source** ✅
- C. Cleaning of live data
- D. Live feature extraction

**Q24. Which is a challenge in data preparation?**

- A. **Getting high-quality data from multiple sources** ✅
- B. Overly clear requirements
- C. Having too little hardware only
- D. Too few features always

**Q25. Another challenge in data preparation is:**

- A. Excess documentation
- B. **Not giving sufficient priority to checking for defects introduced in the pipeline** ✅
- C. No data
- D. Too much testing

**Q26. Which bias risk exists during data preparation?**

- A. **Sample bias** ✅
- B. Algorithmic bias only
- C. Side effects
- D. Reward hacking

**Q27. Which datasets are logically required to develop an ML model?**

- A. Training and production only
- B. **Training, validation and test datasets** ✅
- C. Validation and production only
- D. Test and label datasets

**Q28. The validation dataset is used for:**

- A. Final deployment only
- B. Training the model
- C. Labelling
- D. **Evaluating and then tuning the model** ✅

**Q29. The test dataset is also known as the:**

- A. Validation dataset
- B. Training dataset
- C. Production dataset
- D. **Holdout dataset** ✅

**Q30. The test dataset is used for:**

- A. **Testing the tuned model** ✅
- B. Training
- C. Tuning
- D. Feature selection

**Q31. Why is the test dataset kept separate and not used during training?**

- A. **So test results give a true reflection of model quality** ✅
- B. To save disk space
- C. To increase overfitting
- D. To speed up training

**Q32. Typical split ratios (training:validation:test) range from:**

- A. 50:50:0 to 90:5:5
- B. **60:20:20 to 80:10:10** ✅
- C. 30:30:40 to 40:30:30
- D. 10:10:80 to 20:20:60

**Q33. Is there an optimal ratio for splitting the datasets?**

- A. Yes, always 90:5:5
- B. Yes, always 70:20:10
- C. Yes, always 50:25:25
- D. **No optimal ratio exists** ✅

**Q34. Random splitting may NOT be appropriate when:**

- A. The data is numeric
- B. **The dataset is small or the splits may not be representative** ✅
- C. The algorithm is fast
- D. The dataset is large

**Q35. With limited data, one approach is to:**

- A. **Combine training and validation sets and create multiple split combinations** ✅
- B. Use only one split
- C. Skip evaluation
- D. Use the test set for training

**Q36. With multiple split combinations, overall model performance is:**

- A. The best run only
- B. **The average across all runs** ✅
- C. The worst run only
- D. The first run only

**Q37. Which is a method for creating multiple split combinations?**

- A. A/B testing
- B. Boundary value analysis
- C. Pairwise testing
- D. **K-fold cross validation** ✅

**Q38. Which is also a method for multiple split combinations?**

- A. Back-to-back testing
- B. **Leave-one-out cross validation** ✅
- C. Metamorphic testing
- D. Random forest

**Q39. Wrong data may result from:**

- A. Too many records
- B. Excess labels
- C. Cloud hosting
- D. **A faulty sensor or copy-paste errors** ✅

**Q40. Incomplete data can be caused by:**

- A. Duplicate records
- B. **Security issues, hardware issues and human error** ✅
- C. Over-labelling
- D. Too many features

**Q41. Obsolete data refers to data that:**

- A. **Is not as current as possible** ✅
- B. Is unlabeled
- C. Is encrypted
- D. Is duplicated

**Q42. Unbalanced data may result from:**

- A. Duplicated algorithms
- B. Too many epochs
- C. **Inappropriate bias or poor sensor placement** ✅
- D. High accuracy

**Q43. An example of poor sensor placement causing unbalanced data is:**

- A. **Facial recognition cameras placed at ceiling height** ✅
- B. Cameras in a lab
- C. Cameras with wide lenses
- D. Cameras with encryption

**Q44. Data positively biased toward minorities to support diversity may be:**

- A. Always wrong
- B. **Fair but not balanced** ✅
- C. Always duplicated
- D. Balanced but unfair

**Q45. Duplicate data can:**

- A. Improve fairness
- B. **Unduly influence the resultant ML model** ✅
- C. Remove noise
- D. Reduce all bias

**Q46. Irrelevant data can:**

- A. Be ignored safely
- B. Always improve accuracy
- C. Fix mislabeled data
- D. **Adversely influence results and waste resources** ✅

**Q47. Fraudulent data deliberately inserted into training data is a:**

- A. Duplicate issue
- B. Pre-processing issue
- C. **Security issue** ✅
- D. Privacy issue

**Q48. Which law is cited for data privacy in the EU?**

- A. ISO 26262
- B. SOTIF
- C. **GDPR** ✅
- D. OECD AI principles

**Q49. Which defect category is caused by wrong, mislabeled, obsolete or irrelevant data?**

- A. Evolved model
- B. Compromised model
- C. **Reduced accuracy** ✅
- D. Biased model

**Q50. Which defect category is caused by incomplete, unbalanced, unfair or duplicated data?**

- A. Underfit model
- B. **Biased model** ✅
- C. Reduced accuracy
- D. Compromised model

**Q51. Which defect category is caused by data privacy and security restrictions?**

- A. Biased model
- B. Reduced accuracy
- C. **Compromised model** ✅
- D. Overfit model

**Q52. Privacy issues in data can lead to:**

- A. **Attackers reverse engineering information from the model** ✅
- B. More labels
- C. Better accuracy
- D. Faster training

**Q53. Data labelling is:**

- A. Scaling data
- B. Removing labels
- C. Splitting data
- D. **Enriching unlabeled or poorly labeled data by adding labels** ✅

**Q54. Data labelling uses on average what share of time in ML projects?**

- A. 43%
- B. **25%** ✅
- C. 10%
- D. 17%

**Q55. Drawing rectangles around objects in images is known as:**

- A. Imputation
- B. **Annotation** ✅
- C. Augmentation
- D. Sampling

**Q56. Labelling performed by developers or testers within the organization is:**

- A. Crowdsourced labelling
- B. Hybrid labelling
- C. **Internal labelling** ✅
- D. Outsourced labelling

**Q57. Labelling by an external specialist organization is:**

- A. Crowdsourced
- B. **Outsourced** ✅
- C. Internal
- D. AI-assisted

**Q58. Crowdsourced labelling often asks:**

- A. One annotator only
- B. **Several annotators to label the same data, then decides the final label** ✅
- C. No annotators
- D. The AI to decide alone

**Q59. AI-assisted labelling is a:**

- A. Process without tools
- B. Process without humans
- C. Fully automatic process
- D. **Two-step process in which a human confirms or supplements AI annotation** ✅

**Q60. Reusing a pre-labeled dataset from sources like Kaggle can:**

- A. Increase labelling effort
- B. Guarantee correct labels
- C. Remove the need for testing
- D. **Avoid the need for data labelling altogether** ✅

**Q61. Pressing the wrong button when labelling is a:**

- A. Translation error
- B. Deliberate error
- C. Systemic error
- D. **Random error** ✅

**Q62. Wrong instructions given to labelers cause:**

- A. Random errors
- B. Deliberate errors
- C. Translation errors
- D. **Systemic errors** ✅

**Q63. Malicious annotators cause:**

- A. **Deliberate errors** ✅
- B. Random errors
- C. Systemic errors
- D. Translation errors

**Q64. Conflicting labels from different annotators arise from:**

- A. **Subjective judgements where the choice is open to interpretation** ✅
- B. Standardization
- C. Too much data
- D. Faulty hardware

**Q65. ML-based labelling approaches can lead to incorrect labels because they are:**

- A. Deterministic
- B. **Probabilistic** ✅
- C. Manual
- D. Free
