# Rules
http://www.gamecabinet.com/rules/WavingHands.html
# Class Design
The game is designed for remote play. A server will run the game itself and allow for multiple players to connect. Each client will only send player input to the server and display messages received from the server.
The project will have the following classes:
* main game class - setup local/remote play, and start the game.
* Player - Abstract base class. This will be the class that controls getting input from the player, and outputting and messages to the player.
  * RemotePlayer - a client that connects to the game server.
* GameState - This class will hold everything relevant to the game's ongoing state. It will hold all of the Entities in existence, current global status effects, and may even have the code to resolve player moves.
* Entity - this will be an abstract base class that will represent an entity in the game. Anything targettable.
  * Wizard - this class will hold all the data related to the player's avatar in the game.
  * Monster - will represent summoned monsters.
* Wizard move - this class will hold the move a wizard has made this turn - which spells he cast and at what target.
* status effect - this class will represent an active status effect on an entity.
# Game Flow
The game will loop through the turns until a win condition is satisfied. Every turn will play out like this:
* The game engine asks each Player for input, depending on current status effects that apply to his Wizard.
* Each wizard is updated with the move, meaning it goes into their history and the resulting spells are returned to the engine.
* if the move results in a spell(s) being cast, the Player is queried for a target, and possibly spell conflict resolution.
* For confused players, reverse their move and re-roll one of the hands. A new spell may be cast, the target for it will remain the same. If spell-conflict resolution is needed, it will occur randomly! Save a message saying what was re-rolled.
* Loop over each entity, ask the owner for a target for the entity, depending on the active status effects on that entity.
* The players moves are collected and printed to each player's screen (account for invisibility, blind). Also, print the result of any confusions that occurred.
* Player moves are resolved according to spell priority.
* Some spells kill entities before they can attack. These entities will be removed at this step.
* Entities attack their targets.
* All hps are checked, and entities killed accordingly.
* If a wizard has surrendered and his opponent isn't dead, that wizard loses.
* If a wizard is dead, he loses.
* Decrement all status effects, if they're done - remove them.

