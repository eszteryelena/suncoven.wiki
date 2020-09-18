## Plan:
I plan for my game to be a game where you must dodge enemies and bullets coming from right to left. I plan for the player to control a spaceship which can fire back upon the enemies. I have planned for 3 types of enemies, each acting slightly differently to the rest. I want the game to have multiple levels that range in difficulty. I want there to be powerups that grant the player different advantages.

## concept:
Load the Beginning form, after the play button has been clicked then load the selectCharacter form. If the highscore button is clicked then show the highscores list, and if the exit button is clicked close the form. <br><br>
 If select1 is selected then make the character to play as select 1, or if select2 is selected then make the character to play as select 2, or if select3 is selected then make the character to play as select 3. Then load the typename form. <br><br>
When the name has been typed in and it is appropriate, And the play button is clicked, then load the change form. <br><br>
Load the level system. If Level = 1 then the user will select the water level, if the level is equal to two then the user will select the fire level, if the level is equal to three load the earth level, and if the level is equal to four load the celestial level. <br><br>
Load the primary screen. Declare the variables that will be used. When loaded enable all the timers to start the game.  Repeat Move bad across the screen. Move the player’s character up and down , left and right in response to the arrow keys. If a cauldron reaches the left of the screen then Place cauldron at the right of the screen. If a cauldron  hits the player’  then Decrease lives by 1 Display the lives. If the player hits a rainbow then increase score by either 5 or 10. Display the score. <br><br>
If players score is equal to a 100 then Stop the timers, and pause the game, _Hide the form _ Open the change which corresponds the level that the player is up to Close the primary form<br><br>
When the player clicks begin on the level that they are up to The change form will hide, the next level form will reopen and the speed of the cauldron, the background image, and the bullet image will change to correspond with the level. The change form will close<br><br>
Repeat Until the User reaches level five and completes the quest _Or the user clicks quit _ Or the user runs out of lives and they lose the game Then the game will close or the user can play again. <br><br>


## wire frame:
<img align="left" width="500" height="300" src=" https://freeimage.host/i/2zx7OQ">    
<br><br><br><br><br><br><br><br><br><br><br><br>

***

## Plan for each element:
### Enemies:
these are named used the bad and death classes
<br>
**cauldron:**
this appears on the screen so that if the user hits a cauldron then the user's lives will be reduced by one.
the speed at which the cauldron travels at is determined by the level of difficulty that the user is up to.  

**potion death**
this appears on the screen so that if the user hits a potion then the user's score will be reduced by five.
the amount of potions on the screen is determined by the level of difficulty that the user is up to.    
<img align="left" width="100" height="100" src="https://i.ibb.co/fQJXkSy/potion.png">    
<img align="left" width="100" height="100" src="https://i.ibb.co/MpMKChz/cauldron.png">



<br><br><br>

***

### players:
there are three potential avaratrs that the payer can select these are selected from the selctcharacter form that the player choses when they satrt the game. The payers move across the screen using the arrow keys. <br><br>
<img align="left" width="100" height="100" src="https://iili.io/2zBmD7.png"><img align="left" width="100" height="100" src="https://iili.io/2zC9Ve.png"><img align="left" width="100" height="100" src="https://iili.io/2zCdKb.png">
<br><br><br><br><br>

***
###powerups:
these are created using the collect and potion classes.
<br>
**collect:**
this appears on the screen so that if the user hits a rainbow then the user's score increase by five.
the speed at which the rainbow travels at is determined by the level of difficulty that the user is up to.  

**potion **
this appears on the screen so that if the user hits a potion then the user's lives will be increased by one.
the amount of potions on the screen is determined by the level of difficulty that the user is up to.    
<img align="left" width="100" height="100" src="https://iili.io/2zBa6b.png">    
<img align="left" width="100" height="100" src="https://iili.io/2zB0cx.png">

<br><br><br>

***


### bullets:
These will be fired when the user presses the space bar. Depending on the level that the user is at the theme of the bullet will be different. The bullet will fly across the screen and then if it hits a cauldron it will disappear and the planet will move back to the start of the form.
<br>
**themes:**
The bullet them will depend on the theme of the level. If the user is paying the water level then the bullet will appear as a water droplet, if the user is playing on the fire level then the bullet will appear as a fire shoot, if the user is playing on the earth form then the bullet will appear as a flower. If the user is playing on the celestial form then the bullet will appear as a star.

<br><br>
<img align="left" width="100" height="100" src="https://iili.io/2zCKHQ.png"><img align="left" width="100" height="100" src="https://iili.io/2zCnx1.png"><img align="left" width="100" height="100" src="https://iili.io/2zqGQn.png"><img align="left" width="100" height="100" src="https://iili.io/2zfsXn.png">


