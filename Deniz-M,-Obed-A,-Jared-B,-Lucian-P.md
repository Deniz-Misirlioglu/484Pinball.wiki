Proposal
For this project, we will be creating a galaxy-themed pinball machine with various electrical components. 

Obed: Responsible for creating the plunger for the system. Planning on using a solenoid to launch the ball into the play area. If the voltage supply is too low, then will be looking to use a supply greater than 5V or reconfiguring the plunger system (putting it on the side instead of on the bottom).

Deniz: Responsible for creating a random moving ball blocker which moves horizontally across the pinball board. A conveyor belt object will be built which moves an object capable of moving the pinball and changing its trajectory adding difficulty for the user. This conveyer belt will be supplied with 5V or greater to increase motor speed.

Lucian: Responsible for creating the flipper system. Plan on using either a servo for each flipper or a solenoid depending on what works best with the ball and a 5V supply. This depends on which one can flip the ball better. There is also a possibility to add a simple open-and-close system for the holes in the back to change the playfield a little.

Jared: Responsible for creating the scoring/display system. An OLED display will be used to present the score, when a jackpot is hit, and when a different game state is reached. An Arduino will be used as a central hub to connect all the other systems and to read output from those systems to control the score and game states.


***

Game Logic (How the game works):
1. The user clicks the button at the bottom of the machine to activate the plunger and launch the ball into playfield.
2. Once the ball is in play, the user uses the buttons on the sides of the machine to engage the paddles, keeping the ball in play.
3. The goal of the game is to hit the scoring buttons as much as possible. If the marble enters into one of the two holes at the top, the user gains more points.
4. Obstacles such as the conveyer belt will try to block the user from reaching the extra point buttons.
5. Once the ball falls between the paddles, the game is over and the score of the player is displayed.


***

![Untitled_Draft-1](https://github.com/Deniz-Misirlioglu/484Pinball/assets/104803792/0d23a610-5445-42ec-9504-18eff11a8283)

***
![image](https://github.com/Deniz-Misirlioglu/484Pinball/assets/95976933/c31a8670-a44a-4941-bfde-04309bef8468)