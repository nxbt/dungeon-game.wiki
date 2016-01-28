#Weekly Patch Notes
Here is a record of all of the features added in the past week, recorded every Friday night.

#####Week 1 (1/22/16) 
* Added Character class, many of the methods that were in Dynamic are now in Character, which extends Dynamic.
* The Player and Enemies now extend the Character class instead of the Dynamic class.
* All Characters have a list of known entities, and enemies only path to the player if they know the player exists.
* Enemies now attack the Player with their weapons.
* Gave some enemies bows instead of swords
* Added the _One Tapper_, a sword that deals 1000 damage (for debugging)
* Made some balance changes to weapons, bow can no longer knock enemies into walls.
* Arrow fired from bows now become items if they missed, and can be picked up.
* Holding the left SHIFT key and clicking on a dropped item now automatically adds the item to your inventory.
* Holding the left SHIFT key and hovering on a dropped item now pops up the item's description.
* Enemies now have randomized drops based on their weapon.
* Added fight mode; you can't use weapons outside of fight mode, but you can't pick up items or access your inventory inside of fight mode.
* Chests are randomly placed in rooms and have random loot.
* Wearing the _Inconspicuous Hat_ now stops enemies from attacking you.
* Added the effect system; all characters have an array list of effects, which get updated every frame.
* Added a health potion, a consumable which allows the player to heal.
* Consumables can be used by middle clicking on them in an inventory, or placing them into a hotkey slot and pressing 1-5.
* Dropped items have a random angle.
* Updated how movement and acceleration are handled to be more flexible.
* Added a couple effects (heal, stamina regeneration, mana regeneration, stun, dizziness, immune).

#####Week 2 (1/29/16) 
* TBD