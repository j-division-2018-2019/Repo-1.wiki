# User Interactions
User actions|System Behavior 
-|-|
Plugs the adapter or Battery|checks the status|
-----|Sends the signal|
User inputs the signal to switch on or off|Recives the signal|
-----| verify the signal| 
-----|Turns the system on|
-----|Send notification to attach the payload|
User Attaches the payload|Accepts the payload|
-----|verifies the payload|
-----|Takes the payload to the desired location|
-----|Sends the notification|
-----|Ask the user to pick or unpick the payload|
The user inputs the payload to unpick  |Accepts the input|
-----|Verifies the input|
-----|Sends the notification|
-----|Switches off the system|


# Black box Representation
![capture 10](https://user-images.githubusercontent.com/47033518/52967169-3dd31000-33cf-11e9-877f-40612aa92312.JPG)


# Tree function representation
![ft](https://user-images.githubusercontent.com/47033518/52961167-525bdc00-33c0-11e9-99f9-e66b79cdb455.JPG)




# Glass box Representation
![g box](https://user-images.githubusercontent.com/47033518/52960934-da8db180-33bf-11e9-9229-2fb451b39c13.JPG)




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
