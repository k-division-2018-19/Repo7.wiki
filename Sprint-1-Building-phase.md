
# Sub system Name- Activating Unit

### Fabrication plan
 1. Foam sheet: Cutting and Painting
 
### Interaction aspect details
1. Material Interaction:
components are Arduino mega 2560, 2 channel relay(2), 2 DC motors (60 rpm), jumper wires for the connection, bread board, Bluetooth module. 
2. Energy Interaction:
12 V battery gives the power supply to the motors, and 5V supply from the laptop/adapter/power bank is given to the Arduino. The bot can stop at any point as we can control the movement of the bot through the app. 
3. Data Interaction:
Program is uploaded on Arduino IDE and app created using MIT inventor app through which commands can be given.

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

![](https://user-images.githubusercontent.com/47082801/57247946-ce300100-705e-11e9-99ad-d65c6190c6fa.JPG)
             Fig.2:Subsystem 1: Activation unit
