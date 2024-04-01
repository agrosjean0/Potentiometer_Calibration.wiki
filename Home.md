Welcome to the Potentiometer_Calibration wiki!
# About this Project
The Potentiometer_Calibration library was created to simplify the code for precisely utilizing potentiometers to manually control a pulse width modulated signal from an Arduino REV3. 

WHY is pwm control important???

why would you want manual control over pwm???

Low-level embedded systems programming for Arduino functionality such as timer, ADC, and PWM control can be found inside the calibration folder of the code.
# Components Needed

<ul style="padding-left: 10px;">
<li>Arduino Uno Rev3 (1)</li>
<li> Arduino Connector Cable (1)</li>
<li>10 kOhm Linear Potentiometer (1)</li>
<li> Wires (as needed)</li>

#### Optional (Depends on your application)

<li>LED (1) & 220 Ohm Resistor (1) </li>
<li>Micro Servo (MUIZEI SG90 V2 9 GRAMS - MS18)</li>

<img src="https://hobbywireless.com/bmz_cache/4/4587d4aeab736425380cd321e6ce6431.image.300x300.jpg" alt="Miuzei Micro Servo" width="250" height="250">
</ul>

### My Selected Potentiometers
To prove the proper operation of the library for different types of potentiometers, I tested the library using two types of potentiometers one rotary and one sliding. My selections can be seen below: 

<ul>
<li>TT Electronics/BI Technologies 10 kOhm 16mm Linear Rotary Potentiometer</li>
<div>
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/P160KN2-4QC20B10K.jpg" alt="TT Electronics Rotary Potentiometer" width="300" height="300">
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/rotary_circuit_diagram.PNG" alt="Rotary Pot Circuit Diagram" width="400" height="300">
</div>

[Rotary Potentiometer Datasheet](https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Datasheet/P160.pdf)

<p>Part #: P160KN2-4QC20B10K</p>

[Digikey Purchase Link](https://www.digikey.com/en/products/detail/tt-electronics-bi/P160KN2-4QC20B10K/2408887?utm_adgroup=Battery%20Products&utm_source=google&utm_medium=cpc&utm_campaign=Dynamic%20Search_EN_Product&utm_term=&utm_content=Battery%20Products&utm_id=go_cmp-120565755_adg-9159613275_ad-665604606701_dsa-436222764897_dev-c_ext-_prd-_sig-CjwKCAjwtqmwBhBVEiwAL-WAYbr5_w5lf8_nnbUKBlc_kFEU2S8xYL7xDMtPu71vK45ArjGWSERcxRoC3agQAvD_BwE&gad_source=1&gclid=CjwKCAjwtqmwBhBVEiwAL-WAYbr5_w5lf8_nnbUKBlc_kFEU2S8xYL7xDMtPu71vK45ArjGWSERcxRoC3agQAvD_BwE)

<li> BOURNS 10 kOhm Linear Sliding Potentiometer</li>
<div>
<img src="https://m.media-amazon.com/images/I/71i+MQ8if-L._AC_SX679_.jpg" alt="BOURNS Sliding Potentiometers" width="300" height="300">
<img src="https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/sliding_circuit_diagram.PNG" alt="Sliding Pot Circuit Diagram" width="400" height="300">
</div>

[Sliding Potentiometer Datasheet](https://m.media-amazon.com/images/I/81hZCCxvwSL._AC_SL1500_.jpg)

<p>ASIN: B079ZP3LS5</p>

[Amazon Purchase Link](https://www.amazon.com/dp/B079ZP3LS5?psc=1&ref=ppx_yo2ov_dt_b_product_details)

# Circuit Diagrams / Project Setup
## LED Dimness Control
[[https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/LED_Setup.PNG|alt=TinkerCad test setup with Arduino and LED]]
## Micro Servo Position Control
[[https://github.com/agrosjean0/Potentiometer_Calibration/blob/main/Images/Servo_Setup.PNG|alt=TinkerCad test setup with Arduino and Micro Servo]]

# How to Run/Compile Code
# Demo
# Resources
#### Datasheets for Rotary Potentiometers: 

<a href="https://www.tme.com/Document/a8800d4bf548c3723171950d7cc2898f/ACP_CA14-CE14.pdf"> ACP Carbon Potentiometer Datasheet</a>
<br><a href="https://www.tme.com/us/en-us/details/ca14v-10k/single-turn-tht-trimmers/acp/ca14nv12-5-10ka2020/">TME Purchase Link</a></br>
<br><a href="https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Datasheet/P160.pdf">TT Electronics Potentiometer Datasheet</a></br>
<br><a href=https://www.digikey.com/en/products/detail/tt-electronics-bi/P160KN2-4QC20B10K/2408887">Digikey Purchase Link</a></br>

#### Datasheet for Sliding Potentiometer: 

<br>Sliding Potentiometer / Arduino Tutorial #23: <a href="https://www.youtube.com/watch?v=6Vo4VcylGMk">link</a></br>
<br>What to Order if I am going logarithmic: <a href="https://www.amazon.com/dp/B01CZVZ16O/ref=sspa_dk_detail_1?psc=1&pd_rd_i=B01CZVZ16O&pd_rd_w=p8xgV&content-id=amzn1.sym.d81b167d-1f9e-48b6-87d8-8aa5e473ea8c&pf_rd_p=d81b167d-1f9e-48b6-87d8-8aa5e473ea8c&pf_rd_r=875HT4BQWBWX7EYTZDJJ&pd_rd_wg=rnJFj&pd_rd_r=6d6b26f0-cdfe-4aed-b54c-c79875f82509&s=hi&sp_csd=d2lkZ2V0TmFtZT1zcF9kZXRhaWxfdGhlbWF0aWM">link</a></br>
<br>What to order if I am going linear: ???</br>
<br> Calibration Library for Arduino: <a href="https://www.arduino.cc/en/Tutorial/BuiltInExamples/Calibration">link</a></br>
<br> Help Page: <a href="https://forum.arduino.cc/t/calibrating-a-potentiometer/985210/6">link</a></br>
<br>Help with c in arduino: https://balau82.wordpress.com/2011/03/29/programming-arduino-uno-in-pure-c/</br>
 
