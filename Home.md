#  Lab 3 - For Good Measure: Basic Circuits  
### Lab Members: Katelyn Grider 
### Submission: 2/23/26
***

## Introduction:
The purpose of this lab was to analyze basic DC circuits and verify Kirchhoff's Voltage Law (KVL), Kirchhoff's Current Law (KCL), Thevenin's theorem, and Norton's theorem. A soldered series circuit and a prototype parallel circuit were constructed and tested using a Digital Multimeter (DMM) and DC power supply. 

Measured voltage and current were compared with theoretical values calculated using Ohm's Law and circuit analysis. The results showed strong agreement between theoretical and experimental values, confirming the validity of KVL, KCL, and Thevenin/Norton equivalents within normal experimental error. 
## Methods/Tests 
**Equipment Used**
* Digital Multimeter (DMM)
* DC Power Supply
* Soldering station
* Solder protoboard 
* Breadboard 
* Resistors (measured prior to use) 

**Procedure Summary**
1. Verified resistor values using DMM
2. Built a soldered series circuit (Vin = 10V)
3. Measured voltage drops and current
4. Built a parallel circuit (Vin = 12V)
5. Measured branch currents and voltages
6. Removed load resistor to determine the Thevenin equivalent 
7. Measured:
 * Open-circuit voltage (VTH)
 * Short-circuit current (IN)
 * Equicalnet resistance (RTH)

## Results 

**Verified Resistor Values**
| Value | Measured |
|---|---|
| 1kΩ | 998Ω |
| 2.2kΩ | 2.18kΩ |
| 5.1kΩ | 5.05kΩ |
| 4.7kΩ | 4.82kΩ |
| 6.8kΩ | 6.73kΩ |
| 15kΩ | 1 4.92kΩ |
| 22kΩ | 218kΩ |

**Series Circuit (10V)**

Measured current: 1.22mA

Voltage drops:

| Resistor | Voltage Drop | Current |
|---|---|---|
| 1kΩ | 6.127V | 1.22mA |
| 2.2kΩ | 2.641V | 1.22mA |
| 5.1kΩ | 1.202V | 1.22mA |

Sum of Drops:

(6.127+2.641+1.202)V = 9.97V 

Power Supply = 9.96V 

*This confirms KVL 

**Parallel Circuit Currents**


| Current | Measured |
|---|---|
| I1 | 1.73mA |
| I23 | 0.16mA |
| I4 | -15.3μA |
| I5 | -1.54mA |
>* Negative signs are an indication of reversed DMM leads when taking measurements

*KCL is verified: Sum of entering currents ≈ sum leaving currents 

**Thevenin-Norton Equivalent**
| Variable | Measured | Calculated |
|---|---|---|
| VTH | 9.5V | 9.5V|
| IN | 2.41mA | 2.37mA |
| RTH | 4.011kΩ | 3.94kΩ |

* Agreement within ~2% 


## Discussion: 

**Question 1: KCL**

The algebraic sum of the currents at the node was approximately zero. Minor differences are due to resistor tolerance, DMM precision, and rounding error. Therefore, KCL is verified. 

**Question 2: KVL**

Measured and calculated voltage drops were in close agreement. The total voltage drop equaled the source voltage within measurement error, confirming KVL. 

**Question 3: Power Comparison**

Power supplied: 

$$
\eqalign{
P=VI
}
$$

$$
\eqalign{
P=11.92V × 1.73mA ≈ 0.0206 W
}
$$

The total resistor power (sum of I^2R) closely matched the supplied power. Small differences are due to measurement uncertainty. 

**Question 4: Thevenin & Norton**

Calculated and measured values of VTH, IN, and RTH agreed within ~ 2%. This experimentally confirms Thevenin's and Norton's theorems. 

## Conclusion: 

This laboratory exercise successfully verified Kirchhoff's Voltage Law and Kirchhoff's Current Law by directly measuring voltages and currents in series and parallel circuits. The experimental data closely matched the calculated theoretical values. 

Additionally, Thevenin's and Norton's theorems were validated by measuring the open-circuit voltage, short-circuit current, and equivalent resistance of the circuit. Minor discrepancies were attributed to resistor tolerance and instrument precision. Overall, the lab demonstrated that practical circuit behavior closely follows theoretical predictions. 