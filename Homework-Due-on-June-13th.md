I’ve been struggling with both coding issues and mechanical issues. The first problem I ran into were that my wheels weren’t moving at all so I figured it had to do something with the wiring that’s happening on the breadboard. Unlike everyone else because my form is different it’s difficult to connect some wires in certain areas with the length of the wires being so limited. So I reconnected all of the circuitry again and the motors still weren’t moving. I checked if maybe the wheels were brushing up against the robot too much but it turns out there was nothing wrong so I figured it was probably because the front of the robot drags along the surface its placed on. So I made another wheel on the front of the robot so that it would have less traction and for the most part it really helps the robot except for the fact that it causes some tension when it turns. However the wheels only move when I gave the robot a push so I figured that it might be the code. 
	
That was when I realized that in the code I had some of the variables controlling the speed were set really low therefore it wasn’t enough power to move my robot. Now that the robot moved I also assumed that some of the HIGH and LOW variables were out of order and causing my robot to turn sporadically. Ironically it turns it was because my distance sensor was attached at an awkward angle forcing it to measure slightly upward rather than forward. However I can’t tell if it’s working or not because my robot is still having problems!!!! I fear it might be time for a new prototype. Now I realize that maybe if I have a better robot it would prove more helpful for my findings. On the bright side all the struggling I’ve been going through with the form of the robot will prove to be helpful for me when I decide the planning/troubleshooting for my final robot.
 
After all the reworking of the code and my robot the final code I got is: 

/*Troys thousandth attempt at coding
 */

 //Control Pins for the H-bridge
 const int enable1 = 6; // PWM pin for speed control
 const int in1 = 4;
 const int in2 = 2;
 const int enable2 = 9; // PWM pin for speed control
 const int in3 = 8;
 const int in4 = 7;
 //Control pins for ultrasonic distance sensor
 const int trigPin = 13;
 const int echoPin = 11;
 // Control pins light sensors
 const int leftLDR = A0;
 const int rightLDR = A1;

 void setup() {

   //control pins for ultrasonic sensor
   pinMode(trigPin, OUTPUT);
   pinMode(echoPin, INPUT);

   //control pins for the left motor
   pinMode( enable1, OUTPUT);
   pinMode( in1, OUTPUT);
   pinMode( in2, OUTPUT);

   //control pins for the right motor
   pinMode( enable2, OUTPUT);
   pinMode( in3, OUTPUT);
   pinMode( in4, OUTPUT);

   Serial.begin(9600);

 }

 void loop() {

   long distance;
   distance = measureDistance ();
   Serial.print (distance);
   Serial.println ("cm");

     // check validity of distance
     if (distance >= 200 || distance <= 0) {
     Serial.println("invalid values; heading into the unknown");
     goForward (200);
   }

   else  {
     if (distance > 50) {
       //take left light measurement
       //take right light measurement
       //go towards greater light for a short distance

         if (analogRead (leftLDR) > analogRead (rightLDR) ) {
           Serial.println ("going into the light");
           turnLeft (200);
           goForward (500);
         }
         else {
           Serial.println ("go to the light");
           turnRight (200);
           goForward (500);
         }

      } //end of case for distance more than 50

     else {
       goReverse (150);
     } //end of case for distance less than 50   
   } //end valid range case
 } //end loop

 //The section that follows is used to define the functions used in this code loop

   void goForward (int timeToMove) {
     //Go Forward fora certain abmount of time
     Serial.print ("Move forward for ");
     Serial.println (timeToMove); //both motors go forward
     digitalWrite (in1, HIGH);
     digitalWrite (in2, LOW);
     digitalWrite (enable1, HIGH);
     digitalWrite (in3, HIGH);
     digitalWrite (in4, LOW);
     digitalWrite (enable2, HIGH);
     delay (timeToMove); // wait then bot going forward
   }

    void turnLeft (int timeToMove) {
     Serial.print ("turn left for ");
     Serial.println (timeToMove);
     digitalWrite (in1, HIGH);
     digitalWrite (in2, LOW);
     analogWrite (enable1, 200);
     digitalWrite (in3, HIGH);
     digitalWrite (in4, LOW);
     analogWrite (enable2, 150);
     delay (timeToMove);
   }

   void turnRight (int timeToMove) {
     Serial.print ("turn right for ");
     Serial.println (timeToMove);
     digitalWrite (in1, HIGH);
     digitalWrite (in2, LOW);
     analogWrite (enable1, 150);
     digitalWrite (in3, HIGH);
     digitalWrite (in4, LOW);
     analogWrite (enable2, 200);
     delay (timeToMove);
   }

    void stopRobot (int timeToMove) {
      Serial.print ("stop for ");
      Serial.println (timeToMove); //both motors stop
      digitalWrite (in1, LOW);
      digitalWrite (in2, LOW);
      digitalWrite (enable1, LOW);
      digitalWrite (in3, LOW);
      digitalWrite (in4, LOW);
      digitalWrite (enable2, LOW);
      delay (timeToMove); // wait for humans to enjoy the bot stopping
   }

    void goReverse (int timeToMove) {
     //Go backward for a certain abmount of time
     Serial.print ("Move backwards for ");
     Serial.println (timeToMove); //both motors go in reverse
     digitalWrite (in1, LOW);
     digitalWrite (in2, HIGH);
     digitalWrite (enable1, HIGH);
     digitalWrite (in3, LOW);
     digitalWrite (in4, HIGH);
     digitalWrite (enable2, HIGH);
     delay (timeToMove); // wait for humans to enjoy the bot going in reverse
   }

   long measureDistance () {
     long duration, distance;

     // send wave
     digitalWrite(trigPin, LOW);
     delayMicroseconds(2); // low for 2 microseconds
     digitalWrite(trigPin, HIGH);
     delayMicroseconds(10); // high for 10 microseconds
     digitalWrite(trigPin, LOW);
     duration = pulseIn(echoPin, HIGH); // measure the time to the echo
     distance = (duration / 2) / 29.1; // calculate the distance in cm
     return distance;
   }

