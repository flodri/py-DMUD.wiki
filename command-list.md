py-DMUD come with a few basic commands, here is the full list  
with explanations of what they do (and sometimes how to modify them) :

### in-game commands : ###  
They are destined to be typed in private message with the bot (hence why there is no prefix), to play.  

- "**link start**" : it's the login command  

- "**logout**" : disconnect the player  
    the default logout command assume a game where the charactere
    disapear from the room, that's what `world[p.inst][p.x,p.y,p.z].players.discard(player_id)`
    does, if you want charactere to stay you can remove this line.  

- "**-**" : send what folows to others in the room

- "**look**" : return the room description  
   if you want to make it possible to look at specific stuff instead of
   just the room, use `if text.startswith('look'):` then test if there's
   something after or not, and act accordingly.  

- "**who**" : return a list of who's online  
   The "connected" set store players id, not pseudo, hence the for loop
   to grab the pseudo instead. If you don't want to print the pseudo of
   everyone, but just want a number of people online `return len(connected)`
   after the elif will do the job.  

- "**help**" : return a link to the default command list of py-DMUD  

- "**north/east/south/west/up**" and all abbreviations : if possible, move the player in said direction  

### admins server commands : ###  
They are destined to be typed in a server channel, note that you don't need to have a game character to be an admin.  
  
- "**!quit**" : Disconnect your bot  
  
- "**!save**" : Save everything.  
  
- "**!save quit**" : Save everything, then disconnect your bot.  
  
- "**!admin pseudo**" : Add a admin to your game, if he's already admin remove him  
  
- "**!create inst,x,y,z**" : create a room at inst,x,y,z , it's a 3 steps command in that it'll prompt you to enter a desc and exits.  
  
- "**!desc inst,x,y,z**" : change the description of the room at inst,x,y,z  
  
- "**!exits inst,x,y,z**" : change the exits of the room at inst,x,y,z  
  
- "**!look inst,x,y,z**" : return what a player would see of the room  

- "**!map inst**" : return a top-down view of the instance, if it can't be send to discord (because of the size) it will print it on the console.  

- "**!del inst,x,y,z**" : delete a room and all exits leading to it  
  
### discord server commands : ###  
  
- "**!who**" : return a list of who's online  