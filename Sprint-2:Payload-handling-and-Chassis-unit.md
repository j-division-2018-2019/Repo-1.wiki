# Planning
 ## 3-D Model
![0](https://user-images.githubusercontent.com/47033518/57297078-455fa680-70ec-11e9-9657-4d9149a3bc44.JPG)


 ## Circuit diagram hh
![kru1](https://user-images.githubusercontent.com/47033518/54471092-adbf9500-47d9-11e9-8172-cea5be91f945.JPG)

## Bill of materials
Sl.No.|Parts Name|Material used	|Description about part|Quantity|Fabrication
-|-|-|-|-|-|
1|Servo motorSG90|------|180 degree rotation|1|------
2|Nut|------|2 mm (5),4 mm (2),3mm(1)|8|------
3|Bolt|------|2 mm (14),4 mm (2),3 mm (1)|17|------
4|Screw|------|10mm|4|------
5|Servo base|Foam sheet(board)|80mm*80mm|1|Cutting
8|Washer|Acrylic sheet|6mm diameter|3|------
9|L-shaped clamp|Acrylic sheet|7mm*7mm|1|Bending



## Flow chart
![kru](https://user-images.githubusercontent.com/47130733/54073929-cd732c80-42b2-11e9-9be4-c636cc27cef6.JPG)

# Building Phase
The procedure followed while making the subsystem
1)Using Autodesk inventor we have created and cut the specific dimensions of our gripper using a laser cutting the machine.

2)Next step includes joining the gripper using specific nut and bolt.

3)Next step is drilling the Servo SG90 with gears and gluing process.

4)The last step Connecting the servo motor with the Arduino

# Fabrication Plan
Sl.no|Handcrafted Part|Type of Material|Fabrication Process Detail|Time(minutes)
-|-|-|-|-|
1|L-shaped clamp|Acrylic Sheet|7mm*7mm|15
2|Base|Foam Board|80mm*80mm|60

# Interaction Aspects Of Payload Handling Unit With Other Subsystems

Type of interactions|User interface|Movement unit|
-|-|-
Energy Interaction|0|0|
Data Interaction|0|1|
Material Interaction|0|1|
Spatial Interaction|0|0|

### Explanations

1.No energy flows from user interaction unit to payload unit and movement unit

2.Data flow from payload to movement unit as the payload should move on rope

3.Material i.e, payload flows from user payload handling unit to Movement unit

4.There is no spatial interaction between user interface and payload, Movement unit as signals flows

# Testing Phase
We check the working of gripper by uploading the servo program in Arduino.

# Functionality Test Plan
Functions|Planned Input|Procedure|Expected output|Actual Output|Status
-|-|-|-|-|-|
Carry|Load the Payload|Power supply to the bot and load the payload in carry bag |Bot stores the payload if no payload is present, it notifies the user|Bot stores the payload if no payload is present, it notifies the user|Pass
# Details of the code
we are going to use the one Servo motorSG90, and with help of the Bluetooth Module as of sprint-3 we made the code using Matlab Simulink 
![13](https://user-images.githubusercontent.com/47033518/57275677-ddde3280-70bc-11e9-9261-b413364026af.JPG)
For more Details refer to sprint 1
# Picture of Subsystem

![000](https://user-images.githubusercontent.com/47033518/57299447-354ac580-70f2-11e9-8cd6-a185e92c3c90.jpg)

