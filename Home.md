# Lab 8 - Transistors and Transistor Switches 
# By: Amelia Bolin, James Nichols and Thomas Ruggles
# Summary
The purpose of this lab was to measure voltages at different nodes using a variety of components along with a transistor in three separate circuits. This is to show that, depending on which components are used, transistors can be used for a variety of purposes to achieve a desirable voltage across a component. This was shown using resistors, potentiometers, LED's, and arduino. Current was calculated using Ohm's Law (V=IR) as shown in the tables below.     
# Materials
* Arduino
* Breadboard
* Fluke Multimeter
* Wires
* DC Power Supply (5V)
* Resistors (270, 1K, 1K) 
* LED
* Potentiometer
* Transistor
# Assembly Procedures
The circuits used in this lab were constructed using the following schematics

Circuit 1:
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Circuit%201.png)
Circuit 2:
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Circuit%202.png)
Circuit 3:
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Circuit%203.png)
Circuit 4:
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Circuit%204.png)
Circuit 5:
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Circuit%205.png)
# Test Equipment
Laptop with Arduino software
# Test Procedures
1) Circuit 1 was constructed as shown in the Assembly Procedures and the voltages were measured with respect to ground at each node. The voltage across the various components were determined. The current through the circuit was then calculated using ohms law, the resistance and voltage drop across the resistor. This was done for the switch activated and deactivated.
2) Circuit 2 was then constructed as shown in the Assembly Procedures and the voltages were measured with respect to ground at each node. The voltage across the various components were determined. The current through the circuit was then calculated using ohms law, the resistance and voltage drop across each of the resistors. This was done for the switch activated and deactivated.
3) Circuit 3 was then constructed as shown in the Assembly Procedures.
* The Potentiometer was then adjusted to the point where the LED just turned on and the voltages were measured with respect to ground at each node.
* The potentiometer was then adjusted to the point where the LED just reached its brightest setting and the voltages were measured with respect to ground at each node.
* Four random values in between these two points were selected and the voltages were measured with respect to ground at each node.
4) Circuit 4 was then constructed as shown in the Assembly Procedures and the voltages were measured with respect to ground at each node. The voltage across the various components were determined. The current through the circuit was then calculated using ohms law, the resistance and voltage drop across each of the resistors. This was done for the switch activated and deactivated.
5) Circuit 5 was then constructed as shown in the Assembly Procedures.
* The Potentiometer was then adjusted to the point where the fan motor just turned on and the voltages were measured with respect to ground at each node.
* The potentiometer was then adjusted to the point where the fan motor just reached its fastest setting and the voltages were measured with respect to ground at each node.
* Four random values in between these two points were selected and the voltages were measured with respect to ground at each node.
6) The potentiometer in circuit 5 was then replaced with the Arduino connecting a PWM pin to node T6. The following Arduino program was created to control fan speed looping through the follow states:
* Off: 10 seconds
* Ramp Up: 30 seconds
* Full Speed: 10 seconds
* Ramp Down: 30 seconds

```
void setup() {
  pinMode (11, OUTPUT);
}

int i;
int s;
void loop() {
  for (i = 0; i <= 30; i = i + 1)
    {s = (255/5)/6 * i;
    analogWrite(11, s);
    delay(1000);
    }
  delay(10000);
  for (i = 0; i <= 30; i = i + 1)
    {s = 255 - (255/5)/6 * i;
    analogWrite(11, s);
    delay(1000);
    }
  delay(10000);
}
```

# Test Results
Part 1:  
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/lab8part1%20-%20Copy.png)

Part 2:  
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Lab8part2%20-%20Copy.png)

Part 3:  
![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/L8P3final.png)

![](https://github.com/jtni225/BAE305-Sp19-Lab8/blob/master/Lab%208%20Graph.png)

# Discussion
How  does  the  current through the button compare between circuits 1 and 2
The current through the button is greater in circuit one due to the resistor and diode placement. There is no resistance between the voltage source and the button in circuit two, resulting in very little current passing through.

What  is  the  voltage  drop (VCE) across the transistor (Q1) when the LED is on? In this state, the  transistor  should  be  operating  in  the  saturation  region.  The datasheet  mentions  a  maximum  voltage  drop  (VCE)  of  1.2V.  We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How  does  your  measured  VCE    compare  to  the  ideal  or  the maximum listed in the datasheet?

What  is  the  voltage  drop  (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED? Our maximum voltage drop across the transitor was ,7 V, as discussed in the transiitor lectures. At this point, the current was

How much current is going through the  motor?  How  does  this  compare  to  the  current  that  the  LED  circuit used?  

If  the  switch  was  only  just  barely  able  to  meet  the  current requirements of the LED, could it support the motor directly or would the transistor switch be required?

How does the gain and saturation voltage vary between the circuit configurations?