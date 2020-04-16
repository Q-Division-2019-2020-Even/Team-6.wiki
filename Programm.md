code
// Include Libraries<br>
#include "Arduino.h"<br>
#include "DCMotor.h"<br>
#include "Relay.h"<br>
#include "Servo.h"<br>


// Pin Definitions<br>
#define DCMOTOR_1_PIN_COIL1  5<br>
#define DCMOTOR_2_PIN_COIL1  6<br>
#define DCMOTOR_3_PIN_COIL1  9<br>
#define DCMOTOR_4_PIN_COIL1  10<br>
#define RELAYMODULE1_1_PIN_SIGNAL  2<br>
#define RELAYMODULE2_2_PIN_SIGNAL  3<br>
#define SERVO360MICRO_PIN_SIG  4<br>



// Global variables and defines<br>

// object initialization<br>
DCMotor dcMotor_1(DCMOTOR_1_PIN_COIL1);<br>
DCMotor dcMotor_2(DCMOTOR_2_PIN_COIL1);<br>
DCMotor dcMotor_3(DCMOTOR_3_PIN_COIL1);<br>
DCMotor dcMotor_4(DCMOTOR_4_PIN_COIL1);<br>
Relay relayModule1_1(RELAYMODULE1_1_PIN_SIGNAL);<br>
Relay relayModule2_2(RELAYMODULE2_2_PIN_SIGNAL);<br>
Servo servo360Micro;<br>


// define vars for testing menu<br>
const int timeout = 10000;       //define timeout of 10 sec<br>
char menuOption = 0;<br>
long time0;<br>

// Setup the essentials for your circuit to work. It runs first every time your circuit is powered with electricity.
void setup() <br>
{
    // Setup Serial which is useful for debugging<br>
    // Use the Serial Monitor to view printed messages<br>
    Serial.begin(9600);<br>
    while (!Serial) ; // wait for serial port to connect. Needed for native USB<br>
    Serial.println("start");<br>
    
    
    menuOption = menu();<br>
    
}

// Main logic of your circuit. It defines the interaction between the components you selected. After setup, it runs over and over again, in an eternal loop.<br>
void loop() <br>
{
    
    
    if(menuOption == '1') {
    // DC Motor - Hobby Motor Gear #1 - Test Code
    // The DC motor will turn on and off for 4000ms (4 sec)
    dcMotor_1.on(200);<br>                        // 1. turns on
    delay(4000);<br>                             // 2. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.
    dcMotor_1.off();                   // 3. turns off<br>
    delay(4000);                             // 4. waits 4000 milliseconds (4 sec). change the value in the brackets<br> (4000) for a longer or shorter delay.<br>

    }
    else if(menuOption == '2') <br>{
    // DC Motor - Hobby Motor Gear #2 - Test Code
    // The DC motor will turn on and off for 4000ms (4 sec)
    dcMotor_2.on(200); <br>                       // 1. turns on
    delay(4000);           <br>                  // 2. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.<br>
    dcMotor_2.off();        <br>               // 3. turns off
    delay(4000);                <br>             // 4. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.<br>

    }
    else if(menuOption == '3') <br>{
    // DC Motor - Hobby Motor Gear #3 - Test Code
    // The DC motor will turn on and off for 4000ms (4 sec)<br>
    dcMotor_3.on(200);                        // 1. turns on<br>
    delay(4000);                             // 2. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.<br>
    dcMotor_3.off();                     <br>  // 3. turns off
    delay(4000);                             <br>// 4. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.<br>

    }
    else if(menuOption == '4') <br>{
    // DC Motor - Hobby Motor Gear #4 - Test Code
    // The DC motor will turn on and off for 4000ms (4 sec)<br>
    dcMotor_4.on(200);                        // 1. turns on<br>
    delay(4000);                             // 2. waits 4000 milliseconds (4 sec). change the value in the brackets<br> (4000) for a longer or shorter delay.<br>
    dcMotor_4.off();<br>                       // 3. turns off
    delay(4000);        <br>                     // 4. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.<br>


}
    else if(menuOption == '5')<br> {
    // Relay Module #1 - Test Code
    // The relay will turn on and off for 500ms (0.5 sec)
    relayModule1_1.on();       // 1. turns on
    delay(500);             // 2. waits 500 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.<br>
    relayModule1_1.off();      // 3. turns off.
    delay(500);             // 4. waits 500 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.<br>
    }
    else if(menuOption == '6') {
    // Relay Module #2 - Test Code
    // The relay will turn on and off for 500ms (0.5 sec)
    relayModule2_2.on();       // 1. turns on<br>
    delay(500);             // 2. waits 500 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.<br>
    relayModule2_2.off();      // 3. turns off.<br>
    delay(500);             // 4. waits 500 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.<br>
    }
    else if(menuOption == '7') {
    // Continuous Rotation Micro Servo - FS90R - Test Code
    // The servo will rotate CW in full speed, CCW in full speed, and will stop  with an interval of 2000 milliseconds (2 seconds)<br> 
    servo360Micro.attach(SERVO360MICRO_PIN_SIG);<br>         // 1. attach the servo to correct pin to control it.
    servo360Micro.write(180);<br>  // 2. turns servo CW in full speed. change the value in the brackets (180) to change the speed. As these numbers move closer to 90, the servo will move slower in that direction.
    delay(2000); <br>                             // 3. waits 2000 milliseconds (2 sec). change the value in the brackets (2000) for a longer or shorter delay in milliseconds.
    servo360Micro.write(0);    // 4. turns servo CCW in full speed. change the value in the brackets (0) to change the speed. As these numbers move closer to 90, the servo will move slower in that direction.
    delay(2000);                              // 5. waits 2000 milliseconds (2 sec). change the value in the brackets (2000) for a longer or shorter delay in milliseconds.
    servo360Micro.write(90);<br>    // 6. sending 90 stops the servo 
    delay(2000);                              // 7. waits 2000 milliseconds (2 sec). change the value in the brackets (2000) for a longer or shorter delay in milliseconds.
    servo360Micro.detach();                    // 8. release the servo to conserve power. When detached the servo will NOT hold it's position under stress.<br>
    }
    
    if (millis() - time0 > timeout)
    {
        menuOption = menu();<br>
    }
    
}



// Menu function for selecting the components to be tested
// Follow serial monitor for instrcutions
char menu()<br>
{

    Serial.println(F("\nWhich component would you like to test?"));<br>
    Serial.println(F("(1) DC Motor - Hobby Motor Gear #1"));<br>
    Serial.println(F("(2) DC Motor - Hobby Motor Gear #2"));<br>
    Serial.println(F("(3) DC Motor - Hobby Motor Gear #3"));<br>
    Serial.println(F("(4) DC Motor - Hobby Motor Gear #4"));<br>
    Serial.println(F("(5) Relay Module #1"));<br>
    Serial.println(F("(6) Relay Module #2"));<br>
    Serial.println(F("(7) Continuous Rotation Micro Servo - FS90R"));<br>
    Serial.println(F("(menu) send anything else or press on board reset button\n"));<br>
    while (!Serial.available());<br>
<br>

// Read data from serial monitor if received
    while (Serial.available())<br> 
    {
        char c = Serial.read();<br>
        if (isAlphaNumeric(c)) <br>
        {   
            
            if(c == '1') <br>
          Serial.println(F("Now Testing DC Motor - Hobby Motor Gear #1"));<br>
        else if(c == '2') <br>
          Serial.println(F("Now Testing DC Motor - Hobby Motor Gear #2"));<br>
        else if(c == '3') <br>
          Serial.println(F("Now Testing DC Motor - Hobby Motor Gear #3"));<br>
        else if(c == '4') <br>
          Serial.println(F("Now Testing DC Motor - Hobby Motor Gear #4"));
        else if(c == '5') <br>
          Serial.println(F("Now Testing Relay Module #1"));
        else if(c == '6') <br>
          Serial.println(F("Now Testing Relay Module #2"));
        else if(c == '7') <br>
          Serial.println(F("Now Testing Continuous Rotation Micro Servo - FS90R"));
            else<br>
            {
                Serial.println(F("illegal input!"));
                return 0;<br>
            }
            time0 = millis();
            return c;<br>
        }
    }
}