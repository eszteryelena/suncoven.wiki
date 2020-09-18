### Pseudocode
**Pseudocode is the notation which is a simplified version of code. In my case, my Pseudocode will write the simplified, (English) version of what my code is actually doing. This is the basic outline: **<br><br>
Load the Beginning form, after the play button has been clicked then load the selectCharacter form. If the highscore button is clicked then show the highscores list, and if the exit button is clicked close the form. <br><br>
 If select1 is selected then make the character to play as select 1, or if select2 is selected then make the character to play as select 2, or if select3 is selected then make the character to play as select 3. Then load the typename form. <br><br>
When the name has been typed in and it is appropriate, And the play button is clicked, then load the change form. <br><br>
Load the level system. If Level = 1 then the user will select the water level, if the level is equal to two then the user will select the fire level, if the level is equal to three load the earth level, and if the level is equal to four load the celestial level. <br><br>
Load the primary screen. Declare the variables that will be used. When loaded enable all the timers to start the game.  Repeat Move bad across the screen. Move the player’s character up and down , left and right in response to the arrow keys. If a cauldron reaches the left of the screen then Place cauldron at the right of the screen. If a cauldron  hits the player’  then Decrease lives by 1 Display the lives. If the player hits a rainbow then increase score by either 5 or 10. Display the score. <br><br>
If players score is equal to a 100 then Stop the timers, and pause the game, _Hide the form _ Open the change which corresponds the level that the player is up to Close the primary form<br><br>
When the player clicks begin on the level that they are up to The change form will hide, the next level form will reopen and the speed of the cauldron, the background image, and the bullet image will change to correspond with the level. The change form will close<br><br>
Repeat Until the User reaches level five and completes the quest _Or the user clicks quit _ Or the user runs out of lives and they lose the game Then the game will close or the user can play again. <br><br>
### gui draft
<img align="left" width="500" height="300" src="https://iili.io/2zx7OQ.md.png">    
<br><br><br><br><br><br><br><br><br><br><br><br>

### set up

**Select character**
```
//declare variable called variable 1: used to determine which character is selected
 If select1 is selected then
The variable is equal to one,
The select character form will hide
The typename form will open 
The character will be drawn as select1
The select character will load

> Else
endif

If select2 is selected then
The variable is equal to two,
The select character form will hide
The typename form will open 
 The character will be drawn as select2
The select character will load
   endif
> Else
   endif
      Draw the character as select3
   endif
```
***

**typename**
```
Declares a string: Get PlayerName, only allow them to enter letters
Repeat 
Player enters the name for their group
Loop until PlayerName is valid
on the water form
If the play button is clicked and the name is only letters then open select character form
```
***
**water/fire/earth/celestial**
Declare the variables to be used
```
Graphics object: g needed to draw on
new bad class: creates the object, bad
random speed: creates a new random xspeed the bads
random ystart: creates a new random ystart the bads
list missiles: creates a new list for the missles class
new good class: creates a new character class when the form opens
new collect class: creates a new collect class inside the form
Integers: score, lives, 
Boolean: left, right, up, down
String: move


```
On Startup (When Form Loads)
```
Display name on the form, from typename form
Display lives on the form
Address the buffering issues
Display level on the form
Enable the timers
Set score to 0 
Set lives to 5 
Set level to 1
Draw the seven cauldrons on the form with a random y value
Draw the character on the form with a random y value
Draw the collect on the form with a random y value

```
   
pnlGame
```
draw the character on the form
repeat
set the bad speed depending on the level
```
keydown event (space key pressed)
```
if left arrow is pressed
character will move to the left
if right arrow is pressed
character will move to the right
if up arrow is pressed
character will move up
if down arrow is pressed
character will move down
if space is pressed
the missile will travel across the x value of the screen
```


Play button pressed
```
enable the timers to start the game
```
pause button pressed
```
disables the timers to pause the game
```

Exit button pressed
```
The application will close
```


Timer for good (TmrGood)
```
If the character is moved upwards Then
	If the character is too close to top of PnlGame Then
		Keep character in Game Area
	Else
		Move character upwards
	Endif
Endif

If the character is moved downwards Then
	If character is too close to the bottom of PnlGameThen
		Keep character in Game Area
	Else
		Move character downwards
        Endif
Endif

If the character is moved left Then
	If the character is too close to edge of PnlGame Then
		Keep character in Game Area
	Else
		Move character left
	Endif
Endif

If the character is moved right Then
	If the character is too close to edge of PnlGame Then
		Keep character in Game Area
	Else
		Move character right
	Endif
Endif

For every cauldron 
Endif 
For every bullet shot
If the bullet touches the cauldron 
Check the game score
Move the cauldron back to the right of the form
Remove the bullet
End if 
End if 

```
Timer (Tmrbad)//code in here is repeated every tick of the timer
```
get location of bad from bad class (in moveplanet method)
display location
use the move planet method
if the character touches the bad
end if 
reset bad back to right of panel
set x value of bad
decrease lives by one
display number of lives
run the check lives method

endif 
get location of potion from potion class (in moveplanet method)
display location
use the move planet method
if the character touches the potion
end if 
reset potion back to right of panel
set x value of potion
increase lives by one
display number of lives
run the check lives method

endif 
get location of death from death class (in moveplanet method)
display location
use the move planet method
if the character touches the death
end if 
reset death back to right of panel
set x value of death
decrease scored by five
display the score
run the check lives method

endif 

get location of collect from collect class (in moveplanet method)
display location
use the move planet method
if the character touches the collect
end if 
reset collect back to right of panel
set x value of collect
increase scored by five
display the score
run the check lives method

endif 

```	


Timer (TmrCountdown)//code in here is repeated every tick of the timer
```
If int time left is greater than zero
Minus one from 330
Display the time
```


Check Lives Method
```
Checks if lives are equal to zero
then pause timers
then the application will close
```
Check Score Method
```
Checks if score is equal to one hundred
then pause timers
then the application will close
level is complete
```

