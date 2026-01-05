# FPGA Accelerator for CNN-Based Hand Gesture Recognition

This project presents an **edge AI hardware–software co-design** for real-time hand gesture recognition using a **Convolutional Neural Network (CNN)** accelerated on **FPGA (PYNQ-Z2)** and integrated with an **ESP32** for gesture-based actuation.

---

## 📌 Project Overview

Hand gesture recognition using CNNs is computationally intensive and difficult to deploy on low-power embedded devices.  
This project addresses the challenge by **offloading the Global Average Pooling (GAP) layer to FPGA hardware**, while the remaining CNN layers execute in software.

The final predicted gesture is transmitted to an ESP32 microcontroller to control external hardware such as LEDs.

---

## 🧠 System Architecture

The system is divided into three main components:

1. **Software (Laptop / Host)**
   - CNN training and inference using TensorFlow/Keras
   - Feature extraction up to the GAP layer

2. **Hardware Accelerator (FPGA – PYNQ-Z2)**
   - GAP layer implemented using Vitis HLS
   - AXI-based integration with Zynq Processing System
   - Verified using C simulation and C/RTL co-simulation

3. **Embedded Controller (ESP32)**
   - Receives gesture ID
   - Triggers corresponding hardware action (LED control)

---

## 📂 Folder Structure

fpga-accelerator-for-gesture-recognition/
├── notebooks/
│ ├── 01_model_training.ipynb
│ └── 02_model_inference.ipynb
├── model/
│ └── trained CNN models (.keras / .tflite)
├── pynq/
│ └── FPGA overlay files (.bit, .hwh) and notebooks
├── esp32/
│ └── ESP-IDF source code
├── docs/
│ ├── architecture/ # System block diagram, CNN architecture
│ ├── fpga/ # Vivado block design, RTL, synthesis, simulations
│ └── esp32/ # ESP32 communication workflow
├── results/
│ └── Accuracy plots, confusion matrix, demo outputs
└── README.md


---

## ⚙️ Tools & Technologies

- **Machine Learning:** TensorFlow, Keras, NumPy
- **FPGA:** PYNQ-Z2, Vitis HLS, Vivado
- **Embedded:** ESP32, ESP-IDF, FreeRTOS
- **Interfaces:** AXI, UART
- **Languages:** Python, C/C++

---

## 🧪 Verification & Results

- CNN achieved high classification accuracy across gesture classes
- FPGA GAP accelerator validated using:
  - C Simulation
  - C/RTL Co-simulation (0 mismatches)
- Hardware-software outputs matched software reference
- Successful end-to-end demo: **Gesture → FPGA → ESP32 → LED**

---

## 🚀 Key Highlights

- Hardware–software co-design approach
- FPGA acceleration of CNN GAP layer
- Efficient fixed-point arithmetic implementation
- Real-time embedded actuation using ESP32
- Scalable framework for future edge-AI applications

---

## 🔮 Future Scope

- Full CNN deployment on FPGA
- AXI-DMA based high-speed data transfer
- INT8 / low-precision neural networks
- Multi-accelerator FPGA design
- Direct camera input to FPGA

---

