# Lab 7- Sensors and Feedback Loop

# By: Chris Sanders and Brad Ballard

# Summary
We explored line sensor programs in the previous two labs. In this lab we had to encode our arduino board to get our robot to follow a U made of black electrical tape path on the ground. The robot had to keep the electrical tape in between its two line sensors as it traveled along the path. The robot had to turn around at the end, find the black line again, and travel back along the U. This process had to be repeated 4 times and then the lab was complete.

# Materials


1x Arduino Robot


![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/2.jpg)


1x Redboard


1x Micro USB cord


Arduino Program


Electrical Tape


# Assembly

![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/1.jpg)

The robot used in this lab was built in a previous lab. The equipment like the light sensors were tested in the beginning of this lab to make sure they were working properly. We had to change out the batteries in order to get more accurate voltage outputs. One thing our code needed to do this was to print the voltage values in the serial monitor.  Once we got more accurate numbers, we began programing the robot to perform the required tasks of this lab. The program was written, tested, corrected and finalized.  If the sensor value was greater than 3.5V, it was on tape, and if lower, it was on tile.  The final code is as follows:


// set variables


const int STBY = 3;


const int AIN1 = 2;


const int BIN1 = 7;


const int AIN2 = 4;


const int BIN2 = 8;


const int PWMA = 5;


const int PWMB = 6;



void setup() {


Serial.begin(9600);


}


// the loop routine runs over and over again forever:
void loop() {


  float LeftSensorValue = analogRead(A1)/204.8;


  float RightSensorValue = analogRead(A0)/204.8;


Serial.print(LeftSensorValue);


Serial.print("V\t");


Serial.print(RightSensorValue);


Serial.println("V");


// if the sensors are both on black tape (which only occurs at the end of the line of tape due to a


// wider strip, then turn for 600 milliseconds to pass all black tape associated with the end of the 


// line
  

   if (LeftSensorValue > 3.5 && RightSensorValue > 3.5) {


        digitalWrite(STBY, HIGH);


        digitalWrite(AIN1, HIGH);


        digitalWrite(AIN2, LOW);


        analogWrite(PWMA, 150);


        digitalWrite(BIN1, HIGH);


        digitalWrite(BIN2, LOW);


        analogWrite(PWMB, 150);


        delay(600);


// continue to turn while the left sensor is over white tile


        LeftSensorValue = analogRead(A1)/204.8;


        while (LeftSensorValue < 3.5){


        digitalWrite(STBY, HIGH);


        digitalWrite(AIN1, HIGH);


        digitalWrite(AIN2, LOW);


        analogWrite(PWMA, 130);


        digitalWrite(BIN1, HIGH);


        digitalWrite(BIN2, LOW);


        analogWrite(PWMB, 130);


        LeftSensorValue = analogRead(A1)/204.8;


        }
        
        
   }


// continue to regular line following after turn is complete


// basically reads left and right values and turns whichever way it needs to in order to return to


// following the line (going straight, which is the last section of the code)

  
  else if (LeftSensorValue > 3.5) {


         digitalWrite(STBY, HIGH);


        digitalWrite(AIN1, LOW);


        digitalWrite(AIN2, HIGH);


        analogWrite(PWMA, 45);


        digitalWrite(BIN1, HIGH);


        digitalWrite(BIN2, LOW);


        analogWrite(PWMB, 225);

        
        }


    else if (RightSensorValue > 3.5) {


        digitalWrite(STBY, HIGH);


        digitalWrite(AIN1, LOW);


        digitalWrite(AIN2, HIGH);


        analogWrite(PWMA, 225);


        digitalWrite(BIN1, HIGH);


        digitalWrite(BIN2, LOW);


        analogWrite(PWMB, 45);


        }
              
    
    else


    {


      digitalWrite(STBY, HIGH);


      digitalWrite(AIN1, LOW);


      digitalWrite(AIN2, HIGH);


      analogWrite(PWMA, 75);


      digitalWrite(BIN1, HIGH);


      digitalWrite(BIN2, LOW);


      analogWrite(PWMB, 75);


    }


  delay(1);       // delay in between reads for stability


}



Our robot required very little assembly and repairs in order to complete this lab.

# Test Equipment
1x Fluke Multimeter to make sure voltage readings from sensors were making sense

![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/3.jpg)

# Test Procedures
When we were beginning to program and test our robot, we were having issues with our line sensors’ voltages. The batteries in our robot were running low so we had to change them. Once we did that, the line sensors performed as they should. We then began testing out program. We started by getting our robot to follow the electrical tape. When one of the two sensors detected tape, the robot had to turn slightly to keep the tape in between the two sensors.  We did this by having one of the motors simply turn slower than the other.

![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/6.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/7.jpg)

Once the robot could follow the tape, we began programing the 180 degree turn at the end of the U.  To initiate the turn, all we had to do was to tell the robot to start turning when both sensor values read that they were on the tile.  There was a strip of tape that ran perpendicular to the U at both ends. When the robot would hit these strips, it would have to be able to turn 180 degrees, stop, detect the tape of the U and follow it around again going the other way.

This is where we ran into trouble. We couldn’t figure out how to program the robot to turn around and find the line again. The program we were working on would cause the robot to stop in its 180 degree turn prematurely and begin moving. We had to adjust or “if-else” statement in our program and the delay in our sensors readings to fix this problem. We also had an issue with our robot moving too fast around the U which caused the robot to move over the tape without the sensors picking it up. We had to slow down the speed in the program which allowed the sensors to detect the tape more effectively and make the correct adjustments.  After uploading the new code, everything finally worked.

![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/4.jpg)

# Test Results
After we tested the program repeatedly and worked out all the issues, the robot was able to follow the tape, turn around at the end, detect the tape again and follow the same path but in the opposite direction.

# Discussion
As mentioned in the Test Procedures section above, the majority of our troubleshooting time was spent learning how what we wanted to do would be translated into code, specifically dealing with how we would sense when the left sensor would hit the black tape and then the rest of the following code would commence.  

![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/10.jpg)
![](https://github.com/csandersc142/BAE305-Sp19-Lab7/blob/master/5.jpg)

We ended up accomplishing this with a “while” statement that had the robot continue to turn while the sensor was on the white tile.  A new reading was taken at each iteration of this section of code so that the sensor would be giving up to date information to the while loop.


Also mentioned above was the low battery voltage issue we ran into.  As our battery voltage dropped, our sensor values all read somewhere near 3.3 volts whether they were on the tile or the tape.  This made it impossible to differentiate, especially because the values were jumping around a bit.  We took a guess that the batteries were to blame and luckily switching them out corrected the issue.


One final issue we dealt with was that the tail dragger on the robot got caught a couple of times on the edge of the black tape.  We remedied the issue by using a knife to taper the sides of the taildragger so the plastic would easily slip over the small “step” to get on top of the tape as it passed over the edge.
