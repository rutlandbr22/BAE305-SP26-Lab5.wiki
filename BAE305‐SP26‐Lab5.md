# BAE305-SP26-Lab3 

# Basic Circuits

Submitted: February 16, 2026

Tom Beresnyak and Brandon Rutland

## Introduction

The purpose of this lab was to develop basic circuit construction and measurement skills by building and testing DC resistor networks. A soldered series circuit and a breadboard parallel/series circuit were constructed and measured using a digital multimeter and DC power supply. Voltage and current measurements were collected to experimentally verify Ohm’s Law, Kirchhoff’s Voltage Law (KVL), and Kirchhoff’s Current Law (KCL).

Additional measurements were performed to determine Thevenin and Norton equivalent values and compare calculated results with measured data. The lab emphasized proper meter usage, resistor verification, and safe soldering techniques while reinforcing fundamental circuit analysis principles.

## Methods/Tests

Resistor values were first verified using a digital multimeter before circuit construction. A series circuit was soldered onto a protoboard using the specified resistor values and connected to a regulated DC power supply. Voltage drops across each resistor and total circuit current were measured using proper DMM settings and lead placement.

A second circuit consisting of series-parallel resistor branches was built on a solderless breadboard. Supply voltage was verified to be within tolerance before measurements were taken. Currents through each branch and voltages across each resistor were measured and recorded. The load resistor was then removed to measure open-circuit voltage, short-circuit current, and equivalent resistance for Thevenin/Norton analysis using the procedures defined in the lab manual.

Schematics and circuit drawings were used to guide construction and measurement points.

### Schematics:

> * Diagram 1

<img width="282" height="292" alt="Screenshot 2026-02-16 212511" src="https://github.com/user-attachments/assets/ebfb5fa8-0b58-41d4-ac0c-4208a77d2589" />

>* Diagram 2

<img width="563" height="262" alt="Screenshot 2026-02-16 212602" src="https://github.com/user-attachments/assets/b2202421-43bf-4a77-89c0-c7dd5d49da6b" />

>* Diagram 3

<img width="447" height="291" alt="Screenshot 2026-02-16 212638" src="https://github.com/user-attachments/assets/07be2dd4-9f59-4faf-88c1-bf199673cee6" />

## Results

Measured resistor values, circuit currents, and voltage drops were recorded in tables and compared with calculated values derived from Ohm’s Law and circuit analysis. Separate tables were completed for:

* Verified resistor values

* Series circuit voltage and current measurements

* Parallel/series circuit branch currents

* Voltage comparisons (measured vs calculated)

* Thevenin and Norton equivalent values

Measured and calculated values were then used for KVL, KCL, and power balance verification.

### Data Tables:

>* Table 1: 

<img width="776" height="572" alt="Screenshot 2026-02-16 214847" src="https://github.com/user-attachments/assets/2ed12e69-2efc-4c29-9ac4-d0f15ab4c2bc" />

## Discussion

### Discussion Question 1: KCL

* Are the measured currents in agreement with Kirchhoff’s Current Law? 

The measured currents satisfied Kirchhoff’s Current Law within the expected measurement tolerance. The sum of currents leaving the node was approximately equal to the entering current. Small differences are attributed to meter precision limits and resistor tolerance.

Equation:

<img width="175" height="30" alt="Screenshot 2026-02-16 220122" src="https://github.com/user-attachments/assets/0f1d782a-5296-4120-b3f1-51636a86e11e" /> 

### Discussion Question 2: KVL

* Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law? 

Measured voltage drops were consistent with calculated values using Ohm’s Law and agreed with Kirchhoff’s Voltage Law. The algebraic sum of voltage drops across the loop matched the measured supply voltage within normal experimental error.

Equation: 

<img width="392" height="42" alt="Screenshot 2026-02-16 220158" src="https://github.com/user-attachments/assets/9b971eca-eef5-4046-80b2-76571e60d7f4" />

### Discussion Question 3: Power

* Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated? 

The calculated total resistor power dissipation was close to the measured source power but not exactly equal. The difference is reasonably explained by resistor tolerance, meter rounding, and small wiring/contact losses. The values are close enough to support conservation of power in the circuit.

### Discussion Question 4: Thevenin/Norton

* Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values? 

Calculated Thevenin resistance, open-circuit voltage, and Norton current closely matched the measured values. The small deviations fall within expected component and measurement tolerances, confirming the validity of Thevenin and Norton equivalent circuit theory for the tested network.

Equations: 

<img width="406" height="52" alt="Screenshot 2026-02-16 220226" src="https://github.com/user-attachments/assets/b0fa1ece-2b76-446c-8ef1-4b9788449771" />

<img width="336" height="42" alt="Screenshot 2026-02-16 220416" src="https://github.com/user-attachments/assets/543c817a-69f0-4d39-816d-46a130cf42ff" />

<img width="582" height="48" alt="Screenshot 2026-02-16 220601" src="https://github.com/user-attachments/assets/0a1f8d8e-867b-44bb-bb2c-3dbe4fbe5058" />

## Conclusion 

This lab reinforced practical DC circuit measurement and construction skills while experimentally verifying core circuit laws. Measured values for voltage, current, and equivalent parameters closely matched analytical calculations, supporting the validity of KVL, KCL, and Thevenin/Norton theorems. The exercise also strengthened proper DMM usage, resistor verification, and safe soldering techniques. Overall, the results demonstrated expected circuit behavior within normal component and instrument tolerance ranges.



