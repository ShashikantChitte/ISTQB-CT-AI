# Chapter 11 – Using AI for Testing (195 min)

> **Testing keyword:** visual testing
> **AI-specific keywords:** Bayesian techniques, classification, clustering algorithm, defect prediction, graphical user interface (GUI)

## Learning Objectives

| ID | Level | Objective |
|---|---|---|
| AI-11.1.1 | K2 | Categorize the AI technologies used in software testing |
| HO-11.1.1 | H2 | Discuss, using examples, those testing activities where AI is less likely to be used |
| AI-11.2.1 | K2 | Explain how AI can assist in analyzing new defects |
| AI-11.3.1 | K2 | Explain how AI can assist in test case generation |
| AI-11.4.1 | K2 | Explain how AI can assist in optimization of regression test suites |
| AI-11.5.1 | K2 | Explain how AI can assist in defect prediction |
| HO-11.5.1 | H2 | Implement a simple AI-based defect prediction system |
| AI-11.6.1 | K2 | Explain the use of AI in testing user interfaces |

---

## 11.1 AI Technologies for Testing

All technologies in 1.4 can support some aspect of testing. According to **Harman**, software engineering uses **three broad areas** of AI technology:

| Area | Description | Testing examples |
|---|---|---|
| **Fuzzy logic and probabilistic methods** | Handle **real-world problems that are themselves probabilistic** | Analyze and predict **system failures using Bayesian techniques**: estimate **likelihood of components/functions failing**, reflect **randomness of human interaction** |
| **Classification, learning and prediction** | Embodied by **ML** | **Predicting costs** in project planning, **predicting defects**; **defect management (11.2)**, **defect prediction (11.5)**, **UI testing (11.6)** |
| **Computational search and optimization** | Solve optimization problems via **computational search of large, complex search spaces** (search algorithms) | **Generating test cases (11.3)**, finding the **smallest number of tests achieving a coverage criterion**, **optimizing regression tests (11.4)** |

The categorization is **broad** with **considerable overlap**; it is just one valid categorization.

### 11.1.1 Hands-On Exercise (H2) – Where AI is less likely to be used

Discussion of testing tasks **currently impractical for AI**:

- **Specifying test oracles**
- **Communicating with stakeholders** to clarify ambiguities and retrieve missing information
- **Suggesting improvements to the user experience**
- **Challenging stakeholder assumptions and asking uncomfortable questions**
- **Understanding user needs**

Distinguish **weak (narrow) AI** (limited tasks) from **general AI** (currently not available; see 1.2).

## 11.2 Using AI to Analyze Reported Defects

Reported defects are **categorized, prioritized, and duplicates identified**: **defect triage / analysis**, intended to **optimize elapsed time in defect resolution**. AI can help with:

| Area | How |
|---|---|
| **Categorization** | **NLP** analyzes defect report text and extracts topics (e.g., **affected functionality area**), which together with metadata feed **clustering algorithms** such as **k-nearest neighbors or support vector machines**. They find **suitable categories** and **highlight similar or duplicate defects**. Particularly useful for **automated defect reporting systems** (e.g., **Microsoft Windows, Firefox**) and **large projects with many engineers** |
| **Criticality** | ML models **trained on features of the most critical defects** identify defects **most likely to cause failures** that account for **a large percentage of reported defects** |
| **Assignment** | ML models **suggest which developers** should fix a defect, based on **defect content and previous assignments** |

## 11.3 Using AI for Test Case Generation

- Can **quickly create testing assets** and **maximize coverage** (code or requirements).
- Basis for generation: **source code**, **user interface**, **machine-readable test model**. Some tools use **observation of low-level system behavior** via **instrumentation or log files**.
- **Test oracle problem:** unless a **test model** defining required behavior is used, the tool **doesn't know expected results**. Solutions: **back-to-back testing** with a suitable **pseudo-oracle** (9.3), or use simple failure indicators: **no "application not responding" and no crash**.
- Research vs **non-AI fuzz testing tools**: AI-based tools achieved **equivalent coverage**, found **more defects**, and **reduced the average steps to cause a failure from ~15,000 to ~100**, making **debugging far easier**.

## 11.4 Using AI for Optimization of Regression Test Suites

- As systems change, new tests become candidates for the regression suite. To prevent it growing too large, **frequently optimize** it: **select, prioritize and even augment** test cases.
- AI tools analyze **previous test results, associated defects and latest changes** (e.g., **features broken more frequently**, **tests exercising code impacted by recent changes**).
- Research: **50% reduction** in regression suite size while still detecting most defects; **40% reduction** in execution time for **continuous integration testing** without significant loss in fault detection.

## 11.5 Using AI for Defect Prediction

- Predicts **whether a defect is present**, **how many defects** are present, or **whether defects can be found** (depends on tool sophistication).
- Results are used to **prioritize testing** (more tests for components with more predicted defects).
- Based on **source code metrics, process metrics and/or people and organizational metrics**. So many factors that the relationship with defect likelihood is **beyond human capabilities** → an **AI (typically ML) approach is a necessity**.
- **Most effective when based on prior experience in a similar situation** (same code base and/or same developers).
- Best predictors: **people and organizational measures**, rather than widely used **source code metrics** like **lines of code** and **cyclomatic complexity**.

### 11.5.1 Hands-On Exercise (H2)

Use a dataset (source code measures + defect data) to build a simple defect prediction model and predict defect likelihood for similar code. Use **at least four features** and explore **how results change with different features**.

## 11.6 Using AI for Testing User Interfaces

### 11.6.1 Using AI to Test *Through* the GUI

- Testing through the GUI is typical for **manual testing** (other than component testing) and often the **starting point for test automation**; tests **emulate human interaction**. Scripted automation uses **capture/playback** with **actual coordinates** or **software-defined objects/widgets**. Drawbacks: **brittle object identification**, sensitive to **interface, code and platform changes**.
- **AI reduces brittleness** by identifying objects using various criteria (**XPath, label, id, class, X/Y coordinates**) and choosing the **historically most stable** criteria. Example: a button's **ID changes every release**, so the tool **gives it lower importance** over time and relies on other criteria. It **classifies UI objects as matching the test or not**.
- **Visual testing:** uses **image recognition** to interact with GUI objects **through the same interface as a real user**, with **no access to underlying code**, so it is **completely non-intrusive and independent of the underlying technology**. Scripts interact with **images, buttons and text fields on screen** like a human, **unaffected by overall screen layout**. Earlier limited by **computing resources**, but **affordable AI image recognition** now makes it **mainstream**.

### 11.6.2 Using AI to Test *the* GUI

- ML models (heuristics + supervised learning) judge the **acceptability of UI screens**: identify **incorrectly rendered elements**, **inaccessible or hard-to-detect objects**, and other **visual appearance** issues.
- AI **computer vision** can **compare images (e.g., screenshots)** to find unintended changes in **layout, size, position, color, font** or other visible attributes, supporting **regression testing** of the UI.
- Combining acceptability checks with comparison creates tools that advise whether **UI changes are likely acceptable to users** or **should be flagged for human checking**.
- Also supports **compatibility testing** across **browsers, devices or platforms**.
