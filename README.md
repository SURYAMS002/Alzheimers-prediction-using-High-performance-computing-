
# Alzheimer’s Disease Prediction Optimization Using High-Performance Computing (HPC)

## Overview

This project presents a scalable and high-performance deep learning framework for early and accurate classification of Alzheimer’s disease using MRI brain scans. The system integrates High-Performance Computing (HPC) techniques with deep learning to overcome computational bottlenecks typically faced in large-scale medical imaging tasks.

By combining parallel preprocessing, distributed computing using MPI, GPU acceleration, and automated hyperparameter tuning, the proposed system significantly improves training speed, scalability, and predictive accuracy.

The model classifies MRI scans into four stages of Alzheimer’s disease:

* Non-Demented
* Very Mild Demented
* Mild Demented
* Moderate Demented

---

## Problem Statement

Early detection of Alzheimer’s disease is challenging due to subtle structural brain changes and the complexity of neuroimaging data. Traditional machine learning approaches face limitations such as:

* High computational cost
* Long training time
* Poor scalability with large MRI datasets
* Manual hyperparameter tuning
* Limited real-time deployment capability

With increasing volumes of medical imaging data, there is a critical need for a scalable and computationally efficient system capable of real-time Alzheimer’s stage classification.

---

## Objectives

* Develop a deep learning-based MRI classification framework for Alzheimer’s detection
* Integrate High-Performance Computing techniques to enhance training efficiency
* Implement MPI-based distributed processing
* Utilize GPU acceleration for CNN training
* Automate hyperparameter tuning
* Design a scalable pipeline suitable for clinical and research environments

---

## Research Gap Addressed

This project addresses several key gaps in existing Alzheimer’s prediction systems:

* Limited integration of HPC in medical imaging workflows
* Sequential preprocessing pipelines causing high latency
* Manual and inefficient hyperparameter optimization
* Underutilization of GPU and MPI-based distributed architectures
* Lack of scalable solutions for large-scale MRI datasets

---

## Proposed Methodology

### 1. Parallel Image Preprocessing

MRI image preprocessing is parallelized using Python multiprocessing to reduce CPU-bound computation time.

### 2. Parallel Hyperparameter Tuning

Automated parameter sweeps are executed concurrently to optimize learning rate and batch size combinations efficiently.

### 3. MPI-Based Distributed Processing

MPI (Message Passing Interface) using mpi4py is integrated to distribute computational workloads across multiple processes or nodes, enabling distributed memory parallelism.

### 4. GPU-Accelerated CNN Training

A Convolutional Neural Network (CNN) model is developed using PyTorch and trained using CUDA-enabled GPUs to accelerate matrix computations and reduce training time.

### 5. Optimized HPC Pipeline

All HPC components are integrated into a unified, scalable pipeline combining:

* Parallel preprocessing
* Automated hyperparameter tuning
* Distributed processing
* GPU-based deep learning

This results in a robust and efficient Alzheimer’s classification system.

---

## Performance Results

* Accuracy: 96.95%
* F1 Score: 0.9695 (by epoch 10)
* Strong generalization across all four Alzheimer’s stages
* Significant reduction in preprocessing and training time

The confusion matrix and experimental evaluations demonstrate high classification reliability across all dementia categories.

---

## Technologies Used

* Python
* PyTorch
* CUDA (GPU Acceleration)
* MPI (mpi4py)
* Multiprocessing
* High-Performance Computing Techniques

---

## Applications

* Clinical decision support systems
* Early-stage Alzheimer’s diagnosis
* Large-scale neuroimaging research
* Scalable medical AI deployment

---

## Conclusion

This research demonstrates that integrating High-Performance Computing strategies into deep learning pipelines significantly enhances both computational efficiency and predictive performance in Alzheimer’s disease classification.

The proposed system achieves high accuracy while maintaining scalability, making it suitable for real-world clinical and large-scale medical imaging environments.

