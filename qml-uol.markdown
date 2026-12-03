---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
permalink: /teaching/qml-uol/
---
# Quantum Machine Learning

**CO7263** | **MSc elective** | **University of Leicester** | **Semester 2, 2026/27**

Quantum Machine Learning explores what happens when methods from quantum computing are applied to problems in machine learning and data analysis.

The module introduces quantum computing from first principles before examining quantum kernel methods, variational quantum circuits, quantum neural networks, learning theory, benchmarking, and hybrid quantum-classical systems. The emphasis is not simply on implementing quantum models, but on understanding what they can represent, how they should be evaluated, and what evidence would be required to establish a meaningful advantage over classical methods.

The module is worth **15 credits** and is coordinated by **Dr Vincenzo De Maio**. Teaching includes **20 lectures, 10 tutorials, and 10 computer classes**, complemented by guided independent study and assessment activities.


## Who is this module for?

The module is intended for MSc students in Computer Science, Artificial Intelligence, Data Science, and related disciplines who are interested in emerging computational technologies.

**No previous knowledge of quantum computing or quantum mechanics is assumed.** Quantum-computing concepts are introduced from first principles, and the module includes a review of the relevant mathematical foundations.

Students should nevertheless be comfortable with:

- Python programming
- Basic linear algebra
- Elementary probability
- Fundamental machine-learning concepts

Students are expected to revise mathematical material with which they are unfamiliar and to engage actively with the practical exercises and recommended readings.


## What will you learn?

By the end of the module, students should be able to:

- Explain the foundations of quantum computing relevant to machine learning.
- Implement and evaluate quantum machine-learning methods.
- Compare quantum models with appropriate classical baselines.
- Analyse QML methods using concepts from learning theory.
- Design a hybrid quantum-classical machine-learning pipeline.
- Critically assess claims of performance improvement or quantum advantage.


## Indicative lecture programme

The module includes **20 lectures**, supported by tutorials and hands-on computer laboratories.

### Foundations

1. **Introduction to Quantum Machine Learning**  
   What QML is, classical and quantum data, the current research landscape, and what we mean by quantum advantage.

2. **From Classical to Quantum Information**  
   Classical and quantum information, qubits, amplitudes, measurement, interference, and the motivation for the mathematical formalism used in quantum computing.

3. **Complex Vector Spaces**  
   Complex numbers, state vectors, inner products, normalisation, orthogonality, and Dirac notation.

4. **Operators and Tensor Products**  
   Unitary and Hermitian operators, eigenvalues and eigenvectors, tensor products, and composite quantum systems.

5. **Qubits, Gates and Measurement**  
   Quantum states, single-qubit gates, rotations, measurement, and circuit-based computation.

6. **Multi-Qubit Systems and Entanglement**  
   Controlled operations, composite systems, Bell states, entanglement, and measurement correlations.

7. **Quantum Interference and Search**  
   Interference, Deutsch-Jozsa, Grover search, and amplitude amplification.

8. **Quantum Algorithms for Data Analysis**  
   The quantum Fourier transform, amplitude estimation, similarity estimation, and connections to machine learning.

### Quantum Machine Learning Methods

9. **Classical Kernels and Feature Maps**  
   Support Vector Machines, feature spaces, kernel functions, and the classical kernel trick.

10. **Quantum Kernel Methods**  
    Quantum feature maps, quantum kernels, kernel estimation, QSVMs, and their limitations.

11. **Variational Quantum Algorithms**  
    Parameterised quantum circuits, ansätze, objective functions, and hybrid quantum-classical optimisation.

12. **Training Variational Quantum Circuits**  
    Quantum gradients, the parameter-shift rule, optimisation, initialisation, shot noise, and trainability.

13. **Quantum Neural Networks**  
    Variational quantum classifiers, quantum layers, data re-uploading, and hybrid models.

14. **Expressivity and Inductive Bias**  
    Fourier interpretation of variational circuits, model expressivity, inductive bias, contextuality, and barren plateaus.

### Learning, Evaluation and Systems

15. **Foundations of Statistical Learning**  
    Generalisation, empirical risk, hypothesis classes, model capacity, and training versus test performance.

16. **PAC Learning and Quantum Machine Learning**  
    PAC learning, sample complexity, quantum learning models, and theoretical notions of quantum learning advantage.

17. **Benchmarking Quantum Machine Learning**  
    Classical baselines, experimental design, reproducibility, statistical uncertainty, computational cost, and fair evaluation.

18. **Hybrid Quantum-Classical Systems**  
    Quantum-cloud execution, hybrid workflows, orchestration, queues, latency, shot budgets, noise, and resource management.

### Applications and Outlook

19. **Applications and Learning from Quantum Data**  
    Scientific applications, learning quantum systems, tomography, shadow tomography, classical shadows, and observable prediction.

20. **The Future of Quantum Machine Learning**  
    NISQ and fault-tolerant quantum computing, scalability, data-access bottlenecks, open research questions, and possible routes towards useful QML.


## Tutorials and practical work

The lecture programme is complemented by **10 tutorials** and **10 computer laboratory sessions**.

Tutorials focus primarily on mathematical reasoning, problem solving, discussion, and critical analysis. Computer laboratories focus on implementation and experimentation using Python, Jupyter and [PennyLane](https://pennylane.ai/).

The exact scheduling of lectures, tutorials, and laboratory sessions will follow the University timetable.


### Indicative tutorial activities

Tutorial activities will include:

- Machine-learning, probability, and mathematical foundations
- Complex linear algebra and quantum-state calculations
- Quantum circuit analysis
- Interference and quantum algorithms
- Classical and quantum kernel methods
- Variational optimisation and quantum gradients
- Expressivity, Fourier analysis, and inductive bias
- PAC learning and generalisation
- Critical analysis of published QML benchmarks
- Research discussion and revision


### Indicative computer laboratory activities

The practical programme progressively develops the tools required to build and evaluate complete QML workflows:

1. **Your First Quantum Program**  
   PennyLane, measurements, shots, and simple parameterised circuits.

2. **Linear Algebra for Quantum Computing**  
   Complex vectors, operators, and tensor products in Python.

3. **Quantum Circuits and Entanglement**  
   Quantum gates, Bell states, measurements, and correlations.

4. **Quantum Algorithms**  
   Interference, search, and introductory quantum algorithms.

5. **Classical SVM vs Quantum Kernel**  
   Feature maps, kernel matrices, classical SVMs, and QSVMs.

6. **Training a Variational Quantum Circuit**  
   Parameterised circuits, quantum gradients, and hybrid optimisation.

7. **Quantum Neural Networks**  
   Variational quantum classifiers, data encoding, and data re-uploading.

8. **Generalisation and Model Capacity**  
   Learning curves, model expressivity, and generalisation experiments.

9. **Benchmarking Quantum Machine Learning**  
   Reproducible experiments and comparisons against credible classical baselines.

10. **Hybrid Quantum-Classical Execution**  
    Simulation, cloud execution, and experiments with quantum-computing platforms where appropriate.


## Access to quantum computing platforms

The module provides opportunities for students to gain exposure to contemporary quantum software and hardware ecosystems.

Educational access to **Quandela's cloud platform** is planned for suitable practical activities, allowing selected experiments involving photonic quantum computing, quantum kernels, and hybrid workflows.

Most development and experimentation will use simulation so that practical work does not depend on the availability of quantum hardware.

The module also draws extensively on the [PennyLane](https://pennylane.ai/) ecosystem, including its quantum machine-learning demonstrations, documentation, and educational resources.


## Assessment

The assessment structure is:

- **Class test: 20%**
- **Programming project: 50%**
- **Online examination: 30%**

The programming project requires students to develop and critically evaluate quantum machine-learning models against credible classical baselines.

The emphasis is on **generalisation, reproducibility, fair benchmarking, and scientifically justified conclusions**, rather than simply obtaining high training accuracy.


## Teaching philosophy

This module takes a **critical and evidence-based approach to Quantum Machine Learning**.

Students will not be asked to assume that a quantum model is better simply because it uses a quantum computer. Instead, throughout the module we will ask questions such as:

- What is an appropriate classical baseline?
- Does the model generalise to unseen data?
- Are the experimental comparisons fair?
- What computational resources are required?
- How many quantum-circuit executions or measurements are required?
- Are data-loading and classical-processing costs included?
- Is an observed improvement statistically meaningful?
- Is the claimed advantage empirical, theoretical, or speculative?
- Can another researcher reproduce the result?

The objective is not to convince students that QML provides an advantage, but to give them the **mathematical, computational, and experimental tools needed to determine when, why, and whether it does**.


## Further information

Formal information concerning registration, timetabling, assessment deadlines, and University policies will be provided through the University of Leicester module catalogue and Blackboard.

For academic enquiries about the module, please contact:

**Dr Vincenzo De Maio**  
School of Computing and Mathematical Sciences  
University of Leicester
