# Galaxy Pinball Machine


## Introduction
For this project, our group decided to make a galaxy-themed pinball machine. Our design consisted of the use of solenoids to control the launcher and the flippers, a continuous servo motor to control a moving obstacle on the playfield, and an OLED screen to display the score and game state. Each member of the group was responsible for a different piece which was eventually combined to make a working system. This motor was powered with 5V and was placed on an individual Arduino

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/20b75d65-308c-435a-bab9-0ebe4e6b581c" height = "470" width="400"/>


<div align="center">
 Pinball Machine
</div>
</p>  

## Flippers - Lucian Pfister
For the flippers, I wanted to drive them with a solenoid. I used 2 12V 2A solenoids that I bought on Amazon for $12 each. The flippers were 3D printed and have a pole that goes through the cardboard with a washer holding it in place on the bottom. The solenoids were put under the flippers to drive them up and they were connected to the solenoid with rubber bands. This gave the solenoid room to move a little on the flipper and reduce friction. There were 250V 3A buttons used because of the high current. The solenoids were powered with a 12V supply and had a flyback diode to prevent back current.
<br/>

Here is the circuit for the two solenoids. The inductors are being used to represent the solenoids. The diodes are 1N4007 diodes.
<br/>
<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/blob/main/Images/circuit.PNG">

<div align="center">
Flipper circuit
</div>
</p> 
<br/>
<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/blob/main/Images/flippersloenoid.PNG">

<div align="center">
Flippers and Solenoids
</div>
</p> 
<br/>

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/blob/main/Images/buttons1.PNG">

<div align="center">
Buttons
</div>
</p> 
<br/>

The final design with the new buttons and working solenoid are shown below and in the demo video.


## Pinball Blocker - Deniz
For the pinball blocker, I wanted to create a object that would move back on forward on the playfield as an obstacle to the player. 
With this in mind I had a prototyped design of creating a conveyer belt, on which one side would rotate moving a belt across the
playfield which had an object attached to it. A continuous servo motor was used due to its precise positioning relative to using 
a stepper motor. If a stepper motor was used instead, another device would be needed to control the movement of the belt. The device was powered with an Arduino supplying 5V.


### Design 

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/5ba608f3-4e1b-48b8-8484-7af0f52ba74d" height = "450" width="700"/>
<div align="center">
Above Board View
</div>
<br>
<br>
</p>

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/0f96805c-da8e-450c-8be9-469d58b0dec7" height = "450" width="700"/>
<div align="center">
 Below Board Conveyer Belt System
</div>

<br>
<br>
</p>

In the figure above, the ```blue``` box outlines the Washer with the continuous servo motor attached. The ```red``` box outlines the other washer which allows the belt to move back and forward. The ```green``` box outlines the attachment that is used to connect the belt together, and move the object above the board.

### Code

```
#include <Servo.h>

Servo myservo;

```
This code initialized the continuous servo motor with the Servo.h Arduino library.
```
void setup() {
  myservo.attach(9); // Servo 1 connected to pin 9
  myservo.write(90);
}

void loop() {
  // Move both servos simultaneously
  moveServo1();
}
```
This code sets up the continuous servo motor to pin 9, and writes it with 90 (No Movement) and run the move function in the loop
```
void moveServo1() {
  myservo.write(0);
  delay(4800);
  // Servo is stationary for 1 second.
  myservo.write(90);
  delay(1000);
  // Servo spins in reverse at full speed for 1 second.
  myservo.write(180);
  delay(4800);
  // Servo is stationary for 1 second.
  myservo.write(90);
  delay(1000);
}
```
This code is used to make the continuous motor spin for 4.8 seconds down the playfield. The motor then spins back for 4.8 seconds repeatedly.
## Launcher - Obed
Initially, I designed the plunger with a wooden golf tee attached to one solenoid. During initial testing, this prototype seemed to work fairly well; however, once I transferred my design onto the playfield, I quickly realized that one solenoid would not be strong enough for our purposes. I eventually settled on a design that involved the use of two solenoids wired together in series with the golf tee acting as a base for the marble. To drive the solenoids, we used a 12V power supply, and I attached a flyback diode to the circuit to prevent back current. Once I had a working system, I incorporated a button into the circuit to manually engage the launcher when pushed.

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/95976933/4c480926-6a62-4f43-a847-f2d5caf41ed0">
<div align="center">
Launcher Circuit
</div>
</p>

<br><br/>

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/e2608518-fe99-45c7-917a-2a0ed7819960" height = "250" width="500">
<div align="center">
Initial Design
</div>
</p>
<br><br/>


<p align="center">
  <table style="border-collapse: collapse; margin: auto;">
    <tr>
      <td style="padding-right: 10px; border: none;">
        <img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/95976933/92cc2d95-271d-4308-ba4c-9b968d67ce4f" height="249" width="334">
      </td>
      <td style="padding-left: 10px; border: none;">
        <img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/95976933/5a5713d2-1d1c-412f-856d-c7a8f301c6e6" height="249" width="334">
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center" style="border: none; background: none;">
        Refined Design
      </td>
    </tr>
  </table>
</p>
<br><br/>



![image](https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/4cc3ea24-885f-4ce2-9b4f-f5ad7f42b955)
![image](https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/8fe8102c-eee6-4469-850e-0b130581c7f9)




## OLED Screen - Jared
A scoreboard and scoring system was designed for the pinball machine. This included an OLED screen, an Arduino, a break beam sensor, and an IR sensor.
When the game starts a countdown begins. It will count down from 5 seconds then the user launches the ball. The score will start counting up while the game is being played. If the ball crosses the IR sensor, which is behind the paddles, then the game will be over. The scoreboard will display a game over the screen with a 10-second countdown before starting a new 5-second pre-game countdown. While the game is being played, if the user makes it through the holes on the top then the score gets a 2x multiplier. 
<p align="center">
<img src="https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/05/ESP32-ESP8266-Arduino-OLED-Display-font.jpg" height = "300" width="300"/>
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/c132f3a9-e937-4b7c-92cb-5db9ee9d4782" height = "300" width="300"/>

<div align="center">
OLED Display  
</div>
</p>  
<br> 

### Code
A finite state machine coded in Arduino to track all the states.
This code starts by reading the sensors and starting the timers.
```
// read the state of the sensors
  sensorState = digitalRead(SENSORPIN);
  gameEndSensorState = digitalRead(GAME_END_SENSORPIN);

  unsigned long currentTime = millis();
  unsigned long elapsedTime = currentTime - countdownStartTime;
``` 
Here is a check to see if the countdown is done to start the game then checks if the break beam sensor is broken. If it is then add 2x to the score. If not then keep continuing in the loop.
```
  // check if the countdown is done
  if (!gameStarted && elapsedTime >= countdownDuration) {
    ...
  }

  // check if the sensor beam is broken
  if (sensorState == LOW && gameStarted) {
    if (!jackpotReached) {
      ...
    }
  } else {
    if (jackpotReached && millis() - lastJackpotTime >= 5000) {
      ...
    }
  }
```
This block checks to see if the IR sensor has been triggered. If it is, the game over screen will be displayed and a 10-second countdown will begin. After the countdown, a new game will start after 5 seconds. UpdateScreen is called here and calls a helper method that handles all screen responsibilities.
```
  // check if the game end sensor beam is broken
  if (gameEndSensorState == LOW) {
    if (jackpotReached) {
      ...
    } else {
      ...
    }
  }

  // Update the score every 0.1 seconds if not in jackpot pause or game over, and game has started
  if (millis() - lastScoreUpdate >= 100 && !jackpotReached && !gameOver && gameStarted) {
    score++;
    lastScoreUpdate = millis();
  }

  // Update the scoreboard or display countdown
  updateDisplay();

  lastState = sensorState;
```
### Cost
OLED Screen - $6.99 (1)
Break Beam Sensor - $3.54 (1)
IR Sensor - $9.99 (2)

## Combined System
After all individual parts were built, the system was then combined to work as one continuous pinball game. In this project 2 Arduinos were used and a 12V power supply gave the necessary power to the flippers and the launchers in parallel. 
<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/dc9ee1fd-96e3-44a4-b32d-3d1d8e035a0c" height = "500" width="500"/>
<div align="center">
Combined System 
</div>
</p>  
The red Arduino was used to power the OLED screen, while also giving power to the other Arduino. The green Arduino was used to control the pinball blocker. 

***


<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/1abeb527-ce77-4823-9392-d729783aa07a" height = "500" width="500"/>
<div align="center">
Ball Return 
</div>
</p>
For the ball return system, we created the return so if the ball landed inside the two holes at the top, it would fall down and roll on a ramp. This ramp was then directed towards the back right side of the machine, in which we placed a cup to collect and hold the fallen balls.

***
## Conclusion
Overall the project went well. Complications occurred and building this design was challenging. In the end the pinball machine functioned properly and allowed users to play some fun games of pinball. 
### Youtube Link
https://www.youtube.com/shorts/_XN6GvY_ujE
***
