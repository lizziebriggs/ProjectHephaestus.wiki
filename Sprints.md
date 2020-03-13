## Sprint 1

Dates: 17/01/20 – 24/01/20

Scrum Master: Clement Smith

### Sprint Backlog:

**Designers:**
The designers will work on having a menu which will respond to a press of a button, this menu should be able to be moved around by the player.

**Artist:**
All basic models will be created, they will be primitive and at the first stage of production, this means there will not be a lot of detail and no textures, but the user will be able to visually see what everything is.

**Engineers:**
Re–familiarising themselves with the project, correcting any problems with the high-fidelity prototype and making into the first stage of the game.

### Sprint Review:

**Designers:**
The designers did not complete their task, however did start a basic object that could be moved around in the worldspace by the player, using a script that the engineers made. 

**Artist:**
The artist has created five basic models which has been put into the project, they are not textured but they are finished clean models. 

**Engineers:**
The engineers re-familiarised with the high-fidelity prototype version of the game, fixing some issues with the grabbing mechanic. The engineers also began the base mechanics for the furnace, where the player can place a item to smelt into the furnace, and after a specified amount of the time a smelted item is created.

## Sprint 2

Dates: 24/01/20 – 31/01/20

Scrum Master: Alex Southall

### Sprint Backlog:

**Designers:**
The designers will refine the button pressing. As well as create a laser point for clicking onto assets. continue previous weeks task.

**Artist:**
The artist will create the model for the first Mesopotamia stage.

**Engineers:**
The engineers will add visual elements to the furnace when smelting and will adjust the hammering mechanic on the anvil to register hits. The Technical Director also implemented particle effects so that fire appears when an item is smelting and smoke appears once an item is smelted

### Sprint Review:

**Designers:**
The designers did not complete the task of creating a working UI which used a laser to click on assets. The designers looked at how UI can be used effectively in VR using world space canvases, added text to previous weeks object to create a basic UI object that could be grabbed and read by the player.

**Artist:**
The artist created and exported the first Mesopotamia stage with textures

**Engineer:**
The engineers added a visual timer to the furnace smelting mechanic and improved the anvil hammering mechanic so that the item is held on place on the anvil and hammer hits are registered better. The Lead Engineer also improved grabbing mechanic by adding a laser to showing when the player can pick up an object.

## Sprint 3

Dates: 31/01/20 – 07/02/20

Scrum Master: Lizzie Briggs

### Sprint Backlog:

**Designers:**
Begin development of the job board mechanic, so the player will be able to see what items they can craft. Continue previous week tasks, additionally Sounds will also be sourced to be implemented in future sprints.

**Artist:**
Finish and texture models for the first mesopotamia level and export to be added into the beta development scene

**Engineers:**
Begin development on the anvil hammering gauge - the gauge will not be expected to measure force when the hammer hits the objects but must move back and forth, changing colours to match the threshold values of the object being hammered. This will require the player to hit at accurate timings.

### Sprint Review:

**Designers:**
Basic Job slabs were made that could be grabbed by the player to see information about jobs that need to be completed, however do not have any purpose or user interaction. Some sounds were sourced for future implementation.

**Artist:**
Completed all models for the level, however have not yet been added into the beta development scene.

**Engineers:**
The engineers developed a hammering gauge that appears when a malleable material is place on the anvil, and moves up and down displaying the different thresholds at which the item placed on the anvil must be hit by changing colours as it moves up and down. The gauge was also made to work so that items can have different amounts of thresholds.

## Sprint 4

Dates: 7/02/20 - 14/02/20

Scrum Master: Jack Denne

### Sprint Backlog:

**Designers and Engineers:**
Due to an issue with merging documents on the git, designers and engineers will work together to recover any lost documents to return to the point where they were previously.

**Artist:**
Work on second stage for Egypt and add textures to all currently finished models.

### Sprint Review:

**Designers and Engineers:**
Documents were recovered and correctly merged.

**Designers:**
Added basic job board to project.

**Artist:**
Continued work on Egyptian stage and added textures to first stage.

**Engineers:**
The Lead Engineer developed a prototype portal system in which portals render the scene in which the player is transported to, and the player can move back and forth between portals(/scenes).

## Sprint 5

Dates: 14/02/20 – 21/02/20

Scrum Master: Ian Barrow

### Sprint Backlog:

**Designers:**
Expand job board with tasks that can be selected for completion. Complete previous weeks tasks. Add in item select for forge to allow user to use a single ore type (bronze) and select items they wish to begin crafting.

**Artist:**
Create hub area 3D models. Continue Egypt level assets. Create decorative item for Mesopotamia level that is used to load the level in the hub.

**Engineers:**
Fix bug with player teleportation. Implement anvil hammering to use gauge bar value to determine item quality.

### Sprint Review:

**Designers:**
The designers' tasks were not completed. Designers attempted to create an active job system but were not successful and will be continued in the next sprint.
 
**Artist:**
The artist's tasks were completed fully. 

**Engineers:**
The Lead Engineer was able to fix the bug with the player teleportation so that the player moves smoothly between levels. Both engineers implemented a grading mechanic so that dependant on when the player hammers the item on the anvil, the threshold in which the item is hammered affects whether the final hammered item is bad, okay, good or perfect.

## Sprint 6

Dates: 21/02/20 – 28/02/20

Scrum Master: Clement Smith

### Sprint Backlog:

**Designers:**
The design team will work on starting a function to let the user choose which item they want to create through the furnace as a new additional feature. The design team will also be changing and completing the job board to correctly implement the new feature. Continue previous week tasks  

**Artist:**
The artist will complete and texture Egypt stage whilst also creating some objects to be made within the Egypt level for example a heart scarab, pharaoh mask and amulet. The artist will also texture the hub area this will be the completion of the hub space.    

**Engineers:**
The engineers will continue working on refining the anvil mechanic so that the correct final points of the item is calculated.

### Sprint Review:

**Designers:**
Continued working on active job board mechanic, could not complete task without engineers creating scripts that allowed for a job to be active while all of the others were not active. Next week focus is on creating a player menu and also UI elements for other mechanics in the game.

**Artist:**
Artist finished all tasks apart from some texturing he will do in next week. 

**Engineer:**
The engineers completed the task of calculating the final points of the item once hammered. Points are calculated based on hit timing from the gauge thresholds. The engineers also conducted a white-box test to assert calculations work as expected - all tests passed.

## Sprint 7

Dates: 28/02/20 – 06/03/20

Scrum Master: Alexander Southall

### Sprint Backlog:

**Designers:**
Player UI with working settings feature, continued development on UI graphics, particle effects and sound design. 

**Artist:**
Create different textures for craftable items depending on their quality

**Engineers:**
Continue anvil mechanic development by ensuring the item to come out once hammered is the right model to match the quality of the final item.

### Sprint Review:

**Designers:**
Finished player UI that can be accessed through a wrist button. Allows player to see their total score, change the movement speed and rotation speed settings and also quit the game. Furnace particle effects were fixed so that the fire and the smoke did not go through the model. Changed size of anvil particle effects so that they were smaller. Created a coin particle effect for job completion that has different amount of coins based on the quality of the item that is created. Fire particle effects in hub were created. Changed Mesopotamia anvil hit bar graphics to match the level's aesthetic. Added relevant font and changed job slab graphics. Fixed text on furnace so that it wasn't blurry. Created basic UI for amount of points added to the player when a job is completed. Fully laid out Mesopotamia level, adding scenery outside that were created by the artist. Created a light that turns on when a level is loading.

**Artist:**
Four different item qualities were create

**Engineers:**
The engineers achieved their task so that the correct quality item is produced depending on the thresholds in which the item is hammered. The mechanic has been worked in a way that allows the designers to customise possible outputs without running into errors. The Lead Engineer also completed the job board mechanic which was due to be completed by the Designers by last sprint.

## Sprint 8

Dates: 06/03/20 – 13/03/20

Scrum Master: Alex Southall

### Sprint Backlog:

**Designers:**
Continue with changing UI elements for the Egyptian level, import the Egyptian level asset and setup the scene. Create particle effects for the Egyptian level. Finish particle effects for the HUB Room and fully implement the sound in all current levels and scenes. Created new UI elements for a new furnace feature.  

**Artist:**
Finish textures for both Egypt and Mesopotamia stages as well as add particles and lighting to both.

**Engineers:**
Create mechanic to allow Furnace to use fuel and only operate whilst fuel is being used. Add temperature levels to furnace once fuel is implemented.

### Sprint Review:

**Designers:**
Finished all tasks assigned. Created a new magical fire particle effect using the previous fire as a base, changed a fire particle to a magical dust particle effect. Created a particle effect that activates when a level is loaded and changes colour to be relevant to the level era. Created a blue tinted light to light up the HUB Room. Added invisible walls to the HUB room so the player can not fall down in the pit. Added artists assets to the Mesopotamia level and placed them in the scenery that can be interacted with by the player. Added Egyptian level assets and placed everything in the level. Added scenery in the Egyptian level and created a flame particle for the candles. Added natural faint light in the room. Changed UI elements to match the Egyptian theme. Added sounds and background music to all levels, with the sounds music being relevant to the level that has been loaded. Sounds of coins were sourced and implemented, along with improved footsteps and Egyptian music.  

**Artist:**
Artist fully impletented each model, fixed topology error in Mespotamia, as well as added model for the three fuel sizes and a table workstation

**Engineers:**
The engineers completed a fully functioning furnace mechanic. The furnace now registers fuel which means that items will only smelt when there is fuel present in the furnace. Different sizes of fuel also effect the temperature of the furnace, and further development was done so that the temperature at which an item is smelted will effect the quality of the final item once hammered.
The Technical Director also worked on item rewards so that when the final item is put into the finished item box, the correct particle effect based on the quality of the item is triggered, and if all job tasks for the current level are completed, the key for the next level is produced. The player's score is also updated to display on their watch menu and the corresponding reward for the item (percentage of total reward based on item quality) displays on deposit.