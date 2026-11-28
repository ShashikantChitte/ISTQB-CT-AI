# ISTQB CT-AI Mock Quiz: Set 1 (Questions 1-40)

These are original practice questions based on the CT-AI syllabus topics. They are not actual exam questions. The correct answer is in **bold**.

---

**1. The "AI effect" refers to:**

- a) The improvement of AI through user feedback
- b) **The tendency to stop calling a technology "AI" once it becomes commonplace**
- c) The negative societal impact of AI
- d) AI systems becoming more accurate with more data

**2. A chess-playing program that can only play chess is an example of:**

- a) Super AI
- b) Strong AI
- c) General AI
- d) **Narrow AI**

**3. Which of the following is NOT a typical type of machine learning?**

- a) Unsupervised learning
- b) Reinforcement learning
- c) Supervised learning
- d) **Procedural learning**

**4. Classifying emails as "spam" or "not spam" using labeled examples is:**

- a) Association
- b) **Supervised classification**
- c) Reinforcement learning
- d) Clustering

**5. Grouping customers by purchasing behavior without predefined labels is:**

- a) Classification
- b) Regression
- c) **Clustering (unsupervised learning)**
- d) Supervised learning

**6. Predicting the selling price of a house based on its features is a:**

- a) **Regression problem**
- b) Clustering problem
- c) Association problem
- d) Classification problem

**7. An agent learns by receiving rewards and penalties from its environment. This is:**

- a) Supervised learning
- b) **Reinforcement learning**
- c) Unsupervised learning
- d) Semi-supervised learning

**8. What is the main purpose of the validation dataset?**

- a) To provide the final independent evaluation
- b) To label the data
- c) **To tune hyperparameters and compare candidate models**
- d) To train the model's weights

**9. What is the main purpose of the test dataset?**

- a) To augment the training data
- b) **To give an unbiased evaluation of the final model**
- c) To train the model
- d) To select hyperparameters

**10. A model performs very well on training data but poorly on new data. This is:**

- a) Data poisoning
- b) **Overfitting**
- c) Underfitting
- d) Concept drift

**11. A model performs poorly on both training and new data. This is most likely:**

- a) Adversarial attack
- b) **Underfitting**
- c) Reward hacking
- d) Overfitting

**12. Precision is calculated as:**

- a) (TP + TN) / Total
- b) TP / (TP + FN)
- c) **TP / (TP + FP)**
- d) TN / (TN + FP)

**13. Recall (sensitivity) is calculated as:**

- a) (TP + TN) / Total
- b) FP / (FP + TN)
- c) **TP / (TP + FN)**
- d) TP / (TP + FP)

**14. For a cancer-screening model, where missing a real case is very costly, which metric should be prioritized?**

- a) Accuracy
- b) **Recall**
- c) Specificity
- d) Precision

**15. Why can accuracy be misleading?**

- a) It only applies to regression
- b) It cannot be calculated from a confusion matrix
- c) **With imbalanced classes, a model can score high accuracy by always predicting the majority class**
- d) It ignores true positives

**16. The F1-score is:**

- a) The arithmetic mean of accuracy and recall
- b) The ratio of TP to TN
- c) The geometric mean of FP and FN
- d) **The harmonic mean of precision and recall**

**17. Which metric is typically used to evaluate a regression model?**

- a) F1-score
- b) Precision
- c) Confusion matrix
- d) **Mean squared error (MSE)**

**18. Which metric is commonly used to evaluate clustering quality?**

- a) **Silhouette coefficient**
- b) ROC curve
- c) Mean absolute error
- d) Recall

**19. Which of the following are recognized types of bias in AI systems?**

- a) **Sample bias, algorithmic bias, inherited bias**
- b) Syntax bias, runtime bias, memory bias
- c) Hardware bias, network bias, UI bias
- d) Cost bias, schedule bias, scope bias

**20. Training data that does not represent the real population leads to:**

- a) **Sample bias**
- b) Algorithmic bias
- c) Reward hacking
- d) Concept drift

**21. Reward hacking occurs when:**

- a) The reward is delayed
- b) The system is attacked by an external hacker
- c) The reward function is encrypted
- d) **The agent achieves its defined goal in an unintended way that does not meet the real intent**

**22. Which quality characteristic is specific to self-learning systems and requires re-testing after the system changes itself?**

- a) **Evolution**
- b) Maintainability
- c) Usability
- d) Portability

**23. Why is the test oracle problem more pronounced in AI-based systems?**

- a) AI always gives identical outputs
- b) AI systems cannot be tested
- c) AI has no inputs
- d) **Probabilistic, non-deterministic, and complex behavior makes expected results hard to determine**

**24. Metamorphic testing helps address:**

- a) Memory leaks
- b) Hardware faults
- c) **The test oracle problem**
- d) Data labeling errors

**25. Which statement best describes a metamorphic relation?**

- a) **A known relation between how a change in input should change (or not change) the output**
- b) A relation between test cases and defects
- c) A relation between code coverage and quality
- d) Output must always equal a fixed value

**26. Adversarial examples are:**

- a) **Inputs with small, deliberate perturbations that cause the model to produce wrong output**
- b) Inputs correctly labeled by experts
- c) Duplicate training records
- d) Test cases generated by random testing

**27. Data poisoning is:**

- a) Removing outliers from data
- b) **Deliberately corrupting training data to compromise the model's behavior**
- c) Encrypting the dataset
- d) Normalizing features

**28. Which of the following is a coverage criterion for neural networks?**

- a) Decision table coverage
- b) Statement coverage only
- c) Path coverage of the training script
- d) **Neuron coverage**

**29. Threshold coverage measures:**

- a) Layers tested
- b) The ratio of training to test data
- c) **The proportion of neurons whose activation exceeds a specified threshold**
- d) The number of hyperparameters tried

**30. Which technique helps reduce the number of input parameter combinations in AI testing?**

- a) Smoke testing
- b) Load testing
- c) **Pairwise testing**
- d) Mutation testing

**31. Which method explains an individual prediction of a black-box model by locally approximating it?**

- a) **LIME**
- b) Gradient descent
- c) Backpropagation
- d) K-means

**32. Which is NOT typically part of the data preparation process?**

- a) Data acquisition
- b) **Code compilation**
- c) Pre-processing
- d) Feature engineering

**33. Data augmentation is used to:**

- a) Encrypt data
- b) Remove noisy data
- c) Reduce the number of features
- d) **Increase the amount and diversity of training data by creating modified copies**

**34. Concept drift means:**

- a) The dataset is split incorrectly
- b) The hardware degrades
- c) **The relationship between input and the target output changes over time**
- d) The training script changes

**35. Which activity best detects concept drift in production?**

- a) Unit testing the UI
- b) Code review
- c) **Ongoing monitoring of model performance with periodic re-testing**
- d) Static code analysis

**36. Why is simulation often used as a test environment for autonomous vehicles?**

- a) **It allows safe, repeatable, and large-scale testing of dangerous or rare scenarios**
- b) It removes the need for test data
- c) It guarantees full coverage
- d) It is always cheaper than any real test, so real testing is unnecessary

**37. Mislabeled training data is a problem of which data quality aspect?**

- a) Timeliness
- b) Availability
- c) Portability
- d) **Accuracy (label correctness)**

**38. Which AI-based technique can help testers by predicting where defects are likely to occur?**

- a) Boundary value analysis
- b) **Defect prediction using machine learning**
- c) Code obfuscation
- d) Mutation testing

**39. After a model is retrained, which testing is most appropriate to check for unintended changes in behavior?**

- a) **Regression testing against a stable benchmark/test set**
- b) Usability testing only
- c) Installation testing
- d) Alpha testing only

**40. Why is transparency, interpretability, and explainability important for AI systems?**

- a) It removes the need for testing
- b) It reduces data volume
- c) It makes the model faster
- d) **It helps stakeholders understand and trust why the system makes certain decisions**

---

## Answer Key (Set 1)

1-b, 2-d, 3-d, 4-b, 5-c, 6-a, 7-b, 8-c, 9-b, 10-b, 11-b, 12-c, 13-c, 14-b, 15-c, 16-d, 17-d, 18-a, 19-a, 20-a, 21-d, 22-a, 23-d, 24-c, 25-a, 26-a, 27-b, 28-d, 29-c, 30-c, 31-a, 32-b, 33-d, 34-c, 35-c, 36-a, 37-d, 38-b, 39-a, 40-d
