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

## Artist
