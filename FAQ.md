# Frequently Asked Questions

## **Q. How do I create an arena?**

A. Here's a video tutorial:

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/3aVz9jQKJ2E/0.jpg)](http://www.youtube.com/watch?v=3aVz9jQKJ2E)

***

## **Q. How do I create a kit?**

A. Simply put the items you want in the kit into your inventory & armor slots and type `/duels savekit [name]`!

***

## **Q. How do I create a queue?**

A. If kits are enabled, type `/duels createqueue [money] [kit]`. Otherwise, use `/duels createqueue [money] -`.

***

## **Q. How do I create a join sign for a queue?**

A. Type the following command while looking at a sign:
**With Kit:** `/duels addsign [money] [kit]` 
**Without Kit:**  `/duels addsign [money] -`
*NOTE: There must be a existing queue to create a join sign!*

***

## **Q. How do I setup Sumo with Duels?**

A. Check out the following video:

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/uiSQTC09TXY/0.jpg)](http://www.youtube.com/watch?v=uiSQTC09TXY)

***

## **Q. How do I create BuidUHC / an automatically resetting arena?**

A. You can create a self-resetting arena with **[[Duels Extension] ArenaRegen](https://www.spigotmc.org/resources/duels-extension-arenaregen.59686/)**!

***

## **Q. My players are not receiving kits when a duel starts. What's going on?**

A. You are most likely using a plugin that separates inventories among worlds, such as PerWorldInventory or Multiverse-Inventories. These plugins are not compatible with Duels unless you follow these steps:
1. Move all your arenas into a single world.
2. Create a duel lobby in the same world.
3. Disable dueling in other worlds using the `blacklisted-worlds` option.
4. You're done! This limits dueling to one world, preventing the issue.

***

## **Q. I'm getting an 'invalid plugin.yml' error after installing a Duels extension. Why?**

A. Extensions must be placed inside the folder `plugins/Duels/extensions/` for them to function.

***

## **Q. I want players to be teleported to their last location instead of duel lobby. What should I do?**

A. Simply enable the option `teleport-to-last-location` in **config.yml**!

***