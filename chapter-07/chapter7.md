# Chapter 7 – Testing AI-Based Systems Overview (115 min)

> **Testing keywords:** input data testing, ML model testing
> **AI-specific keywords:** AI component, automation bias, big data, concept drift, data pipeline, ML functional performance metrics, training data

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-7.1.1 | K2 | Explain how system specifications for AI-based systems can create challenges in testing |
| AI-7.2.1 | K2 | Describe how AI-based systems are tested at each test level |
| AI-7.3.1 | K1 | Recall factors associated with test data that can make testing AI-based systems difficult |
| AI-7.4.1 | K2 | Explain automation bias and how this affects testing |
| AI-7.5.1 | K2 | Describe the documentation of an AI component and how it supports testing |
| AI-7.6.1 | K2 | Explain the need for frequently testing the trained model to handle concept drift |
| AI-7.7.1 | K4 | For a given scenario, determine a test approach for developing an ML system |

---

## 7.1 Specification of AI-Based Systems

- Requirements and design specifications are **equally important** for AI-based and conventional systems: they are the basis for checking actual behavior against requirements.
- **Incomplete, untestable specifications → test oracle problem** (see 8.7).

Why AI specifications are especially hard:

1. Requirements are often just **high-level business goals and required predictions** (**exploratory** nature). Projects often **start with a dataset** and ask what predictions it can give, unlike conventional projects that specify logic first.
2. **Accuracy is often unknown until independent testing results exist**. Together with exploratory development this leads to **inadequate specs**, as implementation is already under way when acceptance criteria are decided.
3. **Probabilistic nature** → need to specify **tolerances** for quality requirements such as prediction accuracy.
4. If goals are to **replicate human behavior**, requirements are often "**as good as, or better than** the humans replaced", making a **test oracle** hard to define, especially when humans **vary widely** in ability.
5. AI-based **user interfaces** (natural language, computer vision, physical interaction) need **increased flexibility**, which makes it hard to **identify and document all the ways interactions might happen**.
6. **AI-specific quality characteristics** (adaptability, flexibility, evolution, autonomy) must be defined in requirements (Ch. 2); their **novelty** makes them hard to define and test.

## 7.2 Test Levels for AI-Based Systems

- Systems have **AI and non-AI components**. Non-AI components → **conventional approaches**. AI components may need different testing.
- For all levels that include AI components, testing should be **closely supported by data engineers/scientists and domain experts**.
- Major difference: **two new specialized test levels** for **input data** and **models**.

| Test level | Type | Objective and content |

|---|---|---|
| **Input data testing** (7.2.1) | **New** | Ensure data for **training and prediction** is of the **highest quality** (4.3). Includes **reviews**, **statistical techniques** (e.g., testing data for **bias**), **EDA of training data**, **static and dynamic testing of the data pipeline** |
| **ML model testing** (7.2.2) | **New** | Ensure the selected model meets **specified performance criteria**: **ML functional performance criteria** (5.1, 5.2) and **ML non-functional acceptance criteria for the model in isolation** (speed of training, speed of prediction, computing resources, adaptability, transparency). Also checks that the **framework, algorithm, model, settings and hyperparameters** are **as close to optimal as possible**. May include **white-box coverage** (6.2) |
| **Component testing** (7.2.3) | Conventional | For **non-model components** such as **user interfaces and communication components** |
| **Component integration testing** (7.2.4) | Conventional | Check AI and non-AI components **interact correctly**: inputs from the **data pipeline** are received as expected by the model; **predictions** are exchanged with and used correctly by other components (e.g., UI). For **AIaaS**, normally includes **API testing** |
| **System testing** (7.2.5) | Conventional | Complete integrated system works from **functional and non-functional** viewpoints in an **environment closely representative of operations**: **field trials** or **simulator** (if scenarios are hazardous/hard to replicate). **ML functional performance criteria are re-tested** to ensure model-testing results are **not adversely affected** when embedded (especially after deliberate changes, e.g., **compressing a DNN**). Many **non-functional** requirements are tested here (e.g., **adversarial testing for robustness**, **explainability**), and **hardware interfaces (sensors)** where appropriate |
| **Acceptance testing** (7.2.6) | Conventional | Determine if the system is **acceptable to the customer**. Defining acceptance criteria is **challenging** (8.8). For **AIaaS**, check **suitability of the service** and whether **ML functional performance criteria** are achieved |

### 7.2.1 Data pipeline detail

- Comprises components doing **data preparation** (4.1); testing includes **component and integration testing**.
- The **training pipeline** is like a **prototype**; the **operational pipeline** is **fully engineered and automated**. Test them separately, but **also test functional equivalence** of the two.

## 7.3 Test Data for AI-Based Systems

Challenges:

1. **Big data** (**high volume, high velocity, high variety**) is hard to create and manage (e.g., representative test data for **large volumes of images and audio at high speed**).
2. **Input data may need to change over time** (e.g., photos used to test **facial recognition** must be **"aged"** to reflect ageing people).
3. **Personal/confidential data** needs **sanitization, encryption or redaction** techniques; **legal approval** may be required.
4. If testers **use the same implementation as data scientists** for data acquisition and pre-processing, **defects in those steps may be masked**.

## 7.4 Testing for Automation Bias

- Some AI systems **help humans decide**; humans may be **too trusting**. This is **automation bias** (also **complacency bias**), with **two forms**:

| Form | Description | Example |

|---|---|---|
| **1. Accepting recommendations** | Human **accepts the system's recommendations** and **fails to consider other inputs (including their own)** | ML **pre-populates a form** and the human validates it. Typically **reduces decision quality by ~5%** (possibly much more). **Auto-correct** of typed text often changes meaning and users don't notice or override |
| **2. Missing system failures** | Human **fails to monitor** the system adequately and **misses a failure** | **Semi-autonomous vehicles**: occupant becomes too trusting, pays less attention, and can't react when needed |

- Testers must understand how human decision-making may be compromised and test **both the quality of the system's recommendations and the quality of the human's input** from **representative users**.

## 7.5 Documenting an AI Component

Typical documentation content:

| Section | Contents |

|---|---|
| **General** | Identifiers, description, developer details, hardware requirements, license details, version, date, point of contact |
| **Design** | Assumptions and technical decisions |
| **Usage** | Primary and secondary use cases, typical users, approach to self-learning, known bias, ethical issues, safety issues, transparency, decision thresholds, platform, concept drift |
| **Datasets** | Features, collection, availability, pre-processing requirements, use, content, labelling, size, privacy, security, bias/fairness, restrictions/constraints |
| **Testing** | Test dataset (description and availability), independence of testing, test results, testing approach for robustness, explainability, concept drift and portability |
| **Training and ML functional performance** | ML algorithm, weights, validation dataset, selection of metrics, thresholds for metrics, actual metrics |

Clear documentation gives **transparency**. Documentation key to testing:

1. **Purpose, functional and non-functional requirements** → part of the **test basis**.
2. **Architecture and design** (how AI and non-AI components interact) → **integration test objectives** and possible **white-box** testing.
3. **Operating environment specification** → needed to test **autonomy, flexibility, adaptability**.
4. **Source of input data and metadata** → needed to test **functional correctness of untrustworthy inputs**, **explicit/implicit sample bias**, **flexibility incl. mis-learning from poor data in self-learning systems**.
5. **How the system should adapt to environment changes** → **test basis for adaptability**.
6. **Details of expected users** → so testing can be **representative**.

## 7.6 Testing for Concept Drift

- **Concept drift** = the **operational environment changes over time without the trained model changing**, so outputs become **increasingly less accurate and useful**.
- Examples: **marketing campaigns** changing customer behavior; **seasonal** changes; **abrupt** cultural/moral/societal change, e.g., **COVID-19** affecting **sales projection and stock market models**.
- Systems prone to drift should be **regularly tested against agreed ML functional performance criteria** so drift is **detected early**.
- Mitigations: **retire the system** or **re-train** with **up-to-date data**, followed by **confirmation testing, regression testing**, and possibly **A/B testing** (9.4), where the **updated B-system must outperform the original A-system**.

## 7.7 Selecting a Test Approach for an ML System

The approach is **risk-based** and includes **conventional** and **AI-specific** testing. Typical ML risks and mitigations:

| Risk | Cause / Mitigation |

|---|---|
| **Data quality lower than expected** | Prevent per 4.4. Mitigate with **reviews, EDA, dynamic testing** |
| **Operational data pipeline may be faulty** | **Dynamic testing of individual pipeline components** + **integration testing of the complete pipeline** |
| **ML workflow used may be sub-optimal** | Causes: **no up-front agreement** on workflow, **poor workflow choice**, **data engineers not following it**. Mitigate with **expert reviews** (wrong choice) and **hands-on management or audits** (agreement/implementation) |
| **Choice of framework, algorithm, model, settings, hyperparameters may be sub-optimal** | Causes: **lack of expertise** of decision-makers or **poor evaluation/tuning/test steps**. Mitigate with **expert reviews** and **better management** so evaluation, tuning and test steps are followed |
| **Desired ML functional performance not delivered operationally, though the model met criteria in isolation** | Cause: training/test datasets **not representative of operational data**. Mitigate with **expert/user reviews of datasets** |
| **Criteria met, but users unhappy with results** | Cause: **wrong criteria selected** (e.g., **high recall chosen when high precision was needed**). Mitigate with **expert reviews** or **experience-based testing**; if due to **concept drift**, **test the operational system more frequently** |
| **Criteria met, but users unhappy with the service** | Cause: **lack of focus on non-functional requirements** (AI quality characteristics extend beyond **ISO/IEC 25010**). Mitigate with **risk-based prioritization** of quality characteristics and relevant **non-functional testing**, or **experience-based testing** in system testing (see Ch. 8) |
| **Self-learning system not providing the expected service** | Causes: **inappropriate self-learning data** (→ **expert reviews**); **new self-learnt functionality unacceptable** (→ **automated regression testing incl. performance comparison with previous functionality**); **learning in unexpected ways** (→ **experience-based testing**) |
| **Users frustrated by not understanding decisions** | Cause: lack of **explainability, interpretability, transparency** → see 8.6 |
| **Model excellent on data similar to training data but poor otherwise** | Cause: **overfitting** (3.5.1). Detect by testing with a dataset **completely independent of training data**, or **experience-based testing** |
