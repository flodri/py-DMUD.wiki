### in-game commands : ###
 
To add in game commands, go in the cmd_interpreter() function in MAIN.py,  
then test for the command string you want and perform the action you need,  
you must return a tuple where the first item is what you want to be send to  
the player, and the second the reaction the bot will put under the message,  
you can put False if you don't want any.  

For example, if you want a "potato" command which make the bot send a  
potato emoji, you would do it like this :  

```python
elif text=='potato':return '🥔',False
```  

### admins commands : ###  
  
TODO