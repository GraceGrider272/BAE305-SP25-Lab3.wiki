#  Lab 3 - For Good Measure: Basic Circuits  
### Lab Members: Katelyn Grider 
### Submission: 2/23/26
***

## Introduction:

The purpose of this laboratory exercise was to develop proper soldering skills and to analyze DC circuits in order to verify Kirchhoff's Voltage Law (KVL), Kirchhoff's Current Law (KCL), and Thevenin's and Norton's theorems. A soldered series circuit and a prototype series-parallel circuit were constructed and tested using a Digital Multimeter (DMM) and DC power supply. 

Measured voltage and current were compared with theoretical values calculated using Ohm's Law and circuit analysis techniques. The experimental results showed close agreement with theory, confirming the validity of KVL, KCL, and Thevenin/Norton equivalents within expected experimental error. 

## Methods/Tests 

### Equipment Used
* Digital Multimeter (DMM)
* DC Power Supply
* Soldering station
* Solder protoboard 
* Breadboard 
* Resistors (measured before use) 

### Procedure
**Objective 1 - Soldered Series Circuit**

Resistor values were first verified using the DMM. A series circuit was then constructed on a solder protoboard using proper soldering technique. The soldering iron was allowed to reach operating temperature before use. Each component lead and pad were heated simultaneously before solder was applied, forming reliable joints. 

The completed circuit was powered with V_(in) = 10V. Voltage drops across each resistor, and the circuit current was measured using the DMM. 

**Objective 2 - Series-Parallel Circuit Analysis**

A series-parallel circuit was constructed on a breadboard with V_(in) = 12V. Resistor values were verified prior to installation. 

![2 1 with DC](https://github.com/user-attachments/assets/f9829768-8c08-4782-9ef6-5305fbcf5e6f)
> Set up of the circuit wired to the DC power supply

* Part 2.1: Verification of KCL - currents through each branch were measured using the DMM in current mode. Care was taken to verify meter setting and lead placement before each measurement. 

* Part 2.2: Verification of KVL - Voltages across each resistor were measured using the DMM. Expected voltage drops were calculated using Ohm's Law and the measured currents. 

![2 2 DMM ](https://github.com/user-attachments/assets/a4903b7b-8ee1-4371-b1d0-258ccccde2c4)
>Set up of DMM measurement of current 

* Part 2.3: Thevenin and Norton Equivalent - The load resistor R_5 was removed. The open-circuit voltage across the load terminals was measured to obtain V_(TH). The terminals were then shorted through the DMM (current mode) to measure the Norton current I_N. Finally, the power supply was removed, and the equivalent resistance seen at the load terminals was measured using the ohmeter function to obtain R_(TH). 

## Results 

### Objective 1 - Series Circuit (Soldered)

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
> Table 1

**Measured Voltage and Current**

| Component | Voltage Drop | Current |
|---|---|---|
| 1kΩ | 6.127V | 1.22mA |
| 2.2kΩ | 2.641V | 1.22mA |
| 5.1kΩ | 1.202V | 1.22mA |
| Source | 9.96V | 1.22mA |
> Table 2

$$
\eqalign{
Sum-of-Voltage-drop = (6.127+2.641+1.202)V = 9.97V
}
$$

### Objective 2 - Parallel Circuit

**Part 2.1 - Measured Currents (KCL)**

| Current | Measured |
|---|---|
| I_1 | 1.73mA |
| I_(23) | 0.16mA |
| I_4 | -15.3μA |
| I_5 | -1.54mA |
> Table 3
>* Negative signs are an indication of reversed DMM leads when taking measurements

**Part 2.2 - Voltage Comparison (KVL)**

| Voltage | Measured Magnitude | Equation | Calculated Voltages |
|---|---|---|---|
| V_1 | 8.5V |1.73mA(4.82kΩ) | 8.338V |
| V_2 | 3.35V | 0.16mA(21.65kΩ) | 3.464V |
| V_3 | 3.35V | 15.3μA(220kΩ) | 3.366V |
| V_4 | 3.35V | 1.54mA(2.2kΩ) | 3.388V |
> Table 4
 
**Part 2.3 - Thevenin-Norton Equivalent**

| Variable | Measured | Calculated |
|---|---|---|
| V_(TH) | 9.5V | 9.5V|
| I_N | 2.41mA | 2.37mA |
| R_(TH) | 4.011kΩ | 3.94kΩ |
> Table 5

![VTH](https://github.com/user-attachments/assets/7eaf7274-86d8-4fd7-8f46-9524634db803)
> Measurement taken of V_(TH) with DMM 

![Rth+Rn](https://github.com/user-attachments/assets/8a83618b-b0a4-4ebf-99b5-167c5bfb06fc)
> Measurement taken of R_(TH)/R_N with DMM 

## Discussion 

### Objective 1 - Soldering Performance 

The soldering exercise successfully demonstrated proper soldering technique. The solder joints formed on the protoboard were smooth and shiny, indicating adequate heating and proper wetting of both the component leads and copper pads. The completed series circuit functioned correctly on the first power-up, confirming good electrical continuity. Thus, the exercise reinforced the importance of heating both the pad and the lead simultaneously to avoid cold joints and of applying an appropriate amount of solder. 

![IMG_9578](https://github.com/user-attachments/assets/b9a99731-3ca0-48c1-80d3-09019815a11f)
> Image of completed soldered circuit 

### Objective 2 - Parallel 

**Discussion Question 1 - Verification of KCL**

Kirchhoff's Current Law states that the algebraic sum of the currents entering and leaving a node is zero. From Table 3: 

* I_1 = 1.73mA
* I_(23) = 0.16mA
* I_4 = -15.3μA
* I_5 = -1.54mA

The negative signs indicate the meter leads were reversed, meaning those currents flow in the opposite direction of the assumed direction. When accounting for current directions, the total current entering the node approximately equals the total current leaving the node within experimental error. Small discrepancies are attributed to resistor tolerances, Dmm acuracy limits, and rounding. Therefore, the measured currents are in agreement with Kirchhoff's Current Law. 

![2 1 circuit ](https://github.com/user-attachments/assets/f6c57a20-2ea9-45a6-a574-9c30151c9531)
> Example setup of DMM readings of current measurements 

**Discussion Question 2 - Verification of KVL**

Kirchhoff's Voltage Law states that the algebraic sum of voltages around a closed loop must equal zero. The measured and calculated voltages in Table 4 show close agreement: 

* Differences were generally within a few percent. 
* The sum of voltage drops closely matched the source voltage.

These small deviations are consistent with component tolerances and measurement uncertainty. Therefore, the results agree with Kirchhoff's Voltage Law. 

**Discussion Question 3 - Power Comparison**

The power delivered by the source was calculated using:

$$
\eqalign{
P_(source) = VI 
}
$$

Using measured values:

$$
\eqalign{
P_(source) = (11.92V)(1.73mA) ≈ 0.0206 W 
}
$$

The power dissipated in each resistor was calculated using P = I^2R. The sum of the resistor powers was approximately equal to the power supplied by the source. Minor differences are attributed to measurement uncertainty and resistor tolerance. This confirms the conservation of energy in the circuit. 

**Discussion Question 4 - Thevenin and Norton Comparison**

The measured values were (Table 5):

* V_(TH)=9.5V
* I_N=2.41mA
* R_(TH)=4.011kΩ

The calculated values were:

* R_(TH)=3.94kΩ
* I_N=2.37mA

The percent differences were approximately 1-2%, which is well within the expected experimental tolerance. These confirm that the original network can be accurately represented by its Thevenin and Norton equivalents. Any small discrepancies are due to resistor tolerances, meter precision, and contact resistance. 

## Conclusion 

This laboratory successfully demonstrated proper soldering technique by constructing a functional series circuit. Measurements from series and parallel circuits verified Kirchhoff's Voltage Law and Kirchhoff's Current Law within expected experimental error. 

Additionally, Thevenin's and Norton's equivalent circuits were experimentally determined and closely matched calculated values. Overall, the lab confirmed that practical circuit measurements align with theoretical circuit analysis. 