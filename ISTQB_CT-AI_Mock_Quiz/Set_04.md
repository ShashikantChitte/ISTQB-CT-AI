# ISTQB CT-AI Mock Quiz: Set 4 (Questions 1-40)

These are original practice questions based on the CT-AI syllabus topics. They are not actual exam questions. The correct answer is in **bold**.

---

**1. Which is a typical neural network coverage measure based on neurons whose activation is above zero?**

- a) **Neuron coverage**
- b) Branch coverage
- c) MC/DC coverage
- d) Statement coverage

**2. Sign-change coverage checks:**

- a) **Neurons whose activation changes sign between two test inputs**
- b) Number of layers
- c) Code branches
- d) Syntax errors

**3. Value-change coverage checks:**

- a) Weight initialization
- b) Dataset size
- c) **Neurons whose activation value changes by more than a set amount**
- d) Number of epochs

**4. Distance-based coverage in neural networks relates to:**

- a) Network latency
- b) **How different the activations are across test inputs**
- c) Code length
- d) Hardware distance

**5. Why is code coverage alone insufficient for neural networks?**

- a) Neural networks have no code
- b) **Behavior is encoded in weights, not in explicit code branches**
- c) Coverage tools do not exist
- d) Code coverage is always 100%

**6. Which type of testing makes small input changes to detect model weakness?**

- a) **Adversarial testing**
- b) Load testing
- c) Installation testing
- d) Smoke testing

**7. Adversarial attacks on image classifiers often use:**

- a) Hardware tampering only
- b) Source code edits
- c) Large visible changes only
- d) **Imperceptible pixel perturbations**

**8. Transferability of adversarial examples means:**

- a) Tests move between teams
- b) Data moves to cloud
- c) **Examples crafted for one model may also fool another model**
- d) Models transfer data

**9. A defense against adversarial examples is:**

- a) Disabling logging
- b) Removing the test set
- c) Using fewer layers only
- d) **Adversarial training with perturbed examples**

**10. Which technique tests a model by comparing it to another independently built implementation?**

- a) Usability testing
- b) **Back-to-back testing**
- c) Alpha testing
- d) Installation testing

**11. A/B testing compares:**

- a) Two requirement documents
- b) Two test teams
- c) Two code versions line by line
- d) **Two variants of a system on real users to see which performs better**

**12. Which technique is useful when the expected result cannot be determined easily?**

- a) Code review only
- b) Static analysis only
- c) **Metamorphic testing**
- d) Boundary value analysis only

**13. In metamorphic testing, the original test case is called:**

- a) Oracle
- b) **Source test case**
- c) Follow-up test case
- d) Mutant

**14. In metamorphic testing, the new test case derived using the relation is the:**

- a) Source test case
- b) **Follow-up test case**
- c) Test log
- d) Test plan

**15. Example metamorphic relation: rotating an image by a few degrees should:**

- a) Increase the loss
- b) **Not change the classification**
- c) Delete the label
- d) Always change the class

**16. Example: adding irrelevant whitespace to a spam email should:**

- a) Make it non-spam
- b) **Not change the spam classification**
- c) Improve recall
- d) Crash the model

**17. Pairwise testing is useful in AI testing because:**

- a) It guarantees all bugs found
- b) It replaces data prep
- c) **It reduces combinations of input parameters while covering all pairs**
- d) It removes oracle needs

**18. Which experience-based technique is relevant for AI-based systems?**

- a) Installation testing only
- b) Statement coverage
- c) Mutation analysis only
- d) **Exploratory testing**

**19. Exploratory testing of an AI system helps to:**

- a) Replace training
- b) Generate models
- c) **Discover unexpected behaviors, bias and limits**
- d) Remove validation

**20. Which testing level checks the quality of data used for training and testing?**

- a) **Input data testing**
- b) Alpha testing
- c) Installation testing
- d) Regression only

**21. Testing the trained model itself against acceptance criteria is called:**

- a) Data labeling
- b) Retirement
- c) **ML model testing**
- d) Hyperparameter search

**22. In AI systems, integration testing must consider:**

- a) **Interaction between the ML model and conventional components**
- b) Only documentation
- c) Only UI colors
- d) Only network cables

**23. Which is a challenge in system testing of AI-based systems?**

- a) **Test oracle and non-deterministic outputs**
- b) No requirements allowed
- c) Lack of any inputs
- d) No environment needed

**24. Mutation testing for ML can involve:**

- a) **Changing training data or model parameters to check test suite sensitivity**
- b) Disabling logs
- c) Removing the GPU
- d) Deleting requirements

**25. Which is a form of data testing?**

- a) Checking button alignment
- b) Checking font
- c) Checking installer size
- d) **Checking data for missing values and mislabeled samples**

**26. Static analysis of training data pipelines can detect:**

- a) Reward hacking directly
- b) Concept drift directly
- c) Adversarial examples directly
- d) **Errors in data pre-processing code**

**27. Which activity is vital after deployment for ML systems?**

- a) **Monitoring for drift and degradation**
- b) Deleting logs
- c) Removing monitoring
- d) Ignoring the system

**28. Data drift refers to:**

- a) Change in UI theme
- b) Change in test tool version
- c) **Change in input data distribution over time**
- d) Change in team size

**29. Which statement about self-learning systems is TRUE?**

- a) They need no testing
- b) They can't be monitored
- c) They never change after release
- d) **They may change behavior after deployment, requiring ongoing testing**

**30. Which risk is unique to online learning systems?**

- a) No data input
- b) No hardware needs
- c) No outputs
- d) **Learning from bad or malicious data in production**

**31. Testing "side effects" of an autonomous agent includes checking for:**

- a) Only typos
- b) Only licensing
- c) Only UI text
- d) **Unintended harmful actions while pursuing its goal**

**32. Reward hacking can be detected by:**

- a) Removing the environment
- b) **Reviewing agent behavior against the real intent, not only reward value**
- c) Only maximizing reward
- d) Ignoring agent behavior

**33. An ethical concern in AI testing is:**

- a) Color depth
- b) Compiler flags
- c) Font choice
- d) **Fairness and discrimination in outcomes**

**34. Which testing helps detect algorithmic bias?**

- a) Code formatting checks
- b) **Testing outputs across different demographic groups**
- c) Installation tests
- d) Link checks

**35. Explainability methods like SHAP assign:**

- a) Memory addresses
- b) **Feature importance contributions to predictions**
- c) Random labels
- d) Hardware IDs

**36. Grad-CAM is used to:**

- a) **Highlight image regions influencing a CNN prediction**
- b) Label data
- c) Compress models
- d) Split datasets

**37. Interpretability means:**

- a) **The degree to which a human can understand the model's cause and effect**
- b) Higher accuracy always
- c) Smaller data
- d) Faster execution

**38. Decision trees are generally considered:**

- a) Less interpretable than all models
- b) Unable to classify
- c) **More interpretable than deep neural networks**
- d) Unsupervised only

**39. Safety-critical AI testing often requires:**

- a) Only accuracy figures
- b) No evidence
- c) **Evidence of behavior in rare and hazardous scenarios**
- d) Only user surveys

**40. Which standard family addresses quality models for AI systems?**

- a) ISO 216 paper sizes
- b) ISO 8601 date formats
- c) **ISO/IEC 25000 series (SQuaRE) extended for AI**
- d) ISO 9 only for paint

---

## Answer Key (Set 4)

1-a, 2-a, 3-c, 4-b, 5-b, 6-a, 7-d, 8-c, 9-d, 10-b, 11-d, 12-c, 13-b, 14-b, 15-b, 16-b, 17-c, 18-d, 19-c, 20-a, 21-c, 22-a, 23-a, 24-a, 25-d, 26-d, 27-a, 28-c, 29-d, 30-d, 31-d, 32-b, 33-d, 34-b, 35-b, 36-a, 37-a, 38-c, 39-c, 40-c
