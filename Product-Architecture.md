# Below are the Identified and Prioritized objectives for the Rope Walking robot

1 Safety

2 Cost-effective

3 speed

4 Light Weight

# Weightage for Prioritized objectives

Objectives|Weightage
-|-
Safety|8|
Cost effective|6
speed|4
Light Weight|3


### PUGH Chart

OBJECTIVES|WEIGHTAGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4
-|-|-|-|-|-
Safety|8|+|++|DATUM|-
Cost effective|6|-|0|DATUM|+
speed|4|0|-|DATUM|-
Light Weight|3|+|+|DATUM|0
+Score||11|19||9
-Score||6|4||12
Total||5|15|0|3

# The best-selected concept is design idea 2

# Justifications

Design Idea No|Objective|score given|Justification
-|-|-|-
1|Safety|8|The wheel mechanism is not safe compared to Sliding mechanism as it has high weight
||Cost effective|-6|rope walking robot with Sliding mechanism is much costlier than Wheel mechanism
||Speed|0|Both the wheel and sliding mechanism are of comparable speed
||Light weight|3|Sliding robot has light weight than wheel mechanism
2|Safety|16|The wheel mechanism is not safe compared to wheel and two bar mechanism  due to its high speed
||Cost effective|0|cost of rope walking robot with wheel and two bar mechanism  is comparable to Wheel mechanism
||Speed|-4|The wheel mechanism has much higher speed than wheel and two bar mechanism 
||Light weight|3|wheel and two bar mechanism  based robot has light weight than wheel mechanism based robot
3|Safety|DATUM||
||Cost effective|DATUM||
||Speed|DATUM||
||Light weight|DATUM||
4|Safety|-8|The wheel mechanism is safe compared to four bar mechanism due to its low speed
||Cost effective|6|cost of rope walking robot with four bar mechanism is reasonable compared to Wheel mechanism
||Speed|-4|The wheel mechanism has much higher speed than four bar mechanism
||Light weight|0|Four bar mechanism based robot has  weight comparable to than wheel mechanism based robot


# Clustering of the Glass box into sub systems
![capture](https://user-images.githubusercontent.com/47033518/53560716-06a0f380-3b73-11e9-88e9-4ce77a0cb32b.JPG)



# Identified sub system 
Slno|Sub system|Owners
-|-|-|
1|User interaction unit|[Karthik Patil](https://github.com/Karthikcpatil) |
2|Payload Handling  and Chassis unit|[Krutika](https://github.com/Krutika1047) |
3|Movement unit|[Megha](https://github.com/megha1059) And [Mudassir](https://github.com/mudassir1901) |

# Interaction Details 

### Sub system:1

Type of interactions|Sub system 2|sub system 3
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

 ### Sub  system :2

Type of interactions|Sub system 1|sub system 3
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


 ### sub system:3
Type of interactions|Sub system 1|sub system 2|
-|-|-
Energy Interaction|0|0|
Data Interaction|1|0|
Material Interaction|0|0|
Spatial Interaction|0|0|
1.No energy flows from user interaction unit to payload unit and movement unit

2. Data flow from the user interface to the movement unit as the user inputs the bot to move on the rope

3. There is no Material interaction between the user interface and Movement unit, payload unit 

4. There is no spatial interaction between the user interface and Movement unit, payload unit 