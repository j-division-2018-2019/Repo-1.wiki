# Sub System: Movement Unit

# Planning
 ## 3-D Model
![04](https://user-images.githubusercontent.com/47033518/57293198-9ddd7680-70e1-11e9-8975-71eeade5ca6e.JPG)

 ## Circuit diagram 
![md](https://user-images.githubusercontent.com/47033518/56910050-3adb5680-6ac7-11e9-83b7-924b8f33ef61.JPG)


## Bill of materials
slno|Part Name|Materials which the part made up off|Discriptoin about part|Quantity required|Fabrication process
-|-|-|-|-|-|
1|Dc motor|-|60 rpm |1|-|
2|Battery|-|Led acid battery of 12V|1|-|
3|Arduino MEGA with cable|-|-|1|-|
4|2 Channel Relay|-|-|1|-|
5|Breadboard|-|-|1|-|
6|Jumper cables|-|Two way and one way|10|-|
7|Invento Plastic Spur Gear|Plastic Gear |6mm diameter|3|-|
8|Plastic Large Spur Gear|Plastic Gear|6mm diameter|2|-|
9|Body|Acrylic sheet|200mm*70mm|2|Cutting|
10|Arm|Acrylic sheet|30mm*130mm,5mm thickness,45degree(65mm length) & 90 degree(45mm length) angles|4|Cutting,Bending|
11|Crank|Acrylic sheet|45mm*20mm,7mm hole|4|Drilling|
12|Clamp|Aluminium|15mm*20mm|2|-|
13|Washher|Acrylic sheet|6mm diameter|12|-|
14|Nylon rod|Nylon|0.8cm & 1cm length,6mm diameter|22|Cutting, Drilling|
15|Screw|-|3mm(17),2mm(7)|24|-|
16|Bolt	|-|[M4]50 mm (4), [M5]30mm (4),[M5],25mm(4),[M3] 45mm(4)|16|-|
17|Nut|-|5 mm (7),3mm (16),4mm(6)|29|-|



## Flow chart

![move](https://user-images.githubusercontent.com/47033518/56910110-62322380-6ac7-11e9-814f-e41a1502797b.JPG)

# Building Phase

The procedure followed while making the subsystem

1)Using Autodesk inventor we have created the specific dimensions, cut the cheesy in laser cutting the machine.

2)Fixing of 60 rpm motors and shaft in their respective holes.

3)Fixing of gears and nylon rod for fine adjustment in the shaft.

4)Next is fixing of the crank, arms along with sleeves, washers.

5)Fixing of screw and nylon rod. *Fixing of Arduino,2 channel relay, Bluetooth module and battery on rope robot.

6)The last step includes connection of relay, Arduino, Bluetooth.

# Fabrication Plan
Sl.no|Handcrafted Part|Type of Material|Fabrication Process Detail|Time(minutes)
-|-|-|-|-|
1|Body|Acrylic Sheet|200mm*70mm|15
2|Arm|Acrylic Sheet|30mm*130mm,5mm thickness,45degree(65mm length) & 90 degree(45mm length) angles|60
3|Rod|Nylon Rod|0.8cm & 1cm length,6mm diameter|20
4|Rod|Aluminium Rod|15mm*20mm|20

# Interaction Aspects Of Movement Unit With Other Subsystems

Type of interactions|User interface|Payload handling unit|
-|-|-
Energy Interaction|0|0|
Data Interaction|1|0|
Material Interaction|0|0|
Spatial Interaction|0|0|

1.No energy flows from user interaction unit to payload unit and movement unit

2. Data flow from the user interface to the movement unit as the user inputs the bot to move on the rope

3. There is no Material interaction between the user interface and Movement unit, payload unit 

4. There is no spatial interaction between the user interface and Movement unit, payload unit as signals flows
# Details of the code
we are going to use the one DC motor of 60 rpm, and with help of the Bluetooth Module as of sprint-3 we made the code using Matlab Simulink 
![15](https://user-images.githubusercontent.com/47033518/57275853-52b16c80-70bd-11e9-89e9-83f054f72e2e.JPG)
![14](https://user-images.githubusercontent.com/47033518/57275883-6ceb4a80-70bd-11e9-9870-8dcc73fe3143.JPG)


# Testing Phase

The prototype was working on rope

# Functionality Test Plan

Functions|Planned Input|Procedure|Expected output|Actual Output|Status
-|-|-|-|-|-|
Start|signal from app|Power supply to the bot and input to start the bot|Bot moves as per the command|Bot moves as per the command|Pass
Stop|signal from app|Power supply to the bot and input to stop the bot|Bot moves as per the command|Bot moves as per the command|Pass
# Picture of Subsystem
![phy3 (2)](https://user-images.githubusercontent.com/47033518/57293309-fdd41d00-70e1-11e9-8ac6-726d57bab2c5.jpg)

![phy1](https://user-images.githubusercontent.com/47033518/57293304-f7de3c00-70e1-11e9-87f9-244a13abb026.jpg)

