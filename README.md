
# Localization System in LoRa Wireless Networks

A research project investigating localization techniques for Low-Power Wide-Area Networks (LPWANs) using LoRaWAN.

This project evaluates two widely used localization approaches—Received Signal Strength Indicator (RSSI) and Time Difference of Arrival (TDoA)—through simulation using the FLoRa framework in OMNeT++. The objective is to analyze their localization accuracy, implementation complexity, and suitability for IoT applications such as asset tracking, environmental monitoring, and smart city deployments.

---

## Project Overview

Accurate localization is one of the key challenges in LoRa-based IoT networks because conventional GPS solutions are often expensive and energy intensive.

This research investigates two alternative localization techniques:

- RSSI (Received Signal Strength Indicator)
- TDoA (Time Difference of Arrival)

Both methods were implemented and evaluated within a simulated LoRaWAN environment to compare their positioning performance.

---

## Objectives

- Design a LoRaWAN localization simulation environment
- Implement RSSI-based localization
- Implement TDoA-based localization
- Compare localization accuracy
- Analyze strengths and limitations of each technique
- Evaluate suitability for different IoT scenarios

---

## Technologies

- OMNeT++
- FLoRa Framework
- INET Framework
- LoRaWAN
- LPWAN
- RSSI Localization
- TDoA Localization
- C++
- Network Simulation

---

## System Architecture

The simulated network consists of:

- LoRa End Devices
- Multiple LoRa Gateways
- Network Server
- Application Server

Localization information is collected from multiple gateways and processed at the network server to estimate node positions.

---

## Localization Techniques

### RSSI

- Signal-strength-based positioning
- Low implementation complexity
- No additional synchronization required
- Sensitive to obstacles and environmental conditions

### TDoA

- Time-based localization
- Higher positioning accuracy
- Requires precise gateway synchronization
- Better robustness against signal strength variations

---

## Evaluation

Simulation experiments compare both localization techniques under identical network conditions.

Performance metrics include:

- Estimated node position
- Localization accuracy
- Distance estimation
- Gateway measurements
- Position estimation error

The results demonstrate that TDoA provides more accurate localization than RSSI, while RSSI remains attractive due to its lower implementation complexity.

---

## Repository Structure

```
.
├── README.md
├── docs/
│   └── Research_Report.pdf
├── images/
│   ├── architecture.png
│   ├── communication_process.png
│   ├── localization_results.png
│   └── evaluation.png

```

---

## Key Concepts

- LoRa
- LoRaWAN
- LPWAN
- IoT
- Localization
- RSSI
- TDoA
- Trilateration
- Wireless Communication
- Network Simulation

---

## Future Work

Possible future extensions include:

- Machine learning-assisted localization
- Hybrid RSSI–TDoA localization
- Real-world LoRa hardware validation
- Mobile node localization
- Multi-hop LoRa localization
- Localization under interference and obstacle conditions

---

## Citation

If you use this work, please cite:

> Maryam Ghaem Panah, *Localization System in LoRa Wireless Networks*, Research Project, Faculty of Computer Science and Automation, Technische Universität Ilmenau, Germany, March 2025.

---

## Author

**Maryam (Mona) Ghaem Panah**

M.Sc. Computer & Systems Engineering  
Technische Universität Ilmenau

Research Interests:

- Swarm Robotics
- Multi-Robot Systems
- Wireless Communication Networks
- LoRaWAN
- IoT
- Autonomous Systems
- Distributed Coordination
- Network Simulation
