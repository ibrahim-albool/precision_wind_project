# Adaptive UAV Controller Switching via Reinforcement Learning

## 🚀 Introduction
This repository contains the implementation of our **Reinforcement Learning (RL) Framework for Adaptive UAV Controller Switching**. Our approach dynamically schedules UAV controllers to optimize trajectory tracking under **harsh environmental conditions**, such as **wind gusts, battlefield disturbances, and sudden environmental shifts**.

### 🔹 **Why Adaptive Controller Switching?**
Traditional UAV controllers are designed to handle a wide range of conditions **with a single controller**, often leading to **suboptimal performance** when environmental conditions change rapidly. Instead, we propose:
- **A library of controllers**, each optimized for different conditions.
- **A Reinforcement Learning (RL) agent** to dynamically switch controllers in real-time.
- **Enhanced trajectory tracking and disturbance rejection**, as validated through extensive simulations.

---

## 🎯 **Framework Overview**
Our RL-based controller switching architecture is illustrated below:

<p align="center">
  <img src="figures/figure_2.png" width="600">
</p>

**Figure 2: RL-based adaptive controller switching framework.**  
At any given time, the RL agent selects a controller from the library based on the UAV’s state and environmental conditions.

---

## 🔬 **Experimental Validation**
We evaluate the performance of our **RL switching controller** against a **single-controller approach (Controller 0)** under different conditions:

### **1️⃣ Nominal Conditions (No External Disturbances)**
- The RL switching controller significantly improves tracking accuracy.
- The UAV maintains better adherence to the reference trajectory.

<p align="center">
  <img src="figures/figure_8.png" width="600">
</p>

**Figure 8: Comparison of Controller 0 (Left) and RL Switching Controller (Right) under nominal conditions.**  
Tracking performance improves using adaptive switching.

---

### **2️⃣ Performance Under Disturbances**
- A **10N force is applied for 200ms** at a random time within **t ∈ [2, 9]s**.
- The RL switching controller **outperforms** Controller 0 across all disturbance scenarios.

<p align="center">
  <img src="figures/figure_9.png" width="600">
</p>

**Figure 9: Comparison of Controller 0 (Left) and RL Switching Controller (Right) under disturbances.**  
The RL controller demonstrates superior tracking accuracy.

---

### **3️⃣ Statistical Performance Comparison**
To validate generalization, we conduct **1000 experiments** comparing Controller 0 and the RL switching controller. The results show **significant reductions in tracking error ($L_2$ and $L_\infty$ norms)** under the RL policy.

<p align="center">
  <img src="figures/figure_10.png" width="500">
</p>

**Figure 10: Statistical performance comparison across 1000 experiments.**  
The RL switching controller achieves **lower tracking errors** in both $L_2$ and $L_\infty$ metrics.

---

## 📌 **Citing This Work**
If you use this repository, please cite our paper:

### **BibTeX Citation**
```bibtex
@inproceedings{albool2025adaptive,
  author    = {Albool, Ibrahim and Willis, Andrew and Wolek, Artur and Maity, Dipankar},
  title     = {A Reinforcement Learning Framework to Adaptively Schedule Controllers for {UAVs} Operating Under Harsh Environmental Conditions},
  booktitle = {2025 International Conference on Unmanned Aircraft Systems (ICUAS)},
  pages     = {1124--1131},
  year      = {2025},
  doi       = {10.1109/ICUAS65942.2025.11007841}
}
```

### **Plain Text Citation**
I. Albool, A. Willis, A. Wolek, and D. Maity,  
"A Reinforcement Learning Framework to Adaptively Schedule Controllers for UAVs Operating Under Harsh Environmental Conditions,"  
*2025 International Conference on Unmanned Aircraft Systems (ICUAS)*, pp. 1124-1131, 2025.  
[DOI](https://doi.org/10.1109/ICUAS65942.2025.11007841) | [Free PDF](https://escholarship.org/uc/item/834748zd)

---

## 🙏 **Acknowledgments**
The PPO training code in `algos/`, `nn/` and `main.py` is adapted from the Oregon State University Dynamic Robotics Laboratory repository [RSS-2020-learning-memory-based-control](https://github.com/osudrl/RSS-2020-learning-memory-based-control). It accompanies this paper:

J. Siekmann, S. Valluri, J. Dao, L. Bermillo, H. Duan, A. Fern, and J. Hurst,  
"[Learning Memory-Based Control for Human-Scale Bipedal Locomotion](https://arxiv.org/abs/2006.02402),"  
*Robotics: Science and Systems (RSS)*, 2020.

---

## 🔧 **Installation & Setup**
### **1️⃣ Clone the Repository**
```bash
git clone https://github.com/ibrahim-albool/precision_wind_project.git
cd precision_wind_project
```
### **2️⃣ Install Dependencies**
```bash
pip install -r requirements.txt
```
### **3️⃣ Run Training**
```bash
python main.py ppo
```

### **3️⃣ Run Evaluation**
```bash
python main.py eval <PATH_TO_THE_POLICY>
ex.
python main.py eval LOG_DIRECTORY/from_slurm/6ee620-seed0_04-23-2024/actor.pt
```
