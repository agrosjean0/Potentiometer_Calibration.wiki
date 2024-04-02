Welcome to the Potentiometer_Calibration wiki!
# About this Project
The Potentiometer_Calibration library was created to simplify the code for precisely utilizing potentiometers to manually control a pulse width modulated signal from an Arduino REV3. This library gives users control over the range of the output PWM signal from the calibrate function which takes in the lower and upper limits of the PWM signal (given as percentage values 0-100%). The library increases precision by calibrating the potentiometers and gives users control over their PWM outputs through one simple function call. 

After compilation, the calibration period is started as indicated by the on-board LED. During this time, the user has 10 seconds to adjust the potentiometer to its greatest position and least position until the on-board LED is no longer lit. This means the potentiometer has been calibrated and the user can move and adjust the PWM output for the LED/Servo using the potentiometer. 

Low-level embedded systems programming for Arduino functionality such as timer, ADC, and PWM control is contained in the code of the calibration folder.
# Components Needed

<ul style="padding-left: 10px;">
<li>Arduino Uno Rev3 (1)</li>
<li> Arduino USB Connector Cable (1)</li>
<li>10 kOhm Linear Potentiometer (1)</li>
<li> Wires (as needed)</li>

#### Optional (Depends on your application)

<li>LED (1) & 220 Ohm Resistor (1) </li>
<li>Micro Servo (MUIZEI SG90 V2 9 GRAMS - MS18)</li>

<img src="https://hobbywireless.com/bmz_cache/4/4587d4aeab736425380cd321e6ce6431.image.300x300.jpg" alt="Miuzei Micro Servo" width="250" height="250">
</ul>

### My Selected Potentiometers
To prove the proper operation of the library for different types of potentiometers, I tested the library using two types of linear potentiometers one rotary and one sliding. My selections are listed below with purchasing links: 

<ul>
<li>TT Electronics/BI Technologies 10 kOhm 16mm Linear Rotary Potentiometer</li>
<div>
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/P160KN2-4QC20B10K.jpg" alt="TT Electronics Rotary Potentiometer" width="300" height="300">
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/rotary_circuit_diagram.PNG" alt="Rotary Pot Circuit Diagram" width="450" height="300">
</div>

[Rotary Potentiometer Datasheet](https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Datasheet/P160.pdf)

<p>Part #: P160KN2-4QC20B10K</p>

[Digikey Purchase Link](https://www.digikey.com/en/products/detail/tt-electronics-bi/P160KN2-4QC20B10K/2408887?utm_adgroup=Battery%20Products&utm_source=google&utm_medium=cpc&utm_campaign=Dynamic%20Search_EN_Product&utm_term=&utm_content=Battery%20Products&utm_id=go_cmp-120565755_adg-9159613275_ad-665604606701_dsa-436222764897_dev-c_ext-_prd-_sig-CjwKCAjwtqmwBhBVEiwAL-WAYbr5_w5lf8_nnbUKBlc_kFEU2S8xYL7xDMtPu71vK45ArjGWSERcxRoC3agQAvD_BwE&gad_source=1&gclid=CjwKCAjwtqmwBhBVEiwAL-WAYbr5_w5lf8_nnbUKBlc_kFEU2S8xYL7xDMtPu71vK45ArjGWSERcxRoC3agQAvD_BwE)

<li> BOURNS 10 kOhm Linear Sliding Potentiometer</li>
<div>
<img src="https://m.media-amazon.com/images/I/71i+MQ8if-L._AC_SX679_.jpg" alt="BOURNS Sliding Potentiometers" width="300" height="300">
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/sliding_circuit_diagram.PNG" alt="Sliding Pot Circuit Diagram" width="450" height="300">
</div>

[Sliding Potentiometer Datasheet](https://m.media-amazon.com/images/I/81hZCCxvwSL._AC_SL1500_.jpg)

<p>ASIN: B079ZP3LS5</p>

[Amazon Purchase Link](https://www.amazon.com/dp/B079ZP3LS5?psc=1&ref=ppx_yo2ov_dt_b_product_details)

# Circuit Diagrams / Project Setup
PWM signals are used to control multiple devices. To test my code I utilized test setups for two forms of control: LED dimness control and micro servo position control. Both setups were tested using a rotary and sliding potentiometer and demos for all setups can be found in the demo section of the wiki. Please pay special attention to the wiring diagrams for the rotary potentiometer and sliding potentiometers. 

## LED Dimness Control
The below images show the wiring setup for a circuit to control LED brightness using a rotary potentiometer in both TinkerCad and with actual components. 
[[https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/LED_Setup.PNG|alt=TinkerCad test setup with Arduino and LED]]

<div>
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/Rotary_LED_setup1.png" alt="Physical Setup" width="400" height="300">
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/Rotary_LED_setup2.png" alt="Physical Setup" width="400" height="300">
</div>

##### Notes
- Check the direction of the LED to make sure that the polarity is correct 
- The sliding potentiometer has each of its pins numbered, ensure that the wiring is as follows: <br>
  1 - GND <br>
  2 - Signal <br>
  3 - VCC <br>
The following image reflects this principle:

<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/sliding_pot_wiring.png" alt="Sliding Potentiometer Wiring" width="500" height="400">

## Micro Servo Position Control
The below image shows the wiring setup for a circuit to control the micro servo position using a rotary potentiometer in TinkerCad, as well as the physical setup with a sliding potentiometer. 
[[https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/Servo_Setup.PNG|alt=TinkerCad test setup with Arduino and Micro Servo]]

<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/sliding_servo_setup.png" alt="Physical Setup" width="500" height="400">

##### Notes
The wiring diagram for the micro servo used can be seen below. The signal for the servo is the digital PWM pin 10 blue wire.  

<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/servo_wiring.PNG" alt="Servo Wiring Diagram" width="400" height="150">

# How to Run/Compile Code
##### Pre-requisites
You must have Python installed on your computer to run the compile_script.py file and the avr-gcc folder downloaded to your computer

<ol>
<li>Copy the GitHub project to your machine. </li>
<li>Change the path_win_avr variable in the compile_script.py file to reflect the location of the avr-gcc bin file on your machine. An example is shown below.</li>

![image](https://github.com/agrosjean0/Potentiometer_Calibration/assets/92696445/23285afe-d459-4ffa-9c8d-543ea243733f)

<li>Edit the Test_Calibration.c file to utilize the calibrate function however you need. Or create your own file just make sure to have the following include statement.</li>

![image](https://github.com/agrosjean0/Potentiometer_Calibration/assets/92696445/1be9499b-d47b-47e4-8768-62c87615cff2)

<li>Navigate to the location of the compile_script file and the file you wish to compile</li>
<li>Plug your Arduino and connected circuit to your laptop.</li>
<li>Run the following command, changing the port and level of compilation if needed.</li>
</ol>

![image](https://github.com/agrosjean0/Potentiometer_Calibration/assets/92696445/5725b54c-3018-4ffe-a341-9386924556e2)
After compilation, the calibration period is started as indicated by the on-board LED. During this time, the user has 10 seconds to adjust the potentiometer to its greatest and least position until the on-board LED is no longer lit. This means the potentiometer has been calibrated and the user can move and adjust the PWM output for the LED/Servo using the potentiometer. The results should be similar to that seen in the demo videos. 
##### Notes
If you use an analog pin other than A0 for reading the potentiometer values you MUST make changes in the Pin_Assignments.h file within the Calibration library. Details can be found on page 217 of the [Atmega 328P datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)

Similarly, if a pin other than pin 10 is selected for the PWM signal output you MUST make changes in the Pin_Assignments.h file within the Calibration library.

# Demo
All Demos can be found on the following playlist: [Potentiometer Calibration Demos](https://www.youtube.com/playlist?list=PLlx9cD3vwuPVJ5YDHjfAi0KiAGG4rIOXt). Individual videos can be selected from the options below. 
## Rotary Potentiometer

<div> 

[![Rotary Potentiometer Control of LED Brightness](https://img.youtube.com/vi/Wf9zo4ZQo1k/0.jpg)](https://www.youtube.com/watch?v=Wf9zo4ZQo1k)
[![Rotary Potentiometer Control of Servo Position](https://img.youtube.com/vi/ZbgI3LqYXRM/0.jpg)](https://www.youtube.com/watch?v=ZbgI3LqYXRM)

</div>

## Sliding Potentiometer

<div> 

[![Sliding Potentiometer Control of LED Brightness](https://img.youtube.com/vi/Gbt69026fcA/0.jpg)](https://www.youtube.com/watch?v=Gbt69026fcA)
[![Sliding Potentiometer Control of Servo Position](https://img.youtube.com/vi/hF6T8E8j1Uo/0.jpg)](https://www.youtube.com/watch?v=hF6T8E8j1Uo)

</div>

## PWM Ranges other than 0%-100%

<div>

[![0%-50% PWM](https://img.youtube.com/vi/5EaoPqXJAck/0.jpg)](https://www.youtube.com/watch?v=5EaoPqXJAck)
[![50%-100% PWM](https://img.youtube.com/vi/NGW3rqlEjuw/0.jpg)](https://www.youtube.com/watch?v=NGW3rqlEjuw)

</div>

# Resources
* [Details of Arduino Built-in Calibration Library](https://www.arduino.cc/en/Tutorial/BuiltInExamples/Calibration)
* [Forum about Calibrating a Potentiometer](https://forum.arduino.cc/t/calibrating-a-potentiometer/985210/6)
* [C in Arduino](https://balau82.wordpress.com/2011/03/29/programming-arduino-uno-in-pure-c/)
* [Atmega 328P datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)
* [Timer Calculator](https://eleccelerator.com/avr-timer-calculator/)
