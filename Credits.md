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

### Lighting


### Player Menu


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

### Level Design




### 

## Artist
