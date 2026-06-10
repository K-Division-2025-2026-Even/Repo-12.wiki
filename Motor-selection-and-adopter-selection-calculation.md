# Torque Calculations

### Initial Friction & Torque Calculation for DC motor
$$
\begin{aligned}
m &= 1.5\text{ kg}, \quad \mu = 0.5 \\\\
F &= m \times g \times \mu \\
F &= 1.5 \times 9.8 \times 0.5 \\
F &= 7.35\text{ N} \\\\
\bar{T} &= F \times D \\
\bar{T} &= 7.35 \times 3.5 = 25.725\text{ Nm} \\\\
T &= \bar{T} \div 9.8 \\
T &= 25.725 \div 9.8 \\
T &= 2.625\text{ kg}\cdot\text{cm} \\\\
&2.625 \times 1.5 = 3.9375 \div 2 \\
T &= 1.96875
\end{aligned}
$$

---

### Servo 1
$$
\begin{aligned}
m &= 1.02\text{ kg}, \quad r = 2 \\\\
F &= 1.02 \\
\bar{T} &= F \times 2 = 1.2 \times 2 = 2.4\text{ Nm} \\
T &= \bar{T} = 2.4\text{ kg}\cdot\text{cm} \\
&2.4 \times 1.5 = 3.6 \div 2 = 1.8
\end{aligned}
$$

---

### Servo 2
$$
\begin{aligned}
m &= 0.9\text{ kg}, \quad r = 9 \\\\
F &= 0.9 \\
\bar{T} &= F \times 9 = 0.9 \times 9 = 8.1\text{ Nm} \\
T &= \bar{T} = 8.1\text{ kg}\cdot\text{cm} \\
&8.1 \times 1.5 = 12.15 \div 2 = 6.075
\end{aligned}
$$

---

### Servo 3
$$
\begin{aligned}
m &= 0.7\text{ kg}, \quad r = 8 \\\\
F &= 0.7 \\
\bar{T} &= F \times r = 0.7 \times 8 = 5.6\text{ Nm} \\
T &= \bar{T} = 5.6\text{ kg}\cdot\text{cm} \\
&5.6 \times 1.5 = 8.4 \div 2 = 4.2
\end{aligned}
$$

---

### Servo 4
$$
\begin{aligned}
m &= 0.3\text{ kg}, \quad r = 3 \\\\
F &= 0.3 \\
\bar{T} &= F \times 3 = 0.3 \times 3 = 0.9\text{ Nm} \\
T &= \bar{T} = 0.9\text{ kg}\cdot\text{cm} \\
&0.9 \times 1.5 = 1.35 \div 2 = 0.675
\end{aligned}
$$
# Adapter Sizing for $4 \times$ MG995 Servo Motor

## 1. MG995 Servo Specifications

* **Operating Voltage:** $4.8\text{V} - 7.2\text{V}$ (Rated $6\text{V}$)
* **Stall Torque:** $10 - 12\text{ kg}\cdot\text{cm}$ (at $6\text{V}$)
* **Stall Current:** $1.2 - 2.5\text{ A}$ (at $6\text{V}$)
* **No. of Servos:** $4$

---

## 2. Current Requirement Calculation

**Worst case (Stall Condition):**
* Stall Current per servo ($I_s$) = $2.5\text{ A}$ (max)

Total Current for $4$ servos:
$$
\begin{aligned}
I_{\text{total}} &= \text{Number of Servos} \times \text{Stall Current} \\
&= 4 \times 2.5
\end{aligned}
$$

> ### $I_{\text{total}} = 10\text{ A}$

---

## 3. Add Safety Factor

* $\text{Safety Factor} = 1.2 - 1.5$ (Recommended)
* Let's use $\text{Safety Factor} = 1.2$

Required Adapter Current ($I_{\text{adapter}}$):
$$
\begin{aligned}
I_{\text{adapter}} &= I_{\text{total}} \times \text{Safety Factor} \\
&= 10 \times 1.2
\end{aligned}
$$

> ### $I_{\text{adapter}} = 12\text{ A}$

---

## 4. Adapter Power Calculation

* **Adapter Voltage ($V$):** $6\text{V}$ (Recommended)
* **Adapter Current ($I$):** $12\text{ A}$

Power ($P$):
$$
\begin{aligned}
P &= V \times I \\
&= 6 \times 12
\end{aligned}
$$

> ### $P = 72\text{ W}$

---

## 5. Final Adapter Selection

| Parameter | Value |
| :--- | :--- |
| **Output Voltage** | $6\text{V}$ DC |
| **Minimum Current** | $10\text{ A}$ |
| **Recommended Current** | $12\text{ A}$ |
| **Power Rating** | $72\text{ W}$ ($6\text{V} \times 12\text{ A}$) |

### **Selected Adapter:** 6V, 12A DC SMPS Adapter

---

## Summary
* $1 \text{ Servo (MG995)} \approx 1.2 - 2.5\text{ A}$
* $4 \text{ Servos Total} \approx 10\text{ A}$
* $\text{With Safety Factor} \approx 12\text{ A}$
* $\text{Adapter Voltage} = 6\text{V}$

**Use 6V, 12A (72W) DC Adapter**

