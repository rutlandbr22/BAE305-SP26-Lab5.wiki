Welcome to the BAE305-SP26-Lab5 wiki!
# Laboratory 5 -  Switch and Control: Transistors
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 03/02/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak

# Introduction
The purpose of this laboratory exercise was to investigate the behavior of diodes, LEDs, and bipolar junction transistors (BJTs) when used as switching and current-control devices. The TIP31C transistor was used throughout the experiment to control current flow through an LED and a DC motor under several operating conditions.

## Project Goals:

* Measure voltage drops and current flow in circuits using LEDs and BJTs.

* Compare direct switching versus transistor switching.

* Analyze transistor operation in linear and saturation regions.

* Observe how base current controls collector current and output device behavior (LED brightness and motor speed).

During the lab, multiple circuits were built on a breadboard using resistors, switches, LEDs, a potentiometer, and a motor. Measurements were taken at defined test points and used to calculate voltage drops, current flow, transistor gain, and operating mode.

The results showed that transistor switching allows higher current devices to be controlled using small control currents. The transistor behaved near saturation when fully turned on and operated in an active region when current control was required.

# Methods/Tests
## Equipment Used
* Digital Multimeter (Fluke)
* DC Power Supply (~5V measured)
* TIP31C NPN Transistor
* LED
* DC Motor
* Sliding Switch
* Potentiometer (1kΩ)
* Resistors: 270Ω, 1kΩ, 2.2kΩ
* Breadboard and jumper wires

## Tasks
* Build several simple circuits using semiconductors.
* To learn about the operation of a transistor.

## Circuit Construction

The following circuits were assembled:
1. LED directly controlled by switch.
2. LED controlled by transistor (fixed current).
3. LED controlled by transistor using potentiometer.
4. Motor controlled by transistor using potentiometer.

Voltage measurements were taken relative to ground (T4) according to lab instructions. Currents were calculated using Ohm’s Law:

<img width="102" height="67" alt="Screenshot 2026-03-02 192220" src="https://github.com/user-attachments/assets/d62df068-9399-4a08-afd9-0ee92f34e69e" />


## Procedures
**Part 1-LED Driving Circuits**
1. Measure the resistor values for the resistors you will use in your circuits.
2. Build the circuit in Figure 3 and measure the voltages at each test point. Complete Table 3. Use the voltage values to calculate the current through R1 using Ohm’s Law.
* a. Do not use the voltage drop across the LED in Ohm’s Law. You must use a component with a known resistance to calculate current.
> * Table 1: Real values of the resistors
<img width="195" height="60" alt="Screenshot 2026-03-02 183841" src="https://github.com/user-attachments/assets/4afc66fa-8914-4aa2-861f-c6d1f9c48a3f" />

* b. Measure the voltages at each point with respect to ground (T4). To make sure you don’t include any small voltage drops, attach your black (COMMON) multimeter probe at a point closest to the switch terminal.

> * Figure 3: An LED directly connected to a switch
<img width="206" height="243" alt="Screenshot 2026-03-02 184110" src="https://github.com/user-attachments/assets/def304e3-ab05-4f43-ae3e-4d7e0b09005a" />

> * Table 2: Voltage with respect to ground
<img width="258" height="60" alt="Screenshot 2026-03-02 184443" src="https://github.com/user-attachments/assets/994c50d8-bcca-4410-97de-cb0fe8a6862d" />

* c. Calculate the Voltage Across Values from the measured voltages with respect to ground.
* d. T1 should be 5V but will likely deviate slightly because of small voltage drops. Just make sure to measure as close to the resistor terminal as possible and record the value for use in calculations.

> * Table 3: Measurements in a Circuit with an LED directly connected to a switch
<img width="250" height="107" alt="Screenshot 2026-03-02 175907" src="https://github.com/user-attachments/assets/bc2a5e08-65df-4051-91b3-2c7e5769eded" />

3. Build the circuit in Figure 4 and measure the voltages at each test point. Connect point T7 to the 5VDC output and T1 to the main output. Complete Table 4. Use the voltage values to calculate the currents through the various resistors

> * Figure 4: LED driven by a transistor with a fiixed current
<img width="256" height="285" alt="Screenshot 2026-03-02 184916" src="https://github.com/user-attachments/assets/31ce6472-9642-4ecb-93fd-bbfa7db1d9e4" />

* a. Do not use the voltage drop across the LED or the transistor in Ohm’s Law. You must use a component with a known resistance to calculate current.
* b. Measure the voltages at each point with respect to ground (T4). 
* c. Calculate the Voltage Across Values from the measured voltages with respect to ground. 
* d. T1 and T7 should be 5V but will likely deviate slightly because of small voltage drops. 

> * Table 4: Measurements on a circuit with an LED Connected Through a Transistor
<img width="300" height="155" alt="Screenshot 2026-03-02 175939" src="https://github.com/user-attachments/assets/4f5714c6-cec6-41d9-8965-b70da6b18357" />

* e. What is the voltage drop (VCE) across the transistor (Q1) when the LED is on?
Discussion Question 2: The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?


4. Build the circuit shown in Figure 5 and measure the voltages at each test point. Complete Table 4. Use the voltage values to calculate the currents through various components. 

> * Figure 5: Controlling LED Current Using a Transistor
<img width="256" height="285" alt="Screenshot 2026-03-02 184916" src="https://github.com/user-attachments/assets/7ebc9fe3-02c0-4972-860c-f72b28c661cb" />

* a. Take the Dim LED measurements at the lowest voltage level (T6) from the 1k Potentiometer (R3) at which the LED is just barely visible. Take the Bright LED measurements at the lowest voltage level at which the LED has just reached its full brightness. 
* b. LED Brightness is determined by current. Hook a multimeter up to T2. If the voltage at T2 is not changing, the brightness is not changing. This can help you identify the minimum and maximum brightness points.
* c. Use the potentiometer to change the voltage at T6. Pick 2 different values (between the voltages recorded for the Bright LED and Dim LED levels) to record the measurements from Table 4. You may share multimeters with other groups to complete the measurements faster.
* d. Remember to calculate the Voltage Across Values from the measured voltages with respect to ground. 
* e. In your lab report, create 4 graphs (I-V curve-like) showing IB, IC, Gain, and VCE vs. VT6 (Voltage at T6)

> * Table 5: Controlling LED Current using a Transistor
<img width="503" height="153" alt="Screenshot 2026-03-02 181421" src="https://github.com/user-attachments/assets/face6a85-aa01-4c8b-9c70-d4f72cf3056b" />

**Part 2-Motor Driving Circuit**
5. Build the circuit shown in Figure 6 (remember to switch R1) and measure the voltages at each test point. Complete Table 5. Use the voltage values to calculate the currents through various components.
* a. Take the Slow Motor measurements at the lowest voltage level (T6) from the 1k Potentiometer (R3) at which the motor is just barely starting to move. Take the Fast Motor measurements at the lowest voltage level at which the motor appears to just reach its full speed.

> * Figure 6: Controlling Motor Current and Speed using a Transistor
<img width="292" height="240" alt="Screenshot 2026-03-02 190401" src="https://github.com/user-attachments/assets/0789baa5-510d-4500-94e4-1d1fe15eb876" />

* b. The motor’s speed is related to the current. Hook a multimeter up to T2. If the voltage at T2 is not changing, the speed is not changing. This can help you identify the minimum and maximum speed points.

> * Table 6: Controlling Motor Current and Speed using a Transistor
<img width="807" height="247" alt="Screenshot 2026-03-02 190611" src="https://github.com/user-attachments/assets/dfcadab8-d8df-4a19-a337-7a41d517b281" />

* c. Use the potentiometer to change the voltage at T6. Pick 2 different values (between the voltages recorded for the Slow Motor and Fast Motor levels) to record the measurements from Table 5. You may share multimeters with another group to complete the measurements.
* d. Remember to calculate the Voltage Across Values from the measured voltages with respect to ground. 
* e. In your lab report, create 4 graphs (I-V curve-like) showing IB, IC, Gain, and VCE vs. VT6 (Voltage at T6).

Discussion Question 3: What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED?
Discussion Question 4: How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch can handle up to 200mA and 30V, could it support the motor directly or would the transistor switch be required?

# Results & Discussion

## Results 

### Graphs

## Part 4:
> * Graph 1: IC vs. V
<img width="457" height="282" alt="Screenshot 2026-03-02 193854" src="https://github.com/user-attachments/assets/83ab9677-70f4-4583-afa4-0a62dab760eb" />

> * Graph 2: IB vs. V
<img width="462" height="278" alt="Screenshot 2026-03-02 193933" src="https://github.com/user-attachments/assets/cda4f2f9-ccc4-4353-b092-5c0ac19335df" />

> * Graph 3: VCE vs. T6
<img width="462" height="282" alt="Screenshot 2026-03-02 194001" src="https://github.com/user-attachments/assets/4e52e5bb-7791-4e30-89a3-6140a327f7da" />

> * Graph 4: Current Gain vs. Voltage
<img width="476" height="277" alt="Screenshot 2026-03-02 194023" src="https://github.com/user-attachments/assets/dcdfcdaf-bb89-46c5-9afa-ef63bc6d6f70" />

## Part 5:
> * Graph 5: IC vs. V
<img width="460" height="277" alt="Screenshot 2026-03-02 194358" src="https://github.com/user-attachments/assets/d1a76711-9746-486a-a874-050e4c1ca465" />

> * Graph 6: IB vs. V
<img width="457" height="283" alt="Screenshot 2026-03-02 194505" src="https://github.com/user-attachments/assets/11bd0c38-1239-4d73-923a-78270809b7ff" />

> * Graph 7: VCE vs. T6
<img width="462" height="278" alt="Screenshot 2026-03-02 194528" src="https://github.com/user-attachments/assets/3499a8ea-4b4c-46e2-a64c-06fe7d9344df" />

> * Graph 8: Current Gain vs. Voltage
<img width="458" height="277" alt="Screenshot 2026-03-02 194546" src="https://github.com/user-attachments/assets/50bfd527-8cdd-4426-845f-f44799333b16" />


## Discussion
**Part 1-LED Driving Circuits**
* Discussion Question 1 (Part 1 – Circuit 1 vs Circuit 2) 
> * How does the current through the LED compare between circuits 1 and 2?

The current through the LED was approximately the same in both circuits. In Circuit 1 (direct switch control), the LED current was calculated to be about 18.6 mA, while in Circuit 2 (transistor-controlled), the LED collector current was also approximately 18.6 mA. This indicates that when the transistor is operating in saturation, it behaves similarly to a closed mechanical switch with very low resistance. The transistor allows the same current to flow through the LED while requiring only a small base current for control.

* Discussion Question 2 (Part 1 – Transistor Saturation)
> * How does your measured VCE compare to the datasheet value? Do you think the transistor is operating in saturation?

The measured collector-emitter voltage drop was:

𝑉(CE) ≈ 0.015V

According to the TIP31C datasheet, the maximum saturation voltage is approximately 1.2 V. The measured value is significantly lower than this maximum rating. This confirms that the transistor is operating in the saturation region when the LED is on. In saturation, the transistor behaves like a closed switch with minimal voltage drop across the collector-emitter terminals.

**Part 2 – Motor Driving Circuit**
* Discussion Question 3 (Part 2 – Motor Fast Setting)
> * What is the voltage drop (VCE) across the transistor when the motor is in the Fast setting? How does this compare with the LED circuit?

When the motor is operating at the fast setting, the transistor’s collector-emitter voltage drop (VCE) remains relatively small, indicating that the transistor is still operating near saturation. However, the voltage drop is typically slightly larger than in the LED circuit because the motor draws a much higher current, causing increased internal voltage loss within the transistor. Compared to the LED circuit, the transistor experiences greater electrical stress due to the higher load current required by the motor.

* Discussion Question 4 (Part 2 – Motor Current vs LED Current)
> * How much current is going through the motor in the Fast setting? How does this compare to the LED circuit? Could the switch support the motor directly?

The motor current in the fast setting is significantly higher than the LED current used in Part 1. While the LED circuit operated around 18–20 mA, the motor requires substantially more current to operate at full speed. Since the switch is rated for a maximum of 200 mA at 30 V, directly powering the motor through the switch may exceed the switch’s safe operating limits, especially during startup when motor current spikes occur. Therefore, the transistor switch is required to safely handle the higher current while allowing the low-current switch to control the circuit.

# Conclusion
This laboratory exercise reinforced the practical use of BJTs as switching devices and current controllers. The TIP31C transistor successfully controlled both LED brightness and motor speed by varying base current. Measurements confirmed expected transistor behavior in active and saturation regions, with VCE decreasing significantly when fully turned on.

From an engineering perspective, this lab demonstrated how small control signals can regulate larger power devices, which is fundamental in embedded systems, automation, and biosystems process control applications.
