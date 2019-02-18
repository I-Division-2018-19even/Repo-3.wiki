# Clustering of subsystems:

![](https://user-images.githubusercontent.com/46895639/52936772-3b4ac900-3383-11e9-8180-fbeaea8c699e.png)

## Weight assigned to prioritized objectives 
|Objectives|Weightage|
|----------|---------|
|Stress Relief|9|
|Entertainer|8|
|User-friendly|6|
|Portable|5|
|Cost|4|
|Aesthetically Pleasing|3|

## PUGH Chart
|Objective|Weightage|Design Idea 1| Design Idea 2|Design Idea 3|Design Idea 4|
|---|----|----|-----|-----|-----|
|Stress Relief|9|0|Datum|0|0|
|User-friendly|6|0|Datum|-|++|  
|Portable|5|++|Datum|--|+|
|Cost|4|--|Datum|-|0|
|Aesthetically Pleasing|3|0|Datum|--|+|
|+Score|-|10|Datum|0|12
|-score|-|-8|Datum|-26|0
|Total|-|2|Datum|-26|20|

## Justifications 
|Design Idea No|Objective|Score Given|Justification|
|-|-|-|-|
|1|Stress Relief|0|
||User Friendly|0|
||Cost|-8|Usage of the ball joints and complex components exceeds the cost constrain. 
||Portable|10|Components are light weight and  no heavy support and plate.
||Aesthetically Pleasing|0|
|2.|Stress Relief|Datum|
||User Friendly|Datum|
||Cost|Datum|
||Portable|Datum|
||Aesthetically Pleasing|Datum|
|3.|Stress Relief|0|
||User Friendly|-6|It seems complicated at the first sight and even it is wired.
||Cost|-4| The wooden framework increases the cost.
||Portable|-10|Usage of wood makes it heavy and even the components are heavy.
||Aesthetically Pleasing|-6|The complex wire connections makes it look unpleasing.
|4.|stress Relief|0|
||User Friendly|12|Wireless and has more degrees of freedom.
||Cost|0|
||Portable|5|Use of plastic and other light weight components.
||Aesthetically Pleasing|3| The usage of glass top and minimal visibility of the mechanism makes it look pleasing at first sight.





## Selected design
![](https://user-images.githubusercontent.com/46895639/52915756-d4cf9780-32fd-11e9-915a-e4d7d5c65142.jpg)




## Identified list of subsystem

Sl.No.|subsystem name|
|----|----|
1|User input system
2.|Movement and linkage system|
3.|Notification system

## system interaction details table
### Notification system:
|**|Movement and linkage system |user input system|
|--|--|---
Energy interaction|YES|NO
Data interaction|YES|YES
Material interaction|NO|NO
Special interaction|NO|NO

### Explanation:User input system to movement system only data transfer takes place,when the joystick commands to do it.

### Movement and linkage mechanism:
**|user input system|notification|
|-----|----|-----
Energy Interaction|NO|YES
Data Interaction|YES|YES
Material Interaction|NO|NO
Spatial Interaction|NO|YES

### Explanation:User input system sends the data to the notification system. Even the two systems are spatially connected.

### User input system:

**|Movement and linkage system |Notification|
|----|-----|----
Energy Interaction|NO|NO
Data Interaction|YES|YES
Material Interaction|NO|NO
Spatial Interaction|NO|YES

### Explanation: The movement system and the notification system involve the data interaction.Even they are connected spatially as to notify when control is lost.

## COMPONENT HIERARCHY:

Subsystems|Components
-|-|
User input system|Mobile app,Joystick
Movement and linkage system|Servo motors,Support links,clip mechanism
Notification|Buzzer,LED
         

