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
![screenshot 25](https://user-images.githubusercontent.com/47112955/52899388-7cba6780-320f-11e9-8159-6121a96fc1ee.png)<br><br>
### Functions of the system:<br>
* The device is manually controlled by the user.
* It should move around easily to handle objects.
* It should have fast average time setup.
* The robot must lift the blocks.
* The robot should place blocks according to the users desire.
* It should turn off automatically when it is not in use.
* It should sense the obstacles as well as blocks.
* Notify the user.<br><br>
### The main 3 functions : 
* Activating the robot <br>
* Picking the blocks<br>
* Placing the blocks<br><br>
### Functional Tree<br>
![screenshot 28](https://user-images.githubusercontent.com/47112955/52914749-2bcf6f80-32f2-11e9-9ac9-c2ddbc7f0e19.png)
### Glass Box Representation : <br>
![screenshot 30](https://user-images.githubusercontent.com/47112955/52915418-e57e0e80-32f9-11e9-9bee-473688e30250.png)

## Morphological chart

|Sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|----|--------|-----|-----|-----|-------|
|1   |Switch ON or OFF the robot|Remote|Buttons/switch|Auto timer||
|2   |Picking and placing the block |Fork lift|Grippers|Rack and pinion|conveyor belt|
|3   |Sensors|ultrasonic|laser detection|Sound detection|
|4   |Indication|LED|Buzzer|Voice|Display|
|5   |Movement|Wheel|||
|6|Controller|remote|mobile|laptop|joystick|
|7|Communicating|Wi-Fi|Bluetooth|Wire|Signals|
<br>