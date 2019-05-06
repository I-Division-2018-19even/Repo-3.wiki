## Bill of Materials:
Sl.no|Part Name|Material with which the part is made up of|Description about part|Quantity required|Fabrication process if needed
-|----|-------|-------------------|------|----|
1|Arduino Mega|-|The Arduino Mega 2560 is a microcontroller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button.|1|
2|Bread Board|-| Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate.|1|
3|Servo Motors|-|A servo motor is a closed-loop system that uses position feedback to control its motion and final position. |3|
4|Bluetooth Module|-|HC-05 module is an easy to use Bluetooth SPP (Serial Port Protocol) module, designed for transparent wireless serial connection setup. |1
5|connecting rods|-|150mm*8mm|3|
6|Servo arms with multiple holes for adjustability|-|-|3|
7|Balancing top plate|Foam sheet|(160mm*70mm) (10mm height)|-|Manual cutting|
8|Triangular Base|acrylic sheet|310mm*10mm(equilateral triangle)|-|laser cutting|
9|Hexagonal component base|Acrylic sheet|200mm*55mm*10mm(hexagon)|-|laser cutting|

## FLOW CHART
![](https://user-images.githubusercontent.com/46895639/57208384-28927880-6ff1-11e9-968a-734cc1cdfae1.jpg)


## FABRICATION PLAN
   The idea of the sprint was to make the acrylic cut triangular base of the machine and fix all the 3 servo motors to it.
   Then the next task was to place another acrylic cut base on it in order to place arduino,breadboard and bluetooth module on it.Once all this was done,the next task was to attach the connecting rods to all the three servos and then attach the joints which finally support the plate,to it.Hence we arrive at the final stage which consists of fixing the top plate to the joints by using suitable clamps.

Sl.no|PARTS OF THE SPRINT|Fabrication
-|----|-------|
1|Triangular base|Acrylic sheet
2|Hexagonal mid base|Acrylic sheet
3|Connecting linkages|Acrylic and L clamps
4|Top plate|Foam sheet

# INTERACTION DETAILS:

|**|Movement and linkage system |user input system|
|--|--|---
Energy interaction|YES|NO
Data interaction|YES|YES
Material interaction|NO|NO
Special interaction|NO|NO

### Explanation:User input system to movement system only data transfer takes place,when the app commands to do it.



## CIRCUIT DIAGRAM
![](https://user-images.githubusercontent.com/46895639/57207290-1d881a00-6fea-11e9-853a-a32ae3e31c7e.png)

## IMAGES
## Sprint:

![](https://user-images.githubusercontent.com/46895639/57207585-45787d00-6fec-11e9-96f0-a358f2743f4b.jpg)


![](https://user-images.githubusercontent.com/46895639/57207681-cc2d5a00-6fec-11e9-9389-6bb23f1cc883.jpg)

![](https://user-images.githubusercontent.com/46895639/57207885-ef0c3e00-6fed-11e9-82d8-2d5b1e380afe.jpg)

![](https://user-images.githubusercontent.com/46895639/57208015-e0725680-6fee-11e9-9469-4a835c50237c.jpg)


## CODE:



#include <SoftwareSerial.h>

#include <Servo.h>

Servo servo1;

Servo servo2;

Servo servo3;

int TX = 10;

int RX = 11;

SoftwareSerial HC_06(TX, RX); //Bluetooth TX to 10 and Bluetooth RX to 11.

void setup()

{

servo1.attach(9);

servo2.attach(8);

servo3.attach(12);

Serial.begin(9600);

HC_06.begin(9600);

}

void loop()

{

 if(HC_06.available()> 0 ) 

  {

    int value = HC_06.read(); 

      if(value>=0 && value<=90)

     {


        Serial.println(value); 

        int servo1_position = map(value, 0, 90, 0, 110);

        servo1.write(servo1_position);


       int servo2_position = map(value, 0, 90, 0, 110);


        servo2.write(servo2_position);
  
}

     if(value>90 && value<=180)

  {


      Serial.println(value); 

      int servo3_position = map(value, 91, 180, 110, 0);

        servo3.write(servo3_position);

       int servo1_position = map(value, 91, 180, 0, 110);

       servo1.write(servo1_position);

       int servo2_position = map(value, 91, 180, 110, 0);

      servo2.write(servo2_position);

}
}

}



### Testing Phase:

## Functionally Testing Report:

Function|Planed Input|Test Procedure|Output after testing|Pass/Fail|
-|---------|------------|-----------|---|
1|Proper movement of servo motors based on commands|Commands were given to the servo motors through the app and 2 servos should operate through 1 button and all 3 servos by another botton|Accordingly the plate moves left right and up down|Pass
