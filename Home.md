Welcome to the BAE305-SP26-Lab5 wiki!
# Laboratory 5 -  Switch and Control: Transistors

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

## Procedures
**Part 1-LED Driving Circuits**
1. Measure the resistor values for the resistors you will use in your circuits.
2. Build the circuit in Figure 3 and measure the voltages at each test point. Complete Table 3. Use the voltage values to calculate the current through R1 using Ohm’s Law.
* a. Do not use the voltage drop across the LED in Ohm’s Law. You must use a component with a known resistance to calculate current.
> * Table 1:
<img width="195" height="60" alt="Screenshot 2026-03-02 183841" src="https://github.com/user-attachments/assets/4afc66fa-8914-4aa2-861f-c6d1f9c48a3f" />

* b. Measure the voltages at each point with respect to ground (T4). To make sure you don’t include any small voltage drops, attach your black (COMMON) multimeter probe at a point closest to the switch terminal.

> * Figure 3:
<img width="206" height="243" alt="Screenshot 2026-03-02 184110" src="https://github.com/user-attachments/assets/def304e3-ab05-4f43-ae3e-4d7e0b09005a" />

> * Table 2:
<img width="258" height="60" alt="Screenshot 2026-03-02 184443" src="https://github.com/user-attachments/assets/994c50d8-bcca-4410-97de-cb0fe8a6862d" />

* c. Calculate the Voltage Across Values from the measured voltages with respect to ground.
* d. T1 should be 5V but will likely deviate slightly because of small voltage drops. Just make sure to measure as close to the resistor terminal as possible and record the value for use in calculations.

> * Table 3: 
<img width="250" height="107" alt="Screenshot 2026-03-02 175907" src="https://github.com/user-attachments/assets/bc2a5e08-65df-4051-91b3-2c7e5769eded" />

3. Build the circuit in Figure 4 and measure the voltages at each test point. Connect point T7 to the 5VDC output and T1 to the main output. Complete Table 3. Use the voltage values to calculate the currents through the various resistors

> * Figure 4:
<img width="256" height="285" alt="Screenshot 2026-03-02 184916" src="https://github.com/user-attachments/assets/31ce6472-9642-4ecb-93fd-bbfa7db1d9e4" />

a. Do not use the voltage drop across the LED or the transistor in Ohm’s Law. You must use a component with a known resistance to calculate current.
b. Measure the voltages at each point with respect to ground (T4). 
c. Calculate the Voltage Across Values from the measured voltages with respect to ground. 
d. T1 and T7 should be 5V but will likely deviate slightly because of small voltage drops. 

> * Table 4: 




4. Answer the following questions:
* What is the program doing?
* What are the major sections of this program and their purpose?
5. Connect a 330 Ohm resistor and LED in series to pin 13 on your RedBoard.
<img width="325" height="400" alt="image" src="https://github.com/user-attachments/assets/d426d1ef-fb06-4bcd-ac95-4d06c5b5e74e" />

>Image 1: First Circuit built.


>* Don't forget to connect the circuit to ground.

**Part 2 - Controlling an LED with a Potentiometer**
1. Open the sample program "Analog Read Serial" and run it on the Arduino.
>* GO to Examples -> Basics -> AnalogReadSerial.
2. Keep the previous circuit together. Connect the potentiometer to power (5V and Ground). Insert the variable resistance pin into the A0 on your RedBoard.
* The program should be operating using the "serial monitor" with the Baud Rate at 9600bps.
>* To find the serial monitor, go to Tools -> Serial Monitor.
3. Include the code to control the LED and set the Blinking time to the value that is read from the potentiometer.
<img width="1018" height="465" alt="image" src="https://github.com/user-attachments/assets/00ac680c-25a0-4f95-9528-481dfcb77345" />

> Code 2: The _Blink_ code and _AnalogReadSerial_ example edited together read values from the potentiometer.

**Part 3 - Controlling an LED with a Photoresistor**
1. Use the program from **Part 2**, replacing the photoresistor with a 10k Ohms resistor.
* 5V pin to photoresistor
* Ground to the resistor
* A0 to the node between them
>* Analog input should be connected between the photodetector and the resistor.
2. Test different objects that will block light from the photoresistor.
>* What are the minimum and maximum analog values that are detected in this circuit?
3. Use the following code with an "if else statement" to turn on the LED only when the photoresistor senses a low brightness. (should work as an automatic nightlight)
<img width="550" height="637" alt="image" src="https://github.com/user-attachments/assets/73929358-b9a4-4e46-864c-6ad9dc26f347" />

> Code 3: _if else statement_ used to turn the light on and off depending on the light level

**Part 4 - LED dimmer using PWM**
1. Using the circuit from **Part 2**, change the LED pin to one that is PWM capable.
2. Reading the voltage from the potentiometer, map the voltage values.
* Change the mapped values from 0 to 1023, to display values between o to 255 using the function _map(value, fromLow, fromHigh, toLow, toHigh)_.
*Write these values out using _analogWrite(pin, mappedvalue)_.
<img width="772" height="442" alt="image" src="https://github.com/user-attachments/assets/602fe13d-2ac9-46b4-b523-302e355f0682" />

> Code 4: Using the _map_ and _analogWrite_ functions within the code.

# Results & Discussion
**Part 1 - Blinking an LED**
* The _Blink_ program causes a blue light on the RedBoard to blink every second. Within the program, there are three major sections. The Initialization, Setup, and Loop. For this program, the initialization does not do anything. The setup sets up the basics for the program to run, mainly making the digital pin "LED_BUILTIN" on the board an output, which will be the blinking light. Finally, the loop runs over and over again after the setup has been completed. In this program, it is told to turn the LED on (to high), wait one second, turn it off (to low), wait one second, and then repeat.
*Discussion Question 1: Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions)
until the LED just stops blinking—that is, until the light is still blinking but appears to stay constantly.
> The value of the delay is now about 10-11 ms. This is 1/100 of what it was originally (1000ms). The delay must be this low so that the LED light looks as if it is constantly on; this is called persistence of vision. A professional field this principle plays a great role in is motion pictures or films. This is because the eye has a rendering of images at 1/16th of a second. Being about this threshold causes the LED to appear as if it is blinking. However, being below it makes the LED appear as if it is constantly on. By exploiting this princiciple the eyes and brain are tricked into thinking a string of pictures is one fluid, continuous motion rather than a rapid succession of still images.

**Part 2 - Controlling an LED with a Potentiometer**
*Discussion Question 2: What is the difference between an analog and a digital signal? List a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states that can be conveyed by a digital signal? What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the blinking time?
> A. An analog signal can be continuous and can take a value anywhere between the max and minimum range that the circuit/device is set to. A digital signal is discrete and step-based, usually being binary with LOW(0) and HIGH(1). 

> B. A few real world exampled of analog signals are temperature sensors, microphones, and older radio signals. Two states that can be conveyed by a digital signal are the binary values for LOW(0) and HIGH(1). 

> C. As we change the potentiometer, the Serial Monitor Refresh Rate would change based on the loop in the circuit. Turning the potentiometer to the left would turn up the refresh rate, while turning it to the right would decrease the refresh rate. 

**Part 3 - Controlling an LED with a Photoresistor**
*Discussion Question 3: Does the LED turn on immediately after blocking the light? What about when you remove the object
blocking the light, does the LED turn off immediately? Why?
> The LED does turn on immediately after blocking the light. When the object is removed from blocking the light, the LED turns off immediately. This happens because the threshold set for turning the LED off and back on is set to the values that the photoresistor is reading. When the value crosses a certain number (up or down) the LED is allowed to change from its initial signal, allowing for the light to turn on and off given the photoresistors environment. 

**Part 4 - LED Dimmer using PWM**
*Discussion Question 4: Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED
brightness when you turn the knob of the potentiometer.
> When the brightness of the LED goes up, the duty cycle increases ON-time percentage due to the inputs on the PWM controller. The ON-time decreases due to the power applied to the circuit. 


# Conclusion
This laboratory exercise reinforced the practical use of BJTs as switching devices and current controllers. The TIP31C transistor successfully controlled both LED brightness and motor speed by varying base current. Measurements confirmed expected transistor behavior in active and saturation regions, with VCE decreasing significantly when fully turned on.

From an engineering perspective, this lab demonstrated how small control signals can regulate larger power devices, which is fundamental in embedded systems, automation, and biosystems process control applications.
