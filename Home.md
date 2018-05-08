# Overview
## About 
Magicked provides in-game commands for tracking and ranking player stats, administration and various other quality of life improvements for dedicated Killing Floor 2 Servers. Utilizing Killing Floor 2's built in web admin Magicked maintains the distinct ability of not affect a server's ranked or custom status. It can be ran either directly on the server or remotely, and manage any number of servers at once. It is interfaced via an in-game chatbot or through the chat console of the web admin. 

### Current Features
This is not currently not an exhaustive list of available features but a curt overview.
* Enable and Disable a password quickly from in-game.\
![](https://steamuserimages-a.akamaihd.net/ugc/939436531238798959/C898CA58C59250B7AE2F88617EE2181A5E9A8F57/)
* Greet players upon entering the game.\
![](https://steamuserimages-a.akamaihd.net/ugc/2444768054738546260/320736E3CC5AB47365ECB2A2C64A85584B0A6C06/)
* Quickly load a different map by using the !load_map mapname command. 
* Change game difficulty and length.
* Restart the current map.
* Automatically issue commands based on: time, wave, or trader state
* Record player statistics including: kills, dosh, deaths and play time allowing you to show:
    * The total amount of kills and dosh earned on a server.
    * After wave reports showing the player with the most dosh or kills from the previous wave.
    * And so on!
### Planned Features
* Auto Updating Map Cycle: This will be a section for the Map Cycle that contains the 20 or so most popular maps played on the server, or 20 most popular maps according to the Steam Workshop Map Ratings.
* Steam ID's instead of Steam Names: Plan for Player Stats to be saved to Steam ID's instead of Steam Names, which will mean when a player changes their Steam Name their stats will follow.
* Ticket System: We plan to have a Ticket system. If someone takes your weapon and sells it, or if there are players who kick everyone who try to join, you will be able to make a ticket, that an Admin can read when he gets online.
* Delay Timed Commands in .init files: The ability to start two "!start_tc 60 say Test" commands at once but 30 seconds apart. This will be done with "!start_tc 30 60 say Test where 30 is the amount for the command start to be delayed.
* !top_time: Ability to see top 5 players by time played.
* Player Rank Up Messages: When a player ranks up, there will be a message congratulating the player.

### Credit
Magicked was orgignally created by Z.\ 
Orginal Documentation created by Stephen\  
It is currently being maintained by:\
* Z
* Jabel
* Stephen
* etc

### Special Thanks 

# Setup
## Prerequisites 
Magicked admin does not require any modification to your server to operate properly, however, to utilize all of the features included some modifications may be required. If you are not interested in making any modifications to your web admin you can continue to the basic setup section. 
### Enable Extra Features
1. Enable Weekly and Endless Mode
### Dependencies and Building from Source
* Python 3.4+
* cx_freeze
* requests
* lxml
* colorama
* termcolor

Build by running the provided scripts `build.bat` or `build.sh` after installing dependencies via pip.

## Basic Setup (XX minutes)
1. Download a current build from the releases page.  
2. Extract the downloaded folder. 
3. Ensure that you have read the prerequisite section.
4. Open `magicked_admin.conf`
5. Edit these lines to match your server details:\
`address = 127.0.0.1:8080`\
`username = Admin`\
`password = 123`\
Example:\
`address = 192.168.1.42:8080`\
`username = Magicked`\
`password = SuperSecretPassword`
6. Run python main.py if executing from source. If you're using a binary execute magicked_admin.exe.

If you are running Magicked on the same machine as your server is running on you can keep the address as `127.0.0.1` and just change the **Port Number** to the **Webadmin Port Number**. If you rent or run your server on another PC you will need to change the IP from `127.0.0.1` to the public IP of the machine the server is hosted on in addition to the port number. _This would be the IP that you would connect to in game_\
`Username` and `Password` should be the username and password of whatever web admin account you want Magicked to communicate through.\
If you are executing or building from source you will need to ensure that the example configs are copied from the config folder to the root folder, the build scripts should do this automatically.\

## Advanced Setup (XX minutes)
(Full steps)
More to be included here.   
### Enabling Weekly and Endless Mode
_You can leave your server/s open while you make these edits._

1. Open `current_rules.inc` which is located at `.\kf2server\KFGame\Web\ServerAdmin`\ 
You should now see something that looks like:
````
<dt>Players</dt>
<dd><%rules.numplayers%>/<%rules.maxplayers%></dd>
<dt>Difficulty</dt>
<dd><%rules.difficulty.text%></dd>
<dt>Minimum to Start</dt>
<dd><%rules.minnetplayers%></dd>
<dt>Spectators</dt>
<dd><%rules.numspectators%>/<%rules.maxspectators%></dd>
<dt>Player Map Voting</dt>
<dd><%rules.mapvote%></dd>
<dt>Player Kick voting</dt>
<dd><%rules.kickvote%></dd>
````
3. Now press Ctrl + A in the `current_rules.inc` file and delete all the code. Now copy the code below and paste it into the file.
````
<dt>Wave</dt>
<dd><%wave.num%>/<%wave.max%></dd>
<dt>Difficulty</dt>
<dd><%rules.difficulty.text%></dd>
<dt>Players</dt>
<dd><%rules.numplayers%>/<%rules.maxplayers%></dd>
<dt>Minimum to Start</dt>
<dd><%rules.minnetplayers%></dd>
<dt>Spectators</dt>
<dd><%rules.numspectators%>/<%rules.maxspectators%></dd>
<dt>Player Map Voting</dt>
<dd><%rules.mapvote%></dd>
<dt>Player Kick voting</dt>
<dd><%rules.kickvote%></dd>
````
4. Save, exit and refresh Webadmin to check the changes are working properly, It should look something like.
IMAGE

Now to edit the next file
5. Open `gamesummary.inc` you should see:
````
<div class="gs_mapimage"><img src="<%map.image%>" alt="<%map.name%>"/></div>
<dl class="gs_details">
  <dt class="gs_map">Map</dt>
  <dd class="gs_map"><%map.title.safe%></dd>
  <dt class="gs_players">Players</dt>
  <dd class="gs_players"><%rules.numplayers%>/<%rules.maxplayers%></dd>
  <dt class="gs_time">Time</dt>
  <dd class="gs_time"><%time.elapsed%>/<%time.timelimit%></dd>
</dl>
````
6. Now press Ctrl + A in the gamesummary.inc file and delete all the code. Now copy the code below and paste it into the file.
````
<div class="gs_mapimage"><img src="<%map.image%>" alt="<%map.name%>"/></div>
<dl class="gs_details">
  <dt class="gs_map">Map</dt>
  <dd class="gs_map"><%map.title.safe%></dd>
  <dt class="gs_players">Players</dt>
  <dd class="gs_players"><%rules.numplayers%>/<%rules.maxplayers%></dd>
  <dt class="gs_wave">Wave <%wave.num%>/<%wave.max%></dt>
  <dd class="gs_wave"><%wave.monsters.dead%>/<%wave.monsters.total%></dd>
</dl>
````
7. Save, exit and refresh Webadmin to check the changes are working properly, it should look like

Endless




Weekly



Now you can launch Magicked Admin and it will work with Endless and Weekly mode.

Note: In Endless mode when you have players in your server, webadmin will show for example "Wave 30/31" or "Wave 30/30", however, when the server doesn't have any players it will show "Wave 0/254".

### Multi-Admin
Configuring MultiAdmin (Optional)
If you want to name your chatbot something other than Admin, follow these steps.

Before


After


Go to your servers config folder.
kf2server\KFGame\Config\KF2Server_1_Suicidal

Open KFWebAdmin.ini in Notepad and add the following under [WebAdmin.WebAdmin] and save the edit.
AuthenticationClass=WebAdmin.MultiWebAdminAuth

Now open Webadmin and there should be a new Administrators section under Webadmin Settings.


Click Administrators and click Create Administrator and enter a name for the Chatbot (This is the name you will use to sign in with). Click OK.

Give it a Display Name, Password and Enable the Account (The display name is the name people will see)


Leave Access Order set to "Deny/Allow" and also dont add any Deny Patterns or Allow Patterns.

Click Save and your done.
### Multiple Servers
Magicked Admin can work with any amount of servers you run.

_Note: For each server you make you need to make a copy of server_one.motd and server_one.init and rename them to server_two.motd and server_two.init for a third server it would be server_three.motd and server_three.init and so on._

To configure more servers, find magicked_admin.conf, and open it in Notepad.

Copy the whole section of text you see in your file, and paste it below the first, separate the two with an empty line and in the one you just pasted change [server_one] to [server_two] also change the Port Number to your other Webadmin Port.

Below is an example.
````
[server_one]
address = 127.0.0.1:8080
username = ChattyMcChaterFace
password = ChattyMcChaterFace
game_password = 123
motd_scoreboard = False
map_autochange = False
multiadmin_enabled = True

[server_two]
address = 127.0.0.1:8082
username = ChattyMcChaterFace
password = ChattyMcChaterFace
game_password = 123
motd_scoreboard = False
map_autochange = False
multiadmin_enabled = True
````
You can do this for as many servers as you want.
### Welcome Screen
server_one.motd is your Welcome Screen Scoreboard file. If you open it, you will see
Welcome to our server.
````
%SRV_K Zeds killed on this server.

Top Players (total kills):
1. %PLR [%SCR]		2. %PLR [%SCR]		3. %PLR [%SCR] 
4. %PLR [%SCR]		5. %PLR [%SCR]		6. %PLR [%SCR] 
7. %PLR [%SCR]		8. %PLR [%SCR]		9. %PLR [%SCR]

Have fun and good luck!
````
Magicked Admin will replace %PLR with Player Name, %SCR with Player Kills or Player Dosh, %SRV_K with Server Kills and %SRV_D with Server Dosh (Depending on your configuration).

You can edit it in any way you want.

Here is my Survival Suicidal Welcome Screen as an example of what can be achieved. See this guide and go to the Welcome Screen Explained Section for how to change text colours/size.
````
			<font color="#FF8C00" size="30">Welcome to <b>Noobs R US</b>. Hosted in <b>UK</b>.</font>
		 <font color="#8B0000"><b>Maps Updated : 29th March 2018 | Server IP : 80.3.113.1:7779</b></font>
<font color="#6495ED" size="25">=	-	=	-	=	-	=	-	=	-	=	-	=	-	=</font>
		   <font color="#8B0000"><b>Top Players by Kills &#8595;&#8595; | Total Kills = %SRV_K | Total Dosh = %SRV_D
<font color="#FF8C00">	   1. %PLR [%SCR]		2. %PLR [%SCR]		3. %PLR [%SCR]
	   4. %PLR [%SCR]		5. %PLR [%SCR]		6. %PLR [%SCR]
	   7. %PLR [%SCR]		8. %PLR [%SCR]		9. %PLR [%SCR]</font>
<font color="#6495ED" size="25">=	-	=	-	=	-	=	-	=	-	=	-	=	-	=</font>
      &#8595;&#8595;&#8595;&#8595;&#8595;  <font color="#8B0000"><b>Player Commands : !help, !info, !kills, !dosh, !me, !stats  &#8595;&#8595;&#8595;&#8595;&#8595;
                                 !top_kills, !top_dosh, !server_kills, !server_dosh 
                                  !steam_group, !admin_contact, !server_info</b></font>
````
Notes:
The scoreboard updates every 5 minutes.
If there has not been enough players, the scoreboard will still have some "%PLR [%SCR]" in it. Wait for more players and all 9 places will be filled with player names and player kills/player dosh

### MOTD Init

Init Files Explained
Server_one.init is for Automating Timed/Wave/Trader Messages.

Note: If you do not want to use this feature, you can open the file and delete all of the text.

On my servers, I like to advertise messages like "Join our steam group" or "Like the server? Favorite it.".

So to save you from having to manually start the Timed/Wave or Trader commands every time you restart Magicked Admin there is the server_one.init file that you can put them in and they will start Automatically when you start Magicked Admin.

You could for example have this below in the .init file
start_tc 120 say Like the Server? Favorite it!
start_wc 1 say I'm a bot, type !help for usage.
start_trc say Traders Open! Gear up! Heal Up!
start_trc top_dosh -w
start_trc top_kills -w

Let's go over what these three actually do. It's quite simple.

"start_tc 120 say Like the Server? Favorite it!"
What this does, is it starts a Timed Command that executes every 120 seconds, which will say "Like the Server? Favorite it!" in Game Chat.

"start_wc 1 say I'm a bot, type !help for usage."
This will post a message in game chat on Wave 1 that says "I'm a bot, type !help for usage.".

"start_trc say Traders Open! Gear up! Heal Up!"
This will post a message whenever the Trader Opens and it will say "Traders Open! Gear up! Heal Up!"

"start_trc top_dosh -w"
This will post a message after every wave saying which player earned the most dosh

"start_trc top_kills -w"
This will post a message after every wave saying which player killed the most zeds

# Usage 
## Player commands
* !me - display a summary of your stats
* !stats _player_ - display a summary of _player_'s stats
* !help - displays the help text in chat
* !info - displays information about this project
* !dosh - display the players recorded dosh and rank by dosh
* !top\_dosh - displays the players with the highest recorded dosh
* !kills - display the players recorded kills and rank by kills
* !top\_kills - displays the players with the most recorded kills
* !server\_kills - displays total number of zeds killed on the server
* !server\_dosh - displays total dosh earned on the server 

## Admin commands
* !difficulty {normal|hard|suicidal|hell} - sets difficulty of next game
    - Example: !difficulty hard
* !length {short|medium|long} - sets length of next game
    - Example: !length medium
* !start\_tc _n_ _command_ - repeat _command_ every _n_ seconds
    - Example: !start\_tc 5 say test
* !stop\_tc - stop all timed commands
* !start\_wc _n command_ - run _command_ when wave _n_ is reached.
    - Example: !start\_wc say Wave Started. - posts a message EVERY wave.
    - Example: !start\_wc 4 say Wave 4 Started. - This posts a message when wave 4 starts.
* !stop\_wc - stop all wave commands
* !start\_trc _command_ - run _command_ every time the trader opens
    - Example: !start\_trc say Traders open.
* !stop\_trc - stop trader commands
* !say _mesg_ - display _mesg_ in the chat, generally for use in conjuction with other commands
    - Example: !say This is an example.
* !silent - toggles output in chat
* !restart - immediately restarts the current map
* !load_map _map_name_ - immediately loads _map_name_
* !toggle\_pass - toggles the configured game password (specified in `magicked_admin.conf`)

# Advanced 
## Modifying the Web Admin
## Access Plus
# Troubleshooting 
