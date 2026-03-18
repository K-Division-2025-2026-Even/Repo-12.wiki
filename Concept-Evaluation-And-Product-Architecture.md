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

![WhatsApp Image 2026-03-17 at 10 48 32 PM](https://github.com/user-attachments/assets/baec8834-c785-4568-b2f3-695d91005e1d)


 Sub System Identified

| SL NO. | Sub System | Description |
|--------|------------|-------------|
| 1 | Material Handling Unit | Handles gripping and holding of materials using gripper/robotic arm |
| 2 | Transport Unit | Moves materials from one place to another using conveyor or mechanism |
| 3 | Control / Monitoring Unit | Controls and monitors system using sensors, microcontroller, or PLC |

<h2 align="center">Activity 3: Interaction Details</h2>

<table border="1" cellpadding="8" cellspacing="0" align="center">
  <tr>
    <th rowspan="2">Subsystem</th>
    <th colspan="3">Interaction With</th>
  </tr>
  <tr>
    <th>Subsystem 1</th>
    <th>Subsystem 2</th>
    <th>Subsystem 3</th>
  </tr>

  <!-- Subsystem 1 -->
  <tr>
    <td rowspan="3"><b>Subsystem 1</b></td>
    <td>—</td>
    <td>Yes (Spatial, Data, Material)</td>
    <td>No (Spatial, Material)<br>Yes (Data)</td>
  </tr>
  <tr></tr>
  <tr></tr>

  <!-- Subsystem 2 -->
  <tr>
    <td rowspan="3"><b>Subsystem 2</b></td>
    <td>Yes (Spatial, Data, Material)</td>
    <td>—</td>
    <td>No (Spatial, Material)<br>Yes (Data)</td>
  </tr>
  <tr></tr>
  <tr></tr>

  <!-- Subsystem 3 -->
  <tr>
    <td rowspan="3"><b>Subsystem 3</b></td>
    <td>No (Spatial, Material)<br>Yes (Data)</td>
    <td>No (Spatial, Material)<br>Yes (Data)</td>
    <td>—</td>
  </tr>
  <tr></tr>
  <tr></tr>

</table>
<img width="1203" height="594" alt="Screenshot 2026-03-16 232108" src="https://github.com/user-attachments/assets/4efe8656-9655-43d3-9f34-8c178fc36b04" />
