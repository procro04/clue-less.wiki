## Testing Locally ##

- Pull the latest branch (at this time it is `business_logic_work`). In the ClientGRPCService constructor, change the GrpcChannel.ForAddress IP to the localhost one. 
- Make sure that you are in Debug mode, and also set multiple startup projects and select all 3 projects (like so):
![image](https://github.com/procro04/clue-less/assets/35151483/2e22e8c2-da7d-4e40-8d42-f7513f79b3aa)

- Your first instance of the game will be when you click the "Play" button.
- If you want to start multiple clients (so you are "multiple players"), navigate to YourFolder/Clue-Less/bin/Debug/net6.0 and find the Clue-Less.exe file

- Alternatively, if you want to run the server locally without using the debugger in VisualStudio, copy and paste the `LaunchServer.bat` file from the EN.605.601.83 folder in our shared OneDrive into your ../Clue-Less-Server/bin/Debug/net6.0 where the Clue-Less-Server.exe file is located.

![image](https://github.com/procro04/clue-less/assets/35151483/af4c052a-9654-40f8-9f47-5485a74e1c2b)
- Enter a username, hit the Enter key, select your character, and then click `Start Game`. If you want to play as multiple players at once, DO NOT click `Start Game` until you have entered a username & selected a character on all instances.
- The solution to the game, and the cards in everyone's hands are currently being printed to the console, as shown below. This way you can verify expected behavior. 

![image](https://github.com/procro04/clue-less/assets/35151483/d9e58c7b-a322-4ee9-bbc8-2084becba234)
- Note that movement is also displayed in the console (as you can see by the NPCs having been sent to their home squares). This way you can also verify the expected behavior of movement rules. For example, the final two messages of Professor Plum and Miss Scarlet going into the Study is Prof Plum suggesting Miss Scarlet and her being auto-moved into the room (as expected with suggestions):

![image](https://github.com/procro04/clue-less/assets/35151483/8aa1c9d6-0449-482b-ab12-4bf29a6c34d8)
- The player IDs are assigned based on the order of whoever chooses a character first (in IRL rules it's randomized but no one will know the difference so I didn't put in the effort :P)
- **You can ignore the Restart Server button for now if the game ends - that shows so you can restart the game over again while on the Remote machine to reset the server back to "new" state - I don't have that completely figured out yet, but when testing locally it is not necessary. You can just stop debugging and start over.**

## Testing on the Remote server
- At this time I am keeping the remote server off most of the time, simply to not incur costs and such. If you'd like to test the remote server, let me know and I'll go turn it on.
- Log into the RDP with the login info I've given you. The server will automatically boot when you sign into the RDP.
- From your regular desktop, navigate to YourFolder/Clue-Less/bin/Release/net6.0 and find the Clue-Less.exe file much as you did for local debugging (do make sure you're in the RELEASE folder for this one)

![image](https://github.com/procro04/clue-less/assets/35151483/09342436-78a0-4d9b-b41b-e9718fc9c065)
- Play the game as you normally would. 
- The console on the RDP is where the solutions and everything else as shown in the Debug console above are output for the remote server

![image](https://github.com/procro04/clue-less/assets/35151483/8315cd29-3747-44a1-bcd5-5bb94614f536)
- If you want to short circuit the game, do the Accusation in the Solution output and then use the `Reset Server` button to kill the server.

![image](https://github.com/procro04/clue-less/assets/35151483/afb31143-a1d1-497d-89da-dde725ef3ac7)
- It will take a couple minutes for it to restart. The client will also close when you hit that button. You'll know it's ready for a new game when the console re-opens on the RDP. 