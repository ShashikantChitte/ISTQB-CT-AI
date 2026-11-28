# ISTQB CT-AI Mock Quiz: Set 8 (Questions 1-40)

These are original practice questions based on the CT-AI syllabus topics. They are not actual exam questions. The correct answer is in **bold**.

---

**1. Which statement best describes "flexibility" in AI-based systems?**

- a) The ability to be installed easily
- b) The ability to use less memory
- c) The ability to run faster
- d) **The ability to be used in contexts not originally specified**

**2. Which quality characteristic covers handling of ethical and fairness issues in AI?**

- a) Installability
- b) Replaceability
- c) Co-existence
- d) **Bias and ethics considerations**

**3. "Autonomy" testing aims to verify:**

- a) Button size
- b) Font rendering
- c) Installation steps
- d) **Safe behavior when the system acts without human oversight**

**4. Evolution as a quality characteristic means:**

- a) Software version numbers
- b) Team growth
- c) **The system's ability to improve itself within defined limits and acceptable behavior**
- d) Hardware upgrades only

**5. Which of the following is a test challenge for self-learning systems?**

- a) **Behavior at test time may differ from behavior after later learning**
- b) Requirements are static
- c) Behavior never changes
- d) Tests never expire

**6. Which of the following is a risk with probabilistic systems?**

- a) Results are always repeatable
- b) **The same input can produce different outputs, complicating test results**
- c) They have no outputs
- d) They need no tests

**7. Which defines a "black box" AI system?**

- a) It has no inputs
- b) It is always correct
- c) It uses no data
- d) **Internal decision logic is not easily understood**

**8. Which of the following helps detect unintended side effects?**

- a) Using fewer tests
- b) Removing logs
- c) Ignoring environment
- d) **Monitoring the agent's environment effects during testing**

**9. Which approach reduces the test oracle problem for classifiers?**

- a) Skip testing
- b) Use no expected results
- c) **Use labeled ground-truth test data**
- d) Use only random inputs

**10. "Ground truth" refers to:**

- a) A coverage metric
- b) A hardware term
- c) **The verified correct labels or values for data**
- d) A type of neuron

**11. Which is a limitation of using a human expert as test oracle?**

- a) Always instant
- b) Free and unlimited
- c) **Subjectivity and inconsistency**
- d) Always perfect

**12. Which is the main reason ML testing needs statistical thinking?**

- a) Only one test is run
- b) There are no metrics
- c) **Results are measured as rates and distributions, not single pass/fail outcomes**
- d) Tests are deterministic

**13. A single failing prediction in an ML model:**

- a) Always means the model is rejected
- b) **Does not necessarily mean the model is unacceptable**
- c) Means no bias
- d) Means no training occurred

**14. Acceptance criteria for ML often include:**

- a) **Thresholds for metrics, fairness and robustness**
- b) Only code coverage
- c) Only documentation
- d) Only lines of code

**15. Which is a robustness test for a speech recognition system?**

- a) **Adding background noise and different accents**
- b) Changing the display
- c) Changing fonts
- d) Changing the compiler

**16. Which is a test of "explainability" in practice?**

- a) **Check that explanations are consistent and understandable to stakeholders**
- b) Check installer size
- c) Check network speed
- d) Check logs only

**17. Which risk is associated with explainability methods like LIME?**

- a) **Explanations may be unstable or only locally valid**
- b) They remove bias
- c) They need no data
- d) They always represent the global model

**18. Who typically defines acceptable bias thresholds?**

- a) No one
- b) Compilers
- c) **Stakeholders, legal/ethical experts and domain owners**
- d) Only developers

**19. Which of the following is a human bias a tester should avoid?**

- a) Using a tool
- b) Using version control
- c) Using a checklist
- d) **Confirmation bias when evaluating model results**

**20. Automation bias in AI use means:**

- a) Using automation less
- b) Automating all tests
- c) Distrusting all automation
- d) **Over-trusting automated AI outputs**

**21. Which is an example of sample bias?**

- a) Slow server
- b) **Face dataset mostly containing one ethnicity**
- c) Wrong font
- d) Missing logo

**22. Which is an example of algorithmic bias?**

- a) Dataset typos
- b) UI mismatch
- c) **Optimization favoring overall accuracy that hurts a minority group**
- d) Slow network

**23. Which is an example of inherited bias?**

- a) **Using a pre-trained model that encodes stereotypes**
- b) Network bias
- c) UI bias
- d) Hardware bias

**24. Measurement bias arises when:**

- a) Hardware is new
- b) Models are too small
- c) Tests are fast
- d) **Data collection instruments systematically distort values**

**25. Historical bias in data means:**

- a) **Past societal inequities are reflected in the data**
- b) Data is archived
- c) Data is compressed
- d) Data is old format

**26. Which is an effective step to find bias before deployment?**

- a) **Evaluate performance by subgroup**
- b) Only check training loss
- c) Evaluate only overall average
- d) Skip evaluation

**27. Which practice helps ensure traceability in ML?**

- a) Skipping documentation
- b) Deleting experiment logs
- c) **Logging data, code, parameters and model versions**
- d) Overwriting models

**28. A model card documents:**

- a) Budget
- b) **Intended use, performance and limitations of a model**
- c) Source code only
- d) Hardware wiring

**29. A datasheet for datasets documents:**

- a) Test cases
- b) **Data origin, collection and known limitations**
- c) Model weights
- d) Build scripts

**30. Which activity is part of "AI governance"?**

- a) **Defining accountability and oversight for AI use**
- b) Choosing colors
- c) Cleaning logs
- d) Compiling models

**31. Human oversight options include:**

- a) Only manual
- b) **Human-in-the-loop, on-the-loop, in-command**
- c) Only fully autonomous
- d) No oversight

**32. In "human-in-the-loop" systems:**

- a) Humans are removed
- b) There are no decisions
- c) **A human approves or intervenes in each decision**
- d) The system acts alone

**33. Which is an example of a safety-related test for autonomous cars?**

- a) Font check
- b) Install test
- c) Login test
- d) **Pedestrian crossing at night in rain**

**34. Scenario-based testing for autonomy uses:**

- a) Only unit tests
- b) **Defined driving scenarios with parameters varied**
- c) Only code coverage
- d) Only random numbers

**35. Scenario coverage measures:**

- a) Defect counts
- b) Neuron activations
- c) Code lines
- d) **Proportion of relevant operating scenarios tested**

**36. Operational design domain (ODD) defines:**

- a) The release date
- b) The hardware list
- c) **The conditions in which an autonomous system is designed to operate**
- d) The budget

**37. Which is a fail-safe design for AI controllers?**

- a) Disable sensors
- b) **Fallback to a safe state when confidence is low**
- c) Continue regardless
- d) Remove monitoring

**38. Confidence scores help testers to:**

- a) Remove all errors
- b) **Identify uncertain predictions for review**
- c) Replace metrics
- d) Increase data

**39. Out-of-distribution inputs are:**

- a) **Inputs that differ from training data distribution**
- b) Inputs from testers only
- c) Inputs with labels
- d) Inputs inside training distribution

**40. Models often perform poorly on out-of-distribution inputs because:**

- a) They always generalize
- b) **They have not learned patterns for such data**
- c) They memorize nothing
- d) They are deterministic

---

## Answer Key (Set 8)

1-d, 2-d, 3-d, 4-c, 5-a, 6-b, 7-d, 8-d, 9-c, 10-c, 11-c, 12-c, 13-b, 14-a, 15-a, 16-a, 17-a, 18-c, 19-d, 20-d, 21-b, 22-c, 23-a, 24-d, 25-a, 26-a, 27-c, 28-b, 29-b, 30-a, 31-b, 32-c, 33-d, 34-b, 35-d, 36-c, 37-b, 38-b, 39-a, 40-b
