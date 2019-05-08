# Subsystem Name- Moving Unit

### Fabrication plan
sprint 2 includes the fabrication of sheet, this is designed as base in our project. required holes are made through driller(diameter of 4mm), sheet is made up of foam sheet. 4 motor clamps are attached at the ends of foam sheet, 2 DC geared motors are fixed to the clamps and 4 wheels are attached to the motors. movement is controlled by app. 

### Interaction aspect details
1. Material Interaction:
components used are Arduino mega 2560, jumper wires for connections, 2 channel relay, 2 geared DC motor(60 rpm), Bluetooth module, L clamp, 
2. Energy Interaction:
12v battery gives power supply to the motors , and 5v  supply from the laptop/adapter/power bank is given to the Arduino. The bot can move forward, backward, right, left movement using app. 
3. Data Interaction:<br>
The movement of the bot was designed according to the picture in CAD. Bluetooth controlled bot is controlled by using an android mobile phone. Here android phone is used as a transmitting device and Bluetooth module placed in the bot is used as a receiver. Android phone will transmit command using its inbuilt Bluetooth to the bot so that it can move in the required direction like moving forward, reverse, left, right and stop. This bot has 2 DC motors at its rear side. <br><br>The rear side motor is used for driving the car in the forward and backward direction. A Bluetooth module is used to receive the command from android phone and Arduino mega is used for controlling the whole system. A motor driver is connected to Arduino to run the bot.Motor drivers input pins are connected to arduinos digital pin number respectively. Here we have used 2 DC motors to drive the bot in which one motor is connected in output pin of motor driver and another motor is connected. A 6 volt Battery is also used to power the motor driver for driving motors.


### Program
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
              Fig.2:Subsystem 2: Moving unit

