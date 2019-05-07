# Sub system name- Placing unit

### Fabrication plan
sprint 4 includes the fabrication of acrylic sheet through Lazer cutting. firstly two stands are made which is supported by 4 Lclamps(1/2) this is attached to arm. where holes are drilled and fixed through nuts and bolts at specific distance. A servo motor (MG995) is attached to the arm this movement is controlled by app.  

### Interaction aspect
1. Material Interaction:
2. Energy Interaction:
3. Data interaction:

### Program<br>
#include<Servo.h><br>
int pos2=90;<br>
Servo sb;<br>
void setup() {<br>
  // put your setup code here, to run once:<br>
  Serial.begin(9600);<br>
  sb.attach(4);<br>
 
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
![](https://user-images.githubusercontent.com/47082801/56914440-c1953100-6ad1-11e9-9003-e1a0594132f3.JPG)
### *Final product*
![](https://user-images.githubusercontent.com/47082801/57251101-a2b11480-7066-11e9-9acf-bac63e3bbef7.JPG)