# Project 02: Signal Classification

**Subject:** Signals and Systems  
**Author:** Ahmad Mahbubul Alam

## 1. Overview

This project explores the classification of signals according to their mathematical properties.

We will study periodicity, symmetry, energy, power, and the distinction between deterministic and random signals.

Python will be used to generate, analyse, and visualise different types of signals.

## 2. Learning Objectives

1. Distinguish between periodic and aperiodic signals.
2. Identify even and odd signals.
3. Understand energy and power signals.
4. Distinguish deterministic and random signals.
5. Calculate signal energy and average power.
6. Verify signal properties mathematically and computationally.

## 3. Topics and Experiments

### Experiment 1: Periodic and Aperiodic Signals

- Continuous-time periodic signals.
- Discrete-time periodic signals.
- Fundamental period.
- Periodicity after sampling.

### Experiment 2: Even and Odd Signals

- Even and odd signal definitions.
- Symmetry properties.
- Even-odd decomposition.

### Experiment 3: Energy and Power Signals

- Signal energy.
- Average signal power.
- Energy and power signal classification.

### Experiment 4: Deterministic and Random Signals

- Deterministic signals.
- Random signals.
- Introduction to noise.

## 4. Mathematical Concepts

### Continuous-Time Periodicity

$$
x(t+T)=x(t)
$$

### Discrete-Time Periodicity

$$
x[n+N]=x[n]
$$

### Even Signal

$$
x(-t)=x(t)
$$

### Odd Signal

$$
x(-t)=-x(t)
$$

### Continuous-Time Signal Energy

$$
E=\int_{-\infty}^{\infty}|x(t)|^2\,dt
$$

### Discrete-Time Signal Energy

$$
E=\sum_{n=-\infty}^{\infty}|x[n]|^2
$$

### Average Signal Power

For a continuous-time signal:

$$
P=\lim_{T\to\infty}
\frac{1}{2T}
\int_{-T}^{T}|x(t)|^2\,dt
$$

For a discrete-time signal:

$$
P=\lim_{N\to\infty}
\frac{1}{2N+1}
\sum_{n=-N}^{N}|x[n]|^2
$$

## 5. Development Tools

- Python
- NumPy
- Matplotlib
- SciPy
- Google Colab

## 6. Expected Outcomes

By completing this project, I aim to classify signals using their mathematical properties, calculate their energy and power, and verify theoretical results through Python simulations.

## 7. Project Files

- `README.md` — Project documentation.
- `project_02_signal_classification.ipynb` — Python implementation and experiments.

---

**Parent subject:** [Signals and Systems](../README.md)

**Main repository:** [Wireless Communication Learning](../../README.md)