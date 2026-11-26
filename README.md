# Smart Traffic Signal Optimization

Undergraduate thesis at BINUS University. Our three-person team built a miniature traffic-control prototype that adjusts green-light duration according to vehicle density and gives priority to emergency vehicles. I led the research and development.

## How it works

Traffic input is processed with Python, OpenCV and YOLOv4 to estimate vehicle density. The controller uses those estimates to adjust signal timing. An emergency-priority rule can temporarily override the regular cycle. The design separates traffic monitoring, decisions and signal control, with MQTT for communication.

<img width="690" alt="Traffic signal simulation and system flow" src="https://github.com/user-attachments/assets/311a2852-801f-44ae-884b-f30398d6b023" />

[Algorithm flowchart](https://github.com/user-attachments/assets/30a6086a-d13f-4256-8a40-ed6fc9ad2244)

## My contribution

- Led the three-person team through planning, design, prototyping and validation.
- Developed the density-based timing logic and documented the emergency-priority workflow.
- Designed validation scenarios and presented the research at ICCRAIDS 2026.

## Validation

We evaluated normal, varying-density and emergency scenarios in simulation. Higher vehicle density led to longer computed green phases within the configured timing limit. The results describe the prototype and simulation scenarios.

<img width="490" alt="Experimental results for the adaptive signal controller" src="https://github.com/user-attachments/assets/b1243a7b-d35a-4fc7-a89f-1ff8ecdc87ad" />

**Stack:** Python, OpenCV, YOLOv4, NumPy, MQTT and Arduino IDE.

## Publication

*A Miniature Model for Smart Road Access Management Based on Traffic Density and Emergency Response*, ICCRAIDS 2026.

[IEEE Xplore](https://ieeexplore.ieee.org/document/11519735) · [Scopus](https://www.scopus.com/pages/publications/105041617954)

## Next steps

Test the design with live feeds on an edge device and evaluate coordination between multiple intersections.
