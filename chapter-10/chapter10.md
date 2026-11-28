# Chapter 10 – Test Environments for AI-Based Systems (30 min)

> **Testing keyword:** virtual test environment
> **AI-specific keywords:** AI-specific processor, autonomous system, big data, explainability, multi-agent system, self-learning system

## Learning Objectives

| ID | Level | Objective |

|---|---|---|
| AI-10.1.1 | K2 | Describe the main factors that differentiate the test environments for AI-based systems from those required for conventional systems |
| AI-10.2.1 | K2 | Describe the benefits provided by virtual test environments in the testing of AI-based systems |

---

## 10.1 Test Environments for AI-Based Systems

AI systems are used in a **wide variety of operational environments**, so test environments are equally diverse. Characteristics that make test environments differ from conventional ones:

| Characteristic | Why it affects the test environment |

|---|---|
| **Self-learning** | Self-learning (and some autonomous) systems adapt to **changing operational environments not fully defined at deployment** (see 2.1). Mimicking these **undefined changes** is hard; needs **imagination** from testers and a **level of randomness** built into the test environment |
| **Autonomy** | Autonomous systems respond to environment changes **without human intervention** and must **recognize when to cede autonomy to humans** (see 2.2). Mimicking those circumstances may require **pushing systems to extremes**. Some autonomous systems work in **hazardous environments**, so **representative hazardous test environments** are hard to set up |
| **Multi-agency** | **Multi-agent** systems work in concert with other AI systems; the test environment may need **non-determinism** to mimic the non-determinism of the systems the SUT interacts with |
| **Explainability** | Hard to tell how decisions are made (see 2.7). If it matters before deployment, the environment may need **tools that explain how decisions are made** |
| **Hardware** | Some hosting hardware is **AI-specific** (e.g., **AI-specific processors**, see 1.6). Consider including it in **test planning** |
| **Big data** | Systems consuming **high-volume, high-velocity and/or high-variety** data need **careful planning and implementation** of the environment (see 7.3) |

## 10.2 Virtual Test Environments for Testing AI-Based Systems

### Benefits

| Benefit | Explanation |

|---|---|
| **Dangerous scenarios** | Can be tested **without endangering** the SUT, other interacting systems (incl. **humans**), or the **operational environment** (e.g., trees, buildings) |
| **Unusual scenarios** | Test when real set-up would be **very time-consuming or expensive** (e.g., waiting for a rare event such as a **full solar eclipse** or **four buses entering the same intersection simultaneously**). **Edge cases** hard to create in reality can be created **more easily, repeatedly and reproducibly** |
| **Extreme scenarios** | Test when **expensive or impossible** in reality (e.g., **nuclear disaster**, **deep space exploration**) |
| **Time-intensive scenarios** | Run in **reduced timescales** (e.g., several times per second) instead of hours/days. **Multiple virtual environments in parallel**, typically **in the cloud**, so many scenarios run concurrently, which may not be possible with actual hardware |
| **Observability and controllability** | **Far greater controllability** (e.g., replicate an **unusual set of financial trading conditions**) and **better observability**: all digital parts of the environment can be **continuously monitored and recorded** |
| **Availability** | **Simulated hardware** lets you test with components that **aren't yet developed or are too expensive** |

### Types and examples

Virtual test environments may be **system-specific**, **generic**, or built for **specific application domains**; both **commercial** and **open-source** exist.

| Example | Description |

|---|---|
| **Morse** | **Modular Open Robots Simulation Engine**; simulator for **generic mobile robots (single or multi-robot)**, based on the **Blender game engine** |
| **AI Habitat** | Simulation platform from **Facebook AI** to **train embodied agents (e.g., virtual robots) in photo-realistic 3D environments** |
| **DRIVE Constellation** | **NVIDIA** open, scalable, **cloud-based** platform for **self-driving cars**; can generate **billions of miles** of autonomous vehicle testing |
| **MATLAB and Simulink** | Prepare **training data**, produce **ML models**, and **simulate execution** of AI-based systems incl. models using **synthetic data** |
