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

## SourceConfig.json file
There's a new value in this file, a new one called `buttons`, which contains all the keys that are linked to a single action.\
For example, the action "Jump" has the keys "Spacebar" and "UpArrow" by default.

## Source Game Engine Class Template
In the releases tab, there's a class template for Visual Studio, with which you'll be able to create classes for GameObjects from the Game Engine directly.

## Game Engine Classes and Methods
### Game `Main class for the creating of a game using the Source Game Engine.`
`Game.Run()` Inits the game engine and call the Start() method of all the MainBrain classes instantiated before this method executes.
### GameObject `The main class to instantiate objects into the game using the Source Game Engine.`
`GameObject.name` Specifies the name of the object.\
`GameObject.position` Specifies the position of the object.\
`GameObject.parent` Specifies the parent object of this one.\
`GameObject.activeInHierarchy` Specifies if the current object is active in the hierarchy of objects.\
`GameObject.AddComponent<T>()` Adds a new component into the GameObject.\
`GameObject.GetComponent<T>()` Gets a component from the GameObject.\
`GameObject.GetComponents<T>()` Gets all the components as the same type from the GameObject.\
`GameObject.TryGetComponent<T>(out T component)` Tries to get a component from the GameObject.\
`GameObject.GetChild(index)` Returns a child by index.\
`GameObject.SetActive(state)` Activates/Deactivates the GameObject, depending on the given true or false value.\
`GameObject.Find(name) or Find(name, includeInactive)` Tries to find a GameObject with the specified name.\
### Input `Main class for the managment of the Input system.`
`Input.GetKey(consoleKey)` Returns true while the specified key is pressed.\
`Input.GetKeyDown(consoleKey)` Returns true during the frame the user is pressing the specified key.\
`Input.GetKeyUp(consoleKey)` Returns true during the frame the user is releasing the specified key.\
`Input.GetButton(buttonName)` Returns true while the specified button identified as buttonName is pressed.\
`Input.GetButtonDown(buttonName)` Returns true during the frame the user is pressing the specified button identified as buttonName.\
`Input.GetButtonUp(buttonName)` Returns true during the frame the user is releasing the specified button identified as buttonName.
### MainBrain `Main class for the managment of the Source Game Engine classes.`
`MainBrain.print(message)` Logs an object if the logger it's active.\
`MainBrain.Invoke(method, delay)` Invokes a method in time seconds.
### Time `Class for the managment of the Time on the Source Game Engine.`
`Time.time` The elapsed time since the runtime start.\
`Time.deltaTime` The interval in seconds from the last frame to the current one.
### Vector2 `Represents a two dimensions vector.`
`Vector2.x` X component of the vector.\
`Vector2.y` Y component of the vector.
### Components
See more about this [here](https://github.com/Javialonqv/Source-API/wiki/Game-Engine#gameobject-components).

## GameObject Components
There are some components that can be attached to a GameObject, you can add as many as you want.
### Component (The main class) `The main class for adding components to a GameObject.`
`Component.gameObject` The GameObject where the class is attached.\
`Component.position` The position of the GameObject where the class is attached.
### Text `The component for GameObjects to render text on the screen.`
`Text.text` The text to render.\
`Text.bgColor` The background color of the text.\
`Text.color` The color of the text.
### MainBrain classes
All the *Source Game Engine Classes* inherit from MainBrain and can be added as Components to a GameObject.