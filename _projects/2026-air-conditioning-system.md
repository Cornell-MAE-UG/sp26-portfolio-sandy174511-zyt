---
layout: project
title: Air-Conditioning System
description: Class project
technologies: []
image: 
---
### R-134a Baseline and Conversion to R-1234yf

#### Part A: R-1234yf Operating Pressures

Both saturation temperatures are held fixed (<img src="https://latex.codecogs.com/svg.image?T_e=5^\circ\text{C}" />, <img src="https://latex.codecogs.com/svg.image?T_c=50^\circ\text{C}" />). Values from the R-1234yf saturated-temperature table:

<img src="https://latex.codecogs.com/svg.image?P_1=P_4=P_{sat}(5^\circ\text{C})=3.73\ \text{bar}" />

<img src="https://latex.codecogs.com/svg.image?P_2=P_3=P_{sat}(50^\circ\text{C})=13.02\ \text{bar}" />

Compressor pressure ratio (absolute pressures):

<img src="https://latex.codecogs.com/svg.image?r_p=\frac{P_2}{P_1}=\frac{13.02\ \text{bar}}{3.73\ \text{bar}}=3.49" />

Compared with R-134a (<img src="https://latex.codecogs.com/svg.image?r_p=3.64" />), the R-1234yf pressure ratio is slightly lower.

#### Part B: Thermodynamic States

**State 1** – saturated vapor at 5 °C:

<img src="https://latex.codecogs.com/svg.image?h_1=h_g(5^\circ\text{C})=366.52\ \text{kJ/kg},\quad s_1=1.5987\ \text{kJ/(kg}\cdot\text{K)},\quad v_1=0.0482\ \text{m}^3/\text{kg}" />

**State 3** – saturated liquid at 50 °C:

<img src="https://latex.codecogs.com/svg.image?h_3=h_f(50^\circ\text{C})=269.85\ \text{kJ/kg}" />

**State 4** – isenthalpic expansion, two-phase mixture at 5 °C:

<img src="https://latex.codecogs.com/svg.image?h_4=h_3=h_f+x_4(h_g-h_f)" />

<img src="https://latex.codecogs.com/svg.image?269.85=206.51+x_4(366.52-206.51)\ \Rightarrow\ x_4=0.396" />

**State 2s** – isentropic compression to the condenser pressure:

<img src="https://latex.codecogs.com/svg.image?s_{2s}=s_1=1.5987\ \text{kJ/(kg}\cdot\text{K)},\quad P_{2s}=P_2=13.02\ \text{bar}" />

At 50 °C, <img src="https://latex.codecogs.com/svg.image?s_f=1.2312<s_{2s}<s_g=1.6092\ \text{kJ/(kg}\cdot\text{K)}" />, so state 2s lies inside the saturation dome (saturated mixture). By linear interpolation:

<img src="https://latex.codecogs.com/svg.image?h_{2s}=h_f+(h_g-h_f)\cdot\frac{s_{2s}-s_f}{s_g-s_f}=269.85+(391.98-269.85)\cdot\frac{1.5987-1.2312}{1.6092-1.2312}=388.5875\ \text{kJ/kg}" />

**State 2** – actual compressor discharge:

<img src="https://latex.codecogs.com/svg.image?\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}=0.75\ \Rightarrow\ h_2=h_1+\frac{h_{2s}-h_1}{0.75}=366.52+\frac{388.5875-366.52}{0.75}=395.943\ \text{kJ/kg}" />

### R-1234yf State Table

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|:-----:|:------------|:-----------:|:------:|:---------:|:-----------:|:---------:|
| 1  | Saturated vapor, compressor inlet | 3.73  | 5  | 366.52  | 1.5987 | 0.0482 |
| 2s | Isentropic outlet (saturated mixture) | 13.02 | – | 388.5875 | 1.5987 | – |
| 2  | Actual compressor outlet | 13.02 | – | 395.943 | – | – |
| 3  | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85  | – | – |
| 4  | Expansion-valve outlet (x₄ = 0.396) | 3.73  | 5  | 269.85  | – | – |

#### Part C: R-1234yf System Performance

**1. Refrigeration effect**

<img src="https://latex.codecogs.com/svg.image?q_e=h_1-h_4=366.52-269.85=96.67\ \text{kJ/kg}" />

**2. Required mass flow rate**

<img src="https://latex.codecogs.com/svg.image?\dot{m}=\frac{\dot{Q}_e}{q_e}=\frac{6.5\ \text{kW}}{96.67\ \text{kJ/kg}}=0.06724\ \text{kg/s}" />

**3. Compressor power**

<img src="https://latex.codecogs.com/svg.image?\dot{W}_c=\dot{m}(h_2-h_1)=0.06724\ \text{kg/s}\cdot(395.943-366.52)\ \text{kJ/kg}=1.978\ \text{kW}" />

**4. Cooling COP**

<img src="https://latex.codecogs.com/svg.image?COP_R=\frac{\dot{Q}_e}{\dot{W}_c}=\frac{6.5\ \text{kW}}{1.978\ \text{kW}}=3.285" />

**5. Condenser heat rejection**

<img src="https://latex.codecogs.com/svg.image?\dot{Q}_c=\dot{Q}_e+\dot{W}_c=6.5\ \text{kW}+1.978\ \text{kW}=8.478\ \text{kW}" />

**6. Compressor inlet volumetric flow rate**

<img src="https://latex.codecogs.com/svg.image?\dot{V}_1=\dot{m}v_1=0.06724\ \text{kg/s}\cdot0.0482\ \text{m}^3/\text{kg}=3.24\times10^{-3}\ \text{m}^3/\text{s}=11.667\ \text{m}^3/\text{h}" />

#### Part D: Evaluation of the Conversion

**1. Mass flow rate change**

<img src="https://latex.codecogs.com/svg.image?\frac{0.06724-0.05031}{0.05031}\times100\%=33.65\%\ \text{increase}" />

**2. Compressor inlet volumetric flow change**

<img src="https://latex.codecogs.com/svg.image?\frac{11.667-10.19}{10.19}\times100\%=14.49\%\ \text{increase}" />

**3. Compressor displacement** (same speed and volumetric efficiency):

<img src="https://latex.codecogs.com/svg.image?\frac{V_{d,yf}}{V_{d,134a}}=\frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}=\frac{11.667}{10.19}=1.145" />

The required displacement increases by **14.49 %**.

**4. Compressor power:** <img src="https://latex.codecogs.com/svg.image?1.978-1.79=0.188\ \text{kW}" /> – increases by 0.188 kW.

**5. Cooling COP:** <img src="https://latex.codecogs.com/svg.image?3.63-3.285=0.345" /> – decreases by 0.345.

**6. Condenser heat rejection:** <img src="https://latex.codecogs.com/svg.image?8.478-8.29=0.188\ \text{kW}" /> – increases by 0.188 kW.

**7. Operating pressures:**

- Evaporator pressure increases by <img src="https://latex.codecogs.com/svg.image?3.73-3.626=0.104\ \text{bar}" />
- Condenser pressure decreases by <img src="https://latex.codecogs.com/svg.image?13.189-13.02=0.169\ \text{bar}" />

**8. Why the compressor and expansion valve may need to change:** The pressure difference across the expansion valve changes, and the compressor inlet volumetric flow rate changes. The compressor must handle more volumetric flow (larger displacement), and the expansion valve must be sized for a different pressure drop and a higher mass flow rate, even though cooling capacity and evaporator temperature are unchanged.

## Comparison Table: R-134a vs. R-1234yf

| Quantity | R-134a | R-1234yf | Change |
|:---------|:------:|:--------:|:------:|
| Evaporator pressure (bar abs) | 3.626 | 3.73 | +0.104 |
| Condenser pressure (bar abs) | 13.189 | 13.02 | −0.169 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −32.53 |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65 % |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.943 | +109.72 |
| Compressor power (kW) | 1.79 | 1.978 | +0.188 (+10.5 %) |
| Cooling COP | 3.63 | 3.285 | −0.345 (−9.5 %) |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +0.188 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.667 | +14.49 % |
| Compressor pressure ratio | 3.64 | 3.49 | −0.15 |
