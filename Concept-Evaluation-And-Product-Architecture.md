# Task 2: Pugh Chart - Concept Evaluation


| Design Objectives | Weights | Design 1 (Datum) | Design 2 | Design 3 | Design 4 | Design 5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Safety | 9 | Datum | 1 | 1 | 0 | 1 |
| Ease of use | 7 | Datum | 1 | 0 | 1 | 1 |
| Portability | 5 | Datum | -1 | 0 | 2 | 0 |
| Use of standard | 6 | Datum | 1 | 0 | 1 | 1 |
| Cost | 5 | Datum | -1 | 1 | -1 | 0 |
| **Score (+)** | | **0** | **22** | **14** | **23** | **23** |
| **Score (-)** | | **0** | **10** | **0** | **5** | **0** |
| **Total** | | **0** | **12** | **14** | **18** | **23** |
  


# Task 3: Justification for the Scores Given


| Design No. | Objective | Score Allocated | Justification for the Score |
| :--- | :--- | :--- | :--- |
| **1** | Safely | 8 | Reference design used for comparison; safety level considered baseline. |
| | Easy of use | 8 | Baseline design; usability requirements average compared with other alternatives. |
| | Portability | 0 | Standard fixed conveyor setup with no additional portability advantage. |
| | Use of standard | 8 | Uses common components similar to reference design. |
| | Cost | 8 | Considered base cost for comparison with other designs. |
| --- | --- | --- | --- |
| **2** | Safely | 9 | Includes proximity sensors and overhead protection improving operator safety. |
| | Easy of use | 7 | Robotic arm automation reduces manual intervention and simplifies operation. |
| | Portability | 5 | Robotic arm and roller conveyor increase size and reduce portability. |
| | Use of standard | 8 | Uses widely available motors, sensors and microcontroller components. |
| | Cost | -5 | Robotic arm and advanced components increase overall system cost. |
| --- | --- | --- | --- |
| **3** | Safely | 8 | Safety guard and limit monitoring improve protection during operation. |
| | Easy of use | 8 | Relay logic system provides similar usability compared with reference design. |
| | Portability | 0 | Conveyor structure similar to baseline design with no portability improvement. |
| | Use of standard | 8 | Uses typical mechanical and electrical components similar to baseline. |
| | Cost | 5 | Simple relay logic and components reduce system cost. |
| --- | --- | --- | --- |
| **4** | Safely | 7 | Safety level comparable to reference design with basic protective features. |
| | Easy of use | 7 | Manual switch controller makes operation simple and easy. |
| | Portability | 10 | AGV platform allows movement of system between locations. |
| | Use of standard | 7 | AGV components less common in small systems. |
| | Cost | -5 | AGV system increase system cost. |
| --- | --- | --- | --- |
| **5** | Safely | 9 | Emergency stop and sensor monitoring improve operational safety. |
| | Easy of use | 7 | Robotic arm automation simplifies loading and unloading operations. |
| | Portability | 0 | Hydraulic power pack and Robotic arm increase cost. |
| | Use of standard | 8 | Uses common motors, sensors and controller components. |
| | Cost | 8 | Standard components keep overall cost moderate. |



5.2 Function Clustering

<img width="871" height="596" alt="Screenshot 2026-03-16 232052" src="https://github.com/user-attachments/assets/6b607f47-30d1-460c-8354-2471f41178f1" />


5.3 Interaction between subsystem

```mermaid
graph TD

A[Material Handling System]

A --> S1[Subsystem 1: Handle Material]
A --> S2[Subsystem 2: Transport Unit]
A --> S3[Subsystem 3: Control / Monitoring Unit]

%% Interactions from Subsystem 1
S1 -->|Spatial: YES| S2
S1 -->|Data: YES| S2
S1 -->|Material: YES| S2

S1 -->|Spatial: NO| S3
S1 -->|Data: YES| S3
S1 -->|Material: NO| S3

%% Interactions from Subsystem 2
S2 -->|Spatial: YES| S1
S2 -->|Data: YES| S1
S2 -->|Material: YES| S1

S2 -->|Spatial: NO| S3
S2 -->|Data: YES| S3
S2 -->|Material: NO| S3

%% Interactions from Subsystem 3
S3 -->|Spatial: NO| S1
S3 -->|Data: YES| S1
S3 -->|Material: NO| S1

S3 -->|Spatial: NO| S2
S3 -->|Data: YES| S2
S3 -->|Material: NO| S2

