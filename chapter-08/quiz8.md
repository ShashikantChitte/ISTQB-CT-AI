# Quiz 8 – Testing AI-Specific Quality Characteristics

**67 multiple-choice questions.** The correct answer is highlighted in **bold**.

---

**Q1. In self-learning systems, 'unexpected change' means:**

- A. The test environment is virtual
- B. **Little or no information is available on changes the system makes itself** ✅
- C. The requirements are unknown
- D. The labels are wrong

**Q2. When a self-learning system changes itself, previously passing tests:**

- A. Always pass
- B. Are always deleted
- C. Cannot be rerun
- D. **May produce different results** ✅

**Q3. An unexpected-change challenge may be addressed by:**

- A. Only manual testing
- B. Stopping testing
- C. Removing requirements
- D. **Designing tests that stay relevant as behavior changes, and new tests based on observed behavior** ✅

**Q4. Complex acceptance criteria for self-learning might require:**

- A. Random improvement
- B. No improvement
- C. Only any improvement
- D. **A minimum improvement or improvement linked to environmental factors** ✅

**Q5. To handle complex acceptance criteria you should maintain:**

- A. Only the first version
- B. A paper log only
- C. **A continuous record of the current system baseline functional performance** ✅
- D. Nothing

**Q6. Rapidly adapting systems with insufficient testing time need:**

- A. Fewer requirements
- B. **Automated continuous testing** ✅
- C. No testing
- D. Only manual testing

**Q7. Resource requirements for self-learning concern:**

- A. Label count
- B. User count
- C. **Processing time and memory allowed for improvement** ✅
- D. Test case count

**Q8. Which input to a self-learning system may be an attack?**

- A. **Data poisoning** ✅
- B. Pairwise testing
- C. Metamorphic testing
- D. Boundary value analysis

**Q9. Insufficient specification of the operational environment can be addressed by:**

- A. Removing the environment
- B. Ignoring inputs
- C. Using only training data
- D. **Defining the full scope of environment changes as acceptance criteria** ✅

**Q10. Which tool may be used in a complex test environment for self-learning systems?**

- A. A label editor
- B. **A fault injection tool** ✅
- C. A compiler
- D. A spreadsheet

**Q11. Repeating the same tests on a self-learning system can:**

- A. Have no effect
- B. Delete the model
- C. **Make it more effective at responding to those tests, influencing long-term behavior** ✅
- D. Always improve test quality

**Q12. Undesirable behavior modification is a challenge for:**

- A. **Test case design and test management** ✅
- B. Only labelling
- C. Only hardware
- D. Only deployment

**Q13. Autonomous systems must be able to determine:**

- A. **When they require human intervention and when they do not** ✅
- B. Only how to learn
- C. Only how to label
- D. Only when to shut down

**Q14. Testing autonomy requires:**

- A. **Creating conditions for the system to exercise its decision-making** ✅
- B. Removing human controllers
- C. Only static review
- D. Only documentation checks

**Q15. An autonomy test checks whether the system:**

- A. **Requests human intervention when it should relinquish control** ✅
- B. Never requests help
- C. Always requests help
- D. Deletes its data

**Q16. Another autonomy test checks whether the system:**

- A. **Unnecessarily requests human intervention when it should be autonomous** ✅
- B. Is non-deterministic
- C. Is always silent
- D. Has no sensors

**Q17. Which technique may help generate conditions for autonomy testing?**

- A. Pairwise testing of labels
- B. Mutation testing
- C. A/B testing of users
- D. **Boundary value analysis of the operating environment** ✅

**Q18. Positive bias may be deliberately introduced to:**

- A. Remove labels
- B. Increase bias
- C. **Counter inappropriate bias** ✅
- D. Speed up training

**Q19. Bias can often be detected by testing with:**

- A. No data
- B. The training dataset only
- C. The validation dataset only
- D. **An independent dataset** ✅

**Q20. Identifying all data causing bias is difficult because:**

- A. **ML can use combinations of seemingly unrelated features** ✅
- B. Labels are perfect
- C. Data is too clean
- D. Algorithms are deterministic

**Q21. To identify algorithmic bias you may analyse:**

- A. **Training, evaluation and tuning activities** ✅
- B. Only the SLA
- C. Only the UI
- D. Only hardware

**Q22. To identify sample bias you may review:**

- A. Only hardware cost
- B. **The source of training data and the processes used to acquire it** ✅
- C. Only the UI
- D. Only the GPU

**Q23. Measuring how input changes affect outputs for different groups over many interactions is similar to:**

- A. Fault injection
- B. Boundary value analysis
- C. MC/DC
- D. **The LIME method** ✅

**Q24. Bias can be based on:**

- A. Only visible inputs
- B. Only labels
- C. **Hidden variables not explicit in input data but inferred by the algorithm** ✅
- D. Only hardware

**Q25. Collecting demographic data not used as a model input helps to:**

- A. Reduce neurons
- B. Remove testing
- C. **Correlate attributes with results when testing for inappropriate bias** ✅
- D. Increase training speed

**Q26. Most probabilistic systems are also:**

- A. **Non-deterministic** ✅
- B. Rule-based
- C. Deterministic
- D. Static

**Q27. A challenge of non-deterministic systems is that:**

- A. **There may be multiple valid outcomes for the same inputs and preconditions** ✅
- B. They have no outputs
- C. They never change
- D. There is only one valid outcome

**Q28. Multiple valid outcomes cause problems for:**

- A. Only manual testing
- B. Only documentation
- C. Only deployment
- D. **Confirmation testing, regression testing, reproducibility and automation** ✅

**Q29. Expected results for probabilistic systems may include:**

- A. Only error messages
- B. Exact values only
- C. **Tolerances, e.g., within 2% of the optimal solution** ✅
- D. No expected results

**Q30. To get a statistically valid result for a probabilistic system, testers often:**

- A. Skip the test
- B. Run it once
- C. Use only the training data
- D. **Run the test several times** ✅

**Q31. Why do complex AI tasks create a test oracle problem?**

- A. Because they have no users
- B. Because they are slow
- C. **Testers cannot determine expected results as they normally would** ✅
- D. Because they have no code

**Q32. When AI structure is generated by software and too complex, the system can only be tested as:**

- A. A glass box
- B. A grey box with full insight
- C. **A black box** ✅
- D. A white box

**Q33. A facial recognition system using one model to find a face and another to recognize it illustrates:**

- A. **Complexity from several interacting probabilistic components** ✅
- B. A single deterministic component
- C. Sample bias only
- D. Reward hacking

**Q34. Missing information on training data when testing transparency is comparable to:**

- A. Static analysis
- B. White-box testing with full code
- C. Unit testing
- D. **Black-box testing** ✅

**Q35. Transparency can be tested by:**

- A. Asking users only
- B. **Comparing documented data and algorithm information with the actual implementation** ✅
- C. Counting epochs
- D. Running A/B tests

**Q36. ML explainability is often low because:**

- A. The model has no code
- B. Humans create all rules
- C. **The model is generated by code and does not reflect the way humans think** ✅
- D. Data is labeled

**Q37. Different ML models provide:**

- A. No explainability
- B. **Different levels of explainability** ✅
- C. Identical explainability
- D. Perfect explainability

**Q38. Dynamic testing with perturbations to the test data is used to:**

- A. **Understand explainability** ✅
- B. Increase accuracy
- C. Label data
- D. Reduce training time

**Q39. LIME stands for:**

- A. **Local Interpretable Model-Agnostic Explanations** ✅
- B. Layered Interpretable Model Extraction
- C. Local Intelligent Model Evaluation
- D. Linear Interpretable Machine Estimates

**Q40. The LIME method is:**

- A. A coverage measure
- B. Model-specific and needs code access
- C. A labeling tool
- D. **Model-agnostic and uses injected input perturbations and output analysis** ✅

**Q41. A limitation of LIME is that it:**

- A. **Provides possible reasons rather than a definitive reason** ✅
- B. Requires no inputs
- C. Works for every algorithm
- D. Gives definitive proof

**Q42. Interpretability testing typically uses:**

- A. Compilers
- B. Hardware counters
- C. **User surveys and/or questionnaires** ✅
- D. Coverage tools

**Q43. Interpretability depends heavily on:**

- A. Framework only
- B. The SLA
- C. Hardware
- D. **The stakeholder it applies to** ✅

**Q44. A test oracle is:**

- A. A type of ML model
- B. **The source used to determine the expected result of a test** ✅
- C. A labeling tool
- D. A hardware device

**Q45. Ground truth is:**

- A. The loss function
- B. **The actual real-world result the AI system is trying to predict** ✅
- C. The training algorithm
- D. A test oracle always

**Q46. Ground truth differs from a test oracle because an oracle:**

- A. Is always subjective
- B. Always provides the expected value
- C. Is always automated
- D. **May provide only a mechanism to decide if the system works correctly** ✅

**Q47. Which example shows subjective correctness that complicates oracles?**

- A. A file system
- B. A calculator
- C. **Virtual assistants such as Siri and Alexa** ✅
- D. A compiler

**Q48. An oracle with tolerances could define an autonomous car's stopping point:**

- A. **Within a maximum distance of a specific point** ✅
- B. Anywhere
- C. Exactly at one point
- D. Only on the line

**Q49. For expert systems, expected results may be determined by:**

- A. Random choice
- B. Rerunning the system
- C. A calculator
- D. **Consulting an expert, whose opinion may still be wrong** ✅

**Q50. Experts used as oracles should be:**

- A. Unqualified
- B. Only managers
- C. **At least as competent as the experts the system replaces** ✅
- D. Less competent

**Q51. When experts may not approve of automation of their judgement, ratings should be:**

- A. **Double-blind** ✅
- B. Unreviewed
- C. Public
- D. Single-blind

**Q52. Humans are more likely than AI systems to:**

- A. Never be wrong
- B. Be deterministic
- C. **Caveat their responses, e.g., 'I'm not sure, but...'** ✅
- D. Ignore context

**Q53. Which technique alleviates the test oracle problem?**

- A. Load testing
- B. Statement coverage
- C. Smoke testing
- D. **Metamorphic testing** ✅

**Q54. Another technique alleviating the test oracle problem is:**

- A. Boundary coverage
- B. **Back-to-back testing** ✅
- C. Static analysis
- D. Risk assessment

**Q55. Test objectives and acceptance criteria are based on:**

- A. Developer preference
- B. **Perceived product risks** ✅
- C. Test tool choice
- D. Team size

**Q56. Which is NOT an ISO/IEC 25010 characteristic?**

- A. Reliability
- B. Portability
- C. **Autonomy** ✅
- D. Security

**Q57. Adaptability acceptance criteria include checking:**

- A. The colour scheme
- B. The licensing
- C. **The time and resources used to adapt** ✅
- D. The number of labels

**Q58. Flexibility acceptance criteria include checking:**

- A. Only speed
- B. Only labelling
- C. **How the system copes outside the initial specification** ✅
- D. Only hardware

**Q59. Evolution acceptance criteria include checking how well the system copes when:**

- A. **The profile of data changes (concept drift)** ✅
- B. Labels are deleted
- C. Hardware is removed
- D. The UI colours change

**Q60. Autonomy acceptance criteria include checking whether the system can be:**

- A. **'Persuaded' to request human intervention when it should be fully autonomous** ✅
- B. Compressed
- C. Made non-deterministic
- D. Retrained

**Q61. Transparency can be checked by reviewing:**

- A. The SLA
- B. The number of users
- C. **The ease of accessing the algorithm and dataset** ✅
- D. The GPU

**Q62. External validity testing for bias uses:**

- A. Only random data
- B. **External data such as census data** ✅
- C. Only validation data
- D. Only training data

**Q63. A checklist for ethics testing is:**

- A. ISO 25010
- B. **The EC Assessment List for Trustworthy AI** ✅
- C. ISO 26262
- D. SOTIF

**Q64. Probabilistic and non-deterministic systems:**

- A. Are always correct
- B. Have no outputs
- C. **Cannot be evaluated with precise acceptance criteria** ✅
- D. Must have exact outputs

**Q65. Independent tests can identify reward hacking when they:**

- A. Use no measure
- B. Use the same measure
- C. Use only the training data
- D. **Use a different means of measuring success than the agent being tested** ✅

**Q66. Side-effect testing involves:**

- A. Only measuring speed
- B. Only reviewing code
- C. **Identifying potentially harmful side effects and generating tests that provoke them** ✅
- D. Ignoring side effects

**Q67. Safety testing may be carried out in:**

- A. Only production
- B. Only on paper
- C. Only at acceptance
- D. **A virtual test environment** ✅
