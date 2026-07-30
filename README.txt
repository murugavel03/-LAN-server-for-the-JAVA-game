====================================================
MINECRAFT LAN SERVER - SETUP INSTRUCTIONS
====================================================

This zip has everything EXCEPT the actual server.jar file
(I can't download that for you directly - Mojang's site
isn't reachable from here). You need to grab that one file
yourself, then you're done.

----------------------------------------------------
STEP 1: Download the server.jar
----------------------------------------------------
Go to: https://www.minecraft.net/en-us/download/server

Download "minecraft_server.jar" (make sure the version matches
what your friends are running - check your launcher's version
dropdown first).

Put that downloaded file into this same folder, and RENAME it to:
    server.jar

(so the final folder has: server.jar, start.bat, eula.txt,
server.properties, whitelist.json)

----------------------------------------------------
STEP 2: Extract this whole zip
----------------------------------------------------
Extract it somewhere simple, like:
    C:\MinecraftServer

----------------------------------------------------
STEP 3: Start the server
----------------------------------------------------
Just double-click:
    start.bat

First run will take a minute - it generates the world.
Wait until you see "Done!" in the black console window.

----------------------------------------------------
STEP 4: Add your friends to the whitelist
----------------------------------------------------
Since online-mode is OFF (so non-official/cracked accounts
can join), the server needs a whitelist so random people
can't join under fake names.

In the running server console window, type (one line per friend):
    whitelist add FriendUsername

Example:
    whitelist add Steve123
    whitelist add Alex456

Then type:
    whitelist reload

Only these exact usernames will be allowed to connect.

----------------------------------------------------
STEP 5: Find your local IP address
----------------------------------------------------
Open Command Prompt and type:
    ipconfig

Look for "IPv4 Address" under your WiFi adapter.
Example: 192.168.1.15

----------------------------------------------------
STEP 6: Friends connect
----------------------------------------------------
Friends (on the SAME WiFi/router) open Minecraft:
    Multiplayer > Add Server
    Server Address: 192.168.1.15:25565
    (use YOUR IP from Step 5)

----------------------------------------------------
STEP 7: Windows Firewall
----------------------------------------------------
When you first start the server, Windows may pop up a
firewall prompt. Click "Allow access" for both Private
and Public networks. If it doesn't pop up, manually allow
"java.exe" through Windows Defender Firewall.

----------------------------------------------------
STEP 8: Shutting down safely
----------------------------------------------------
In the server console, type:
    stop

This saves the world properly. Don't just close the window.

----------------------------------------------------
NOTES
----------------------------------------------------
- online-mode=false in server.properties = non-official/
  cracked accounts CAN join, using any username they type.
- white-list=true = ONLY usernames you added in Step 4 can
  actually connect. This is your protection since there's
  no account verification anymore.
- To change settings later (max players, difficulty, etc.),
  edit server.properties with Notepad, then restart the server.
- RAM allocation is set to 6GB max (-Xmx6G) inside start.bat,
  which fits your 16GB system comfortably. You can lower it
  to -Xmx4G if you want to save more RAM for the game client.

====================================================
