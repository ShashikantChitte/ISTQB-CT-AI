# Chapter 1 – Introduction to AI (105 min)

> **Source:** ISTQB® Certified Tester AI Testing (CT-AI) Syllabus v1.0
> **AI-specific keywords:** AI as a Service (AIaaS), AI development framework, AI effect, AI-based system, artificial intelligence (AI), neural network, deep learning (DL), deep neural network, general AI, General Data Protection Regulation (GDPR), machine learning (ML), narrow AI, pre-trained model, super AI, technological singularity, transfer learning
> **Testing keywords:** none

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-1.1.1 | K2 | Describe the AI effect and how it influences the definition of AI |
| AI-1.2.1 | K2 | Distinguish between narrow AI, general AI and super AI |
| AI-1.3.1 | K2 | Differentiate between AI-based systems and conventional systems |
| AI-1.4.1 | K1 | Recognize the different technologies used to implement AI |
| AI-1.5.1 | K1 | Identify popular AI development frameworks |
| AI-1.6.1 | K2 | Compare the choices available for hardware to implement AI-based systems |
| AI-1.7.1 | K2 | Explain the concept of AI as a Service (AIaaS) |
| AI-1.8.1 | K2 | Explain the use of pre-trained AI models and the risks associated with them |
| AI-1.9.1 | K2 | Describe how standards apply to AI-based systems |

---

## 1.1 Definition of AI and the AI Effect

- **AI** as a term dates from the **1950s**: building and programming "intelligent" machines that imitate humans.
- Modern definition (ISO/IEC): *"The capability of an engineered system to **acquire, process and apply knowledge and skills**."*
- What people call "AI" depends on **current perception**:
  - 1970s: a computer beating a human at chess was seen as AI.
  - Today: **Deep Blue** (beat Kasparov) used **brute force**, did not learn from data and could not self-learn, so many no longer call it "true AI".
  - **Expert systems** (1970s–80s) encoded human expertise as **rules** that ran without the expert present. They were AI then, but are not considered AI now.
- **AI Effect** = the *changing perception* of what counts as AI. As society's perception changes, the definition changes. So any definition made today will probably change and may not match past ones.

## 1.2 Narrow, General and Super AI

| Type | Also called | Description | Status |

|---|---|---|---|
| **Narrow AI** | Weak AI | Programmed for a **specific task** with **limited context** (game-playing, spam filters, test case generators, voice assistants) | Widely available today |
| **General AI** | Strong AI | **Wide-ranging cognitive abilities** similar to humans; can reason, understand its environment and act accordingly | As of 2021, **none realized** |
| **Super AI** | – | Replicates human cognition (general AI) **plus** massive processing power, practically unlimited memory and access to all human knowledge (e.g., the web); expected to quickly become **wiser than humans** | Hypothetical |

- **Technological singularity** = the point where AI moves from **general AI to super AI**.

## 1.3 AI-Based vs Conventional Systems

| | Conventional system | AI-based system (using ML) |

|---|---|---|
| How logic is made | Programmed by humans in an **imperative language** (if-then-else, loops) | **Patterns in data** are used by the system to decide how to react to new data |
| Understandability | Relatively **easy** for humans to see how inputs become outputs | Prediction-making is often **harder to understand** (see 2.7) |
| Example | Hand-coded rules | A cat-image classifier trained on cat images; it **finds the features itself** and applies those patterns to new images |

- AI-based systems can be built with many technologies (1.4).
- The **AI Effect** may decide what is currently called "AI-based" vs "conventional".

## 1.4 AI Technologies

AI can be implemented with a wide range of technologies. An AI-based system typically uses **one or more** of them:

- **Fuzzy logic**
- **Search algorithms**
- **Reasoning techniques**
  - Rule engines
  - Deductive classifiers
  - Case-based reasoning
  - Procedural reasoning
- **Machine learning techniques**
  - Neural networks
  - Bayesian models
  - Decision trees
  - Random forest
  - Linear regression
  - Logistic regression
  - Clustering algorithms
  - Genetic algorithms
  - Support vector machine (SVM)

## 1.5 AI Development Frameworks

Frameworks support **data preparation, algorithm selection, and compiling models** to run on processors such as **CPUs, GPUs or Cloud TPUs**. Choice depends on the **programming language** and **ease of use**. Popular (as of April 2021):

| Framework | Notes |

|---|---|
| **Apache MXNet** | Open-source deep learning framework used by **Amazon (AWS)** |
| **CNTK** | **Microsoft** Cognitive Toolkit; open-source deep-learning toolkit |
| **IBM Watson Studio** | Suite of tools to develop AI solutions |
| **Keras** | High-level open-source **Python** API; runs on top of **TensorFlow and CNTK** |
| **PyTorch** | Open-source ML library run by **Facebook**; image processing and NLP; **Python and C++** interfaces |
| **Scikit-learn** | Open-source ML library for **Python** |
| **TensorFlow** | Open-source ML framework based on **data-flow graphs** for scalable ML, from **Google** |

Frameworks constantly evolve, combine, and get replaced.

## 1.6 Hardware for AI-Based Systems

- Hardware is used for **model training** and **model implementation (deployment)**.
- Example: a speech-recognition model may **run on a low-end smartphone** but need **cloud computing to train**. Common approach for devices not connected to the internet: **train in the cloud, deploy to the device**.
- ML benefits from hardware with:
  1. **Low-precision arithmetic** (e.g., 8 bits instead of 32 – usually enough for ML)
  2. Ability to handle **large data structures** (e.g., matrix multiplication)
  3. **Massively parallel** processing
- **CPU vs GPU**
  - CPUs: support complex operations ML rarely needs, only a **few cores**, faster clock speeds, less efficient for ML.
  - GPUs: **thousands of cores**, built for massively parallel but simple processing, so they **typically outperform CPUs** for ML. For **small-scale ML**, GPUs are generally the best option.
- **AI-specific hardware:** purpose-built **ASICs** and **SoC**. Features: multiple cores, special data management, **in-memory processing**. Best for **edge computing**, with training done in the cloud.
- **Neuromorphic processors:** under development; do **not** use traditional **von Neumann** architecture; loosely mimic **brain neurons**.

| Provider | Hardware |

|---|---|
| **NVIDIA** | GPUs and AI-specific processors (e.g., **Volta**) |
| **Google** | ASICs for training and inference: **Cloud TPUs** (on Google Cloud) and **Edge TPU** (runs AI on individual devices) |
| **Intel** | **Nervana** neural network processors (training + inference); **Movidius Myriad** vision processing units (inference, computer vision) |
| **Mobileye** | **EyeQ** SoC family; intensive vision processing, low power, used in vehicles |
| **Apple** | **Bionic** chip for on-device AI in iPhones |
| **Huawei** | **Kirin 970** smartphone chip with built-in neural network processing |

## 1.7 AI as a Service (AIaaS)

- AI components (e.g., ML models) can be **built in-house**, **downloaded from a third party**, or **used as a web service (AIaaS)**. A **hybrid** approach is possible.
- With ML as a service you get **access to a model over the web**, plus possible support for **data preparation, storage, training, evaluation, tuning, testing and deployment**.
- Providers (e.g., **AWS, Microsoft**) offer services such as **face and speech recognition**, helping organizations that lack resources/expertise.
- Third-party models are likely trained on a **larger, more diverse dataset** than many newcomers can access.

### 1.7.1 Contracts for AIaaS

- Similar to non-AI cloud **SaaS** contracts.
- Include an **SLA** (service-level agreement) covering **availability** (e.g., 99.99% uptime), **security**, and **response time to fix defects**.
- SLAs **rarely define ML functional performance metrics** (e.g., accuracy).
- Usually **subscription** based; if SLA is missed, the provider normally gives **credits** for future services.
- Liability is usually **limited (to fees paid)**, so systems depending on AIaaS are typically **low-risk applications** where loss of service isn't very damaging.
- Often a **free trial** replaces an acceptance period. The consumer must use it to **test whether functionality and performance (e.g., accuracy) meet their needs**; this covers the **lack of transparency** of the service (see 7.5).

### 1.7.2 AIaaS Examples (as of April 2021)

| Service | What it is | Pricing basis |
|---|---|---|
| **IBM Watson Assistant** | AI chatbot | Number of **monthly active users** |
| **Google Cloud AI and ML Products** | Document AI: form parser, document OCR | Number of **pages** processed |
| **Amazon CodeGuru** | Reviews ML **Java** code and recommends improvements | Number of **lines of source code** analyzed |
| **Microsoft Azure Cognitive Search** | AI cloud search | **Search units** (storage + throughput) |

## 1.8 Pre-Trained Models

### 1.8.1 Introduction

- Training ML models is **expensive**: data preparation uses lots of **human effort**; training uses lots of **computing resources**.
- A **pre-trained model** is a cheaper, often more effective alternative: it offers similar functionality and is used as the **basis for a new model** that extends/focuses it.
- Available only for a **limited number of technologies**, e.g., **neural networks and random forests**.
- Example: **ImageNet** has **14+ million images in 1000+ categories**. Reusing a model already trained on it saves cost and largely removes the risk of failure.
- Without modification, a pre-trained model can be **embedded** in the system or **used as a service**.

### 1.8.2 Transfer Learning

- Take a pre-trained model and **modify it for a second, different requirement**.
- Used on **deep neural networks**: **early layers** do basic tasks (e.g., straight vs curved lines); **later layers** do specialized tasks (e.g., building architecture types).
- Reuse all but the later layers (no need to train early layers); **retrain the later layers** for the new need. The model may also be **fine-tuned** with extra problem-specific data.
- Effectiveness depends on **similarity** between the original and the new function. Cat species → dog breeds works far better than cat species → people's accents.
- Examples: ImageNet models (**Inception, VGG, AlexNet, MobileNet**) for image classification; **Google's BERT** for NLP.

### 1.8.3 Risks of Pre-Trained Models and Transfer Learning

1. May **lack transparency** compared to an in-house model.
2. **Insufficient similarity** between the pre-trained function and the needed one (which the data scientist may not fully understand).
3. **Different data preparation steps** (see 4.1) between original development and new use can hurt performance.
4. **Shortcomings are inherited** and may be undocumented (e.g., **inherited bias**, see 2.4). Rarely used models likely have more unknown defects and need more rigorous testing.
5. Transfer-learning models are likely to share the **same vulnerabilities** (e.g., **adversarial attacks**, 9.1.1). If it's known which pre-trained model you use, **attackers may already know its vulnerabilities**.

> Good **documentation** of the pre-trained model (see 7.5) helps mitigate many of these risks.

## 1.9 Standards, Regulations and AI

- **ISO/IEC JTC1** prepares international standards that contribute to AI.
  - **ISO/IEC JTC1/SC42** = AI subcommittee, set up in **2017**.
  - **ISO/IEC JTC1/SC7** (software and systems engineering) published a technical report on **"Testing of AI-based systems"**.
- Standards also exist at **regional** (e.g., European) and **national** levels.
- **GDPR** (EU, in effect **May 2018**):
  - Sets obligations for data controllers on **personal data** and **automated decision-making**.
  - Requires assessing/improving AI **functional performance**, **mitigating discrimination**, and ensuring individuals' right **not to be subjected to automated decision-making**.
  - Key testing point: **personal data (including predictions) should be accurate**; not every prediction, but **accurate enough for its purpose**.
- **DIN** (German national standards body) developed the **AI Quality Metamodel**.
- **IEEE** is working on **ethics and AI standards** (IEEE Global Initiative on Ethical Considerations in AI and Autonomous Systems); many still in development.
- **Safety-related AI** must follow regulatory standards, e.g., **ISO 26262** and **ISO/PAS 21448 (SOTIF)** for **automotive**. These are mandated by government bodies (selling a car without ISO 26262 compliance may be illegal in some countries).
- Standards on their own are **voluntary**; they become mandatory through **legislation or contract**. Many follow them anyway to benefit from expert knowledge and higher quality.
