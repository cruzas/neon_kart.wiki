# Welcome to the Tron Kart wiki!

Note that this project is still under development and changes will be made in the future to the following documentation. You may contact us for any feedback you have for our project. 

Feel free to contact me at: samuel_cruz@outlook.com.

# User Guide
## Description
This is a game inspired from the classic Tron game and Mario Kart. However, this is a twist from the aforementioned games. Each player has three lives. A player loses a life if he/she runs into the other player's trail. Note that a player is allowed to run into their own trail and that there are no “walls” in this game, i.e. if a player goes “beyond” the screen, the player will reappear on the left or the right of the screen or the top or the bottom of the screen, depending on where the player “exited” the screen from. 

## Instructions

For the players:

| Command | Left Player | Right Player |
|---------|-------------|--------------|
| Up      | W           | Up Arrow     |
| Down    | S           | Down Arrow   |
| Right   | D           | Right Arrow  |
| Left    | A           | Left Arrow   |
| Stop    | E           | Right Shift  |

Other instructions:

To pause the game, just type `P`. After pausing, you can continue by typing `C` or quit the application by typing `Q`.

## Features
* Two players can play this game
* Each player has a total of 3 lives
* The player can stop his/her kart
* The player can pick up two power ups (which appear randomly on game-screen): speed-up and longer trail
* Background game music and sound effects for player collision
* Visual animation for player collision

# Work Done
### First Week of Development
During the first week of development, our team initially searched for prospective modules on https://www.python.org/, eventually deciding upon using the pygame module. Due to the limitation of using the pygame module on python 2.7, we looked for a way to be able to implement it with python 3.4, ultimately achieving our goal.

Subsequently, we followed some tutorials on youtube from an account named “sentdex”, whom you may find on the following link: https://www.youtube.com/channel/UCfzlCWGWYyIQ0aLC5w48gBQ.

Afterwards, we started developing the game’s logic, such as what determines the validity of a collision between two objects. This was achieved mainly thanks to the research of one of our team members who led the team to the answer by suggesting an analysis of the logic behind the classic Snake game.

### Second Week of Development
In the second week of development, we started thinking about features that the game could include. We decided that the game should include the features mentioned above as well as not having an infinite trail for any player.

In comparison to the first week, this is where we did most of the actual coding of the game. Notably, one of our team members suggested using an object-oriented-paradigm (OOP) for our game. This led us forward in the development of the game as introducing this OOP allowed for the creation of objects to which we could add numerous features. As a result, this provided an effective way of structuring our program.

Furthermore, during this week, many visual and audio features were added to the game. This included the addition of icons for the power-ups (designed by our team), a background for the game-screen, background music, game-event sounds, visual effects and notably, the implementation of the trail of each player’s “kart” and the players' “kart” itself.


### Future

The project will continue to grow up thanks to the contributions of the initial members. Other contributions, suggestions and corrections from other people are well-accepted.


## Tron Team

 - [Francesco Arrigo](https://github.com/framtk)
 - [Nelson Brochado](https://github.com/dossan)
 - [Sami Rami](https://github.com/ramisU)
 - [Samuel Cruz](https://github.com/cruzas)