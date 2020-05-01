code



/*
    Input instuctions :-
    *To move the base by 10cm forward - 'a'<br>
    *To move the base by 10cm back - 'b'<br>
    *To rotate the base 60 degrees clockwise - 'c'<br>
    *To rotate the base 60 degrees anti-clockwise - 'd'<br>
    *To lower the 1nd Arm by 4 sec - 'e' (dc motor anti clock wise rotation)<br>
    *To raise the 1nd Arm by 4 sec - 'f' (dc motor clockwise rotation)<br>
    *To lower the 2nd Arm by 4 sec - 'g'(dc motor anti clock wise rotation)<br>
    *To raise the 2nd Arm by 4 sec - 'h' (dc motor clockwise rotation)<br>
    *To make the Gripper to hold the Object - 'i'<br>
    *To make the Gripper to leave the Object - 'j'<br>
    
*/
#include <Servo.h><br>

void setup() <br>
{
  Serial.begin(9600);<br>
  pinMode(13,OUTPUT);  //Lead Screw Motor<br>
  pinMode(8,OUTPUT);  //Lead Screw Motor<br>
  pinMode(12,OUTPUT);  //Base Rotation Motor<br>
  pinMode(7,OUTPUT);  //Base Rotation Motor<br>
  pinMode(10,OUTPUT); //1nd Arm Bending Motor<br>
  pinMode(5,OUTPUT); //1nd Arm Bending Motor<br>
  pinMode(11,OUTPUT);//2nd Arm Bending Motor<br>
  pinMode(6,OUTPUT);//2nd Arm Bending Motor<br>
   Grip.attach(31);  // Configures the Servo in Gripper onto pin 31 with Servo object<br>
}
void loop() <br>
{
  char data=Serial.read();  //Reads the Input from the Serial Monitor which is obtained through Bluetooth Module<br>
  if(data=='a')<br>
  {
    digitalWrite(13,HIGH); //Rotates the Lead Screw Motor Clockwise for 20 Seconds <br>
    digitalWrite(8,LOW);  //Makes the Base move forward by 10cm<br>
    delay(20000);<br>
    digitalWrite(13,LOW);  //Stops the Motor<br>
    digitalWrite(8,LOW);<br>
  }
  else if(data=='b')<br>
  {
    digitalWrite(13,LOW); //Rotates the Lead Screw Motor Anti-Clockwise for 20 Seconds <br>
    digitalWrite(8,HIGH); //Makes the Base to come back by 8cm<br>
    delay(20000);<br>
    digitalWrite(13,LOW);  //Stops the Motor<br>
    digitalWrite(8,LOW);<br>
  }
  else if(data=='c')<br>
  {
    digitalWrite(12,HIGH); //Rotates the Motor placed on the Base Clockwise for 1 second<br>
    digitalWrite(7,LOW);  //Rotates the Base Clockwise by 60 degrees <br>
    delay(1000);<br>
    digitalWrite(12,LOW);  //Halts the Rotation of the Base<br>
    digitalWrite(7,LOW);<br>
  }
   else if(data=='d')<br>
  {
    digitalWrite(12,LOW); //Rotates the Motor placed on the Base Anti-Clockwise for 1 second<br>
    digitalWrite(7,HIGH); //Rotates the Base Anti-Clockwise by 60 degrees <br>
    delay(1000);<br>
    digitalWrite(12,LOW);  //Halts the Rotation of the Base<br>
    digitalWrite(7,LOW);<br>
  }
   else if(data=='e')<br>
  {
    digitalWrite(11,HIGH); //Rotates the Motor placed between 1st and 2nd Arm, Clockwise for 800 milli-seconds<br>
    digitalWrite(6,LOW); //Lowers the 2nd Arm by 40 degrees <br>
    delay(800);
    digitalWrite(11,LOW);  //Halts the Movement of 2nd Arm<br>
    digitalWrite(6,LOW);<br>
  }<br>
   else if(data=='f')<br>
  {
    digitalWrite(11,LOW); //Rotates the Motor placed between 1st and 2nd Arm, Anti-Clockwise for 800 milli-seconds<br>
    digitalWrite(6,HIGH); //Raises the 2nd Arm by 40 degrees <br>
    delay(800);<br>
    digitalWrite(11,LOW);  //Halts the Movement of 2nd Arm<br>
    digitalWrite(6,LOW);<br>
  }
   else if(data=='g')<br>
  {
    digitalWrite(10,HIGH); //Rotates the Motor placed between 1st and 2nd Arm, Clockwise for 800 milli-seconds<br>
    digitalWrite(5,LOW); //Lowers the 2nd Arm by 40 degrees <br>
    delay(800);
    digitalWrite(11,LOW);  //Halts the Movement of 2nd Arm<br>
    digitalWrite(5,LOW);<br>
  }<br>
   else if(data=='h')<br>
  {
    digitalWrite(11,LOW); //Rotates the Motor placed between 1st and 2nd Arm, Anti-Clockwise for 800 milli-seconds<br>
    digitalWrite(5,HIGH); //Raises the 2nd Arm by 40 degrees <br>
    delay(800);<br>
    digitalWrite(11,LOW);  //Halts the Movement of 2nd Arm<br>
    digitalWrite(5,LOW);<br>
  }
  else if(data=='i') // Clenches the gripper<br>
  {
    for(gripos=0; gripos<=90; armpos++) //loop to increment the position of Servo in each iteration by 1 degree upto 90 degree<br>
        {
          Grip.write(armpos);  //Commands the Toy Servo in Gripper to go to the position in variable 'gripos'
          delay(10);  //Waits 10 milli-seconds to go to that position<br>
        }
  }<br>
  else if(data=='j') //Un-Clenches the Gripper<br>
  {
    for(gripos=90; gripos>=0; armpos--) //loop to decrement the position of Servo in each iteration by 1 degree upto 0 degree<br>
        {
          Grip.write(armpos);  //Commands the Toy Servo in Gripper to go to the position in variable 'gripos'
          delay(10);  //Waits 10 milli-seconds to go to that position<br>
        }
  }