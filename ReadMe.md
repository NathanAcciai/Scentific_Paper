# Graph Neural Network for Continuous Traffic Density Estimation

This repository contains the implementation of a **Graph Neural Network (GNN)** for reconstructing traffic density over an entire urban road network using **very sparse sensor measurements**.

The work addresses the **Traffic Flow Reconstruction (TFR)** problem, where only a small subset of roads is monitored, and the goal is to estimate traffic conditions across all unobserved segments.

---

##  Overview

Urban traffic monitoring systems are typically limited by the **high cost of deploying sensors**, resulting in **partial and sparse observations**. This project proposes a **data-driven approach** capable of reconstructing traffic density across the full network using:

* A **graph-based representation** of the road network
* A **lightweight GNN architecture**
* A **feature encoding strategy** combining spatial and temporal information

Unlike traditional PDE-based methods, the proposed approach:

* avoids expensive physical modeling
* generalizes across different cities
* supports real-time inference

---

##  Problem Definition

Given:

* A road graph ( G = (N, E) )
* A small subset of nodes ( S \subset N ) with traffic sensors

Goal:

* Estimate traffic density ( \delta_t ) for all nodes ( N ), including unmonitored roads

This corresponds to a **node-level regression problem on graphs** with extreme data sparsity (≈1–3% observed nodes).

---

##  Methodology

### Graph Modeling

* Nodes represent **road segments**
* Edges represent **connectivity between roads**
* Additional **reverse edges** model traffic backpropagation effects at junctions

### Node Features

Each node includes:

**Static features**

* Number of lanes
* Road type
* Sensor presence

**Dynamic features**

* Time encoding (sin/cos for cyclicity)
* Day-of-week encoding
* Traffic density history (t, t−15, …, t−60)

---

##  Model Architecture

The model consists of:

1. **Feature Encoder**

   * Encodes static + temporal features
   * Separate encoding for traffic history

2. **Gated History Block**

   * Learns the importance of past traffic states
   * Prevents over-reliance on historical values

3. **Graph Convolutional Network (GCN)**

   * 9 layers
   * Captures spatial dependencies and traffic propagation

4. **Fully Connected Network (FCN)**

   * Produces final traffic density estimates

---

##  Training Strategy

A **leave-one-out masking approach** is used:

* At each iteration, one sensor is hidden
* The model predicts its value using remaining sensors
* This enforces **robust spatial propagation**

Loss function:

* Weighted **Smooth L1 loss**
* Higher penalty for errors in high-traffic conditions

---

##  Continuous Prediction

The model supports **recursive inference**:

* Previous predictions are reused as inputs
* Enables real-time deployment
* No need for full ground truth at each timestep

Cold-start can be initialized with:

* zeros
* historical averages (TTT)
* external estimates

Results show minimal sensitivity to initialization.

---

##  Datasets

Experiments were conducted on real-world data:

* **Florence (Italy)**

  * ~20,000 road segments
  * 96 sensors

* **Pisa (Italy)**

  * ~10,000 road segments
  * only 7 sensors

Time resolution:

* 15-minute intervals

---

##  Results

* RMSE ≈ **0.3 – 0.4 vehicles per 20m**
* Stable performance across:

  * different months
  * unseen time periods
  * different cities

Key findings:

* Feature encoding + gated history significantly improve performance
* Model generalizes **without retraining**
* Backbone graphs reduce error but lose spatial resolution

---

##  Performance

* Training: ~14 hours on RTX 4090
* Inference: **~15 seconds for a full day (96 timesteps)**

This makes the model suitable for **real-time applications**.

---

##  Contributions

* Lightweight GNN for large-scale traffic reconstruction
* Explicit modeling of **traffic propagation and backpropagation**
* Robust **continuous estimation framework**
* Strong **generalization across cities and time periods**

---

##  Technologies

* Python
* PyTorch / PyTorch Geometric
* Graph Neural Networks
* Optuna (hyperparameter tuning)

---

##  Reference

**Acciai, N., Bilotta, S., Fanfani, M., Nesi, P.**
*Graph Neural Network for Continuous Traffic Density Estimation on Unmonitored Roads from Very Few Scattered Measurements*

---

##  Contact

For questions or collaborations, feel free to reach out.

