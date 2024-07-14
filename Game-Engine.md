# Source Game Engine
The integrated "Game Engine" in the Source API.

## Getting Started
First of all, you need to include the **API.GameEngine** namespace in your project.\
To initialize the Game Engine, you need to create a `Game` class instance, add all the "start" elements of your game and the execute `Game.Run()`\
To add objects, you need to instantiate *GameObjects* and add *Source classes* to them.\
There's a template called *Source Game Engine Class* with two methods in it:\
`Start()` which is called at the start of the game.\
`Update()` which is called once per frame.

Here you can add all the logic than you want.