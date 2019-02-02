# NEED STATEMENT:
There is a need for innovative useless machine as an entertainment source in a company workplace. Company management expects the machine to aid for stress relieving of there employees.
Useless machine is any gadget which has no purpose. It could be an engineering joke or have an recreational aspect without any application.

## Sources
Internet, Online and technical blogs, YouTube videos.
 
# USELESS MACHINE:
A useless machine is a device which has a function but no direct purpose or devices which have no function or which malfunction are not considered to be "useless machines".

# EXISTING MACHINES:
### TYPE 1:  The ultimate useless machine
 
![fig 1.1-useless box](https://cdn.instructables.com/F33/UAO2/ILY0RL2P/F33UAO2ILY0RL2P.LARGE.jpg?auto=webp&width=432&crop=3:2)

## Working:
When idle, the circuitry is fully powered down. The toggle is “Reverse” direction, and the micro-switch is being held in the off position by the servo arm.

When a person turns the toggle switch to the forward position, it also provides power to the motor causing it to rotate the arm towards the toggle switch. 
As the arm moves away from it's off position it releases the micro-switch providing the backup power needed for the motor to retract after the toggle switch is turned off.
When the toggle gets switched “OFF” it actually reverses the motor’s direction. The arm reverses direction returning towards it's 'OFF' position. When the arm runs into the micro-switch it stops.

## Components:
1. Battery Holder 2-AA Cells 
2. DPDT Toggle Switch
3. SPDT Micro-Switch (Just about any with 3 pins and a lever should work.)
4. Gear Motor

link1:   [https://www.youtube.com/watch?v=jh86qheC2Es](https://www.youtube.com/watch?v=jh86qheC2Es)

 link2:  [https://www.instructables.com/id/The-Most-Useless-Machine/](https://www.instructables.com/id/The-Most-Useless-Machine/)

### TYPE 2:  The ON-OFF useless machine

![Fig 2](https://cdn.instructables.com/FS9/10RU/HRGNRAA0/FS910RUHRGNRAA0.LARGE.jpg)

## Working:

The theory behind this setup is straightforward due to the functions of the littleBits modules. 
Power is split by the Branch module to both the toggle switch and the roller switch. At first, both switches are off. 
Then, both switches feed into the "Double OR" module. This means that if either switch is on, then power is supplied to the rest of the circuit. 
The servo motor is configured to swing, so when the toggle switch is turned on, the servo swings the shutoff arm to turn off the toggle switch. 
At the same time, the servo triggers the roller switch, so the servo continues to run. When the servo swings back to its original position, the roller switch is turned off, thus turning the entire machine off. 

## Components:
You need the following components : 
1. Power (any of the power modules will do) 
2. Branch 
3. Roller Switch 
4. 2 Wires 
5. Servo Motor 
6. Double OR 
7. Toggle Switch 

link1: https://youtu.be/lk7akG23IHA

link2: https://www.instructables.com/id/Most-Useless-Machine-littleBits-Edition/


### TYPE 3 : Arduino Based Musical Strip

![fig 3](https://hackster.imgix.net/uploads/attachments/391591/screen_shot_2017-12-08_at_11_00_05_am_OmlJE76dy1.png?auto=compress%2Cformat&w=900&h=675&fit=min)

## working:

The strip responds in a few ways:

Changes color/brightness/saturation based on volume of each octave.
Repeats the same 11 LED pattern across the strip (but morphs the colors and flip-flops each set so it looks more continuous.
As it gets louder, the pattern chases along the strip.
At the loudest, it strobes white briefly.
You need to test out the pink noise to get it tuned correctly. this changes from board to board.

### Components:

1. Arduino Nano (or any equally small Arduino type).
1. Sound Detector Module.
1. 5 volt power supply (or 12 volt with Stepdown Module)
1. Individually Addressable LED strips 60 leds per. meter

link 1:https://create.arduino.cc/projecthub


### TYPE 4: Fidget spinning Bot

![Fig 4](https://cdn.instructables.com/FVU/2B21/J44FN57I/FVU2B21J44FN57I.LARGE.jpg?auto=webp&width=933)

## Working:
Everyone know what is a fidget spinner. A lot of you might have one. And this is the result of our build, INFINITY SPINNING FOREVER! You don't need to waste your time on spinning a fidget spinner because you have a robot that will do this for you.

## Components:

1. Arduino
2. 2 servo motors
3. M10 Screw with 2 nuts and 2 washers
4. two M2 screw
5. two zip ties

link1: https://www.instructables.com/id/Fidget-Spinning-Robot/    

# DIY Projects

## 1.Advanced Useless Machine

![Fig 1](https://cdn.instructables.com/FQT/JREU/IF9TA987/FQTJREUIF9TA987.LARGE.jpg)
 

Power supply 12V,connected by the L298 driver to stepper motor.  
5V to supply logic part and servos. tests on a breadboard.
Program on Atmega written in Arduino IDE (program code) In a large summary, box starts its operation in position "0", while holding the contactor. when is more switches on , flap does not close. If it turn of all the switches flap closes and a few empty loops scanning, arm returns to position "0".

Parts Used:
- Old inkjet printer
- 8 Standard switches
- RC-Servo 
- ATmega8
- L293D
- L7805

link:[https://makezine.com/projects/the-most-useless-machine/](link:)


## 2.Mood Cue
     A Scientific Temperature-mood-coorelation
![Fig 2](https://cdn.instructables.com/FJZ/LKDJ/J6IF6DOX/FJZLKDJJ6IF6DOX.LARGE.jpg)

There are studies thats show that mood affects the body temperature of a person. This projects uses a temperature sensor to sense the body temperatures of a person and guess the corresponding mood.
## Components required
* Arduino 
* Servo motor
* Temperature sensor - TMP36
* Popsicle
* Box
Tools
* Blade 
* Glue gun and Glue sticks

### Construction
   Take a popsicle stick and begin shaving down the sides with the blade of an x--acto knife until you get an arrow-like shape. Roughen it up with an x-acto blade to increase surface area for glue bonding.
 Glue this pointer to the servo horn with hot glue. Connect the red wire of the servo motor to 5V.Connect the black wire of the servo motor to GND. Connect the white wire of the servo motor to pin 9 on the Arduino.Connect the top pin of the sensor to 3.3V. Connect the bottom pin of the sensor to ground.Connect the middle pin of the sensor to pin A0 on the Arduino.Take the lid of a box and tape the Arduino on it securely. Then snake the wires through a notch. Add some paper and draw the different moods from sad to neutral to angry. Glue the servo to the base of the box with the pointer pointing at neutral. 

[link:](https://www.instructables.com/id/Mood-Cue-a-Scientific-Temperature-Mood-Correlation/)