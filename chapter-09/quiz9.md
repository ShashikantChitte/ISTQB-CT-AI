# Quiz 9 – Methods and Techniques for Testing AI-Based Systems

**78 multiple-choice questions.** The correct answer is highlighted in **bold**.

---

**Q1. An adversarial attack involves:**

- A. Overloading the server
- B. Changing the hardware
- C. **Subtly perturbing valid inputs to cause incorrect predictions** ✅
- D. Deleting the training data

**Q2. Perturbed inputs used in adversarial attacks are known as:**

- A. Tours
- B. Metamorphic relations
- C. Pseudo-oracles
- D. **Adversarial examples** ✅

**Q3. Adversarial examples were first noticed with:**

- A. Autonomous cars
- B. **Spam filters** ✅
- C. Chatbots
- D. Image classifiers

**Q4. In image classifiers, adversarial attacks can work by changing:**

- A. The file name
- B. **A few pixels invisible to the human eye** ✅
- C. The hardware
- D. The whole image

**Q5. Adversarial examples are generally:**

- A. Unique to one model
- B. Never reusable
- C. Only for rule engines
- D. **Transferable between ML systems trained for the same task** ✅

**Q6. A white-box adversarial attacker knows:**

- A. Only the hardware
- B. Nothing about the model
- C. Only the output labels
- D. **The algorithm, settings and parameters of the model** ✅

**Q7. A black-box adversarial attacker typically:**

- A. Uses metamorphic relations
- B. **Builds a duplicate model and finds adversarial examples on it** ✅
- C. Edits the training data
- D. Reads the source code

**Q8. Why does a black-box attack on a duplicate model work on the original?**

- A. Labels are shared
- B. **Adversarial examples are generally transferable** ✅
- C. Models are identical
- D. The attacker has the weights

**Q9. If a duplicate model cannot be built, an attacker may use:**

- A. **High-volume automated testing to discover adversarial examples** ✅
- B. Reward hacking
- C. Pairwise testing
- D. Manual labelling

**Q10. The purpose of adversarial testing is to:**

- A. Speed up training
- B. Reduce labels
- C. **Identify vulnerabilities so preventative measures can be taken** ✅
- D. Poison data

**Q11. Identified adversarial examples are typically:**

- A. Hidden
- B. **Added to the training data so the model learns to recognize them** ✅
- C. Added to the test set only
- D. Deleted

**Q12. In a data poisoning attack, the attacker manipulates:**

- A. **The training data** ✅
- B. The UI
- C. The hardware
- D. The test environment only

**Q13. Data poisoning may insert:**

- A. **Backdoors or neural network trojans** ✅
- B. Only SLAs
- C. Only hardware faults
- D. Only labels

**Q14. The more common data poisoning approach uses:**

- A. **Corrupted training data such as mislabeled data** ✅
- B. Only trojans
- C. Only DoS
- D. Hardware faults

**Q15. Indiscriminate poisoning attacks are comparable to:**

- A. EDA
- B. **A denial-of-service attack** ✅
- C. Pairwise testing
- D. A/B testing

**Q16. A well-known poisoning example is:**

- A. **The corruption of the Microsoft Tay chatbot** ✅
- B. The Deep Blue match
- C. The ImageNet release
- D. The DeepXplore study

**Q17. Falsely reporting millions of spam emails as not spam is an example of:**

- A. Adversarial testing
- B. Pairwise testing
- C. **Data poisoning** ✅
- D. Metamorphic testing

**Q18. Which technique may detect poisoned data because it appears as outliers?**

- A. **EDA** ✅
- B. Tours
- C. Back-to-back testing
- D. Pairwise testing

**Q19. Reviewing data acquisition policies helps ensure:**

- A. Faster training
- B. **The provenance of training data** ✅
- C. Model explainability
- D. Pairwise coverage

**Q20. A/B testing can help detect data poisoning by checking that the updated system is:**

- A. Unrelated
- B. Completely different
- C. Deleted
- D. **Still closely aligned with the previous version** ✅

**Q21. Regression testing with a trusted test suite can help determine whether:**

- A. Labels are correct
- B. **A system has been poisoned** ✅
- C. Hardware is old
- D. A GPU is used

**Q22. Pairwise testing is a form of:**

- A. **Combinatorial testing** ✅
- B. Back-to-back testing
- C. Metamorphic testing
- D. Experience-based testing

**Q23. Exhaustive testing of AI systems with many parameters is:**

- A. Recommended
- B. Easy
- C. Always required
- D. **Practically infinite** ✅

**Q24. Why is pairwise testing the most widely used combinatorial technique?**

- A. It guarantees no defects
- B. It tests every combination
- C. **It is easy to understand, has ample tool support and most defects involve few parameters** ✅
- D. It needs no tools

**Q25. Research shows most defects are caused by interactions involving:**

- A. Only hardware
- B. No parameters
- C. All parameters
- D. **Few parameters** ✅

**Q26. Large pairwise suites for AI often require:**

- A. Only users
- B. **Automation and virtual test environments** ✅
- C. No testing
- D. Only manual testing

**Q27. Which is a parameter for pairwise testing of a self-driving car?**

- A. Licence cost
- B. **Weather, road types, traffic and visibility** ✅
- C. Team size
- D. Source code size

**Q28. Which is a self-driving function that could be a parameter?**

- A. **Adaptive cruise control or lane keeping assistance** ✅
- B. Email sending
- C. Spreadsheet formulas
- D. Label editing

**Q29. Camera input degrading as it gets dirtier illustrates:**

- A. Data poisoning
- B. Reward hacking
- C. **Sensor effectiveness as a parameter** ✅
- D. Concept drift

**Q30. For safety-critical AI such as self-driving cars, pairwise testing:**

- A. Is forbidden
- B. **May not be sufficient but is effective at finding defects** ✅
- C. Is always sufficient
- D. Is useless

**Q31. The pairwise testing exercise requires at least:**

- A. One parameter
- B. **Five parameters and five hundred possible combinations** ✅
- C. Ten parameters and ten combinations
- D. Two parameters and ten combinations

**Q32. Back-to-back testing is also known as:**

- A. Exploratory testing
- B. Statistical testing
- C. **Differential testing** ✅
- D. Pairwise testing

**Q33. In back-to-back testing an alternative version of the system is used as a:**

- A. Data pipeline
- B. Test environment
- C. **Pseudo-oracle** ✅
- D. Training set

**Q34. A pseudo-oracle for functional suitability:**

- A. Must share code with the SUT
- B. Must run faster than the SUT
- C. Must be identical to the SUT
- D. **Need not meet the same non-functional criteria as the SUT** ✅

**Q35. A pseudo-oracle may be developed:**

- A. **By a different team, on a different platform, architecture and language** ✅
- B. Only by the same team
- C. Only with the same code
- D. Only in the cloud

**Q36. In ML, a pseudo-oracle can be created using:**

- A. Only hardware
- B. The same model
- C. Only labels
- D. **Different frameworks, algorithms and model settings** ✅

**Q37. To be effective, a pseudo-oracle and SUT should:**

- A. Share the same defects
- B. Share all code
- C. Share the same libraries
- D. **Have no common software** ✅

**Q38. Common code in the pseudo-oracle and SUT is a risk because:**

- A. It removes bias
- B. **The same defect may make both results match while both are wrong** ✅
- C. It changes the data
- D. It slows tests

**Q39. A/B testing compares:**

- A. **The response of two variants to the same inputs** ✅
- B. Two requirements
- C. Two datasets only
- D. Two hardware units only

**Q40. A/B testing is:**

- A. A white-box technique
- B. A coverage metric
- C. A static technique
- D. **A statistical testing approach** ✅

**Q41. Splitting a marketing list into two halves for two offers is an example of:**

- A. Pairwise testing
- B. Adversarial testing
- C. Metamorphic testing
- D. **A/B testing** ✅

**Q42. A/B testing does NOT:**

- A. Compare variants
- B. Help with oracles
- C. Use statistics
- D. **Generate test cases or guide test design** ✅

**Q43. For AI system updates, A/B testing checks that the updated variant:**

- A. Has no metrics
- B. Is identical
- C. **Performs as well as or better than the previous variant** ✅
- D. Performs worse

**Q44. A smart city transport routing update could be A/B tested by comparing:**

- A. Label counts
- B. Number of neurons
- C. Source code lines
- D. **Average commute times on consecutive weeks** ✅

**Q45. For self-learning systems, A/B testing accepts a change if:**

- A. It always accepts changes
- B. It always rejects changes
- C. It deletes the model
- D. **The system is improved, otherwise it reverts to its previous state** ✅

**Q46. A major difference between A/B and back-to-back testing is that A/B:**

- A. Requires no inputs
- B. **Compares two variants of the same system while back-to-back detects defects** ✅
- C. Requires only white-box knowledge
- D. Detects defects while back-to-back compares variants

**Q47. Metamorphic testing generates follow-up test cases from:**

- A. The SLA
- B. A random seed only
- C. The training data only
- D. **A source test case based on a metamorphic relation** ✅

**Q48. A metamorphic relation describes:**

- A. How data is labeled
- B. How hardware is chosen
- C. **How a change in test inputs is reflected in expected results** ✅
- D. How models are deployed

**Q49. For an average function, reordering the numbers should give an expected result that:**

- A. Halves
- B. Doubles
- C. Becomes zero
- D. **Stays the same** ✅

**Q50. For an average function, multiplying each element by 2 gives an expected result of:**

- A. **The original result multiplied by 2** ✅
- B. The original plus 2
- C. Zero
- D. The same result

**Q51. Metamorphic testing is particularly useful when:**

- A. A perfect oracle exists
- B. No input exists
- C. The system has no output
- D. **Generating expected results is problematic due to the lack of an inexpensive test oracle** ✅

**Q52. Which application has metamorphic testing been used for?**

- A. **Image recognition, search engines, route optimization and voice recognition** ✅
- B. Only compilers
- C. Only printers
- D. Only spreadsheets

**Q53. In an actuarial AI, if cigarettes smoked increases, the predicted age at death should:**

- A. Increase
- B. Double
- C. Become random
- D. **Decrease or stay the same** ✅

**Q54. Metamorphic testing was first proposed in:**

- A. **1998** ✅
- B. 2008
- C. 1958
- D. 2018

**Q55. Follow-up expected results in metamorphic testing are:**

- A. **Relative to the source test case, not absolute** ✅
- B. Always zero
- C. Always absolute
- D. Always random

**Q56. How many diverse MRs can reveal over 90% of defects found by a traditional oracle?**

- A. A hundred
- B. **Three to six** ✅
- C. Twenty
- D. One

**Q57. Which tool does Google use for automated metamorphic testing of Android graphics drivers?**

- A. DeepXplore
- B. TensorFuzz
- C. **GraphicsFuzz** ✅
- D. Keras

**Q58. Commercial tools for metamorphic testing are:**

- A. Widely available
- B. Free from Google only
- C. **Currently not available** ✅
- D. Mandatory

**Q59. Metamorphic testing can be applied by testers who:**

- A. **Understand the domain, even with little experience of the technique** ✅
- B. Know only hardware
- C. Are ML experts only
- D. Have no domain knowledge

**Q60. Experience-based testing includes:**

- A. Training, tuning and testing
- B. **Error guessing, exploratory testing and checklist-based testing** ✅
- C. Unit, system and acceptance
- D. Pairwise, A/B and back-to-back

**Q61. Error guessing for AI may use knowledge of:**

- A. **How ML systems failed in the past due to systemically biased training data** ✅
- B. Contract terms
- C. Marketing plans
- D. Hardware costs

**Q62. Exploratory testing is especially useful when there are:**

- A. Perfect specifications
- B. **Poor specifications or test oracle problems** ✅
- C. No data
- D. No users

**Q63. Exploratory testing should be used to:**

- A. **Supplement systematic techniques such as metamorphic testing** ✅
- B. Avoid documentation
- C. Replace all other testing
- D. Avoid testing data

**Q64. A tour is:**

- A. A type of metric
- B. **A metaphor for a set of strategies and goals for exploratory testing with a special focus** ✅
- C. A model type
- D. A hardware tour

**Q65. A data tour identifies:**

- A. **Types of training data, their distribution, variations, format and ranges** ✅
- B. Only hardware details
- C. Only test cases
- D. Only requirements

**Q66. EDA is described as:**

- A. A deployment step
- B. A coverage measure
- C. **Interactive, hypothesis-driven exploration of data** ✅
- D. A static review only

**Q67. EDA typically requires tool support for:**

- A. **Interaction with the data and data visualization** ✅
- B. Only compiling
- C. Only labelling
- D. Only deployment

**Q68. How many ML tests are in Google's ML test checklist?**

- A. Fourteen
- B. **Twenty-eight** ✅
- C. Seven
- D. Fifty

**Q69. Which is in the 'ML Data' area of Google's checklist?**

- A. **Feature expectations are captured in a schema** ✅
- B. Training is reproducible
- C. Models are not too stale
- D. Models are canaried before serving

**Q70. Which is in the 'Model Development' area?**

- A. The data pipeline has privacy controls
- B. Data invariants hold for inputs
- C. **All hyperparameters have been tuned** ✅
- D. The ML pipeline is integration tested

**Q71. Which is in the 'ML Infrastructure' area?**

- A. **Serving models can be rolled back** ✅
- B. All features are beneficial
- C. A simpler model is not better
- D. Models are numerically stable

**Q72. Which is in the 'Monitoring Tests' area?**

- A. Model specs are unit tested
- B. Training is reproducible
- C. **Training and serving are not skewed** ✅
- D. New features can be added quickly

**Q73. To mitigate a test oracle problem, a previous version of the system can serve as a pseudo-oracle in:**

- A. Adversarial testing
- B. **Back-to-back testing for regression testing** ✅
- C. Pairwise testing
- D. Tours

**Q74. Which technique may be used for automated regression testing of a self-learning system?**

- A. **A/B testing** ✅
- B. Exploratory tours
- C. Pairwise testing
- D. Data tours

**Q75. Metamorphic testing is NOT suitable for:**

- A. Oracle problems
- B. Finding defects cost-effectively
- C. Use by less experienced testers
- D. **Providing definitive results** ✅

**Q76. Adversarial testing is typically appropriate when:**

- A. **Mishandling adversarial examples could have significant impact or the system may be attacked** ✅
- B. The system has no users
- C. No ML is used
- D. The system never changes

**Q77. Pairwise testing is often appropriate when:**

- A. There are no inputs
- B. There is one parameter
- C. There is no model
- D. **AI systems are complex with multiple parameters** ✅

**Q78. Network coverage is often suitable for:**

- A. Games only
- B. Documents
- C. **Mission-critical systems** ✅
- D. Spreadsheets
