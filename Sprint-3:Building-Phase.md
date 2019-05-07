# Sub system name- Picking unit
### Fabrication plan
sprint 2 includes gripper which is made up of acrylic sheet, then through lazer cutting required parts and holes are made. these parts are assembled and are fixed by the nuts and bolts. servo motor is attached to the gripper for the movement.

### Interaction aspect 
1. Material Interaction:
2. Energy Interaction:
3. Data Interaction:

### Program



#include<Servo.h><br>
int pos1=0,pos2=90;<br>
Servo sb;<br>
void setup() {<br>
  // put your setup code here, to run once:<br>
  Serial.begin(9600);<br>
  sb.attach(5);<br>
 
}<br>

void loop() {<br>
  // put your main code here, to run repeatedly:<br>
   char data;<br>
   data=Serial.read();<br>
   Serial.println(data);<br>
   switch(data)<br>
   {
   
    case '6' :
    
      
    pos1=pos1+10;
    sb.write(pos1);
    delay(100);

   
    break;
    case '7':
   
    pos1=pos1-10;
    sb.write(pos1);
    delay(100);
    break;
  
   }
        
  
   
}

### Sub system photo
![](https://user-images.githubusercontent.com/47082801/56757489-fb082c80-67b1-11e9-8c09-ba6b843952b4.JPG)
                              Fig.3:Subsystem 3: Picking unit