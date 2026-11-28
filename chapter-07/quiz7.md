# Quiz 7 – Testing AI-Based Systems Overview

**69 multiple-choice questions.** The correct answer is highlighted in **bold**.

---

**Q1. Incomplete, untestable specifications for an AI system lead to:**

- A. Better flexibility
- B. Reduced bias
- C. Lower cost
- D. **A test oracle problem** ✅

**Q2. Why are AI system requirements often only high-level business goals?**

- A. Because AI has no stakeholders
- B. **Because AI development is exploratory and often starts with a dataset** ✅
- C. Because testers write them
- D. Because hardware dictates it

**Q3. In many AI projects the accuracy of the system is often unknown until:**

- A. The data is labeled
- B. **Independent testing results are available** ✅
- C. The GPU is chosen
- D. Deployment ends

**Q4. The probabilistic nature of AI systems makes it necessary to:**

- A. Skip acceptance criteria
- B. **Specify tolerances for some quality requirements such as accuracy** ✅
- C. Use only deterministic tests
- D. Avoid specifying accuracy

**Q5. When a system aims to replicate human behavior, requirements are often 'as good as or better than humans', which makes defining:**

- A. **A test oracle difficult** ✅
- B. Hardware simple
- C. Datasets easy
- D. Requirements complete

**Q6. AI-based user interfaces such as NLP or computer vision demand:**

- A. No testing
- B. Less flexibility
- C. Fewer requirements
- D. **Increased flexibility, which makes documenting all interactions challenging** ✅

**Q7. Which quality characteristics must be defined in AI requirements specification?**

- A. Only maintainability
- B. Only portability
- C. **Adaptability, flexibility, evolution and autonomy** ✅
- D. Only performance efficiency

**Q8. For AI-based systems, non-AI components can be tested using:**

- A. Only metamorphic testing
- B. No testing
- C. Only A/B testing
- D. **Conventional approaches** ✅

**Q9. Testing at all levels including AI components should be closely supported by:**

- A. **Data engineers/scientists and domain experts** ✅
- B. Only end users
- C. Only suppliers
- D. Only marketing

**Q10. What is the major difference from conventional test levels?**

- A. Only unit testing
- B. **Two new specialized test levels for input data and models** ✅
- C. No acceptance testing
- D. No system testing

**Q11. The objective of input data testing is to ensure data for training and prediction is:**

- A. Unlabeled
- B. Encrypted
- C. As large as possible
- D. **Of the highest quality** ✅

**Q12. Input data testing includes:**

- A. Only GUI testing
- B. Only load testing
- C. Only A/B testing
- D. **Reviews, statistical techniques, EDA and static/dynamic testing of the data pipeline** ✅

**Q13. Testing data for bias is an example of:**

- A. Pairwise testing
- B. System testing
- C. Acceptance testing
- D. **A statistical technique in input data testing** ✅

**Q14. The training data pipeline can be considered:**

- A. Identical to the GUI
- B. Irrelevant to testing
- C. The fully engineered operational version
- D. **A prototype compared with the operational pipeline** ✅

**Q15. What should be considered between the training and operational data pipelines?**

- A. **Testing their functional equivalence** ✅
- B. Merging them with the UI
- C. Removing one
- D. Ignoring differences

**Q16. The objective of ML model testing is to ensure the model:**

- A. Uses CPUs
- B. Is the largest available
- C. Has no hyperparameters
- D. **Meets specified performance criteria** ✅

**Q17. ML model testing includes which non-functional criteria?**

- A. User interface colours
- B. Network cost
- C. **Speed of training and prediction, resources, adaptability and transparency** ✅
- D. Hardware warranty

**Q18. ML model testing also aims to confirm the choices of framework, algorithm and hyperparameters are:**

- A. Hidden
- B. Random
- C. The cheapest
- D. **As close to optimal as possible** ✅

**Q19. White-box coverage criteria (e.g., neuron coverage) may be used in:**

- A. Input data testing only
- B. **ML model testing** ✅
- C. Acceptance testing only
- D. Nowhere

**Q20. Component testing for AI-based systems applies to:**

- A. Only the ML model
- B. Only the dataset
- C. **Non-model components such as UIs and communication components** ✅
- D. Only the data pipeline

**Q21. Component integration testing checks that:**

- A. Labels are correct
- B. Training is fast
- C. **Pipeline inputs are received as expected by the model and predictions are used correctly by other components** ✅
- D. The model is optimal

**Q22. For AI as a service, component integration testing normally includes:**

- A. Hardware replacement
- B. **API testing of the service** ✅
- C. Data labelling
- D. Training the model

**Q23. System testing should take place in an environment that is:**

- A. Only a developer laptop
- B. **Closely representative of the operational environment** ✅
- C. Only virtual
- D. Completely unrelated

**Q24. System testing may use a simulator when:**

- A. **Test scenarios are hazardous or difficult to replicate operationally** ✅
- B. Cost is zero
- C. Data is labeled
- D. Testing is manual only

**Q25. During system testing, ML functional performance criteria are:**

- A. **Re-tested to ensure they are not adversely affected when the model is embedded** ✅
- B. Only documented
- C. Replaced by SLAs
- D. Ignored

**Q26. Re-testing ML functional performance is especially important when:**

- A. The team grows
- B. The UI colour changes
- C. The documentation is updated
- D. **The AI component has been deliberately changed, e.g., compressing a DNN** ✅

**Q27. Which test level typically covers adversarial testing for robustness?**

- A. Input data testing
- B. Component testing
- C. Unit testing
- D. **System testing** ✅

**Q28. Interfaces with hardware components such as sensors may be tested during:**

- A. Input data testing
- B. **System testing** ✅
- C. Documentation
- D. ML model testing

**Q29. Acceptance testing determines whether:**

- A. The model is optimal
- B. The pipeline is prototype
- C. **The complete system is acceptable to the customer** ✅
- D. The data is labeled

**Q30. For AI as a service, acceptance testing may be needed to:**

- A. **Determine suitability of the service and whether performance criteria are met** ✅
- B. Replace the SLA
- C. Train the service
- D. Label data

**Q31. Big data is characterized by:**

- A. A single type of data
- B. **High volume, high velocity and high variety** ✅
- C. Low volume only
- D. Low velocity

**Q32. Photos to test a facial recognition system may need to be 'aged' because:**

- A. Cameras change
- B. Labels expire
- C. Photos fade
- D. **Input data may need to change over time to reflect real-world events** ✅

**Q33. Personal or confidential test data may require:**

- A. Only public release
- B. Immediate deletion always
- C. No special handling
- D. **Sanitization, encryption or redaction and possibly legal approval** ✅

**Q34. If testers use the same implementation as data scientists for data acquisition and pre-processing:**

- A. **Defects in these steps may be masked** ✅
- B. Bias is removed
- C. Defects are found faster
- D. Coverage increases

**Q35. Automation bias is also called:**

- A. **Complacency bias** ✅
- B. Sample bias
- C. Confirmation bias only
- D. Algorithmic bias

**Q36. The first form of automation bias is when the human:**

- A. Retrains the model
- B. Labels data wrongly
- C. **Accepts the system's recommendations and fails to consider other inputs** ✅
- D. Misses a system failure by not monitoring

**Q37. The second form of automation bias is when the human:**

- A. Accepts all recommendations
- B. Ignores training data
- C. Overrides every output
- D. **Misses a system failure because they do not adequately monitor the system** ✅

**Q38. Pre-populating a form by ML and a human validating it typically reduces decision quality by about:**

- A. 0.5%
- B. 50%
- C. **5%** ✅
- D. 25%

**Q39. A semi-autonomous vehicle occupant who gradually pays less attention illustrates:**

- A. **The second form of automation bias** ✅
- B. Sample bias
- C. The first form
- D. Concept drift

**Q40. Testing for automation bias should cover:**

- A. Only the hardware
- B. Only the UI
- C. Only the model
- D. **Both the system's recommendation quality and the human input quality from representative users** ✅

**Q41. Which is in the 'General' section of AI component documentation?**

- A. **Identifiers, version and point of contact** ✅
- B. Test results
- C. Metric thresholds
- D. Dataset features

**Q42. Which is in the 'Usage' section of AI component documentation?**

- A. Test dataset availability
- B. Weights
- C. **Known bias, ethical issues, safety issues and concept drift** ✅
- D. Hardware requirements

**Q43. Which is in the 'Datasets' section?**

- A. Assumptions
- B. Developer details
- C. **Features, collection, labelling, privacy and bias/fairness** ✅
- D. Concept drift

**Q44. Which is in the 'Testing' section?**

- A. ML algorithm
- B. Primary use cases
- C. **Test dataset, independence of testing and test results** ✅
- D. License details

**Q45. Which is in 'Training and ML functional performance'?**

- A. Hardware
- B. Point of contact
- C. Typical users
- D. **ML algorithm, weights, validation dataset and metric thresholds** ✅

**Q46. Purpose and requirement documentation typically forms part of the:**

- A. **Test basis** ✅
- B. Labels
- C. Weights
- D. Data pipeline

**Q47. Documentation of the operating environment is needed to test:**

- A. **Autonomy, flexibility and adaptability** ✅
- B. Only privacy
- C. Only recall
- D. Only licensing

**Q48. Knowing the source of input data and metadata helps test:**

- A. Only SLAs
- B. **Untrustworthy inputs, sample bias and mis-learning from poor data** ✅
- C. Only UIs
- D. Only hardware

**Q49. Details of expected users are needed to:**

- A. Write the SLA
- B. Train faster
- C. **Make testing representative** ✅
- D. Pick the GPU

**Q50. Concept drift is when:**

- A. The dataset is mislabeled
- B. The model overfits
- C. The model changes without the environment
- D. **The operational environment changes without the trained model changing** ✅

**Q51. Concept drift typically makes model outputs:**

- A. Random only
- B. **Increasingly less accurate and useful** ✅
- C. Unchanged
- D. More accurate

**Q52. Which is an example of an abrupt change causing concept drift?**

- A. A new GPU
- B. **The COVID-19 pandemic affecting sales projections** ✅
- C. A UI redesign
- D. A software patch

**Q53. Systems prone to concept drift should be:**

- A. **Regularly tested against agreed ML functional performance criteria** ✅
- B. Never retested
- C. Tested only by users
- D. Tested once

**Q54. Typical mitigations for concept drift include:**

- A. Deleting the documentation
- B. Adding more layers always
- C. Ignoring it
- D. **Retiring the system or re-training it with up-to-date data** ✅

**Q55. After re-training for concept drift, testing may include:**

- A. Only data labelling
- B. Only unit testing
- C. No testing
- D. **Confirmation testing, regression testing and possibly A/B testing** ✅

**Q56. In A/B testing for concept drift, the updated B-system must:**

- A. Underperform the A-system
- B. **Outperform the original A-system** ✅
- C. Be unrelated
- D. Match the A-system exactly

**Q57. The test approach for an ML system is based on:**

- A. **A risk analysis** ✅
- B. Marketing
- C. Developer preference
- D. Random choice

**Q58. A mitigation for 'data quality lower than expected' is:**

- A. Hardware upgrade
- B. Contract change
- C. More epochs
- D. **Reviews, EDA and dynamic testing** ✅

**Q59. A faulty operational data pipeline is mitigated by:**

- A. More labelling
- B. More documentation only
- C. **Dynamic testing of pipeline components and integration testing of the pipeline** ✅
- D. Changing the framework

**Q60. A sub-optimal ML workflow may be mitigated by:**

- A. Larger datasets
- B. **Expert reviews, hands-on management or audits** ✅
- C. More GPUs
- D. A new SLA

**Q61. If the model meets criteria in isolation but not operationally, the likely cause is:**

- A. Excess documentation
- B. **Datasets not representative of operational data** ✅
- C. Too many neurons
- D. Wrong hardware

**Q62. Users unhappy although criteria are met may be due to:**

- A. The GPU
- B. **Selection of the wrong criteria, e.g., high recall instead of high precision** ✅
- C. Too much data
- D. Too many tests

**Q63. If users are unhappy with results because of concept drift, the mitigation is:**

- A. **More frequent testing of the operational system** ✅
- B. Changing hardware
- C. Less testing
- D. Deleting the model

**Q64. If users are unhappy with the service although criteria are met, the cause may be:**

- A. Too many classes
- B. Too much labelling
- C. Excess bias
- D. **Lack of focus on non-functional requirements** ✅

**Q65. A mitigation for new self-learnt functionality being unacceptable is:**

- A. Removing documentation
- B. **Automated regression testing with comparison to previous functionality** ✅
- C. Adding clusters
- D. Using a CPU

**Q66. Detecting a system learning in unexpected ways may use:**

- A. Hardware tests
- B. Boundary testing
- C. None
- D. **Experience-based testing** ✅

**Q67. Users frustrated by not understanding system decisions suggests a lack of:**

- A. Memory
- B. Speed
- C. Accuracy
- D. **Explainability, interpretability and transparency** ✅

**Q68. A model with excellent predictions on training-like data but poor results otherwise suggests:**

- A. Underfitting
- B. **Overfitting** ✅
- C. Reward hacking
- D. Concept drift only

**Q69. Overfitting can be detected by testing with a dataset that is:**

- A. Empty
- B. **Completely independent of the training dataset** ✅
- C. Unlabeled
- D. The same as training
