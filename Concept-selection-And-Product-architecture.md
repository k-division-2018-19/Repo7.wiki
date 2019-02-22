# Concept selection<br><br>
### Design idea 1

![whatsapp image 2019-02-19 at 3 19 29 pm](https://user-images.githubusercontent.com/47112955/53143748-61f54380-35bf-11e9-8d76-54a65d795371.jpeg)

### Design idea 2
![img_20190219_113413](https://user-images.githubusercontent.com/47112955/52999869-ef645680-344c-11e9-957e-7e9862726bd5.jpg)



### Design idea 3

![img_20190219_113421](https://user-images.githubusercontent.com/47112955/52999965-32262e80-344d-11e9-830b-30fe700e7329.jpg)



### Design idea 4
![img20190221191335](https://user-images.githubusercontent.com/47112955/53173842-790f5200-360e-11e9-80a6-83d4bd1ab8a0.jpg)

### Design idea 5

![img_20190219_113404](https://user-images.githubusercontent.com/47112955/52999747-998fae80-344c-11e9-8b0d-3d550eb870dc.jpg)<br>
# **Identified & Prioritized Objectives**
1.Safety<br>
2.Stable<br>
3.constructing firm castle<br>
4.Portability<br>
5.user friendly<br>

# **Weightage for stated objectives**<br>
|Objectives|Weightage|
|----------|---------|
|Safety|9|
|Stable|8|
|constructing firm castle|7|
|Portability|5|
|user friendly|4|

# PUGH Chart
|Objectives|Design 1|Design 2|Design 3|Design 4|Design 5|
|----------|--------|--------|--------|--------|------|
|Safety    |0      |-       |0       |Datum   |+|
|Stable|0   |+       |0       |Datum|0|
|construct a firm castle  |-      |   --|+      |Datum   |--|
|portability   |0      |-      |+        |Datum|-|
|User Friendly | -      | -    | -        |Datum|--|
|+ score    |  0   |8      |12      |0|9|
|- score    |11      |25       |5       |0|27|
|Total      |-11    | -17     |7     |0|-18|

**The best concept selected is 3.**

# Justification 
|Design Idea no.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|1|Safety|0|It holds the object with the help of vacuum suction method that holds the object firmly.|
| |Stable|0|It is freely standable doesn't need any support |
| |Constructing a firm castle|-|Placing the blocks and maintaining the timing would be difficult.|
| |portability|0|since it is of moderate weight and comes with wheels ,it is portable|
||User friendly|-|Controlling  the robot would be difficult|
| | | | |
| | | | |
|2|Safety|-|The system is not safe as objects may slide & fall from the holder while moving.|
| |Stable|+|It doesn't require any support for system to be placed.|
| |Constructing a firm castle|--|Placing the blocks is difficult and it may also disturb the already placed blocks|
| |portability|-|It has big body and fork lift mechanism so it won't be easy take it another place.|
||User friendly|-|Controlling  the robot would be difficult as it can't place the blocks properly|
| | | | |
| | | | |
|3|Safety|0|It holds the object with the help of grippers that holds the object firmly.|
| |Stable|0|It is freely standable doesn't need any support|
| |Constructing a firm castle|+|Since it comes with grippers it would be easy to hold the blocks and place the blocks.|
| |portability|+|since it is of moderate weight and comes with wheels ,it is portable|
||User friendly|-|control the gripper the arm would be difficult.|
| | | | |
| | | | |
|5|Safety|+|It holds the object with the help of grippers that holds the object firmly.|
| |Stable|0|It has wide base so it is stable.|
| |Constructing a firm castle|--|It won't be able to build castle of big height and can disturb the blocks while placing another block.|
| |portability|-|It has caterpillar mechanism for moving which is slow and weight would be bit high .|
||User friendly|--|it don't have 360 rotation and controlling the caterpillar track and gripper is quite difficult.|




![Clustering](https://user-images.githubusercontent.com/47082801/53184129-846c7880-3622-11e9-8ab9-ca6bb8f166aa.png)



# Identified Sub Systems
1. Power Unit
2. Sensing Unit
3. Pick & Place Unit

# Interaction Details
1. Power Unit

|Power unit|Interactions|Sensing Unit|Pick & Place Unit|
|----------|------------|------------|-----------------|
||Material|No|No|
||Energy|Yes|Yes|
||Data|No|No|
||Spatial|No|Yes|

# Justification

*There is flow of power to the sensing unit for functioning.

*Power is required to pick and place the blocks to respective place.

*Power is required for the movement of the parts to pick and place the blocks to build castle. 

2.Sensing Unit

|Sensing Unit|Interactions|Power Unit|Pick & Place Unit|
|------------|------------|----------|-----------------|
||Material|No|Yes|
||Energy|Yes|No|
||Data|No|Yes|
||Spatial|No|No|

# Justification

*As the sensor sense the object the system picks & places the block.

*Power is supported to sensing unit for its working.

*Proper data input is provided from sensor to pick & place unit.

3.Pick & Place unit

|Pick & Place Unit | Interactions| Power Unit| Sensing Unit|
|------------------|-------------|-----------|-------------|
||Material|No|Yes|
||Energy|Yes|Yes|
||Data|No|Yes|
||spatial|No|No|

# Justification:

*As the sensor sense the object the pick & place unit picks it to required area.

*As the system begins to start it acquires power requirement from power supply unit.

*Power supply is needed for both pick & place unit and sensing unit to operate.

*Data is sent from sensing unit to system.

# COMPONENT HIERARCHY<br>
![screenshot 40](https://user-images.githubusercontent.com/47112955/53226406-e8358680-36a0-11e9-8633-de3937df7fc6.png)


# FUNCTIONAL TREE