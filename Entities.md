# Entity hierarchy

Entities in dungeon-game are handled by a class hierarchy. At the top, there is the entity abstract class. It contains the update function and draw function. Below it, there are the static and dynamic entity classes. Dynamic contains code for physics and collision. Dynamic branches off into individual entity classes, such as the play and enemy class. Static also branches into the Hud entity class, which is the super class for all entities displayed on the hud.

## List of Abstract Entity Classes
* [Entity](https://github.com/nxbt/dungeon-game/blob/master/dungeon-game-core/src/com/dungeon/game/entity/Entity.java)
* [Dynamic](https://github.com/nxbt/dungeon-game/blob/master/dungeon-game-core/src/com/dungeon/game/entity/Dynamic.java)
* [Static](https://github.com/nxbt/dungeon-game/blob/master/dungeon-game-core/src/com/dungeon/game/entity/Static.java)