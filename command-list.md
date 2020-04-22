py-DMUD come with a few basic commands, here is the full list
with explanations of how they're made and how to modify them :

### in-game commands : ###

- "**logout**" : disconnect the player  
    the default logout command assume a game where the charactere
    disapear from the room, that's what `world[p.inst][p.x,p.y,p.z].players.discard(player_id)`
    does, if you want charactere to stay you can remove this line.  

- "**-**" : send what folows to others in the room  
   TODO  

- "**look**" : return the room description  
   if you want to make it possible to look at specific stuff instead of
   just the room, use `if text.startswith('look'):` then test if there's
   something after or not, and act accordingly.  

- "**who**" : return a list of who's online  
   The "connected" set store players id, not pseudo, hence the for loop
   to grab the pseudo instead. If you don't want to print the pseudo of
   everyone, but just want a number of people online `return len(connected)`
   after the elif will do the job.  

- "**north/east/south/west/up**" and all abbreviations : if possible, move the player in said direction  
   TODO  

### admins commands : ###  
  
- "**!quit**" :  
  
- "**!save**" : 
  
- "**!save quit**" :  
  
- "**!admin**" :  
  
- "**!create**" :  
  
- "**!desc**" :  
  
- "**!exits**" :  
  
- "**!look**" :  
  
### discord server commands : ###  
  
- "**!who**" : return a list of who's online  