# Lab 8-Transistors and Transistor Switches
# By: Lukas Banhidy, AJ Smith, and Stephen Woolums
# Summary
The goal of this lab was to use the given materials to create circuits to measure voltages to test the transistor and would eventually utilize the transistor with Arduino to have control over the fan's speed over a duration of time.
# Materials
Materials used were a bread board, an Arduino, 2.2 Ohm, 270 Ohm, and 1 kOhm resistors, wires, a potentiometer, a TIP 31C transistor, a diode, a LED, a fan, a push button, and a DMM.
# Assembly Procedures
The assembly process for this lab was building the circuit as specified by the schematic and making the small changes needed for each iteration.
# Test Procedure
The first test was checking the value of the resistors by using the DMM to measure the actual resistance across each of the three resistors. For each circuit, voltage measurements were taken at the specified test points to ground on the schematics and across the specified components in the circuit.From these values, currents and gains could be calculated. The final testing step was uploading the Arduino code for part 7 onto the board and checking to see if it would follow the required speed control over the specified duration.
# Test Results
The results from the testing can be found in the images below:

Resistor Testing:

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/resistors%20lab%208.png)

Circuit 1:

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/lab%208%20circuit%201.png)

Circuit 2:

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/lab%208%20circuit%202.png)

Circuit 3:

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/lab%208%20circuit%203.png)

Circuit 4:

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/lab%208%20circuit%204.png)

Circuit 5:

https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/lab%208%20circuit%205.png

Part 7: The code on the Arduino was successful and followed delay, ramp up, max speed, ramp down, and repeat process.

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/lab8.jpeg)

![](https://github.com/LSBA227/Lab-8--TRANSISTORS-AND-TRANSISTOR-SWITCHES-/blob/master/20190318_165328.jpg)

# Discussion
**Question 1:** The current through the button for circuits 1 and 2 resulted in the exact same values across the LED.

**Question 2:** When the LED was on in circuit 2, Vce was 0.032V. This much closer to the ideal voltage drop, which is to be a fraction of a volt, for the transistor compared to the 1.2V listed in the data sheet early on in the lab document.

**Question 3:** The voltage drop, Vce, for circuit 5 was 0.077V. The voltage drop for the motor is about 2.5 times larger than what is was in the LED circuit.

**Question 4:**  Around 2.17 Amps was passing through the motor when the switch was on. If the switch was just barley able to meet the current requirements for the LED, a transistor switch would be necessary in order meet the requirements for the motor because the current needed through the motor is significantly larger than what is required for the LED.

**Question 5:** The Saturation voltage for circuit 2, 3, 4, and 5 are all very similar when the switch is on or the component is in the high/bright mode. The saturation voltage for the off or dim/low mode are similar for circuits 2 and 3, but circuit 4 is almost 1V larger and circuit 5 is much smaller than the rest. The gain for circuit 5 is also substantially larger than the gain in circuit 3.