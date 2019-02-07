# Need Statement 
There is a need of a smart machine which can move on rope and can carry some payload. 

 ## Introduction to our project
Throughout the history of robot development, most of the subjects are based on wheeled mobile robots and are moving on the floor.It is a robot that climbs along a rope and therefore can move across the space through the rope. This robot needs only a DC motor and two servo motors for the climbing operation.

Robotics is an exciting field in engineering and natural sciences. Robotics has already made a significant contribution to many industries with the widespread use of industrial robots for tasks such as assembly, welding, painting, and handling materials. In parallel, we have witnessed the emergence of special robots which can undertake assistive jobs, such as search and rescue, de-mining, surveillance, exploration, and security functions. Indeed, the interest in mobile machines, such as climbing and walking robots, has broadened the scope of investigation in robotics. 
 
# Some existing solutions for our project
# 1.Piston mechanism based robot
The conceptual design of the robot, which is based on a box-shaped compartment. fig 1 shows the main
parts of the robot that performed piston mechanism. Unlike most of other robots’ structures for which the bases were made
from metals’ frames, this rope climbing robot’s base frame is a box-shaped compartment made from perspex. Other
components and links are attached around the compartment to stabilize and lower its center of gravity to reduce the risk of
flipping while in motion. Besides functioning as the base frame, the compartment is also for storage purpose and can be
modified to fit with other applications such as gripper for pick-and-load operation. There are 2 clampers that made from
servo motors to make sure the robot climbs in the desired directions such as forward, backward, up, down, diagonal and
vertical direction. Other than the 2 servo motors used for controlling the climbing direction, an additional 1 unit of servo
motor is used to control the opening and closing of the compartment.
# Piston mechanism
the piston mechanism consists of crank, connecting rod and end bar. A DC motor is connected with
the crank to rotate it. When the crank is rotated, angular motion of the crank is converted into linear motion of the end bar
and input torque from the DC motor is transformed into linear force on the robot. In order for the linear motion to succeed,
the end bar is attached to a slider, as shown in Fig. 1b, so that the slider will guides the end to move in linear direction. Then,
with the help from the 2 clampers, the linear motion will be used to climb the rope.
# components of piston based rope climbing robot
1 Hand drill DC motor

2 Servo motors

3 Relay

4 Micro controller

5 DC voltage supply(5-12 V)

6 Relay

7 Limit switch

8 LED's

![Fig 1](http://www.simpleimageresizer.com/_uploads/photos/adf0d420/Rear-view-of-the-proposed-model.jpg)

[video for the piston based mechanism based robot](https://www.youtube.com/watch?v=m5gP6hXR28I)

# 2 Simple rope walking robot
It is a robot which can climb a rope.The idea was to reach ceiling but stop a few inches beneath for a couple of seconds and then go back down and also stop a few inches above the floor for a few seconds.It can be some kind of a delivery system for a small objects
# Possible upgrades
1 adding second sensor to simplify reading distance
2 extending the range of climbing by sorting distance in two distances
3 Adapting robot to various types of ropes by simplifying the installation on it
# components
 1 Ultrasonic sensor

2 Robo core

3 1 battery of 9 volts

4 servo motor

5 Pin cable

[video for the simple rope walking robot](https://www.youtube.com/watch?v=pgtKwCLNf2Y)

# 3 Rope climbing robot with surveillance capability

# Design of the Proposed Rope Climbing Robot 

In all rope climbing robots two aspects are important,
grip on the rope and smoothness while movement.
These two characteristics are important to carry a
weight with a robot and easily to maintain an overall
stability of the robot. The designed robot is planned to
climb ropes vertically and horizontally and can be
manually controlled through a wireless transceiver
regardless of the nature of the rope or characteristics
such as size of the rope, whether the rope vertical or
horizontal directional and whether the rope is having
some obstacles like knots or bend at some points on the
rope. The robot is planned to have, the design is simple
as possible and overall cost is minimized for use the
robot in practical situations.
In all rope climbing robots two aspects are important,
grip on the rope and smoothness while movement.
These two characteristics are important to carry a
weight with a robot and easily to maintain an overall
stability of the robot. The designed robot is planned to
climb ropes vertically and horizontally and can be
manually controlled through a wireless transceiver
regardless of the nature of the rope or characteristics
such as size of the rope, whether the rope vertical or
horizontal directional and whether the rope is having
some obstacles like knots or bend at some points on the
rope. The robot is planned to have, the design is simple
as possible and overall cost is minimized for use the
robot in practical situations.
In all rope climbing robots two aspects are important,
grip on the rope and smoothness while movement.
These two characteristics are important to carry a
weight with a robot and easily to maintain an overall
stability of the robot. Our designed robot is planned to
climb ropes vertically and horizontally and can be
manually controlled through a wireless transceiver
regardless of the nature of the rope or characteristics
such as size of the rope, whether the rope vertical or
horizontal directional and whether the rope is having
some obstacles like knots or bend at some points on the
rope. The robot is planned to have, the design is simple
as possible and overall cost is minimized for use the
robot in practical situations.
#  components
1 micro controller

2 Dc motor dropping

3 Dc motor(porsche)

4 IR sensors

5 RF modules

6 Decoders

7 Relays

8 Remote control

9 Battery

10 Camera

[video for the rope climbing robot with surveillance capability](https://www.youtube.com/watch?v=6WCSvenmQAg)

# 4 Wheel mechanism based rope walking robot
# Design of the robot
The design of a rope climbing robot was an exercise in bio-mimicry, an attempt in copying
the exact motion of a sloth bear while climbing. The advantages of bio-mimicry are well
known, but the true justification is that since much of the proposed robotic behavior already
has precise analogies in nature, it is reasonable to copy them for our applications. Biological
systems, having evolved over millions of years, provide us proven and efficient solutions to
problems of navigation, motion, sensing and searching. Such a design based on a biological
organism, if perfected, would be much better than its conventional counterparts. The design
which results from this exercise is quite robust, versatile and has many potential applications
in industry.
The design of the gripper is an essential part of the rope climbing robot. During the vertical
climb, the gripper has to bear the entire weight of the robot and the payload. This, is the main
consideration for the design of the gripper. The gripping mechanism can be approximated by
another four-bar mechanism. This mechanism is to be attached to links 4 and 5 of the
backbone. 

[Video of wheel mechanism based rope climbing robot](https://www.youtube.com/watch?v=z61yruDM2vg)

![Image of the wheeled rope walking robot](http://www.simpleimageresizer.com/_uploads/photos/2e106868/download_3.jpg)
# 5 Robo sloth-A rope climbing robot

# Design of the robot

SLOTH is a robot that is used for rope climbing. Studying the anatomy and moving of a real biological sloth animal has inspired SLOTH's mechanical design and its climbing gaits. SLOTH robot is constructed by three small servos and is controlled through an SSC II serial servo controller. The maximum climbing speed of this 0,25Kgr and 20cm long robot is 60 meters per hour. SLOTH robot can be used as a telepresence robotic system by carrying a small video camera to offer "visual access" in places where access by human presence is difficult and dangerous (like earthquake affected buildings, poisonous and toxic gas trapped rooms etc).
The robot's control software (Control Panel) has been developed in Visual Basic 6. The program's GUI includes eight buttons for the easy control of the robot. The "Port" button is used for the definition of the serial port and the "Mode" button is used to define if the robot will climb only one step at a time or it will climb continuously. The "Grab" and "Release" buttons are used for the preparation of the rope and the "Climb Up", "Climb Down" and "Stop Climb" buttons are used for the climbing.

![Image for the robo sloth](http://www.simpleimageresizer.com/_uploads/photos/2e106868/download_2.jpg)

[Video of Robo sloth rope walking robot](https://www.youtube.com/watch?v=rBT2Zo-PL0w)