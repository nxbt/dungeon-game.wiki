#Weekly Patch Notes
This is a record of all of the features added in the past, updated weekly, recorded after the last changes every Wednesday night.

#####Week 5 (8/31/16)
* Updated to a newer version of libGDX to take advantage of new features
* Reworked pathfinding to use new libGDX AI
* Added village castle generation
* Started working on a tutorial sequence
* Added doors back into the game
* Added keys
* Added locked doors
* Added a guide NPC who will help you through the tutorial sequence
* Added particle effects, which are pooled to reduce impact on lag
* Enemies now bleed when hit
* Torches now give off ember
* Light from entities now only shows after the entity has been seen by the player
* Enemies explode into chunks when killed
* Added a dummy enemy that ignores the player - specifically for the tutorial sequence
* Reworked castle generation
* Added clickable tag to entities which will specify if the entity can be clicked on or not
* Created a new tutorial sequence to teach new players how to play the game
* Added footprints
* Characters on low life will bleed
* Lights will turn on when first seen
* New gold counter animation
* Added bones sprite
* Added bars
* Fixed a bug where dual wielding swords would cause them to colide with each other
* Fixed a bug where the tiles would "smear" on the top and right sides of the 
* Fixed a bug where popups would presist between floors
* Various other bug fixes and optimizations

#####Week 4 (8/19/16)
* Time traveled 6 month and 2 days into the future
* Refactored everything
* Minor text fixes
* (Actually though lots of changes that we can't be bothered to list here)

#####Week 3 (2/10/16) 
* Refactored Sword swinging.
* Fixed Crash when pathing outside of an area.
* Started adding sounds engine.
* Fixed a bug where entities wouldn't appear in the right spot.
* Added background textures to HUD slots.
* Added wiki pages for effects.
* Added friendly NPCs for the player to interact with.
* Added speech bubbles for characters to talk with.
* Fixed Bug w/ fireballs and Arrows knocking back even when dealing 0 damage.
* Sight debug (F10) now renders shaded areas for sight.
* Added gold, the game's currency.
* Enemies now drop gold and gold can be found in chests. (We're gonna be rich!)
* Picking up gold immediately adds it to your gold counter.
* Added conversations that can be started by clicking on a speech bubble.
* Dialogue options can be selected by clicking on them.
* Dialogue follows a tree structure.
* Added new effect: tangled; tangled characters can't move, but can still attack. 
* Added a new spell: vines.
* Vines can be shot out of the wand, and any enemy hit becomes tangled.
* Created a criteria system. Criteria can be check to see if it's true at any time.
* Updated chest spawning.
* The player no longer regenerates mana normally.
* Mana potions have been added to regen mana.
* You can now dual wield weapons, weapons in your right hand can be used with the right mouse button.

#####Week 2 (1/29/16) 
* Added a new type of weapon: medium. Mediums are used to cast spells, which have also been added.
* A wand has been added. Wand is the first medium added to the game.
* Wand currently has 2 spells to cast: fireball and heal. They can be cycled through using the O and P keys.
* the fireball spell creates a fireball entity towards where the player is pointing.
* the heal spell applies a heal effect to the player.
* changed how projectiles are handled to be more flexible.
* the effect icon on the HUD now has a background.
* added the window class, for drag-able windows.
* completely redesigned the inventory window. It's now made up of slot graphics and a new backdrop, and also extends the new window class.
* The inventory window now has an exit button in the top right.
* pressing ESC now closes the focused window.
* Fixed bug where bows weren't consuming arrows.
* HUD now displays contents of consumable slots and weapon slots. Clicking on the consumable slot will consume the item in that slot.
* Added button to open the inventory to the HUD.
* Moved the effect icons to the top right of the screen, instead of the top left.
* Added dynamic background behind effect icons.
* Added background for character portrait on the HUD for later use.
* Added textured slots for consumable slots and weapon slots.
* Reworked Visibility: characters now have a polygon that represents the area around them that they can see, entities that enter that area become permanently known to the character that sees them.
* Added item description pages, which contain in depth descriptions of the item. Can be accessed by holding SHIFT + right clicking on any item.
* Added character's face to the HUD.
* Certain calculations are staggered, where each entity only calculates them once every three frames to reduce lag.
* Fixed (beef) jerky angle bug.
* Removed OP bows and replaced them with reasonable bows
* Enemies now start with a random angle, instead of them all facing to the right.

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
* Enemies now have randomized drops based on their items.
* Added fight mode; you can't use weapons outside of fight mode, but you can't pick up items or access your inventory inside of fight mode.
* Chests are randomly placed in rooms and have random loot.
* Wearing the _Inconspicuous Hat_ now stops enemies from attacking you.
* Added the effect system; all characters have an array list of effects, which get updated every frame.
* Added a health potion, a consumable which allows the player to heal.
* Consumables can be used by middle clicking on them in an inventory, or placing them into a hotkey slot and pressing 1-5.
* Dropped items have a random angle.
* Updated how movement and acceleration are handled to be more flexible.
* Added a poison effect, which deals damage to a character in 30 frame intervals.
* Player mana and stamina regen are handled by permanent effects
* Weapons have a list of effects that they add to an character when they hit.
* On the HUD there is now a list of currently active effects (only specific effects show).
* Updated how everything in the game now references the world (by having a private variable instead of taking in the world for each function).