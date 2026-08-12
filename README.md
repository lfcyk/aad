# Algorithms for Automated Driving

Implementation of fundamental autonomous-driving algorithms using **Python** and the **CARLA simulator**, based on the *Algorithms for Automated Driving* course by Thomas Fermi.

The project covers the core components of an autonomous-driving pipeline, from camera perception and coordinate transformations to vehicle modeling and feedback control.

## 🚗 Overview

This project explores and implements algorithms commonly used in autonomous-driving systems:

**Perception → Coordinate Transformation → Vehicle Modeling → Control → Simulation**

The implementations were tested and visualized using the CARLA autonomous-driving simulator.

## 🧠 Topics Covered

### Camera & Perception

* Camera calibration
* Intrinsic and extrinsic camera parameters
* Coordinate transformations
* Image-to-world coordinate conversion
* Lane detection
* Deep-learning-based lane detection

### Vehicle Modeling

* Kinematic bicycle model
* Vehicle state representation
* Vehicle motion and steering relationships

### Vehicle Control

* PID control
* Longitudinal and lateral control
* Pure Pursuit
* Trajectory tracking
* Controller parameter tuning

### CARLA Simulation

* Sensor data processing
* Vehicle control through CARLA
* Autonomous lane following
* Visualization and evaluation of vehicle behavior

## 🛠️ Technologies

* **Python**
* **CARLA**
* **PyTorch**
* **NumPy**
* **OpenCV**
* **Matplotlib**
* **Jupyter Notebook**

## 📁 Repository Structure

```text
.
├── notebooks/          # Jupyter notebooks and experiments
├── src/                # Algorithm implementations
├── results/            # Plots and experiment results
├── media/              # Simulation screenshots/GIFs
├── requirements.txt
└── README.md
```

## 📊 Results

### Lane Detection

[Add a screenshot or GIF of the lane detection result here]

### Pure Pursuit

[Add a screenshot or GIF showing the vehicle following a reference trajectory]

### PID Control

[Add plots showing tracking performance and controller behavior]

## 🔬 Key Takeaways

Through this project, I gained practical experience with:

* Translating mathematical models into executable vehicle-control algorithms
* Working with coordinate frames used in autonomous-driving systems
* Processing camera and sensor data
* Designing and tuning feedback controllers
* Evaluating autonomous-driving algorithms in simulation
* Integrating perception and control components within CARLA

## 📚 Course

This project is based on:

**Algorithms for Automated Driving — Thomas Fermi**

https://thomasfermi.github.io/Algorithms-for-Automated-Driving/

The original course material and repository are credited to Thomas Fermi. This repository contains my implementations, experiments, and results from working through the course.

## 📌 Disclaimer

This repository is primarily a learning and educational project. The implementations follow the structure and exercises provided by the original course.
