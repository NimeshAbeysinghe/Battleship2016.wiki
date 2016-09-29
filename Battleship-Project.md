Project Wiki for the Battleship

# Additional Ideas and Extensions

###Ideas

Currently we can play the game only by using the Mouse. Instead of using mouse, we can set this game to be able to control by using key board as well. As an example, the player can choose the ships by using Tab key and enter to place the ship on the grid, the player can use arrow keys to move the ship inside the grid. 

Currently the Player needs to enter the username once he/she finished the game. I think its better to have that option at the beginning of the game. 

###Extensions

There should be an option to Exit the game and return to the main menu and when playing the game. A restart option should be available for the user to restart the game while it is being played.

An option to change the background of the game can also be created.

###Currently-existing Code Comments

I searched phrases TODO, BUG and FIXME in all the files in the source code.But could not able to find a result of these phrases. 

#Coding Standards

The coding standards that will be used for this project are the same coding standards as the standards used for programming in C#. Some of the coding conventions for C# are as follows:-

* do use PascalCasing for class names and method names.
* do use camelCasing for method arguments and local variables.
* do use predefined type names instead of system type names like Int16, Single, UInt64, etc
* do use implicit type var for local variable declarations. Exception: primitive types (int, string, double, etc) use predefined names.

The full coding list of coding standards for C# can e found in the link below
[C# Coding Conventions](https://msdn.microsoft.com/en-us/library/ff926074.aspx)

###FIle Description
DeploymentController  - Deals with the players actions relating to the deployment of their ships.
DiscoveryController - The battle phase is handled by the DiscoveryController. 
EndingGameController - The EndingGameController is responsible for managing the interactions at the end of a game. 

GameController - The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game. 

GameLogic –
Opens the graphic window and plays music and if the user quits the music will stop and the graphic window will close. 

GameResources –
Deals with all of the actions relating to the games resources (images, audio, etc.).

GameState – 
The GameStates represent the state of the Battleships game play and delas the with actions the player performs. This is used to control the actions and view displayed to the player. 

HighScoreController –
Controls displaying and collecting high score data according to the users when the game is being played.

MenuController –
The menus and user interactions are handled by this class.

UtilityFunctions-
The user interactions with the mouse are deal with.
 
AIHardPlayer –
The logic of the AIHardPlayer is a type of player which deals with the logic of the programme. The AI knows it has multiple ships. It is on the hard difficulty.

AIMediumPlayer-
The logic of the AIHardPlayer is a type of player which deals with the logic of the programme. The AI knows it has multiple ships. It is on the medium difficulty.

AIOption –
It is an enumeration. Contains the difficulties Easy, Medium and Hard.
AIPlayer –
Can deploy ships, and also has the functionality to generate coordinates and shoot tiles. 

AttackResult - 
Once a shot has been made and returns the result. 

BattleShipsGame –
Add the two players to the game controls the shooting and switching of turns between players and checks if ships are destroyed.

Direction –The direction the ship can be disposed. 
ISeaGrid-
When the grid has changed gives an indication. 

Player-
Can see the enemy gris and can deploy its own ships.A Player can also attach.
ResultOfAttack -
 It is an enumeration which will hold the  result of an attack 
SeaGrid –
This is a read only grid which Controls the grid which the ships are deployed onto.

Ship –
It is an enumeration which holds the ship details like name etc. 

ShipName –
It is an enumeration which holds only the names of the ship.

Tile –
It will know the location of the grid and if it has been shot before.

TileView –
An enumeration of the values that are visible for a given tile











