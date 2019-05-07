# Planning
 ## 3-D Model
There is no requirement for making the 3-D model. 

 ## Circuit diagram 
![mega](https://user-images.githubusercontent.com/47033518/56866092-2e85c980-69f3-11e9-959d-4cd693958a57.JPG)

## Bill of materials

![bom](https://user-images.githubusercontent.com/47033518/56866124-6f7dde00-69f3-11e9-9760-1287f41b3245.JPG)

## Flow chart
![User interface](https://user-images.githubusercontent.com/47033518/56866150-bc61b480-69f3-11e9-815f-351a1aa6a61a.JPG)

# Building Phase
1)we created the app using MIT inventor

2)we made the connections according to the circuit diagram
 
3)We configured the HC-05 Bluetooth module by changing user name and password using Arduino ide 

# Interaction Aspects Of User interface With Other Subsystems
Type of interactions|Movement Unit|Payload handling unit|
-|-|-
Energy Interaction|0|0|
Data Interaction|1|1|
Material Interaction|1|0|
Spatial Interaction|0|1|

# Explanations  
1.No energy flows from user interaction unit to payload unit and movement unit

2.Data flow as the user inputs signals to accept payload and move on the rope

3.Material i.e, payload flows from user interaction unit to payload handling unit

4.There is a spatial interaction between user interface and payload, Movement unit as signals flows

# Functionality Test Plan

Functions|Planned Input|Procedure|Expected output|Actual Output|Status
-|-|-|-|-|-|
Input|Press the buttons|Power supply to the bot and input to start/stop the bot|Bot moves as per the command|Bot moves as per the command|Pass
# App Details 

## The view of the screen on the App
![app_User](https://user-images.githubusercontent.com/47033518/56866276-f8494980-69f4-11e9-9799-d8194ca0a9d7.JPG)

 ## The code of the App

![app_code](https://user-images.githubusercontent.com/47033518/56866289-27f85180-69f5-11e9-939d-caa267aa6912.JPG)


