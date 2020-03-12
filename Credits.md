Here is laid out the exact details of what was achieved and can be found in the Beta version of Project Hephaestus

## Engineers

### Virtual Reality Controls
* Used Oculus assets to implement player controls
* Player can grab interactable objects
* VR controllers mapped so player can move with left joystick and turn with right joystick
* Player collider does not obstruct movement when holding objects

[Lizzie Briggs]

### Anvil
* Hold hammerable items
* Display striker gauge
* Register thresholds of which item can be hammered and speed for the gauge
* Register hammer hits
* Particle effects correspond to hit dependant on threshold at which item is hammered
* Calculates grade of item dependant on hammer hit timing
* Create hammered item
* Editable thresholds values and speeds of hammerable items for the designers
* Allows customisation of what can be created (dependant on quality of item) for the designers
* Forward designing implemented so extension of item creation will be possible
** E.g. item to be smelted and hammered multiple times to produce final item
* Assigns rewards for final item when deposited by player

[Ian Barrow and Lizzie Briggs]

### Furnace
* Takes in fuel and registers temperature dependant on amount and speed at which fuel is added
* Displays amount of fuel remaining as a gauge and current temperature of the furnace
* Furnace only smelts item when it has enough fuel
  * Text displays remaining smelting time, an displays "Out of Fuel" message when fuel is used up
* Player selects item of which the furnace must produce
  * Furnace creates selected item which can be hammered into the desired item
* Temperature at which the item is smelted affects the quality grading of the final item
* Particle effects for fire when the furnace has fuel and smoke particles appear for short time when item has smelted

[Ian Barrow and Lizzie Briggs]

### Level Portals
* Portals set up to be correctly positioned corresponding with level entrance.
* Podium holds item to activate portal
* Item contains variable relating to level ID to be loaded and colour for particle effect
* Level scene loads in as additional to hub area scene, creating smooth transition into level areas
* Portals transform position to the exit portal
* If item removed or replaced on podium, scene is unloaded/replaced

[Ian Barrow]

### Job selection
* Job board contains grabbable jobs, with job information required for player
* Finger interaction activates selected job based on button
* Item deposit requires to match current job
* Reward dependant on item quality giving percent of job reward

[Ian Barrow]

### Item Rewards
* Final item box registers item put once completed
  * Different particle effects triggered dependant on quality grade of item
* Points from final item displayed onto UI
* Checks if all jobs for the level is completed - if so spawns key for next level
  * Key is projected out of final item box
* Player's wrist menu is updated to display new score

[Lizzie Briggs]

## Designers

### Virtual Reality Controls
* Helped implement initial oculus player controller that can move around

[Jack Denne]
* Helped fix issue with player not being able to walk while holding an object due to collider size

[Clement Smith]

### Particles
* Made anvil particles smaller so they do not splash in users face.
* Fixed smoke particle so that it floated out through the roof of furnace.
* Fixed fire particle so that it did not float through the furnace model, made it so that it spits out flames from the front of furnace.
* Created fire particle that was later changed to a magical fire particle, that changes colour gradually from blue to purple throughout the particles lifetime.
* Created a magical dust particle that rains down from the roof in the hub.
* Created a coin particle effect that has four different versions depending on the quality of the item that is put in. Coin asset created by [Clement Smith].
* Created a flame flickering particle for the Egyptian level that is on top of the candles.

[Jack Denne]

* Created a level loader particle that changes colour depending on the level that is loaded.

[Clement Smith]

### Audio
* Walking sound sourced, edited by cutting parts and implemented. 
* Coin reward sound sourced, edited by cutting sound and cloning to lap each other for a better noise also implemented.
* Hammer hitting sound sourced, edited but cutting a long clip down to get the perfect hit and implemented.
* Furnace fire sound sourced, edited by cutting down so it can be looped and sound natural and implemented.
* Furnace smoke sound sourced, edited by making it quite so if doesn't overpower the fire and implemented.
* Furnace ding sound sourced, edited by cutting down so there is a loud and singular ding to get the players attention and implemented.
* Hub ambience sound sourced, edited by cutting and making it smooth on a loop to continuously play throughout the game. Also implemented.
* Mesopotamia ambience sound sourced, edited by cutting and making it smooth on a loop to continuously play throughout the level. Also implemented. 
Egypt ambience sound sourced, edited by cutting and making it smooth on a loop to continuously play throughout the level. Also implemented.

[Clement Smith]

### Lighting
* Added purple light effect that emits from the magical flame particles.
* Added orange light that emits from the furnace flames.
* Added small point lights in the Mesopotamia level that allows the player to be able to see all objects, but still allows shadows from the directional light in the scene.
* Added larger point light in the Egyptian level so that the inside of the room is lit up.
* Added blue HUB light that compliments the magical flames, allowing the player to be able to see items in the HUB room more clearly.

[Jack Denne]

* Added cream light that turns on when the portal is activated, providing a glowing effect from the protal.

[Clement Smith]

### Player Menu
* Implemented UI Helpers prefab from oculus that can be used to interact with UI elements in VR.
* Created button on the players wrist that can be clicked to open a menu.
* Created different menus that can be interacted with and opened by clicking on different buttons.
* Created settings menu that has two different player settings that can be changed to the players liking, including the Player Movement Speed and the Player Rotation Speed.
* Created a quit menu that closes the application. 

[Jack Denne]

* Designed buttons assets for the player menu, including the settings, the score, the quit and the resume.

[Clement Smith]

### World UI Elements

* Created anvil hit timing bar for Mesopotamia level.
* Created anvil hit timing bar for Egypt level.
* Created UI for the additional points to display when completing a task.
* Created a UI image for the jobs in Mesopotamia so it makes them more relevant for the period and so it is appealing to look at.  
* Created a UI image for the jobs in Egypt so it makes them more relevant for the period and so it is appealing to look at.
* Created buttons for the four custom objects which display above the furnace. 
* Sourced and implemented font to furnace and point system, also fixing the blurriness.
* Created custom fuel gauge on the furnace for the Mesopotamia level. 
* Created custom fuel gauge on the furnace for the Egypt level. 
* Created coin asset to be used within the item completion particle effect. 

[Clement Smith]

* Helped influence final design choices

[Jack Denne]

### Level Design
* Placed Mesopotamia updated level into final scene
* Placed Mesopotamia Pots, Runes and Dice into scene, moved placement of furnace and also added a table for the fuel and another table for the materials
* Placed Furnace, anvil and Job board stations into Mesopotamia level, corresponding to level design ideas
* Added out of order stations that will be used in future development of the level
* Added Egyptian level into final scene
* Added Egyptian Anubis, Jackal, Candles and Sarcophagus into scene
* Placed Furnace, anvil and Job board stations into Egyptian level, corresponding to level design ideas
* Added Invisible walls to the HUB area and the Mesopotamia level so that the player is more limited to the areas that they can access, along with not being able to lose items by throwing them out of the map

[Jack Denne and Clement Smith]





### 

## Artist
## Models and Textures
* Created Concept art for every stage and item used
* Modelled and texture first version of mespotamia stage
* Resized and retextered Mespotamia stage
* Fixed holes in the Mesopotamia stage
* Modelled and textured the Anvil
* Modelled and textured the Hammer
* Fixed the Hammer from breaking apart
* Modelled and textured The Storage Box
* Modelled and Textured the Grindstone
* Modelled and textured the Job Board
* Modelled and textured Mesopotamia Decoration (Pots, runes, sun dials
* Created Five versions of craftable seal
* Added a sky box to the mesopotamia stage
* Modelled and textured Egypt stage
* Modelled and Textured Egypt Decoration (Candles, Anubis statue, Anubis Dog, Sarcophagus)
* Modelled and textured Hub Room
* Modelled and textured Big Dice
* Exported every model into unity
* Created 28 textures