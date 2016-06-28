
CODE MICHEAL SHOWED ME ONLY CAME UP AS BLUE COLOR

WENT BACK TO ORIGINAL CODE

TRIED IT WITHOUT DIGITAL WRITE SEQUENCES AND COLOR READING WERENT AS ACCURATE ( TO CONDENSE)

 else if (blue > red && blue < green)   
  {  
   Serial.println(" - (Purple Color)");  
   digitalWrite(redLed, LOW);  
   digitalWrite(greenLed, LOW);  
   digitalWrite(blueLed, HIGH); // Turn BLUE LED ON  
  }  

Error opening serial port 'COM10'. (Port busy)

YELLOW ISNT REALLY SHOWING UP

CHANGE <20 TO <30

TAKE OUT NUMBER COMPLETELY

DOESNT RECOGNIZE YELLOW STILL AND NOW PURPLE ANYMORE

CHANGE <20 TO <10 OK BUT NOT AS ACCURATE

CHANGE <20 TO <15 ACCURATE AND CAN NOW TELL 5 COLORS!!

abs(red - blue - green) <3)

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
  }


exit status 1
lvalue required as left operand of assignment

Arduino: 1.6.7 (Windows 10), Board: "Arduino/Genuino Uno"

C:\Users\Troy\Documents\Arduino\lcd\lcd.ino:17:31: fatal error: LiquidCrystal_I2C.h: No such file or directory

 #include <LiquidCrystal_I2C.h>

                               ^

compilation terminated.

exit status 1
Error compiling.

  This report would have more information with
  "Show verbose output during compilation"
  enabled in File > Preferences.

SCOTT SENT ME PERSONAL CODE AND STILL GETTING SAME MESSAGE

TRIED SAVING IT IN ARDUINO LIBRARIES FOLDER, BUT STILL NO LUCK

TRIED DELETING THE MACOSX FOLDER AND STILL DIDNT WORK

NOT ENOUGH PINS

ANALOG PINS CAN SUBSTITUTE DIGITAL PINS

TROUBLESHOOTING FROM STEP ONE BECAUSE MOTORS ARENT WORKING

TEST CODE FOR MOTORS AND FIGURED OUT WIRING PROBLEMS

TALKED WITH MICHAEL AND FIGURED OUT THE LCD DISPLAY LIBRARY WAS FINE IT WAS THE #LIQUIDCRYSTAL THAT WAS CONFUSING THE PROGRAM

CODE IS A SUCCESS, BUT ONCE AGAIN THE SENSOR ITSELF IS FAIRLY INACCURATE

-------Mechanics--------

BUILDING NEW ROBOT THINKING ABOUT VISION OF LCD DISPLAY 

HOW TO INCORPORATE TRANSPARENCY WITOUT INTERFERRENING WITH THE COLOR SENSOR

TAKING OUT LDR  AND SERVER MOTOR

LDR MIGHT BE INTERFERRED BY THE LEDS FROM COLOR SENSOR

SERVER MOTOR TAKES UP 9 PIN

