# Concept generation
### **Problem Definition:**<br>
**"Design a castle building  robot for an upcoming project competition which is safe and stable ,should build a firm castle , easily operable, and also it should be portable.Robot must be able to handle blocks of size 4cm*4cm whose weight is 20g-70g. The self weight of the robot must be below 7kg and the cost of it should not  exceed Rs.4000.Robot should build castle upto height 18cm .The robot should move around easily to build a castle according to user's wish.The building process should be quick and should be controlled manually .The robot must lift the blocks and place it according to the users desire.It should turn off automatically when it is not in use,It should sense the obstacles& Notify the user."**<br><br>


### Inputs,Outputs of the system . <br>
|Inputs|Outputs|
|-------|------|
|Electrical energy|Mechanical Energy|
|Command (instruction)|Movement and pick and place action|
|Blocks|Desired castle|<br><br>
### Black  Box representation<br>
![screenshot 25](https://user-images.githubusercontent.com/47112955/52899388-7cba6780-320f-11e9-8159-6121a96fc1ee.png)<br>

|User actions|System action|
|-------------------------|------------------------------------|
|Switching ON the power button| * Take power supply from the source|
|                             | * Indication |
|Moving the robot towards the block| * Move as the instructions given|
| |* sensing the block and indication|
|Picking the object through remote control| Pick as the instructions given|
|Moving the robot towards the required area|Move as the instructions given while holding the block|
|Placing the block|Place the block in required area|
|Switching OFF the power button|Stop taking power supply|
|                              |Indication|<br><br>
### Functional Tree<br>
![screenshot 28](https://user-images.githubusercontent.com/47112955/52914749-2bcf6f80-32f2-11e9-9ac9-c2ddbc7f0e19.png)
### Glass Box Representation : <br>

![screenshot 34](https://user-images.githubusercontent.com/47112955/53000576-bc22c700-344e-11e9-9b30-8491bebaadfc.png)


## Morphological chart

|Sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|----|--------|-----|-----|-----|-------|
|1   |Switch ON or OFF the robot|Remote|Buttons/switch|Auto timer||
|2   |Picking and placing the block |Fork lift|Grippers|Rack and pinion| * robotic arm|
| | | | | | * Vacuum sucker |
| | | | | | * Electromagnetic picker |
|3   |Sensors|ultrasonic|laser detection|IR sensor|
|4   |Indication|LED|Buzzer|Voice|Display|
|5   |Movement|Wheel|roller|caterpillar track|
|6|Controller|remote|mobile|laptop|joystick|
|7|Communicating|Wi-Fi|Bluetooth|Wire|Signals|
<br>

## **Designs**<br>


### Design idea 1
![img_20190219_113404](https://user-images.githubusercontent.com/47112955/52999747-998fae80-344c-11e9-8b0d-3d550eb870dc.jpg)


### Design idea 2
![img_20190219_113413](https://user-images.githubusercontent.com/47112955/52999869-ef645680-344c-11e9-957e-7e9862726bd5.jpg)



### Design idea 3

![img_20190219_113421](https://user-images.githubusercontent.com/47112955/52999965-32262e80-344d-11e9-830b-30fe700e7329.jpg)



### Design idea 4
![img_20190219_113430](https://user-images.githubusercontent.com/47112955/53000058-7285ac80-344d-11e9-8e55-959a656b61e2.jpg)

### Design idea 
![img_20190219_113444](https://user-images.githubusercontent.com/47112955/52999439-c394a100-344b-11e9-95c3-9980e2300984.jpg)