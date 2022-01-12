#  NEED STATEMENT:INTERACTIVE SYSTEMS 

  # INFORMATION COLLECTED BY VARIOUS SOURCES
| SI.NO|COMPONENTS OR PARTS|MECHANISM\WORKING PRINCIPLE|LINKS|
|-----|-------------------|---------------------------|-----|
|1.  | Arduino UNO, MLX90614, 128*32 OLED display ,adafruit standard LCD 16*2|WORKS ON  LCD/OLED AND USED TO MEASURE BODY TEMPERATURE IN CELSIUS AND FARENHEIT|https://create.arduino.cc/projecthub   https://www.youtube.com/watch?v=NzMncrfZAmU   https://www.youtube.com/watch?v=0iNoJzhLny0
| 02 | Arduino Nano R3 | Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online. You can tell your board what to do by sending a set of instructions to the microcontroller on the board. | https://www.electronicscomp.com/arduino-nano-3.0-development-board?gclid=EAIaIQobChMIx9yS0I-q9QIVggsrCh26fAYJEAQYAyABEgIE_PD_BwE |
| 03 | Resistor 1k,10k ohm | Resistors are electronic components which have a specific, never-changing electrical resistance. The resistor's resistance limits the flow of electrons through a circuit. | https://www.amazon.in/GoBagee%C2%AE-BRANDED-carbon-resistor-Tolerance/dp/B094725XFJ/ref=asc_df_B094725XFJ/?tag=googleshopdes-21&linkCode=df0&hvadid=397006679227&hvpos=&hvnetw=g&hvrand=18296119462485301370&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1007768&hvtargid=pla-1397980100114&psc=1&ext_vrnc=hi |
|4.|Arduino UNO, SG90 Micro-servo motor, IR proximity sensor, jumper wires| The IR sensor detects the infrared energy emitted from one's body heat and triggers the process to dispense the fluid.|https://create.arduino.cc/projecthub/shafeeqahamed1178/ir-based-touchless-hand-sanitizer-942139 https://www.youtube.com/watch?v=gFkE2m8VRtI https://www.youtube.com/watch?v=ZhpxzzYQIQA |

***
## Existing solutions to the problem
### Infrared Temeperature guns 
**DRAWBACKS:requires a physical person to operate it**
![.](https://dam-assets.fluke.com/s3fs-public/styles/product_slideshow_main/public/flukeig/products/images/temperature/jpeg/f-568_01a_1500x1000.jpg)



 ###  Infrared Thermometers Contactless NUOS IR Touchless Thermal Scanner
_DRAWBACKS:cost is high_

![](https://www.nuos.in/nuosthermalscanner/img/news/12.png)

***






|OBJECTIVES|CONSTRAINTS|FUNCTION|
|----------|-----------|--------|
|Measure the body  temperature in celsius or farenheit |Results in 5 seconds|Alert at highertemperature ,|
|it is a contactless ,Automatic device|Cost of machine within 2000||
|user friendly|Work 10 hours continously||