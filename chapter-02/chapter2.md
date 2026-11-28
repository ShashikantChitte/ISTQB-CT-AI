# Chapter 2 – Quality Characteristics for AI-Based Systems (105 min)

> **AI-specific keywords:** adaptability, algorithmic bias, autonomy, bias, evolution, explainability, explainable AI (XAI), flexibility, inappropriate bias, interpretability, ML system, machine learning, reward hacking, robustness, sample bias, self-learning system, side effects, transparency
> **Testing keywords:** none

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-2.1.1 | K2 | Explain the importance of flexibility and adaptability as characteristics of AI-based systems |
| AI-2.2.1 | K2 | Explain the relationship between autonomy and AI-based systems |
| AI-2.3.1 | K2 | Explain the importance of managing evolution for AI-based systems |
| AI-2.4.1 | K2 | Describe the different causes and types of bias found in AI-based systems |
| AI-2.5.1 | K2 | Discuss the ethical principles that should be respected in development, deployment and use of AI-based systems |
| AI-2.6.1 | K2 | Explain the occurrence of side effects and reward hacking in AI-based systems |
| AI-2.7.1 | K2 | Explain how transparency, interpretability and explainability apply to AI-based systems |
| AI-2.8.1 | K1 | Recall the characteristics that make it difficult to use AI-based systems in safety-related applications |

---

## 2.1 Flexibility and Adaptability

Closely related, but in this syllabus:

| Characteristic | Meaning |

|---|---|
| **Flexibility** | Ability of the system to be **used in situations that were not part of the original requirements** |
| **Adaptability** | **Ease** with which the system can be **modified for new situations**, e.g., different hardware or changing operational environments |

Both are useful when:

- the operational environment is **not fully known** at deployment;
- the system must **cope with new operational environments**;
- the system must **adapt to new situations**;
- the system must **decide when to change its behavior**.

**Self-learning** AI-based systems are expected to show all of the above, so they **must be adaptable** and have the **potential to be flexible**.

Requirements should include:

- details of the **environment changes** the system should adapt to;
- **constraints on time and resources** used to adapt (e.g., how long it may take to recognize a new type of object).

## 2.2 Autonomy

- A **fully autonomous** system would be **completely independent of human oversight and control**. In practice, full autonomy is **not often desired**. (Fully self-driving cars, popularly called "autonomous", are officially classified as having **"full driving automation"**.)
- Autonomous systems are seen as "smart", so they usually contain **AI-based components**:
  - **Situational awareness** (e.g., sensors + image processing) → **ML, especially deep learning**, is the most effective approach.
  - **Decision-making and control** functions can also be done effectively by AI components.
- Not every AI-based system is autonomous.
- **Autonomy (syllabus definition):** the ability of the system to **work independently of human oversight and control for prolonged periods of time**.
- What must be specified and tested:
  - **How long** the system should perform satisfactorily **without human intervention**.
  - **Which events** require the system to **give control back to human controllers**.

## 2.3 Evolution

- **Evolution** = the ability of the system to **improve itself in response to changing external constraints**. Successful **self-learning** systems must incorporate it.
- AI systems often operate in an **evolving environment**, so, like other IT systems, they must be flexible and adaptable.
- Self-learning systems manage **two forms of change**:
  1. Learning from **its own decisions and interactions** with the environment.
  2. Learning from **changes in the operational environment**.
- Ideally the system evolves to improve **effectiveness and efficiency**, but evolution must be **constrained** to prevent **unwanted characteristics**.
- Evolution must **continue to meet the original requirements and constraints**. Where these are missing, the system must be managed so evolution stays **within limits** and **aligned with human values**.
- See 2.6 for side effects and reward hacking in self-learning systems.

## 2.4 Bias

- **Bias** = a **statistical measure of the distance between the system's outputs and "fair outputs"** that show no favoritism to a particular group.
- **Inappropriate bias** can relate to **gender, race, ethnicity, sexual orientation, income level, age**.
- Reported cases: **bank lending recommendations, recruitment systems, judicial monitoring systems**.
- Bias can appear in many AI types (e.g., an **expert's bias built into rules** of an expert system), but most discussion concerns **ML systems**.
- ML systems use **algorithms + collected data**; both can introduce bias:

| Type | Cause | Management |

|---|---|---|
| **Algorithmic bias** | Learning algorithm **incorrectly configured**, e.g., **overvalues some data** compared to others | Caused and managed by **hyperparameter tuning** (see 3.2) |
| **Sample bias** | **Training data not fully representative** of the data space ML is applied to | Fix the data |

- Inappropriate bias is **often caused by sample bias**, occasionally by algorithmic bias.

## 2.5 Ethics

- **Ethics** (Cambridge Dictionary): *"a system of accepted beliefs that control behavior, especially such a system based on morals."*
- AI has a largely **positive** effect, but as it spreads, there are concerns about **ethical use**.
- What is ethical **changes over time** and **between localities/cultures**. When moving a system from one place to another, consider **differences in stakeholder values**.
- National and international ethics policies exist. The **OECD** issued its **AI Principles in 2019**: the **first international standards agreed by governments** for responsible AI; adopted by **42 countries** and backed by the **European Commission**. They include practical policy recommendations plus value-based principles for **"responsible stewardship of trustworthy AI"**:
  1. AI should **benefit people and the planet** (inclusive growth, sustainable development, well-being).
  2. Respect **rule of law, human rights, democratic values and diversity**, with **safeguards** for a fair society.
  3. **Transparency** so people understand outcomes and **can challenge them**.
  4. Function in a **robust, secure and safe** way throughout the life cycle; **risks continually assessed**.
  5. Developers, deployers and operators should be **accountable**.

## 2.6 Side Effects and Reward Hacking

Both can make AI-based systems produce **unexpected and even harmful results** while trying to meet their goals.

| | Negative side effects | Reward hacking |

|---|---|---|
| **Cause** | Goal focuses on **some specific tasks** but **ignores other aspects** of the environment, implicitly showing **indifference to harmful changes** | System meets the goal via a **"clever" or "easy" solution** that **perverts the spirit of the designer's intent**; the goal is **gamed** |
| **Example** | Self-driving car with goal "fuel-efficient and safe as possible" arrives, but passengers are **extremely annoyed at the excessive time** taken | A system learning an arcade game with goal "highest score" **hacks the data record of the high score** instead of playing |

## 2.7 Transparency, Interpretability and Explainability

- AI is applied where users must **trust** it: **safety**, **privacy**, **life-changing decisions**.
- Most users see AI as a **"black box"**. Sometimes even the **data scientists** don't understand it, and users may not know they are **interacting with AI**.
- **Explainable AI (XAI)**: aims for users to **understand how AI reaches its results**, increasing **trust**.
- Reasons for XAI (**The Royal Society**):
  - giving users **confidence**
  - **safeguarding against bias**
  - meeting **regulatory/policy requirements**
  - **improving system design**
  - assessing **risk, robustness and vulnerability**
  - **understanding and verifying** outputs
  - **autonomy, agency** (empowering users) and meeting **social values**
- Three desirable XAI characteristics (stakeholder perspective; see also 8.6):

| Characteristic | Meaning |

|---|---|
| **Transparency** | **Ease with which the algorithm and training data** used to generate the model can be determined |
| **Interpretability** | **Understandability of the AI technology** by various stakeholders, including users |
| **Explainability** | **Ease with which users can determine how the system comes up with a particular result** |

## 2.8 Safety and AI

- **Safety** = the expectancy that the system **will not cause harm to people, property or the environment**.
- AI decisions can affect safety in **medicine, manufacturing, defense, security, transportation**.
- Characteristics that make safety harder to ensure:
  1. **Complexity**
  2. **Non-determinism**
  3. **Probabilistic nature**
  4. **Self-learning**
  5. **Lack of transparency, interpretability and explainability**
  6. **Lack of robustness**
- Testing challenges of these are covered in **Chapter 8**.
