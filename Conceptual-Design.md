# User Interactions
User actions|System Behavior 
-|-|
Plugs the adapter or Battery|Receives the signal|
-----|cheacks the status|
-----|Turns the system on|
-----|Ask the user to attach the payload|
User Attaches the payload|verifies the payload|
-----|Acepts the payload|
-----|locks the safety lock of the payload
-----|Sends the notification|
-----|Ask the user how much distances to be coverd|
User inputs distance|Accepts the input|
-----|Takes the payload to the desired location|
-----|Sends the notification|
-----|Ask the payload status|
user inputs the payload status|Verifies the input|
-----|Accepts the input|
-----|Removes the safety lock of the payload|
-----|Places the payload at desired location|
-----|Sends the notification|
-----|Switches off the system|


# Black box Representation
![expo_2](https://user-images.githubusercontent.com/47033518/52895650-84fcad80-31e3-11e9-8a49-d5ce7fa14b1a.JPG)

# Tree function representation
![team 1](https://user-images.githubusercontent.com/47033518/52916300-a48af780-3303-11e9-8dbb-b960292a7607.JPG)



# Glass box Representation
![conceptual desgin](https://user-images.githubusercontent.com/47033518/52898736-9c4d9200-3207-11e9-80e8-41b7317962a2.JPG)



# Morphological chart
Sl. No|Functions|Mean 1|Mean 2|Mean 3|Mean 4
-|-|-|-|-|-
1|Power Input|Batteries|Adapters|Solar Panel|UPS 
2|Sensing|Ultrasonic sensor|IR sensor|Sound sensor|Photo electric sensors
3|Accepting the Signal|Bluetooth|Wi-fi|RF Module|Arduino
4|Picking and unpicking	Robotic|gripper|Hook|Vertical platforms	
5|Controlling|Laptop|Mobile|Tablet|Remote
6|Mechanisms|Four bar mechanism|Wheel mechanism|Piston mechanism|
7|Indication after the payload is picked|LED's|Beep Sound|LCD|Vibrate
