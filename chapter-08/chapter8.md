# Chapter 8 – Testing AI-Specific Quality Characteristics (150 min)

> **Testing keywords:** test oracle
> **AI-specific keywords:** algorithmic bias, autonomous system, autonomy, expert system, explainability, inappropriate bias, interpretability, LIME method, ML training data, non-deterministic system, probabilistic system, sample bias, self-learning system, transparency

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-8.1.1 | K2 | Explain the challenges in testing created by the self-learning of AI-based systems |
| AI-8.2.1 | K2 | Describe how autonomous AI-based systems are tested |
| AI-8.3.1 | K2 | Explain how to test for bias in an AI-based system |
| AI-8.4.1 | K2 | Explain the challenges created by the probabilistic and non-deterministic nature of AI-based systems |
| AI-8.5.1 | K2 | Explain the challenges created by the complexity of AI-based systems |
| AI-8.6.1 | K2 | Describe how transparency, interpretability and explainability can be tested |
| HO-8.6.1 | H2 | Use a tool to show how explainability can be used by testers |
| AI-8.7.1 | K2 | Explain the challenges in creating test oracles resulting from AI-specific characteristics |
| AI-8.8.1 | K4 | Select appropriate test objectives and acceptance criteria for the AI-specific quality characteristics of a given system |

---

## 8.1 Challenges Testing Self-Learning Systems

| Challenge | Explanation | How to address |

|---|---|---|
| **Unexpected change** | Original requirements/constraints are known, but **little or no information on changes the system makes itself**. If it devised an **innovative or "gamed" implementation** that can't be seen, designing tests is hard. When the system changes itself, **results of previously passing tests can change** (a **test design challenge**) | Design tests that **stay relevant as behavior changes** (avoids a regression-testing problem); may need **new tests based on observed new behavior** |
| **Complex acceptance criteria** | Need expectations for **improvement** when self-learning: simple "improvement" → maybe a **minimum improvement**, or improvement **linked to environmental factors** (e.g., "≥10% improvement in function X if factor F changes by more than Y") | Specify and test **more complex acceptance criteria**; keep a **continuous record of the current baseline functional performance** |
| **Insufficient testing time** | Need to know **how quickly** the system should learn/adapt; hard to specify. If it adapts fast, **no time to run manual tests after each change** | Specify suitable **acceptance criteria** (8.8) and use **automated continuous testing** |
| **Resource requirements** | Acceptance criteria for **resources allowed for self-learning/adaptation** (processing time, memory), and whether usage should be **linked to a measurable improvement** | Affects **specification of acceptance criteria** |
| **Insufficient specification of operational environment** | System may change if inputs are **outside expected ranges** or **not reflected in training data**; inputs may be **attacks such as data poisoning** (9.1.2). Hard to predict all environments and changes | Ideally define the **full scope of possible environment changes as acceptance criteria** |
| **Complex test environment** | Need an environment that can **mimic all high-risk operational changes**; may use tools (e.g., **fault injection tool**), **manipulating inputs and sensors**, or **access to different physical environments** | Test tools, environment management |
| **Undesirable behavior modifications** | System modifies behavior from inputs; testers may not be able to prevent it (e.g., **third-party system** or **testing a production system**). **Repeating the same tests** may make the system better at those tests and influence long-term behavior | Prevent testing from **adversely changing** the system (a **test case design and test management** challenge) |

## 8.2 Testing Autonomous AI-Based Systems

- Autonomous systems must **decide when they need human intervention and when not**. Testing autonomy requires **creating conditions** for the system to exercise this decision-making.
- Tests may check whether the system:
  1. **Requests human intervention** when it **should relinquish control** (e.g., **environment change** or **exceeding the limits of its autonomy**).
  2. **Requests human intervention after a specified period of time** when it should relinquish control.
  3. **Unnecessarily requests** human intervention when it **should keep working autonomously**.
- **Boundary value analysis applied to the operating environment** can help generate the conditions.
- Challenge: defining how **autonomy parameters** show up in the operating environment and creating the test scenarios.

## 8.3 Testing for Algorithmic, Sample and Inappropriate Bias

- Evaluate ML systems against the different biases and **act to remove inappropriate bias**; sometimes **positive bias is deliberately introduced** to counter inappropriate bias.
- **Independent dataset testing** can often detect bias, but it's **hard to identify all data causing bias** because ML can use **combinations of seemingly unrelated features** to create unwanted bias.
- Testing for algorithmic, sample and inappropriate bias (see 2.4) may involve:
  1. **Analysis during training, evaluation and tuning** to see whether **algorithmic bias** exists.
  2. **Reviewing the source of training data and acquisition processes** to identify **sample bias**.
  3. **Reviewing pre-processing** in the ML workflow for effects that could cause **sample bias**.
  4. **Measuring how input changes affect outputs over many interactions**, examining results by **groups** the system may be biased for/against. **Similar to LIME** (8.6); can be done **in production** as well as pre-release.
  5. **Obtaining extra information about input attributes potentially related to bias** and correlating it with results (e.g., **demographic data** that isn't a model input). Bias can come from **"hidden" variables** not explicit in the input but **inferred by the algorithm**.

## 8.4 Challenges Testing Probabilistic and Non-Deterministic Systems

Most probabilistic systems are also **non-deterministic**. Challenges:

1. **Multiple valid outcomes** for the same preconditions and inputs → expected results are harder to define. Problems for: **confirmation testing reuse**, **regression testing reuse**, **reproducibility**, **test automation**.
2. The tester needs **deeper knowledge of required behavior** to define reasonable checks instead of an exact value; expected results may include **tolerances** (e.g., "is the actual result within 2% of the optimal solution?").
3. Where a single definitive output is impossible, **run the test several times** to get a **statistically valid** result.

## 8.5 Challenges Testing Complex AI-Based Systems

- AI is often used for tasks **too complex for humans** → **test oracle problem** (testers can't determine expected results). E.g., finding **patterns in large data volumes** that humans can't find.
- When the **internal structure is generated by software** and too complex to understand, the system can **only be tested as a black box**; even visible structure gives **no additional useful information**.
- Complexity increases with **probabilistic/non-deterministic** behavior (8.4).
- It's worse with **several interacting components**, each probabilistic. E.g., a **facial recognition** system with **one model to find a face** in an image and **another to recognize which face**. Interactions are hard to comprehend → hard to identify all risks and design adequate tests.

## 8.6 Testing Transparency, Interpretability and Explainability

- Developers may provide info on **sources of training data, labelling, component design**. If unavailable, test design is hard (e.g., can't identify **gaps in training data**). Comparable to **black-box vs white-box** testing.
- **Transparency** testing: **compare documented info on data and algorithm with the actual implementation**; see how closely they match.
- In ML it is often harder than in conventional systems to **explain the link between a specific input and output**, because the **model is itself generated by code (the algorithm)** and **doesn't reflect how humans think**. Different models offer **different explainability** and should be chosen according to requirements (including **explainability and testability**).
- **Dynamic testing with perturbations** to the test data helps understand explainability; methods can **quantify and visualize** it. Some are **model-agnostic**; others are **model-specific** and need model access. **Exploratory testing** also helps understand input–output relationships.
- **LIME (Local Interpretable Model-Agnostic Explanations):**
  - **Model-agnostic**; uses **dynamically injected input perturbations** and **output analysis** to show the input–output relationship.
  - Limitations: gives **possible reasons, not a definitive reason**; **not applicable to all algorithms**.
- **Interpretability** depends on **who** it applies to; stakeholders have different needs. Measuring understanding is hard because stakeholders **vary in ability and may disagree**, and typical stakeholder profiles may be hard to identify. Usually done through **user surveys and/or questionnaires**.

### 8.6.1 Hands-On Exercise (H2)

Use a tool to explain the previously built model (e.g., **LIME** for an **image or text classification** model) and generate explanations of decisions, especially **how input features influence outputs**.

## 8.7 Test Oracles for AI-Based Systems

- **Test oracle** = the **source used to determine the expected result of a test**. The **test oracle problem** = difficulty determining expected results.
- For complex, non-deterministic or probabilistic systems, hard without **ground truth** (the **actual real-world result** the AI tries to predict). **Ground truth ≠ test oracle**: an oracle may provide **only a mechanism to decide whether the system works correctly**, not necessarily an expected value.
- **Self-learning/evolving** systems modify themselves, so **functional expectations must be updated frequently**.
- Correctness may be **subjective**: e.g., **virtual assistants (Siri, Alexa)** – users have different expectations and results depend on **word choice and clarity of speech**.
- Sometimes expected results can use **limits/tolerances** (e.g., an **autonomous car's stopping point within a maximum distance** of a target).
- For **expert systems**, consult an **expert** (who may be wrong). Considerations:
  1. Experts **vary in competence**; they must be **at least as competent as the experts being replaced**.
  2. Experts **may disagree** even with the same information.
  3. Experts may **not approve of automating their judgement** → ratings should be **double-blind** (neither experts nor evaluators know which ratings were automated).
  4. Humans are more likely to **caveat** responses ("I'm not sure, but…"); if the AI can't do this, **consider it when comparing**.
- Techniques that **alleviate the oracle problem:** **A/B testing** (9.4), **back-to-back testing** (9.3), **metamorphic testing** (9.5).

## 8.8 Test Objectives and Acceptance Criteria

- Based on **perceived product risks**, often found from analysis of required **quality characteristics**.
- Include **ISO/IEC 25010** characteristics (**functional suitability, performance efficiency, compatibility, usability, reliability, security, maintainability, portability**) **plus**:

| Aspect | Acceptance criteria |

|---|---|
| **Adaptability** | Check the system **still functions correctly and meets non-functional requirements after adapting** (e.g., **automated regression testing**); check the **time** to adapt; check the **resources** used to adapt |
| **Flexibility** | How the system copes **outside the initial specification** (e.g., **automated regression testing in the changed environment**); check **time and/or resources** used to change itself for a new context |
| **Evolution** | How well the system **learns from its own experience**; how it copes when the **data profile changes (concept drift)** |
| **Autonomy** | How it responds when **forced outside the operational envelope** for full autonomy; whether it can be **"persuaded" to request human intervention** when it should be fully autonomous |
| **Transparency, interpretability, explainability** | **Transparency:** review **ease of accessing the algorithm and dataset**. **Interpretability/explainability:** **question system users** (or people with similar background if actual users unavailable) |
| **Freedom from inappropriate bias** | Use an **independent bias-free test suite** or **expert reviewers**; compare results with **external data such as census data** to check bias on **inferred variables** (**external validity testing**) |
| **Ethics** | Check against a checklist such as the **EC Assessment List for Trustworthy AI**, which supports the key requirements of the **Ethics Guidelines for Trustworthy AI** |
| **Probabilistic and non-deterministic systems** | **Cannot be evaluated with precise acceptance criteria**; when working correctly the system **may return slightly different results for the same tests** |
| **Side effects** | **Identify potentially harmful side effects** and try to **generate tests that make the system show them** |
| **Reward hacking** | **Independent tests** can identify it when they use **a different means of measuring success** than the intelligent agent under test |
| **Safety** | Evaluate carefully, perhaps in a **virtual test environment** (10.2); may include **attempts to force the system to harm itself** |

For ML systems, the required **ML functional performance metrics** should be specified (Ch. 5).
