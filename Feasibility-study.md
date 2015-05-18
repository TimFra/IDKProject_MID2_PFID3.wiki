![](http://i.imgur.com/oVLG5Rj.png)

## Feasibility Study & Benchmarking

###Introduction
After deciding on a concept, we had to find out if it was feasible for us to create. We knew that, after watching Lars lecture where he moved a dot on the first panel, he might have some code that we could use. 

Naturally, we started to examine his code, read up on Firebase documentation for both Java and Android development and experiment. We also wrote down the minimal features and functions needed. Early on we found a drawing application made for Android that was actually built for Firebase implementation. 

###Android
Our minimum requirements includes a drawing function based on an example code named Android Drawing (Firebase.com, 2015). In order for two individuals to participate and play a game, we so far refer to as “DrawStuff” (working title), we also needed a communication function. We decided on trying to merge AndroidChat, a GitHub (2015) repository, with AndroidDrawing as a base of our Android application. 

The idea is to let MainActivity control these two modules. At the beginning of the application life cycle it would allow the user to pick either Drawing or Guessing. Depending on the choice, the application will launch our modified version of one of these modules. At the end of the game, MainActivity will help the user back to the main menu where the option can be made again. 

###Java Swing
By using Lars (Holmberg, 2015) code for the ScreenSwing Java Application we are hoping to be able to mirror an ongoing session of our DrawStuff application onto a public display panel. The idea is to use some of his code to draw out in real-time what the two active players are drawing and guessing. This would involve showing both a mirror of the drawing as well as fetching the guesses from the chat. A wishful feature would also be the marketing aspect of the public panel, where we would like to show replays of previous games and guesses if there is no active session going on. This feature is mainly to attract new and previous players to participate in new games of DrawStuff. 

###Benchmarking
Further into the project we aim to benchmark a few, but carefully selected, core tasks of our concept. Firstly, have a user launch the application, pick the drawer role and then draw the selected word. Secondly, have a user launch the application, pick the guesser role and then guess words in the application chat window. As a finish, we would like the user to perform a full game session of DrawStuff with another player. 

In our benchmarking we will look for time to complete the task, failures to complete the task and errors that occur while trying to perform the task. Our goal is to have a 100% of the test subjects complete each core task given to them. There should be a maximum of one (1) error per core task. 