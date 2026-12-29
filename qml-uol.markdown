---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
permalink: /teaching/qml-uol/
---
# Quantum Machine Learning
### CO7263 | University of Leicester

**Can quantum computers really learn better than classical computers?**

That is one of the central questions we will investigate in this module. Quantum Machine Learning (QML) explores what happens when methods from quantum computing are applied to machine learning and data analysis.
We will start with the mathematical foundations of quantum computing and progressively explore quantum kernels, variational quantum circuits, quantum neural networks, learning theory, benchmarking, and hybrid quantum-classical systems.

But this module is not just about implementing quantum algorithms. It is about understanding **how they work, what they can achieve, where they fail, and what evidence we would need before claiming that quantum computing offers a genuine advantage.**

You will learn to approach QML not simply as a programmer, but as a computer scientist.

## A slightly different kind of module

Let's put this down bluntly. You can already ask ChatGPT or Copilot to explain quantum computing. You can find excellent YouTube tutorials, textbooks, and ready-made implementations of quantum algorithms. So why attend a lecture?

Because **getting an answer is not the same as understanding it**.

In CO7263, lectures will not always consist of me explaining concepts while you take notes. Instead, you may be asked to:

- Predict what a quantum circuit will do before running it.
- Work through a mathematical derivation and explain why it works.
- Identify errors in a convincing but incorrect explanation.
- Challenge a claim made by a research paper or a generative AI system.
- Compare competing algorithms and decide what constitutes a fair experiment.
- Investigate why a quantum model performs worse than a classical one.
- Defend a scientific conclusion using mathematics and experimental evidence.

Our approach can be summarised as: **Predict → Derive → Test → Challenge**

This does not mean abandoning traditional teaching. Mathematical explanations, formal derivations and worked examples remain central to the module. It means using them to answer questions, solve problems and investigate ideas rather than simply memorising results.

### This module might surprise you if…

- **You expect every lecture to be a monologue.** Sometimes I will ask questions instead of immediately providing answers.
- **You think getting the correct answer is all that matters.** I will often be more interested in how you obtained it.
- **You believe quantum computers must be better because "it says quantum".** We will spend quite some time questioning that assumption.
- **You trust an explanation because it sounds convincing.** Especially when it comes from generative AI.
- **You think mathematics is something to memorise.** We will use it to understand, predict and explain quantum behaviour.
- **You expect every experiment to work.** Failed experiments and unexpected results can be extremely informative.
- **You think scientific disagreement is a problem.** Respectfully challenging assumptions and conclusions is part of doing science.

**None of this means you must enjoy speaking in front of others or participating in every activity.**

There will be opportunities to think individually, write down answers, work with a partner, or contribute to group discussions. Different students participate and learn in different ways, and that is perfectly fine.
What matters is your willingness to engage with the ideas, develop your understanding and question what you are told.

**You do not have to agree with me. In fact, I would be delighted if you could demonstrate mathematically that I am wrong.**

## Who is this module for?

CO7263 is intended for MSc students in Computer Science, Artificial Intelligence, Data Science and related disciplines who are interested in emerging computational technologies. **No previous knowledge of quantum computing or quantum mechanics is assumed**. We will introduce quantum computing from first principles, including a review of the mathematical foundations.

However, students should be comfortable with:

- Python programming
- Basic linear algebra
- Elementary probability
- Fundamental machine-learning concepts

This is a postgraduate module. You will be expected to revise unfamiliar mathematical material, attempt exercises independently and engage with the recommended readings.

**You do not need to arrive knowing quantum computing. You do need to be willing to learn the mathematics behind it.**

## What will you learn?

By the end of the module, you should be able to:

1. Explain the mathematical and computational foundations of quantum computing relevant to machine learning.
2. Implement quantum machine-learning algorithms using Python and PennyLane.
3. Understand quantum kernels, variational circuits and quantum neural networks.
4. Analyse QML methods using concepts from statistical learning theory.
5. Design hybrid quantum-classical machine-learning pipelines.
6. Compare quantum models against appropriate classical baselines.
7. Critically evaluate experimental results and claims of quantum advantage.

## How is the module organised?

CO7263 is a 15-credit postgraduate module coordinated by Dr Vincenzo De Maio.

Teaching includes:

| Activity | Sessions |
|---|---:|
| Lectures | 20 |
| Tutorials | 10 |
| Computer practical classes | 10 |

The module also includes guided independent study.

### Lectures: Understand and question

Lectures introduce concepts, mathematical foundations, algorithms and scientific questions. They combine explanations and derivations with predictions, discussions, worked examples and occasional live demonstrations.

### Tutorials: Practise and explain

Tutorials focus on mathematical reasoning, problem-solving and critical analysis. You will work through exercises individually or collaboratively, developing the ability to explain each step rather than simply produce an answer.

### Practical classes: Implement and experiment

Computer practicals use Python, Jupyter and PennyLane to implement quantum algorithms and investigate their behaviour. You will build circuits, debug implementations, compare experimental results with theoretical predictions and evaluate QML models.

The exact scheduling of teaching sessions follows the University timetable.

## Indicative lecture programme

The programme progresses from quantum-computing foundations to QML methods, learning theory and experimental evaluation.

### Part I: Foundations

| Lecture | Topic |
|---|---|
| 1 | Introduction to Quantum Machine Learning |
| 2 | From Classical to Quantum Information |
| 3 | Complex Vector Spaces |
| 4 | Operators and Tensor Products |
| 5 | Qubits, Gates and Measurement |
| 6 | Multi-Qubit Systems and Entanglement |
| 7 | Quantum Interference and Search |
| 8 | Quantum Algorithms for Data Analysis |

We begin with complex numbers, linear algebra, quantum states, measurement, quantum gates and entanglement.

We then introduce fundamental quantum algorithms, including Grover search and the quantum Fourier transform.

### Part II: Quantum Machine Learning Methods

| Lecture | Topic |
|---|---|
| 9 | Classical Kernels and Feature Maps |
| 10 | Quantum Kernel Methods |
| 11 | Variational Quantum Algorithms |
| 12 | Training Variational Quantum Circuits |
| 13 | Quantum Neural Networks |
| 14 | Expressivity and Inductive Bias |

We investigate how quantum circuits can be used for machine learning, how their parameters can be trained, and what determines their expressive power.

We also examine practical challenges such as optimisation, shot noise and barren plateaus.

### Part III: Learning, Evaluation and Systems

| Lecture | Topic |
|---|---|
| 15 | Foundations of Statistical Learning |
| 16 | PAC Learning and Quantum Machine Learning |
| 17 | Benchmarking Quantum Machine Learning |
| 18 | Hybrid Quantum-Classical Systems |

We study generalisation, sample complexity, fair benchmarking and the computational resources required to execute QML workloads. A recurring question will be whether an observed improvement is meaningful once classical baselines, statistical uncertainty and computational costs are considered.

### Part IV: Applications and Outlook

| Lecture | Topic |
|---|---|
| 19 | Applications and Learning from Quantum Data |
| 20 | The Future of Quantum Machine Learning |

We conclude by examining scientific applications, quantum-data learning, tomography, classical shadows and open research questions. We also discuss the possible role of fault-tolerant quantum computing in future QML applications.

## Tutorials and practical work

The module includes 10 tutorials and 10 computer laboratory sessions.

### Indicative tutorial activities

Tutorials will cover:

- Mathematical foundations and probability
- Complex linear algebra and quantum-state calculations
- Quantum circuit analysis
- Interference and quantum algorithms
- Classical and quantum kernel methods
- Variational optimisation and quantum gradients
- Expressivity and inductive bias
- PAC learning and generalisation
- Critical evaluation of published benchmarks
- Research discussion and revision

### Indicative computer laboratories

| Lab | Topic |
|---|---|
| 1 | Your First Quantum Program |
| 2 | Linear Algebra for Quantum Computing |
| 3 | Quantum Circuits and Entanglement |
| 4 | Quantum Algorithms |
| 5 | Classical SVM vs Quantum Kernel |
| 6 | Training a Variational Quantum Circuit |
| 7 | Quantum Neural Networks |
| 8 | Generalisation and Model Capacity |
| 9 | Benchmarking Quantum Machine Learning |
| 10 | Hybrid Quantum-Classical Execution |

Most practical work will use local quantum simulators.

Educational access to Quandela's quantum-cloud platform is planned for suitable activities, subject to availability. This may provide opportunities to explore photonic quantum computing and hybrid workflows.

The module also makes extensive use of the PennyLane ecosystem.

## Assessment

The module has three assessment components:

| Assessment | Weight |
|---|---:|
| Class Test | 20% |
| Programming project | 50% |
| Final online examination | 30% |

The foundations assessment evaluates mathematical and conceptual understanding.

The programming project requires you to implement quantum machine-learning methods and compare them against credible classical baselines.

You will be expected to consider generalisation, reproducibility, experimental design, statistical uncertainty and computational cost.

**A quantum model performing worse than a classical baseline is not necessarily a failed project.**

An experiment that is carefully designed, correctly implemented and critically evaluated can provide valuable scientific insight regardless of which model performs best. Official assessment details, deadlines and submission requirements will be communicated through Blackboard.

## A note on generative AI

Generative AI can be a useful learning tool, but it is not an unquestionable source of truth. **You should be able to understand, reproduce and verify mathematical explanations, code and experimental conclusions obtained with AI assistance.**

Throughout the module, we will occasionally examine convincing but incorrect AI-style explanations and investigate why they fail. For assessed work, students must follow the specific AI-use rules provided in the relevant assessment brief.

## One final principle

Throughout CO7263, we will return to the same question:

**Can quantum machine learning outperform classical machine learning?**

Our objective is to develop the mathematical, computational and scientific tools needed to investigate that question rigorously.

**Predict before observing. Explain before trusting. Benchmark before claiming advantage.**

## Further information

Formal information concerning registration, timetabling, assessment deadlines and University policies is available through the University of Leicester module catalogue and Blackboard.

For academic enquiries:

**Dr. Vincenzo De Maio**  
School of Computing and Mathematical Sciences  
University of Leicester
