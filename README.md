# 🚦 Smart Traffic Light Optimization System Based on Traffic Density

<img width="511" height="512" alt="Smart Traffic Light - Banner_GitHub" src="https://github.com/user-attachments/assets/3d05c684-e9ff-4c17-9f5b-3ddcb3e091fb" />


An intelligent traffic management framework that dynamically adjusts traffic signal timing based on real-time vehicle density to improve intersection efficiency and emergency response.

🎓 Bachelor Thesis – BINUS University

📄 IEEE Conference Publication (ICCRAIDS 2026)

📚 Scopus Indexed

🔗 DOI:
https://ieeexplore.ieee.org/document/11519735

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🚀 Features

- **Adaptive Traffic Signal Control**  
  Dynamically adjusts traffic light durations according to real-time vehicle density instead of using fixed signal timing.

- **Traffic Density Analysis**  
  Estimates congestion levels by processing live camera feeds or simulated traffic scenarios.

- **Emergency Vehicle Priority**  
  Detects emergency situations and temporarily prioritizes affected traffic lanes to improve response time.

- **Modular System Design**  
  Separates detection, decision-making, and traffic control modules for easier maintenance and future expansion.

- **Simulation-Based Validation**  
  Supports multiple traffic scenarios to evaluate system performance under normal and abnormal road conditions.

- **Research-Oriented Architecture**  
  Designed as an academic research project with reproducible experiments and technical documentation.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🏗️ System Architecture

The proposed system follows a modular architecture that separates traffic monitoring, data processing, decision-making, and traffic signal control.

The workflow begins with cameras or simulated sensors collecting traffic information from each road segment. Vehicle density is then analyzed and forwarded to the optimization module, which determines the most efficient traffic signal duration based on current road conditions. During emergency situations, the priority module overrides the normal traffic cycle to provide faster access for emergency vehicles.

This modular approach improves scalability, simplifies maintenance, and enables future deployment on embedded or edge-computing platforms.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🔄 System Workflow

The following simulation illustrates how the proposed system responds under different traffic conditions, including both normal traffic flow and emergency scenarios.

<img width="1508" height="1238" alt="System Flow and Illustration (1) (1)" src="https://github.com/user-attachments/assets/311a2852-801f-44ae-884b-f30398d6b023" />

The simulation demonstrates:

- Normal traffic operation
- Density-based signal optimization
- Emergency vehicle prioritization
- Adaptive traffic signal timing

<img width="853" height="1322" alt="Algorithm Flow_page-0001" src="https://github.com/user-attachments/assets/30a6086a-d13f-4256-8a40-ed6fc9ad2244" />


The system operates through the following sequence:

1. Capture traffic conditions using cameras or simulated sensors.
2. Detect and estimate vehicle density from each incoming road.
3. Analyze congestion levels and traffic priorities.
4. Calculate optimal traffic signal timing.
5. Update traffic light phases dynamically.
6. Continuously monitor traffic conditions and repeat the optimization cycle.
7. Override normal operation whenever emergency vehicles are detected.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🛠️ Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Machine Learning | YOLOv4 |
| Numerical Computing | NumPy |
| IoT Communication | MQTT |
| Development Platform | Arduino IDE |
| Documentation | IEEE Conference Format |
| Version Control | Git & GitHub |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 📊 Experimental Results

The proposed system demonstrates how adaptive traffic signal control can improve intersection efficiency compared to conventional fixed-time traffic lights.

<img width="586" height="387" alt="Result-2" src="https://github.com/user-attachments/assets/b1243a7b-d35a-4fc7-a89f-1ff8ecdc87ad" />

The adaptive traffic signal controller was evaluated using multiple traffic density scenarios.

Results show a strong positive correlation between vehicle density and the computed green light duration, allowing the system to dynamically allocate signal timing according to traffic demand.

Compared with conventional fixed-time traffic lights, the adaptive approach provides longer green phases only when necessary while maintaining an upper safety limit.

Key outcomes include:

- Dynamic signal timing based on current traffic conditions.
- Improved intersection utilization during peak traffic.
- Emergency vehicle prioritization through adaptive signal control.
- Modular architecture suitable for future embedded deployment.
- Successful simulation across multiple traffic scenarios.

The project was successfully completed as an undergraduate thesis and presented at the IEEE International Conference on Computing, Robotics and Artificial Intelligence in Data Science (ICCRAIDS 2026).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 👨‍💻 My Contributions

As the lead researcher and developer, I was responsible for:

- Research planning and literature review
- System architecture design
- Traffic optimization logic development
- Vehicle density analysis implementation
- Simulation design and validation
- Technical documentation
- Conference paper preparation
- IEEE conference presentation

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 📄 Publication

This project resulted in a peer-reviewed conference publication.

**Title**

*A Miniature Model for Smart Road Access Management Based on Traffic Density and Emergency Response*

**Conference**

2026 IEEE International Conference on Computing, Robotics and Artificial Intelligence in Data Science (ICCRAIDS)

**Publication Links**

- IEEE Xplore: https://ieeexplore.ieee.org/document/11519735
- Scopus Indexed Publication: https://www.scopus.com/pages/publications/105041617954

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🔮 Future Improvements

Future development of this project may include:

- Real-time deployment using Raspberry Pi or NVIDIA Jetson devices.
- Integration with live CCTV traffic cameras.
- Web-based monitoring dashboard for traffic visualization.
- Cloud-based data storage and remote management.
- Improved vehicle detection models for higher accuracy.
- Multi-intersection coordination for city-scale traffic optimization.
- Integration with smart city infrastructure and IoT platforms.
