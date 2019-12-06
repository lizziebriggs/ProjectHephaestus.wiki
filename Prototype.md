## Prototype

[A video](https://youtu.be/EjEbw6-_h7A) has been uploaded to YouTube demonstrating the high-fidelity prototype

[Programming: Lizzie Briggs and Ian Barrow][Whiteboxed Scene: Alex Southall]

### Evaluation
Overall the prototype was successful in delivering a demonstration of some of the more basic features of the game, such as grabbing items, smelting them in the furnace and hammering them into new items.

The main issue found in the prototype was the inaccuracy of which the player can pick objects up - although objects become highlighted when they can  be grabbed, the controls were temperamental as whether the object would actually be picked up or not, which becomes very irritating. As well as this, due to the collider on the object, when the player is finally holding the item it stops them moving in the direction the user is holding it, for example if the player holds the item directly in front of them, they cannot move forwards, and if the player picks the item up from under them, they begin to fly upwards. Another issue related to this is that the player cannot hammer the item whilst they are holding it, which although isn't a major issue, if rectified to allow the player to hold the item down onto the anvil would help create a more realistic smithing experience. However, this can be fixed easily by adjusting the state of the objects collider when it is being held by the player.

Another slight bug is that a timer is meant to delay how long it takes for items to smelt - as the video shows, as soon as items are thrown in the furnace, they are smelted right away, and also fall straight to the floor. Therefore the timer functionality will need to be fixed, as well as adjusting where the smelted item spawns so that it does not fall straight out the furnace.