# Chapter 9 – Methods and Techniques for Testing AI-Based Systems (245 min)

> **Testing keywords:** A/B testing, adversarial testing, back-to-back testing, error guessing, experience-based testing, exploratory testing, metamorphic relation (MR), metamorphic testing (MT), pairwise testing, pseudo-oracle, test oracle problem, tours
> **AI-specific keywords:** adversarial attack, adversarial example, data poisoning, ML system, trained model

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-9.1.1 | K2 | Explain how testing ML systems can help prevent adversarial attacks and data poisoning |
| AI-9.2.1 | K2 | Explain how pairwise testing is used for AI-based systems |
| LO-9.2.1 | H2 | Apply pairwise testing to derive and execute test cases for an AI-based system |
| AI-9.3.1 | K2 | Explain how back-to-back testing is used for AI-based systems |
| AI-9.4.1 | K2 | Explain how A/B testing is applied to AI-based systems |
| AI-9.5.1 | K3 | Apply metamorphic testing for testing AI-based systems |
| HO-9.5.1 | H2 | Apply metamorphic testing to derive and execute test cases for a given scenario |
| AI-9.6.1 | K2 | Explain how experience-based testing can be applied to AI-based systems |
| HO-9.6.1 | H2 | Apply exploratory testing to an AI-based system |
| AI-9.7.1 | K4 | For a given scenario, select appropriate test techniques for an AI-based system |

---

## 9.1 Adversarial Attacks and Data Poisoning

### 9.1.1 Adversarial Attacks

- **Adversarial attack:** an attacker **subtly perturbs valid inputs** to the trained model to cause **incorrect predictions**. The perturbed inputs are **adversarial examples**.
- First noticed with **spam filters** (slightly modified spam still readable but not detected). Now more associated with **image classifiers**: changing **a few pixels invisible to the human eye** can make a neural network classify an image as a very different object **with high confidence**.
- Adversarial examples are generally **transferable**: an example that makes one ML system fail often makes **another ML system trained for the same task** fail, even with **different training data and architectures**.

| Attack type | Description |

|---|---|
| **White-box** | Attacker **knows the algorithm, model settings and parameters** (reasonable transparency). Makes **small input perturbations** and monitors which cause **large output changes** |
| **Black-box** | Attacker **explores the model's functionality**, **builds a duplicate model**, then uses a **white-box approach on the duplicate**. Because of **transferability**, examples usually work on the original. If no duplicate is possible, **high-volume automated testing** can discover adversarial examples |

- **Adversarial testing** = performing adversarial attacks **to identify vulnerabilities** so preventative measures can be taken. Identified adversarial examples are **added to the training data** so the model learns to recognize them correctly.

### 9.1.2 Data Poisoning

- Attacker **manipulates training data** for one of two goals:
  1. **Insert backdoors or neural network trojans** to enable future intrusions; or (more often)
  2. Use **corrupted training data (e.g., mislabeled data)** to make the model give **incorrect predictions**.
- Attacks can be **targeted** (misclassify in specific situations) or **indiscriminate** (e.g., like **denial of service**).
- Examples: **Microsoft Tay chatbot** (a relatively small number of harmful Twitter conversations trained it via feedback to produce tainted conversations); **falsely reporting millions of spam emails as not spam** to skew spam filters.
- Concern: **public, widely used AI datasets** becoming poisoned.
- **Detection/prevention:**
  - **EDA** (poisoned data may appear as **outliers**).
  - **Review data acquisition policies** to ensure **provenance** of training data.
  - **A/B testing** to check the updated version is **still closely aligned with the previous version**.
  - **Regression testing with a trusted test suite**.

## 9.2 Pairwise Testing

- AI systems (big data, real-world interaction like **self-driving cars**) can have an **extremely high number of parameters**; exhaustive testing is a **practically infinite** number of tests.
- **Combinatorial testing** greatly reduces test count, ideally **without compromising defect detection**. **Pairwise testing** is the **most widely used** because it is **easy to understand**, has **ample tool support**, and research shows **most defects are caused by interactions of few parameters**.
- Even pairwise suites may be large → **automation and virtual test environments** (10.2) often needed.
- **Self-driving car example – parameters:**
  - Environment constraints: **road types and surfaces, weather, traffic, visibility**.
  - Vehicle functions: **adaptive cruise control, lane keeping assistance, lane change assistance**.
  - **Sensor input** at varying effectiveness (e.g., a **camera gets dirtier** during a journey).
- Research is **unclear on the rigor needed** for combinatorial testing of **safety-critical AI**. Pairwise may **not be sufficient** but is **effective at finding defects**.

### 9.2.1 Hands-On Exercise (H2)

For an AI-based system with **at least 5 parameters and at least 500 possible combinations**, use a **pairwise tool** to get a reduced set, execute them, and **compare the pairwise count with the full combination count**.

## 9.3 Back-to-Back Testing

- Potential solution to the **test oracle problem**. Also known as **differential testing**.
- An **alternative version of the system is used as a pseudo-oracle** and its outputs are compared with the SUT's. The pseudo-oracle could be an **existing system**, or **built by a different team**, possibly on **another platform, architecture and language**.
- For **functional suitability**, the pseudo-oracle **need not meet the same non-functional criteria** (e.g., may be **slower**, so **cheaper**).
- In ML: use **different frameworks, algorithms and model settings** to create an **ML pseudo-oracle**; sometimes a **conventional non-AI** system can be the pseudo-oracle.
- For effectiveness there should be **no common software** in pseudo-oracle and SUT; otherwise **the same defect may cause both to match while both are wrong**. **Reuse of immature open-source AI code** and **poor documentation** of reusable AI solutions can compromise the pseudo-oracle.

## 9.4 A/B Testing

- **Compare the response of two variants (A and B) to the same inputs** to decide **which is better**. A **statistical** approach, typically needing **several test runs**.
- Simple example: **two promotional offers** emailed to two halves of a marketing list; success decides which to use. E-commerce/web companies use it **in production**, diverting consumers to different functionality.
- It's one approach to the **test oracle problem** (the **existing system is a partial oracle**). It **does not generate test cases** or guide test design (though **operational inputs** are often used).
- For **AI system updates** with agreed acceptance criteria (e.g., **ML functional performance metrics**): check the **updated variant performs as well as or better than** the previous. Works for simple classifiers and complex systems (e.g., **smart city transport routing** compared via **average commute times on consecutive weeks**).
- For **self-learning systems:** after a change, run automated tests and compare with the state before. **If improved, accept; otherwise revert** to the previous state.
- **A/B vs back-to-back:** A/B **compares two variants of the same system**; back-to-back is used **to detect defects**.

## 9.5 Metamorphic Testing (MT)

- Generates **follow-up test cases from a source test case that passed**, by changing (**metamorphizing**) it according to a **metamorphic relation (MR)**. The MR is based on **a property of a required function** and describes **how a change in inputs is reflected in the expected results**.

### Example: average function

- **Source test:** set of numbers + expected average (passed).
- **MR 1:** **change the order** of numbers → expected result **stays the same** (no need to calculate it).
- **MR 2:** **multiply each element by 2** → expected result = **original × 2** (any multiplier works → infinite follow-ups). So expected results may be **the same or different** from the source.

### Key characteristics

- Applicable to most test objects, **functional and non-functional** (e.g., installability with parameters selected in different sequences).
- Especially useful when **expected results are hard to generate** (no inexpensive **test oracle**), e.g., **big-data analysis** AI or when testers don't know **how the ML algorithm derives predictions**.
- Used in AI for **image recognition, search engines, route optimization, voice recognition**.
- Can work **even if no source test case can be verified as correct**: generate tests and check that **the relationships between outputs hold**. Example: an **actuarial AI** predicting age at death: **more cigarettes smoked → predicted age at death should decrease (or at least stay the same)**.
- **First proposed in 1998.** Expected results of follow-ups are **relative** to the source, not **absolute**.
- Easy concept; can be applied by testers with **little experience** who **understand the domain**; **similar cost** to traditional techniques.
- **Effective:** only **3–6 diverse MRs** can reveal **over 90%** of defects findable with a traditional oracle.
- Follow-ups can be **auto-generated** from well-specified MRs, but **no commercial tools** currently. **Google** uses automated MT for **Android graphics drivers** with the open-source **GraphicsFuzz** tool.

### 9.5.1 Hands-On Exercise (H2)

1. Derive several MRs for an AI application (some with **same** expected results, some **different**).
2. Generate **source test cases** (needn't be guaranteed to pass; remember MT's limits without a **"gold standard"**).
3. Derive **follow-up test cases**.
4. **Run** them.

## 9.6 Experience-Based Testing of AI-Based Systems

Includes **error guessing, exploratory testing and checklist-based testing**.

- **Error guessing:** based on tester knowledge, **typical developer errors**, and **failures in similar systems or previous versions**. AI example: knowing ML systems have failed due to **systemically biased training data**.
- **Exploratory testing:** tests are **designed, generated and executed iteratively**; later tests derive from earlier results. Especially useful with **poor specifications or test oracle problems**; should **supplement systematic techniques** such as MT.
- **Tour** = a **metaphor for a set of strategies and goals** for exploratory testing with a **special focus**. AI tours may focus on **bias, underfitting, overfitting**. E.g., a **data tour**: identify **types of data used for training, distribution, variations, format, ranges**, then use them to test the model.
- **EDA** is closely related to exploratory testing: examining data for **patterns, relationships, trends and outliers**; **interactive, hypothesis-driven** ("We explore data with expectations. We revise our expectations based on what we see… and we iterate"). Needs tools for **data interaction** and **data visualization**. Exploratory techniques driven by visualization can **validate the ML algorithm, identify changes giving efficient models, and leverage domain expertise**.

### Google ML Test Checklist (28 tests written as assertions)

| Area | Tests |

|---|---|
| **ML Data** | 1. Feature expectations are captured in a schema. 2. All features are beneficial. 3. No feature's cost is too much. 4. Features adhere to metalevel requirements. 5. The data pipeline has appropriate privacy controls. 6. New features can be added quickly. 7. All input feature code is tested |
| **Model Development** | 1. Model specs are reviewed and submitted. 2. Offline and online metrics correlate. 3. All hyperparameters have been tuned. 4. The impact of model staleness is known. 5. A simpler model is not better. 6. Model quality is sufficient on important data slices. 7. The model is tested for considerations of inclusion |
| **ML Infrastructure** | 1. Training is reproducible. 2. Model specs are unit tested. 3. The ML pipeline is integration tested. 4. Model quality is validated before serving. 5. The model is debuggable. 6. Models are canaried before serving. 7. Serving models can be rolled back |
| **Monitoring** | 1. Dependency changes result in notification. 2. Data invariants hold for inputs. 3. Training and serving are not skewed. 4. Models are not too stale. 5. Models are numerically stable. 6. Computing performance has not regressed. 7. Prediction quality has not regressed |

### 9.6.1 Hands-On Exercise (H2)

Perform a **data tour** on a model and dataset (types of data and distributions for various parameters) and **EDA** to find **missing data and/or potential bias**.

## 9.7 Selecting Test Techniques for AI-Based Systems

- **Non-AI components:** same selection as conventional testing. **AI components:** choices may be more constrained.
- For a **test oracle problem**, mitigate (based on risk) with:

| Technique | Notes |

|---|---|
| **Back-to-back testing** | Needs **test cases** and an **equivalent system as pseudo-oracle** (for regression testing this can be the **previous version**). For effective defect detection, an **independently developed** system may be needed |
| **A/B testing** | Often uses **operational inputs** as test cases; compares **two variants of the same system** using **statistical analysis**. Can check for **data poisoning** of a new variant, or **automated regression testing of a self-learning system** |
| **Metamorphic testing** | Can be used by **inexperienced testers** to cost-effectively find defects (but they must **understand the domain**). **Not suitable for definitive results** (expected results are **relative**). **No commercial tools**, but many tests can be **generated manually** |

- **Adversarial testing:** for ML models where **mishandling adversarial examples could have significant impact** or the system **may be attacked**. Similarly **data poisoning testing**.
- **Pairwise testing:** when the system is **complex with multiple parameters**.
- **Experience-based testing:** often suitable, especially for **training data and operational data**. **EDA** validates the ML algorithm, finds efficiency improvements, leverages domain expertise. Google finds its **ML test checklist** effective.
- **Neural network coverage:** often suitable for **mission-critical systems**; some criteria are more rigorous than others.
