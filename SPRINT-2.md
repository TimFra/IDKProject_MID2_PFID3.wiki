![](https://camo.githubusercontent.com/91c12764acd4914535b00b6ebdc8e45313a46aa1/687474703a2f2f692e696d6775722e636f6d2f6f564c4735526a2e706e67)

#Sprint 2 (18 may 2015-22 may 2015)

###Introduction 
When discussing our game logic we decided to do some more benchmarking. We looked up other drawing games and researched how they move their players through the game. Below you can take part of which games we looked at and what our conclusion was. You can aslo look at the task flow of our game and see what we did during our second sprint.

### Task Flow

This task flow shows how the game logic is set and how every decision corresponds to an action within the game.

[[![](http://i.imgur.com/CzxiZvJ.png)](http://i.imgur.com/CzxiZvJ.png)](http://i.imgur.com/CzxiZvJ.png)
_**Click on the image to see full size**_

###Draw Stuff: The look of our application after Sprint 2
![](http://i.imgur.com/3z0SLNr.png) ![](http://i.imgur.com/Qkd1uBz.png)

This is how our application looks after the second sprint (a weeks work). It follows our graphical profile and we have tried to implement more of the orange colors from the logo. We have given the buttons styles to make the application look more polished. We still have some work to do and some fragments to implement to make the game more like other drawing games. In Sprint 3 we will try to implement a color and tool picker view as well as a word category view. For now we have a fully functioning game that needs some more styling.

###Draw Stuff: The look of our public screen after Sprint 2
![](http://i.imgur.com/0aEc5av.png)

This is the look of our winner screen on our public screen. After Sprint 2 the public screen presents the players with the drawn picture as well as the chat (which they can also see in their phones). When someone wins the game presents the winner. The game aslo tells the players when someone is drawing or if the drawer has quit (so that someone else can chose to draw). During Sprint 3 we will try to implement the colors to the public screen chat as well so that it looks more like the smartphone version. That will make it more readable. We will also try to implement the colors for drawing.

### Benchmarking: Updated UX and UI research

#### RitaGissa
[![](http://i.imgur.com/DwET5aY.png)](http://i.imgur.com/DwET5aY.png)

The first screen is simple and contains different options for either starting a new game with someone or continuing to play with someone you are in a current session with. If you choose to play a new game, the next screen shows the different words you can draw and then sends you to the drawing screen. To indicate that you're finished with the drawing, you get a popup notification where you can either accept or decline. The first session is then done and you get brought back to the first screen again. 

#### GASLite (Multiplayer)

[![] (http://i.imgur.com/P3tV2oe.jpg)] [![] (http://i.imgur.com/P3tV2oe.jpg)

The first screen on this app is a login screen where you choose your username and your avatar. When you have chosen these, you get re-directed to a server screen where you connect to one of the servers that are available. Once you have picked one, your game starts and you get the option wether you want to draw or just guess. If you want to draw you get a place in the draw que. The player which is first in line then starts drawing and the other participants guesses in a chat function. If someone guesses the correct answer they get points, as well as the one drawing. When it's your turn to draw you get a word which you are to start drawing.

#### Draw and Guess

[![](http://i.imgur.com/XZFpNQU.png)](http://i.imgur.com/XZFpNQU.png)
This game application is made by "OpenMyGame" and is based on a player drawing and multiple players guessing the word. The first player that guesses the right word wins the game. This is all within a chat function and from what we could see, there is no penalty for guessing wrong or just chatting within the chat function. The rolls seem to be randomized and as a drawer you get a 10 second window to embrace the word that you should illustrate. This game was in need of alot of tweaks and updates, it didn't really feel as natural as some other similar games.

####Draw N Guess

 [![](http://i.imgur.com/m9pJG5Z.jpg)](http://i.imgur.com/m9pJG5Z.jpg)

Draw N Guess is a game made by "TIME PLUS Q" and like "Draw and Guess" it's based on a multiplayer guessing system within a chat function, but the difference with this game is that there is a lower time limit to guess the word and also lines that illustrate how many letters the word/words contain e.g _ _ _ _ _. When the game session ends all the players gets reseted and a new game starts with a new randomized drawer. It felt very natural and was very fun to play.

#### Drawing Trivia

[![](http://i.imgur.com/hHaVOUX.jpg)](http://i.imgur.com/hHaVOUX.jpg)

The starter screen in this application is simple, you have two different choices; either you can play or change settings. If you chose to play, you're going to be sent to the guessing page where there will appear different pictures and you can start guessing. When you guesses right there will be an overlay screen to indicate that you were right and then there is only one button (continue) where you have to push that to get to the next guessing screen.

#### Wow Animal Guess

[![](http://i.imgur.com/DrOGbxz.jpg)](http://i.imgur.com/DrOGbxz.jpg)

In this game the first screen only gives you one option, which is to play. You can of course chose settings but the main focus is on the play button. When you push the play button you are getting sent to the guessing screen. In this game you get an overlay when the correct word is written and this screen will tell you that you were right and also give you the option to share your result on different social media like Facebook. There is also a button to continue and when you pushed that,you will be sent to the next guessing screen.


### Result and Conclusion
 
The meaning of this research was to get an idea of how similar applications worked in terms of navigation and indication of correct guesses. One of our goals with this research was also to get an insight of how a chat function could be displayed and used. 

As the game applications below illustrates, there is a strong correlation with bright colors and child themed styles. Some games were meant for single player, which gave us good feedback on how a system lifecycle works even though our game is meant for multiplayers. In general the home screen on the games were simple, most of them had one or two buttons to chose from where one was for playing and one was for settings. There were few steps throughout the game sessions; you got the starter screen, guesser screen and a screen that indicated the correct answer, almost all of the games had a type of overlay to mark down your answear was correct and gave you an option to continue. When one session was done you got sent back to the home screen. 

When trying the chat functions in the games, we noticed how easy it was to write something to the other players. In one of the games the chat was a bit fast in changing screens when someone guessed right. When the right answear was sent, you directly got sent to a new drawing screen and you didn't always get the chance to see the right answer. 

The starter screen we have at the moment is, as well as the games we tried, very simple and straight forward. After doing some research we feel that this is something to keep because we want to keep the application easy and quick. One of the main goals with this research was to find out how other games handle the indication of the correct answer and to the changing of the screens. As we previously mentioned, the other games used an overlay layout and this feels like the right thing to use for our game as well, because of the simplicity of it when changing screens. 

The conclusion we got by conducting the research on the different chat functions in the drawing games was that it was fun to use and that it worked well. The screen should however reveal the answer for a while so everyone can see the right answer before moving on in the game. It's important to have a delay on the screen when the correct answer is given to not upset users if they missed the answer. 