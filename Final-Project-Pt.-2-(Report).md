Color blindness is a disability that is often overlooked by many because people with mild to severe color blindness never show symptoms of vulnerability and/or weakness. However, for some people having the disability can cause people to feel these ways whether they show it or not. Personally I always had trouble differentiating hues of color which is ironic seeing how I’m studying Interior Design. For the Arduino Robotics Class I wanted to create a robot that could sense color and display what the color is to help people with color blindness. 

Working with the form of the robot can be difficult when thinking about where the sensors are going to be placed in relationship to the breadboard. Fortunately because of working with the difficult form of my prototype I was able to plan out the shape of my robot beforehand in correspondence with the sensors, breadboard, and batteries. I wanted a simple form with hints of transparency that display the circuitry on the inside while protecting the circuit. Also learning from the prototype I created before I knew that the wheels couldn’t be place with the motors facing into the robot. 

After I had the form, all the sensors, and the concept I just needed the code which I received partially from what we did in class for the motors and the color sensing code Michael received from the company that produced the color sensor. Despite having both the codes that work, they didn’t have do what I actually wanted them to do so I had to do some observational investigations with the data it was outputting in the serial print monitor and some online investigation on how to work with the lcd display and motors. 

Working with the color sensors I had to copy down the numerical data being displayed for the Red, Green and Blue values. From what I comprehend the color sensor like the distance sensor sends waves and when the wave bounces back it gets information. The information it gets however displays different numbers in RGB values rather than cm. After doing investigation for about a half an hour with different hues of every color I was able to deduct certain assumptions from the data. Examples of this include with shades of Black the numerical values tend to be higher and also have the most Green, then blue, and finally red. In opposition, with a color like white where the numerical values were quite low, but also the Red, Green, and Blue values are fairly tiny and all close in relation to each other. 

When talking with Michael about how to get the robot to do what I want out of the information the color sensor is giving me he told me to use If statements along with the > and < symbols.

*			bool isPurple() {								*
  		color();

  		if (
    		( abs(red - blue) < 5) //  red and blue pretty close
    		&& (green  < 15) // and green is pretty small
    		&& (red > 40)   // and red (and blue) are pretty big
  		) {
    		// I think I have purplse
   		return (true);
  		}
 		else
    		return false;
*			}									*

However the methodology that was being used in the code was making the display only read everything as blue. So I then troubleshot and started from the beginning, but found no problems. At this point I basically had to figure out how I could manipulate the code in a way that I could keep the formatting correct, but manipulate it so that I could get different colors based off of what I observed. So then I observed what numerical values I got with Red, Green and Blue. After molding all the information I had gathered I realized I didn’t need to use numerical values for the RGB values I could use the same greater than and less than symbols Michael had shown me but with the actual words it understands. My first few attempts didn’t go too well however because I realized that the wiping out the digital write sequences in the code to condense it was confusing Arduino because the pins weren’t being accounted for. After the quick fix I was able to apply the data I got and manipulate the code to print purple.

*			else if (blue > red && blue < green)					*   
  		{  
   		Serial.println(" - (Purple Color)");  
   		digitalWrite(redLed, LOW);  
   		digitalWrite(greenLed, LOW);  
   		digitalWrite(blueLed, HIGH); // Turn BLUE LED ON  
*			}									*

	After making the robot able to sense purple I was ready to move on to the next color. The problem I was having is with my methodology was that if certain colors RGB values overlapped ( for example, follow the same order Red the highest, then Blue, then Green) then there would be no way to differentiate the color with code. This happened to be the case with Yellow and Orange because they are so close to each other in value and tone in general. So I decided to just go with Yellow. I realized that Yellow wasn’t showing up as accurately when I tried using the same method as I did with the rest of the colors though. It turns out it was because the 30 in the first line was to high of a value so I changed it to 20 (and then later to 15).

*			if (red < blue && red < green && red < 15)				*

After the change my new code for yellow worked!

*			 else if (green > red && green < blue)					*
  			{
    			Serial.println(" - (Yellow Color)");
    			digitalWrite(redLed, LOW);
    			digitalWrite(greenLed, HIGH); // Turn GREEN LED ON
    			digitalWrite(blueLed, LOW); 
 *			 }									*

I was unable to get other colors to work with this methodology since other colors tended to have RGB values that were equal to each other or the numerical values would be too different however I suspected that if I did try to get brown and white to work when looking at Michaels example they would look similar to this:

*			abs(red - blue - green) <3)						*

else if (( abs(red - blue) < 3) && (red - green) <3)  
  			{  
   			Serial.println(" - (White Color)");  
   			digitalWrite(redLed, LOW);  
   			digitalWrite(greenLed, HIGH); // Turn GREEN LED ON 
   			digitalWrite(blueLed, LOW); 

  			else if (red < green && green = blue) 
  			{  
  			Serial.println(" - (Brown Color)");  
   			digitalWrite(redLed, HIGH);  // Turn RED LED ON
   			digitalWrite(greenLed, LOW);
  			 digitalWrite(blueLed, LOW);  
*			  }									*

After being able to get my robot to read color I had to figure out how I would be able to get the lcd display to work, but after looking at various links online I couldn’t find any error messages that match mine. So I asked Scott for help since I knew he had experience with the display, unfortunately after messing with it for about 20 minutes he told me he would have to call it quits because he couldn’t figure it out. Ironically, the only reason the lcd display in the code was simple. After Michael troubleshot a few times it turned out it was just extra text that was in the code from the link given to me that needed to be removed.

	For the motors I did some minute tweaking to the coding so that the robot would turn to the display side that way the user doesn’t have to walk on the other side of the robot to see what is being displayed. I did that by messing with the delay and high and low settings and I got the final code which is.

*************************************************************************************
// Control pins for the right half of the H-bridge
const int enable2 = 9; // PWM pin for speed control
const int in3 = 8;
const int in4 = 7;

//other half
const int enable1 = 6; // PWM pin for speed control
const int in1 = 3;
const int in2 = 2;

//Control pins for ultrasonic distance sensor
const int trigPin = 12;
const int echoPin = 11;

/*
Color Sensor      Arduino
-----------      --------
VCC               5V
GND               GND
s0                8
s1                9
s2                12
s3                11
OUT               10
OE                GND
*/
const int s0 = A0;
const int s1 = A1;
const int s2 = A2;
const int s3 = A3;
const int out = A4;
// LED pins connected to Arduino
int redLed = 2;
int greenLed = 3;
int blueLed = 4;
// Variables
int red = 0;
int green = 0;
int blue = 0;

//Set Minimum Distance required for Bot to maintain from obstacles (in cm)
const int minimumDistance = 20;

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
//control for color sensor
pinMode(s0, OUTPUT);
pinMode(s1, OUTPUT);
pinMode(s2, OUTPUT);
pinMode(s3, OUTPUT);
pinMode(out, INPUT);
pinMode(redLed, OUTPUT);
pinMode(greenLed, OUTPUT);
pinMode(blueLed, OUTPUT);
digitalWrite(s0, HIGH);
digitalWrite(s1, HIGH);
}

void loop() {

long distance;
distance = measureDistance ();

// check validity of distance
if (distance >= 15 || distance <= 0) {
stopRobot (2000);
color();
Serial.print("R Intensity:");
Serial.print(red, DEC);
Serial.print(" G Intensity: ");
Serial.print(green, DEC);
Serial.print(" B Intensity : ");
Serial.print(blue, DEC);
//Serial.println();

if (red < blue && red < green && red < 15)
{
Serial.println(" - (Red Color)");
digitalWrite(redLed, HIGH); // Turn RED LED ON
digitalWrite(greenLed, LOW);
digitalWrite(blueLed, LOW);
}

else if (blue > red && blue < green)
{
Serial.println(" - (Purple Color)");
digitalWrite(redLed, LOW);
digitalWrite(greenLed, LOW);
digitalWrite(blueLed, HIGH); // Turn BLUE LED ON
}

else if (blue < red && blue < green)
{
Serial.println(" - (Blue Color)");
digitalWrite(redLed, LOW);
digitalWrite(greenLed, LOW);
digitalWrite(blueLed, HIGH); // Turn BLUE LED ON
}

else if (green < red && green < blue)
{
Serial.println(" - (Green Color)");
digitalWrite(redLed, LOW);
digitalWrite(greenLed, HIGH); // Turn GREEN LED ON
digitalWrite(blueLed, LOW);
}

else if (green > red && green < blue)
{
Serial.println(" - (Yellow Color)");
digitalWrite(redLed, LOW);
digitalWrite(greenLed, HIGH); // Turn GREEN LED ON
digitalWrite(blueLed, LOW);
}

else {
Serial.println();
}
delay(100);
digitalWrite(redLed, LOW);
digitalWrite(greenLed, LOW);
digitalWrite(blueLed, LOW);
}

else  {
if (distance < minimumDistance) {
//turn left, take measurement
//turn right, take measurement
//go towards greater distance

turnLeft (100);
int leftDistance = measureDistance();
turnRight (200);
int rightDistance = measureDistance();
turnLeft (100); //return to forward position

if (leftDistance >= 200
|| leftDistance <= 0
|| rightDistance >= 200
|| rightDistance <= 0)
{

}
else if (leftDistance > rightDistance) {
turnLeft (100);
}
else {
turnRight (100);
}
} //end of case for distance less than minimumDistance

//begin case for valid range with distance greater than minimumDistance
else  {
goForward (500);
}
} //end valid range case

}

//The section that follows is used to define the functions used in this code loop

void color()
{
digitalWrite(s2, LOW);
digitalWrite(s3, LOW);
//count OUT, pRed, RED
red = pulseIn(out, digitalRead(out) == HIGH ? LOW : HIGH);
digitalWrite(s3, HIGH);
//count OUT, pBLUE, BLUE
blue = pulseIn(out, digitalRead(out) == HIGH ? LOW : HIGH);
digitalWrite(s2, HIGH);
//count OUT, pGreen, GREEN
green = pulseIn(out, digitalRead(out) == HIGH ? LOW : HIGH);
}

void goForward (int timeToMove) {
//Go Forward for a certain amount of time
Serial.print ("Move forward for ");
Serial.println (timeToMove); //both motors go forward
digitalWrite (in1, HIGH);
digitalWrite (in2, LOW);
analogWrite (enable1, 150);
digitalWrite (in3, HIGH);
digitalWrite (in4, LOW);
analogWrite (enable2, 150);
delay (timeToMove); // wait for humans to enjoy the bot going forward
}

void turnLeft (int timeToMove) {
Serial.print ("turn left for ");
Serial.println (timeToMove);
digitalWrite (in1, HIGH);
digitalWrite (in2, LOW);
analogWrite (enable1, 150);
digitalWrite (in3, HIGH);
digitalWrite (in4, LOW);
analogWrite (enable2, 100);
delay (timeToMove);
}

void turnRight (int timeToMove) {
Serial.print ("turn right for ");
Serial.println (timeToMove);
digitalWrite (in1, HIGH);
digitalWrite (in2, LOW);
analogWrite (enable1, 100);
digitalWrite (in3, HIGH);
digitalWrite (in4, LOW);
analogWrite (enable2, 150);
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

// send the pulse
digitalWrite(trigPin, LOW);
delayMicroseconds(2); // low for 2 microseconds
digitalWrite(trigPin, HIGH);
delayMicroseconds(10); // high for 10 microseconds
digitalWrite(trigPin, LOW);
duration = pulseIn(echoPin, HIGH); // measure the time to the echo
distance = (duration / 2) / 29.1; // calculate the distance in cm
return distance;
}
************************************************************************************

In the future I definitely plan to add in the minor tweaking in the coding so that the lcd display actually reads out the colors. Maybe I might eventually take on the challenge of adding more colors to the robots knowledge, but to do so I need to practice more. During the experience I encountered a lot of mistakes that I didn’t bother to put down in this report such as wiring issues and mechanical issues because those were simple fixes, but are listed in my journal style report. I think in the future not choosing the easy route will pay off even though it didn’t necessarily pay off this time.



P.S. : For more insight, errors I incurred and the overall thought process of how my robot came to be see the journal style entry!!
