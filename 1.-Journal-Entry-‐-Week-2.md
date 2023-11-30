Jeremy Peralta 

TECH 190  

9/11/23 

Today, I want to reflect on the recent progress made in game simulation and development. The field continuously has improved and there are some main points I would like to discuss based on my observations.  

First of all, the past week I have read through articles containing a new evolution in ray tracing for games. The innovation within hardware ray tracing has enabled big open-world games such as Cyberpunk 2077 and GTA V to contain more realistic graphics within their imaginary worlds while decreasing the burden of processing power for hardware especially for older graphics cards. A personal example of this is when I played Fortnite the other day, when I played a match there were realistic shadows and lighting cast upon the moving characters and objects around them. One specific example I recalled was a tree’s shadow cast on the ground, opposite to where the Sun on the map is located. Overall, this makes the game display a better depth of field and more immersive graphics. Sadly, this also removes the nostalgic, cartoonish graphics I grew up with when playing Fortnite for the first time. However, these technological improvements are slowly being incorporated into video game making software like Unity and Unreal Engine. 

Second of all, on the topic of Unity, this software has helped me make substantial progress on my Flappy Bird game. The last time I was coding “Flailing Fowl” - my personal name for the Flappy Bird project in Unity - I was adding logic and UI (otherwise known as User Interface) into the game. 

One problem I met during my coding session was the score not resetting whenever I restarted the game. For example, when Fowl passed through 5 of the pipe obstacles. The score would display: ‘5’ which lines up with what Fowl carried out. However, when I restarted the game, the score continued to display ‘5’ for the new attempt. I realized this was caused by my code within LogicScript because I never told it to reset the variable ‘playerScore’ back to 0 whenever the game restarts which meant that the player’s score would continuously increase by 1 even if they failed multiple times. I was able to fix this by inputting ‘playerScore = 0’ and ‘ScoreText.text = playerScore;’ into ‘void start {}’ so the code executes whenever the game is reset. 

 