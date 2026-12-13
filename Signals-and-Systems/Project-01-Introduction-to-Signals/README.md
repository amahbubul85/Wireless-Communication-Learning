# Project 01: Introduction to Continuous-Time and Discrete-Time Signals

**Subject:** Signals and Systems

**Author:** Ahmad Mahbubul Alam

## 1. Overview

This project introduces the fundamental concepts of continuous-time and discrete-time signals through mathematical analysis, Python implementation, and visualisation.

A cosine signal is used as the primary example to explore signal generation, uniform sampling, and horizontal shifting in both the angle domain and the time domain.

The project provides a practical foundation for understanding how continuous-time signals are represented and processed in digital systems.

## 2. Learning Objectives

By completing this project, I aim to:

1. Understand the difference between continuous-time and discrete-time signals.
2. Represent signals mathematically using independent variables.
3. Generate continuous-time cosine signals using Python.
4. Generate discrete-time signals through uniform sampling.
5. Understand the relationship between sampling frequency and sampling period.
6. Visualise continuous-time and discrete-time signals.
7. Understand horizontal shifting in the angle domain.
8. Relate phase shifts to time shifts in periodic signals.

## 3. Signal Parameters

The cosine signal used in the experiments is defined as:

**Continuous-time signal:**

\[
x(t)=A\cos(2\pi ft+\phi)
\]

**Discrete-time signal:**

\[
x[n]=A\cos\left(2\pi f\frac{n}{f_s}+\phi\right)
\]

Where:

- \(A\): Signal amplitude
- \(f\): Signal frequency
- \(f_s\): Sampling frequency
- \(n\): Discrete-time sample index
- \(t\): Continuous-time variable
- \(\phi\): Initial phase

## 4. Experiments and Visualisations

### Figure 1: Continuous-Time and Discrete-Time Signals

- Generate a continuous-time cosine signal.
- Generate its discrete-time representation through uniform sampling.
- Visualise both representations.
- Understand the relationship between the sampling frequency and sampling period.

### Figure 2: Horizontal Shifting in the Angle Domain

- Generate a cosine signal in the angle domain.
- Apply positive and negative horizontal shifts.
- Visualise the effect of phase shifts.
- Understand the relationship between phase and horizontal displacement.

### Figure 3: Horizontal Shifting in the Time Domain

- Convert angular displacement into time displacement.
- Visualise the original and shifted cosine signals.
- Understand the relationship between phase shift and time shift.

## 5. Python Libraries

- **NumPy:** Mathematical calculations and signal generation.
- **Matplotlib:** Signal plotting and visualisation.

## 6. Development Environment

All Python implementations are developed and executed using **Google Colab**.

The notebook can be opened directly from Google Colab or through this GitHub repository.

## 7. Project Files

| File | Description |
|---|---|
| `README.md` | Project documentation |
| `project_01_continuous_discrete_signals.ipynb` | Python implementation and visualisations |

## 8. Key Concepts Learned

This project establishes the foundation for understanding:

- Continuous-time and discrete-time representations.
- Uniform sampling.
- Sampling frequency and sampling period.
- Phase and horizontal shifting.
- Relationship between angular and time-domain representations.

These concepts will be used in subsequent projects involving signal classification, signal transformations, and digital signal processing.

---

**Parent subject:** [Signals and Systems](../README.md)

**Main repository:** [Wireless Communication Learning](../../README.md)
