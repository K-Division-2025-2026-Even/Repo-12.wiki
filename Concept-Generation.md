2.1 Establishing Functions
## Functions from User vs Designer Perspective

| SL NO. | Functions from User Perspective | Functions from Designer Perspective |
|--------|--------------------------------|------------------------------------|
| 1 | Reduce manual labour | Design automated handling mechanism |
| 2 | Move materials from one place to another | Design transportation system |
| 3 | Place materials at exact location | Develop accurate positioning mechanism |
| 4 | Increase productivity | Optimize system efficiency |
| 5 | Handle cubical boxes | Design box handling / gripping mechanism |
| 6 | Enable smooth workflow | Design continuous conveyor mechanism |
| 7 | Reduce material damage | Provide cushioning and stable transport |
| 8 | Support loading and unloading | Design loading / unloading mechanism |
| 9 | Operate automatically | Implement automation control system |
| 10 | Work during power failure | Provide battery backup system |
| 11 | Allow horizontal material movement | Design horizontal conveyor movement |
| 12 | Provide precise picking and placing | Implement precise control and sensors |
| 13 | Allow 360° rotation | Design rotational mechanism |
| 14 | Ensure safe operation | Implement safety features |
| 15 | Fit within compact machine size (1.5 cubic feet) | Optimize mechanical structure size |



2.2 Function tree
![WhatsApp Image 2026-03-17 at 10 45 09 PM](https://github.com/user-attachments/assets/6c310244-3424-4751-a5f6-1d09b3874a83)


## 2.3 Sub System Identified

| SL NO. | Sub System | Description |
|--------|------------|-------------|
| 1 | Material Handling Unit | Handles gripping and holding of materials using gripper/robotic arm |
| 2 | Transport Unit | Moves materials from one place to another using conveyor or mechanism |
| 3 | Control / Monitoring Unit | Controls and monitors system using sensors, microcontroller, or PLC |

2.4 Establishing Means-Morphological Chart
<img width="1658" height="586" alt="Screenshot 2026-03-13 002449" src="https://github.com/user-attachments/assets/f4346e57-cbc0-4012-8e72-a492c016c7ae" />
<img width="1658" height="265" alt="Screenshot 2026-03-13 002522" src="https://github.com/user-attachments/assets/dfaf703b-fa50-4246-8c16-eb8062c1c4be" />

2.5 Concept Generation
---

# 📊 ✅ Concept Design Table Diagram Code

```markdown
```mermaid
graph LR

T[Transportation]
L[Loading]
P[Power Supply]
C[Control System]
M[Monitoring]
S[Safety]
SC[Speed Control]
D[Drive Mechanism]

T --> T1[Belt Conveyor]
T --> T2[Roller Conveyor]
T --> T3[Chain Conveyor]
T --> T4[AGV]
T --> T5[Belt Conveyor]

L --> L1[Forklift]
L --> L2[Robotic Arm]
L --> L3[Pneumatic Pusher]
L --> L4[Robotic Arm]
L --> L5[Robotic Arm]

P --> P1[AC Motor]
P --> P2[DC Geared Motor]
P --> P3[Battery]
P --> P4[Battery]
P --> P5[Hydraulic Power]

C --> C1[PLC]
C --> C2[Microcontroller]
C --> C3[Relay Logic]
C --> C4[Manual + Controller]
C --> C5[Microcontroller]

M --> M1[IR Sensor]
M --> M2[Proximity Sensor]
M --> M3[Load Cell]
M --> M4[IR Sensor]
M --> M5[Limit Switch]

S --> S1[Emergency Stop]
S --> S2[Overload Protection]
S --> S3[Safety Guard]
S --> S4[Alarm]
S --> S5[Emergency Stop]

SC --> SC1[VFD]
SC --> SC2[DC Speed Control]
SC --> SC3[Stepper Controller]
SC --> SC4[PWM]
SC --> SC5[PWM]

D --> D1[Electric Motor]
D --> D2[Chain Drive]
D --> D3[Gear Drive]
D --> D4[DC Geared Motor]
D --> D5[Gear Drive]

2.5.1 Concept 1
![WhatsApp Image 2026-03-12 at 10 33 38 PM](https://github.com/user-attachments/assets/0ce9f43e-4909-4c1e-b151-be4667c11e64)

2.5.2 Concept 2
![WhatsApp Image 2026-03-13 at 12 28 50 AM](https://github.com/user-attachments/assets/3b642410-8ead-4491-9fb3-1deeb6736014)

2.5.3 Concept 3
![WhatsApp Image 2026-03-12 at 11 00 08 PM](https://github.com/user-attachments/assets/79cbdac0-f93b-4a64-a356-9868d8e55ab8)

2.5.4 Concept 4
![WhatsApp Image 2026-03-17 at 9 08 41 AM](https://github.com/user-attachments/assets/f0b195ef-6258-46e6-9f66-701b27ad9dec)

2.5.5 Concept 5
![WhatsApp Image 2026-03-12 at 10 46 18 PM](https://github.com/user-attachments/assets/5086f4b1-681e-4af3-8ca5-bb91f251378c)
