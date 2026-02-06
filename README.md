# Transformer Differential Protection | MATLAB/Simulink

##  Overview
This project implements a **transformer differential protection scheme** using **MATLAB/Simulink** to detect and isolate **internal faults**. The relay compares primary and secondary currents and issues a trip command when the differential current exceeds a preset threshold.

---

##  Protection Logic
- Measure three-phase currents on both sides of the transformer  
- Compute RMS currents  
- Refer secondary current to primary side  
- Calculate differential current  
- Trigger relay and trip breakers for internal faults  

---

##  Tools Used
- MATLAB  
- Simulink  
- Simscape Electrical  

---

##  Key Observations
- Stable operation under normal conditions  
- Fast and selective fault detection  
- Clear isolation of transformer during internal faults  

---

##  Run Instructions
1. Open the `.slx` model in MATLAB  
2. Run the simulation  
3. Observe current waveforms and relay trip signal  

---

##  Author
**Sanmith G S**  
- M.Tech – Smart Electric Grid , NIT Warangal
- B.E - Electrical Electronics , BMS College Of Engineering

---

##  Keywords
Transformer Protection, Differential Relay, MATLAB Simulink, Power System Protection
