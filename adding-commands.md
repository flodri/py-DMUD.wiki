### in-game commands : ###
 
To add in game commands, go in the cmd_interpreter() function in MAIN.py,  
then simply test for the command string you want and perform the action  
you need, anything returned by cmd_interpreter() will be send to the player.  

For example, if you want a "potato" command which make the bot send a  
potato emoji, you would do it like this :  

`elif text=='potato':return '🥔'`  

### admins commands : ###  
  
TODO