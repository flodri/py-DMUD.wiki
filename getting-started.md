This is a small tutorial on how to run a stock instance of py-DMUD, from scratch,
on windows.

### 1 - Installing Python :  
Go to https://www.python.org/downloads/ and download the latest version of 
python for your operating system.  
Once the installator is downloaded, run it, and be sure to check this box :  
![](https://docs.blender.org/manual/fr/2.81/_images/about_contribute_install_windows_installer.png)  
(credit goes to the blender doc for this image)

### 2 - Installing discord.py :  
Discord.py is the library that allow py-DMUD to interact with the discord API.  
It is the only needed library and you **MUST** install it for py-DMUD to work.  
If you didn't forget to check the box at step 1, it should be as simple as  
typing `pip instal discord.py` in your terminal :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719725695584174110/unknown.png)  

### 3 - Creating a discord bot :  
Go to https://discord.com/developers/applications , login with your discord account  
then click on "New application", Name it how you want, this is **not** going to be your  
bot pseudo.  
When your application is created, click on it, then go in the "bot" pannel then click  
on "add bot" :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719728097167016016/unknown.png)  
Once your bot is created, on the same page you will be able to give it a profile picture
or change it's pseudo.  
On the same page, you should see a "Token" section :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719728870378569870/unknown.png)  
Make to sure **keep it secret**, since **anyone with it can** take **control** of **your bot** !  
This being said, copy it, you will need it for the next step.  
If you want to invite your bot into a server, go into the OAuth2 pannel, then check  
the Bot box in scope, then check the permissions you want to give it.  
For py-DMUD it must at least be : Send Messages, Embed Link, Read Messages History, Add Reactions  
Then Copy the generated link and use it to invite your bot.  

### 3 - Installing py-DMUD :  
Go to https://github.com/flodri/py-DMUD  
Then click "Clone or dowload", then "Download ZIP" :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719726400483098665/unknown.png)  
Once you have the .zip, extract it to the location of your choice.  
You should have something like this :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719731164415262810/unknown.png)  
Go edit the init.py file with the IDE of your choice, then paste your bot TOKEN here :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719731737063587876/unknown.png)  
You can then close the file.  
Next, go edit the admins file, and add your full discord pseudo, like this :  
![](https://cdn.discordapp.com/attachments/574664170209804331/719732134012780584/unknown.png)  
(don't forget the " arround your pseudo !)
You will be able to add other admins with the "!admin pseudo" command after.  

### 4 - Running py-DMUD :  
If you followed all of the previous step, you now just have to double click on MAIN.py  
and hoppefully after that your Bot should be online and ready to serve :)  
Send it "link start" in private message to test.  