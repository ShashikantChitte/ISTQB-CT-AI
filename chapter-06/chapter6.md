# Chapter 6 – ML: Neural Networks and Testing (65 min)

> **AI-specific keywords:** activation value, deep neural network (DNN), ML training data, multi-layer perceptron, neural network, neuron coverage, perceptron, sign change coverage, sign-sign coverage, supervised learning, threshold coverage, training data, value change coverage
> **Testing keywords:** none

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-6.1.1 | K2 | Explain the structure and function of a neural network including a DNN |
| HO-6.1.1 | H1 | Experience the implementation of a perceptron |
| AI-6.2.1 | K2 | Describe the different coverage measures for neural networks |

---

## 6.1 Neural Networks

- Artificial neural networks were first meant to **mimic the human brain** (many connected biological neurons).
- **Single-layer perceptron:** one of the first artificial neural networks; **one layer (a single neuron)**; used for **supervised learning of classifiers** that decide whether an input **belongs to a specific class or not**.
- Most current networks are **deep neural networks (DNNs)**: **several layers**, i.e., **multi-layer perceptrons** (Figure 3).

### Structure of a DNN – three types of layers

| Layer | Role |

|---|---|
| **Input layer** | Receives inputs (e.g., **pixel values** from a camera) |
| **Hidden layers** | Between input and output; made of **artificial neurons (nodes)** that perform computations |
| **Output layer** | Gives results to the outside world (e.g., a value for the **likelihood the image is a cat**) |

- Each neuron connects to **each neuron in the next layer**; layers may have **different numbers of neurons**. Information flows **from input neurons to output neurons**.

### Computation in each neuron (Figure 4)

- Every neuron **except those in the input layer** computes an **activation value** using an **activation function** that takes:
  1. the **activation values of all neurons in the previous layer**,
  2. the **weights** on the connections (these **change as the network learns**),
  3. the neuron's **bias** (a **preset constant**; **not related to the bias in 2.4**).
- Different activation functions give different activation values. Values are typically **centered around zero**, range **-1 ("disinterested") to +1 ("very interested")**.

### How training works (supervised)

1. Each neuron starts with a **preset bias**.
2. **Training data** passes through the network; each neuron runs its activation function → an **output**.
3. Output is **compared with the known correct result** (labeled data).
4. The **difference is fed back** through the network to **modify the weights** to **minimize the difference**.
5. As more data is fed in, **weights are gradually adjusted**; training ends when outputs are **good enough**.

### 6.1.1 Hands-On Exercise (H1)

A guided exercise: a **perceptron learns a simple function (e.g., AND)** by **modifying weights over several epochs until the error is zero**. Can use a **spreadsheet or simulation**.

## 6.2 Coverage Measures for Neural Networks

- **White-box coverage** (statement, branch, **MC/DC**) is **mandatory in some safety-related standards** for traditional imperative code and recommended by many practitioners for other critical apps. Coverage helps design new test cases and increases confidence.
- For neural networks these measures give **little value** because **the same code runs each time**. Instead, coverage is based on the **structure of the network (neurons)**, mostly using **activation values**.
- **New research area**: papers only since **2017**, so **little objective evidence** of effectiveness. (Statement/decision coverage, used for **50+ years**, also have little objective evidence of relative effectiveness, though they're mandated for medical devices and avionics.)

| Coverage | Full coverage requires | Notes |

|---|---|---|
| **Neuron coverage** | **Each neuron's activation value > 0** | **Very easy**; near **100%** with very few tests on many DNNs. Most useful as an **alarm signal when not achieved** |
| **Threshold coverage** | **Each neuron's activation value > a specified threshold** | From **DeepXplore** research (threshold **0.75**), which found **thousands of incorrect corner cases** with this **white-box** approach. Renamed to distinguish it from neuron coverage with threshold **zero** |
| **Sign-change coverage** | Each neuron reaches **both positive and negative** activation values | – |
| **Value-change coverage** | Each neuron reaches **two activation values whose difference exceeds a chosen value** | – |
| **Sign-sign coverage** | For **pairs of neurons in adjacent layers**: changing the **sign** of a neuron in layer 1 makes a neuron in layer 2 **change sign**, while **all other neurons in layer 2 keep their signs** | Similar concept to **MC/DC** for imperative code |

- Other layer-based measures exist (simpler than sign-sign). A successful approach using **nearest neighbor algorithms** to find meaningful change in neighboring neuron sets is implemented in the **TensorFuzz** tool.
