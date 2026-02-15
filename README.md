# Neural Network Inverse Kinematics Solver

### **Overview**
This project implements a Deep Learning approach to solving the Inverse Kinematics (IK) problem for hyper-redundant robotic manipulators. Traditional iterative solvers (like Jacobian Transpose or CCD) often suffer from high computational cost and singularity issues in real-time control loops.

By treating IK as a non-linear regression problem, this project compares three neural network architectures—**LSTM**, **RNN**, and **Feedforward NN (FNN)**—to approximate the mapping between task space (end-effector coordinates) and joint space (angles). The resulting model allows for near-instantaneous path planning with high accuracy, suitable for dynamic robotic control.



---

### **Key Features**
* **Data-Driven Kinematics:** Replaces computationally expensive geometric calculations with high-speed neural network inference.
* **Sequential Path Planning:** Utilizes **Long Short-Term Memory (LSTM)** networks to capture the temporal dependencies of a moving arm, ensuring smooth trajectory generation rather than jittery point-to-point solutions.
* **Singularity Robustness:** The model learns valid joint configurations from the dataset, avoiding mathematical singularities common in analytical solvers.
* **comparative Analysis:** Includes benchmarking scripts to evaluate LSTM vs. RNN vs. FNN performance based on Mean Squared Error (MSE) and inference time.

---

### **Technical Approach**

#### **1. Dataset Generation**
The model is trained on a synthetic dataset generated via forward kinematics.
* **Input (X):** End-Effector Position $(x, y, z)$ and Orientation (Roll, Pitch, Yaw).
* **Output (Y):** Corresponding Joint Angles $(\theta_1, \theta_2, \dots, \theta_n)$.
* **Volume:** The dataset covers the full workspace of the manipulator to ensure generalization.

#### **2. Model Architectures**
* **LSTM (Best Performer):** Designed to handle time-series trajectory data. It retains memory of the previous arm state, minimizing "jerk" between consecutive movement commands.
* **FNN:** A standard multi-layer perceptron used as a baseline for static point-to-point prediction.
* **RNN:** Tested for sequential processing but demonstrated higher vanishing gradient issues compared to LSTM.



---

### **Results**
The comparative study validated that the **LSTM architecture** achieved the lowest Mean Squared Error (MSE) on unseen test trajectories.

* **Accuracy:** successfully tracked complex helical and circular paths with minimal deviation.
* **Speed:** Inference time was consistently lower than iterative Jacobian convergence, validating suitability for real-time control ( > 60 Hz).

---
