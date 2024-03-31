## Team Project Provided Guidelines 

**For a thorough guide to playing the board game in real life, [please visit this link](https://www.youtube.com/watch?v=Vib1LsK4Ln4)!**

### Rules
* The rooms are laid out in a 3x3 grid with a hallway separating each pair of adjacent rooms. _(Board is in Content; Rendering is by Token Manager)_
* All characters are located in starter squares as indicated in the schematic in fig. 1. _(Board mgr, Token Mgr)_
* The first move for each player is to move their character to the adjacent hallway. _(Board  mgr & Validation mgr to make sure the move is legitimate)_
* Each hallway only holds up to one character. If a character is currently in a hallway, you may not move there. _(Board mgr, Validation mgr)_
* When it is your turn, you don’t need to roll a die.
* Your options of moving are limited to the following:
_(Menu mgr for offering suggestion/accusation options; Board mgr & validation mgr will Verify legality of move, Token mgr will render you in the location, Validation mgr will validate suggestions/accusations & show cards if necessary; Notification mgr will display the card shown and also what is happening during player turns)_
     * If you are in a room, you may do one of the following:
          * Move through one of the doors to the hallway (if it is not blocked).
          * Take a secret passage to a diagonally opposite room (if there is one)
          * And make a suggestion.
     * Making a suggestion involves moving the player you want to suggest is the culprit AND the weapon to the room you are currently in (it MUST be the 
      room you are in) 
* If you were moved to the room by another player who has made a suggestion, you may, if you wish, stay in that room and make your own suggestion.
     * Otherwise, you may move through a doorway or take a secret passage as described above.  
* If you are in a hallway, you must do the following:
     * Move to one of the two rooms accessible from that hallway and make a suggestion.
     * If all exits are blocked (i.e., there are characters in all of the hallways) and you are not in one of the corner rooms (with a secret passage), 
      and you weren’t moved to the room by another player making a suggestion, you cannot make a suggestion (but you can make an accusation).
* Your first move must be to the hallway that is adjacent to your home square. The inactive characters stay in their home squares until they are moved to a room by someone making a suggestion.
* As in the regular game, whenever a suggestion is made, you only specify the character and the weapon. The room must be the room the player making the suggestion is currently in.
* The suspect in the suggestion is moved to the room in the suggestion.
* You may make an accusation at any time during your turn.
* You don’t need to show weapons on the board, since they really don’t do anything (but this would be a nice feature). But you should show where each of the characters is located.

### Playability Rules/Functional Requirements:
* Each player should access the game from a separate computer or browser, with a graphical user interface. _(Menu mgr, gRPC Service)_
* The game rules are the same as in regular Clue except for the navigation (which is described above). _(Validation mgr)_
* Each time the game state changes (a character is moved, a suggestion is made, a player disproves a suggestion, or a player is unable to disprove a suggestion) all players should be notified. _(Notification mgr)_
* You should document the message interfaces between the clients and the Clue-Less server in your software requirements specification document. There will be messages from a client to the server, messages from the server to a specific client, and broadcast messages to all clients from the server. These messages should be considered as triggers for use cases at the subsystem (client or server) level. _(gRPC Service; Notification mgr)_
* Consider using a text-based client for the minimal system, and a GUI version in the target. _(Menu mgr??)_
* Feel free to change any of the names of characters, rooms, or weapons, as well as graphics.

## Rules from Real Life Ruleset:
* Each player will need to have cards dealt to them that are not included in the who dunnit randomizer result _(Board mgr; Menu mgr)_
* Each player is assigned the character closest to them as their character _(Board mgr, Token mgr)_
* The turns proceed clockwise and the first player is randomly chosen _(Board mgr; Notification mgr)_
* If you are in a room at the start of your turn, you can exit through any of the doors, but you cannot re-enter a room you left on the same turn. _(Board mgr; Validation mgr; Token mgr)_
* You can only use a secret passage if you started your turn already inside of the room that contains the passage* If you begin your turn in a room, you can also decide you don’t want to move at all and can stay in a room if you desire. _(Board mgr, Validation mgr, Token mgr)_
* You cannot re-enter a room you left on the same turn _(Board mgr, Validation mgr)_
* The player to the LEFT of the person who did the suggesting must secretly show the suggester their deck if they have any part of that suggestion in their hand (for example, let's say the person to the left of the suggester has the rope card - they must show it - to disprove the suggestion). If the player to the left does NOT have any of those cards, the player to THEIR left should secretly show, and so on and so forth. HOWEVER, once one card has been shown, the chain stops.  _(Board mgr; Validation mgr; Menu mgr)_
* Any time you are shown cards, there is a clue tracker to record that card on, as well as who showed you that card. _(Menu mgr)_
* The person who showed the card may also want to note who they showed the card to on their clue tracker _(Menu mgr)_
* The moved persons/weapons MUST stay in the room after the suggestion and will not be moved back to where they originally were. They will stay there until a new suggestion is made and one or more players/weapons will be moved on a new suggestion _(Board mgr; Validation mgr)_
* There is no limit to the number of players or weapons in a single room _(Board mgr; Token mgr)_
* Players making an accusation should be shown the “whodunnit” solution secretly; Each person can only make ONE accusation per game. _(Menu mgr; Validation mgr; Board mgr)_
     * When making an accusation, you must be in A room but you do not have to be in THE room you are going to name (_Beth note: I am therefore interpreting this to mean you do not have to move the token to the room you are in, since the room you are in doesn't have to be part of the accusation_).
     * If they are wrong, gameplay continues. 
          * The accuser’s turn is skipped for the remainder of the game
          * They are still required to be part of the game so they can show cards to disprove suggestions
     * If accusation is correct, reveal cards to everyone, you win, game over.
* It is possible for everyone to make an incorrect accusation, and the game ends, and the murder got away.

### Game Board Requirement:
![image](https://github.com/procro04/clue-less/assets/35151483/ef0d6ee6-c946-4ba9-a094-4e66f54dcb3c)

