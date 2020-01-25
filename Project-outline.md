# Class Design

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