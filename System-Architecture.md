**Please note that this is a living document and may be changed as the project progresses.**

### Client Responsibilities:
* Display & handle login (GRPC layer for the client & Menu Manager)
* Establish network connections (GRPC layer for the client)
* Display menu options (Menu Manager)
* Display game board, tokens & interactables (Token Manager)
* Display “detective sheet” clue tracker (if able, defaulted to cards player was dealt from the start; Menu Manager)
* Display player action notifications to players as necessary (Will go thru Notif Manager on the sever and  display in the Menu on the client)
* Draw updated game state (as players move, or are moved, to different board coordinates) (Token Manager)
* Contain & serve sprites & other graphics (Content)

### Server Responsibilities: ###
* Manage network traffic (GRPC layer; GRPC communicates through profobufs, which exist on both the client and server)
     * Over-network requests (gRPC Service)
* Validate player actions (Validation Manager; Will work in conjunction with the Board Manager)
     * What actions can the player take?
     * Validate players are taking appropriate/allowed actions
     * A validator will be needed for guessing/accusing
     * A validator will be needed for disproving suggestions
* Manage game state (Board Manager)
     * Will need a randomizer for who dunnit, what room, what weapon as the solution 
     * Will need a randomizer to deal cards not in the whodunnit randomized selection
     * Will need to track the location of characters & weapons on the board for validation
     * Will need a turn tracker and to prohibit players whose turn it is not to take actions.
* Manage notifications (Notification Manager)
     * Manages global notifications 
