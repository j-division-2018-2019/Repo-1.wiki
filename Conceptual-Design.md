 
 # Problem Definition
Design a safe rope walking robot that should be cost-effective. The robot should move as fast as possible and should be light weighted. The robot should carry a maximum payload of 50 grams and The maximum volume of the robot should 12x8x8 cubic inches and The project should be completed within 3 months. The robot should be wireless and pick the payload and walk on the rope. The robot should notify the user when no load is placed and carry a payload in the cover. 

# Main functions
1 The robot should be able to walk on the rope and carry some payload

2 The robot should pick the payload and carry it and walk on the rope

3 The robot should notify the user when no load is placed

4 The robot should carry the payload which should be in cover



# User Interactions
User actions|System Behavior 
-|-|
Plugs the adapter or Battery|checks the status|
-----|Turns on the system|
User inputs the signal|Recives the signal|
-----| verifies the signal| 
-----|Send notification to attach the payload|
User Attaches the payload|Accepts the payload|
-----|verifies the payload|
-----|Takes the payload to the desired location|
-----|Sends the notification|
-----|Ask the user to pick or unpick the payload|
The user inputs the command to unpick|Accepts the input|
-----|Verifies the input|
-----|Sends the notification|
-----|Switches off the system|


# Black box Representation
![capture 1](https://user-images.githubusercontent.com/47033518/53170947-634a5e80-3607-11e9-8fad-992c413b5eee.JPG)


# Function tree representation
![capture 100](https://user-images.githubusercontent.com/47033518/53188572-b3d3b300-362b-11e9-833d-8d69cf48c7d2.JPG)




# Glass box Representation
![01](https://user-images.githubusercontent.com/47033518/53190091-de733b00-362e-11e9-9562-f6819b0966de.JPG)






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

# Conceptual Designs
# Design idea 1:
![whatsapp image 2019-02-27 at 2 04 30 pm](https://user-images.githubusercontent.com/47033518/53476752-26fc7f80-3a99-11e9-95b9-9309f55a13f9.jpeg)

# Design idea 2:
![whatsapp image 2019-02-27 at 2 04 31 pm](https://user-images.githubusercontent.com/47033518/53476837-56ab8780-3a99-11e9-88a4-9d51741a3c3e.jpeg)

# Design idea 3:
![whatsapp image 2019-02-22 at 1 25 42 pm](https://user-images.githubusercontent.com/47033518/53476916-88245300-3a99-11e9-8742-a1be567b94b6.jpeg)

# Design idea 4:
![whatsapp image 2019-02-27 at 2 03 45 pm](https://user-images.githubusercontent.com/47033518/53476958-a1c59a80-3a99-11e9-9ff3-4afb3051f848.jpeg)