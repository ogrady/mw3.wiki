How to approach the different topics in the source:

## Prequisites:
Controller != MVC-Controller (Controller represents the interface of the game
to interpret various input methods and how they affect the game.)

## Actor
If you are trying to implement a new mech, pilot, automatic machinegun, chances are that you are looking for this class. They consist of the logical unit, containing all the data for that specific Actor, a controller, which can be any means by which the Actorcan be controlled, a renderer, which paints the Actor on the screen, and an audiomanager, which plays specific sounds on specific occasions.

### Controller
Those provide input for an Actor. This could be mouse and keyboard, a joystick, an AI, a network-connection, voice-interface; you call it!

### Renderer
Each entity on the screen has it's own renderer, which draws itself on the map. For that purpose, renderers register themselves as listeners for the entity and receive state-updates for the oberserved object (see IBitmask of states a rederer gets passed from the observed object). It can then adjust the current image (which should be preloaded) to the current state and display it when called.

### Audiomanager
When an entity performs an action, we probably want to hear a sound for that (lasersounds, explosions, whatnot). Each entity has it's own Audiomanager, which registers ActionSounds to actions of the character, which plays the sound whenever said action is being executed. So an Audiomanager might register a sound "pew.wav" to the primary attack of a mech to connect those two.

## Movable
Movables are much like Actors, but are not to be controlled by players (although technically they could be). Typical instances would be moving plattforms or falling rocks.

## Physics
* move(..) called in Movable objects will be called in the Controller depending on the input. (Ex.: Mech derives from Entities derives from Movable, where Mech then holds it's own move(..).) => Apply physics depending on the changes in move(..).

## Network
Not implemented yet.

## Printing debug-messages to the console
* instead of using System.out, use logger.print(MESSAGE, TYPE) from the running instance of MetalWarriors (which is a singleton and can be accessed as such) 
* when you start a new task that doesn't fit any flag you may add one to the LogMessageType-enum which is located at logger/LogMessageType.java
* to specify the flags you want to use create a file in the root directory of your project named "debugflags" and write the flags down line by line (as specified in logger/LogMessageType). Please do not commit this file! General flags will be activated by default. Note that the file is only loaded when the DEBUG variable in MetalWarriors is active
* example file:
    PHYSICS_DEBUG
    INPUT_DEBUG
    GFX_DEBUG
Will add the flags for physics, input and graphics messages.

## Building Menues
Screens, that consist solely of a GUI (e.g. the settings-menu, the start-menu, that is: no ingame-screens with one or two buttons on the side but whole forms) are built using the Nifty-GUI-framework. They can be built using the [Nifty-GUI-editor](http://hub.jmonkeyengine.org/forum/topic/nifty-gui-editor/).
