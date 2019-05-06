## There are 3 sprints in our project:

1. Activating & Moving unit
2. Picking unit(gripper)
3. Placing unit(robotic arm)

# Sprint 1
# Sub system Name- Activating & Moving unit

### Fabrication plan
sprint 1 includes the fabrication of sheet, this is designed as base in our project. required holes are made through driller(diameter of 4mm), sheet is made up of foam sheet. 4 motor clamps are attached at the ends of foam sheet, 2 DC geared motors are fixed to the clamps and 4 wheels are attached to the motors. movement is controlled by app. 

### Interaction aspect details
1. Material Interaction:
2. Energy Interaction:
3. Data Interaction:

### Program<br>
void setup() {<br>
  // put your setup code here, to run once:<br>
  Serial.begin(9600);<br>
  pinMode(7,OUTPUT);<br>
 pinMode(8,OUTPUT);<br>
  pinMode(11,OUTPUT);<br>
   pinMode(12,OUTPUT);<br>
}
<br>
void loop() {<br>
  // put your main code here, to run repeatedly:<br>
   char data;<br>
   data=Serial.read();<br>
   Serial.println(data);<br>
   switch(data)<br>
   {

    case '1':
    digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(11,HIGH);
    digitalWrite(12,LOW);
    delay(100);
     digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
    delay(200);
    break;
    
    case '2':
       digitalWrite(7,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,HIGH);
    delay(100);
        digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
     delay(200);
    break;
    
     case '4':
      digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,LOW);
    delay(100);
      digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
     delay(200);
    break;
   case '3':

       digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
    delay(100);
       digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
     delay(200);
    break;
   
    case '5':
       digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
    delay(100);
    break;
    
    default:
     digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);
    delay(100);
    
   }
        
 
   
}
### sub system photo
![](https://user-images.githubusercontent.com/47082801/56757387-afee1980-67b1-11e9-95af-c41d7653808d.JPG)
              Fig.1:Subsystem 2: Moving unit


![](https://user-images.githubusercontent.com/47082801/57247946-ce300100-705e-11e9-99ad-d65c6190c6fa.JPG)
             Fig.2:Subsystem 1: Activation unit
