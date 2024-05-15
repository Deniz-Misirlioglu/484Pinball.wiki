# Galaxy Pinball Machine


## Introduction
For this project, our group decided to make a galaxy-themed pinball machine. Our design consisted of the use of solenoids to control the launcher and the flippers, a continuous servo motor to control a moving obstacle on the playfield, and an OLED screen to display the score and game state. Each member of the group was responsible for a different piece which was eventually combined to make a working system.

<p align="center">
<img src="https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/20b75d65-308c-435a-bab9-0ebe4e6b581c" height = "470" width="400"/>


<div align="center">
Figure 1: Pinball Machine
</div>
</p>  

## Flippers

## Pinball Blocker

## Launcher - Obed
Initially, I designed the plunger with one solenoid 

## OLED Screen - Jared
A scoreboard and scoring system was designed for the pinball machine. This included an OLED screen, an Arduino, a break beam sensor, and an IR sensor.
When the game starts a countdown begins. It will count down from 5 seconds then the user launches the ball. The score will start counting up while the game is being played. If the ball crosses the IR sensor, which is behind the paddles, then the game will be over. The scoreboard will display a game over the screen with a 10-second countdown before starting a new 5-second pre-game countdown. While the game is being played, if the user makes it through the holes on the top then the score gets a 2x multiplier. 

A finite state machine coded in Arduino to track all the states.
```
// read the state of the sensors
  sensorState = digitalRead(SENSORPIN);
  gameEndSensorState = digitalRead(GAME_END_SENSORPIN);

  unsigned long currentTime = millis();
  unsigned long elapsedTime = currentTime - countdownStartTime;

  // check if the countdown is done
  if (!gameStarted && elapsedTime >= countdownDuration) {
    gameStarted = true;
  }

  // check if the sensor beam is broken
  if (sensorState == LOW && gameStarted) {
    if (!jackpotReached) {
      jackpotReached = true;
      lastJackpotTime = millis();
      score *= 2; // Double the score for jackpot
      gameResume = true;
      countdownStartTime = millis();
      countdownDuration = 5000; // 5 seconds countdown to resume the game
    }
  } else {
    if (jackpotReached && millis() - lastJackpotTime >= 5000) {
      jackpotReached = false;
      gameResume = false;
    }
  }

  // check if the game end sensor beam is broken
  if (gameEndSensorState == LOW) {
    if (jackpotReached) {
      gameResume = false;
      jackpotReached = false;
      countdownStartTime = millis();
      countdownDuration = 5000; // 5 seconds countdown to resume the game
    } else {
      gameOver = true;
      countdownStartTime = millis();
      countdownDuration = 10000; // 10 seconds countdown to start a new game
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

## Combined System

## Conclusion

### Youtube Link
https://www.youtube.com/shorts/_XN6GvY_ujE