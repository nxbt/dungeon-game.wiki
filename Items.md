# Items and the Inventory system

Inventories are classes that store items and interact with them. Every inventory is comprised of slots, and each slot can store one of any items at a time. Certain slots can only hold certain items, and parents of inventories can poll individual slots to determine their contents. For example, player armor slots can only contain armor, and this armor is polled for an update function, to apply special effects. Slots can also exist independently.

Weapons are randomly generated from a selection of parts. For instance swords are made by combining a Hilt, Guard, and Handle.