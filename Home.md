Overview
This guide is intended for developers who wish to customize or extend the Minecraft addon. It provides a detailed breakdown of the file structure, functions, and components used in the project. Every key component, function, and script is documented with references to their respective locations within the project.

File Structure
The project is organized into the following directories and files:

scripts/: The primary directory containing all the logic and event handling scripts.
main.ts: The entry point of the addon where global variables and main event subscriptions are defined.
events/: Contains scripts that handle Minecraft events.
afterEvents/: Handles events that occur after a specific action (e.g., player break block, player join).
beforeEvents/: Handles events that occur before a specific action (e.g., chat send, item use).
libraries/: Contains utility scripts and data management functions.
admin/: Handles administrative actions and menus.
data/: Manages data related to players, items, and the world.
enchantments/: Manages custom enchantments.
chatFormat.ts: Handles chat formatting functions.
commands.ts: Handles all custom commands within the addon.
Detailed Breakdown of Scripts
1. scripts/main.ts
Purpose: Entry point of the addon, initializing global variables and subscribing to key events.
Key Variables:
playersData: Stores player-specific data using the PlayerData class.
allPlayers: Retrieves all players in the world at the start.
Event Subscriptions:
Player Interactions: playerInteractWithEntity, playerInteractWithBlock
Player Lifecycle: playerSpawn, playerLeave, playerJoin
Block Events: playerBreakBlock
Chat Events: chatSend
Item Use: itemUse
2. scripts/commands.ts
Purpose: Contains all custom commands available in the addon.
Key Functions:
Command Handlers:
help(event, args): Displays the help menu.
report(event, args): Handles player report commands.
punish(event, args): Restricts player actions.
unpunish(event, args): Lifts restrictions on a player.
plot(event, args): Creates a plot for the player.
addPerm(event, args): Adds permissions for another player to interact with the plot.
removePerm(event, args): Removes permissions for a player.
resetPlots(event, args): Resets all plots.
Utility Functions:
invalidPermissions(event): Sends an error message when a player lacks the necessary permissions.
setPlotArea(event, args): Sets the plot area for the world.
3. scripts/libraries/data/generators/generatorData.ts
Purpose: Manages data related to block generators.
Key Variables:
validBlockTypes: Defines valid blocks that can be generated, categorized by tool type.
toolTypes: Maps tools to their respective categories (e.g., pickaxes, axes).
4. scripts/libraries/data/item/ItemData.ts
Purpose: Handles item-specific data and operations.
Class: ItemData
Methods:
getDynamicProperty(key): Retrieves dynamic properties of an item.
setDynamicProperty(key, value): Sets dynamic properties on an item.
getLore(), setLore(lore): Manages item lore.
addEnchantment(enchantment): Adds custom enchantments to an item.
updateLore(): Updates the lore of the item based on its current properties.
5. scripts/libraries/chatFormat.ts
Purpose: Handles formatting for in-game chat messages.
Key Functions:
removeFormat(str): Strips Minecraft formatting codes from a string.
chatSuccess(player, message): Sends a success message to a player.
chatWarn(player, message): Sends a warning message to a player.
chatError(player, message): Sends an error message to a player.
chatServer(player, message): Sends a server-branded message.
6. scripts/libraries/data/world/worldData.ts
Purpose: Manages data related to the world.
World Data Handler: Contains functions to get, set, and delete world data properties.
get(key, world): Retrieves a property from the world.
set(key, value, world): Sets a property on the world.
has(key, world): Checks if a property exists.
delete(key, world): Deletes a property.
7. scripts/events/afterEvents/playerBreakBlock.ts
Purpose: Handles events that occur after a player breaks a block.
Key Functions:
telekinesisAfterBreak(event): Manages the custom behavior when a block is broken, including applying enchantments and effects.
Integration:
References toolTypes and validBlockTypes from generatorData.ts to determine block drops.
8. scripts/libraries/enchantments/enchantmentHandler.ts
Purpose: Handles custom enchantment logic.
Key Variables:
enchantments: Stores data about all available custom enchantments.
enchantmentTitles: Maps enchantment names to their display titles.
Key Functions:
handleEnchantmentMenu(player, playerItem, playerSlot): Opens the custom enchantment menu.
openEnchantmentMenu(player): Opens the enchantment menu for a player.
9. scripts/events/afterEvents/playerJoin.ts
Purpose: Handles events that occur after a player joins the game.
Key Functions:
handlePlayerJoin(event): Manages the player's first join experience, sending messages and setting default inventory items.
10. scripts/libraries/admin/adminMenuHandler.ts
Purpose: Handles the admin menu and actions.
Key Functions:
handleAdminMenu(player): Displays the admin menu to the player.
openBaseMenu(player, commandRan): Opens the menu for a specific admin action.
11. scripts/libraries/admin/adminActions/moderationActions.ts
Purpose: Contains actions related to player moderation.
Key Functions:
warn(player, targetPlayer): Warns a player.
kick(player, targetPlayer): Kicks a player from the server.
ban(player, targetPlayer): Bans a player from the server.
unban(player, targetPlayer): Unbans a player.
12. scripts/events/beforeEvents/chatSend.ts
Purpose: Handles chat-related events before they are sent.
Key Functions:
chatSend(event): Processes chat messages, applying rank colors and handling commands.
13. scripts/events/beforeEvents/ItemUseOn.ts
Purpose: Handles events that occur before an item is used on a block.
Key Functions:
handleAdminStick(event): Opens the admin menu if the player uses the admin stick.
14. scripts/libraries/data/player/playerData.ts
Purpose: Manages player-specific data, such as ranks and effects.
Class: PlayerData
Methods:
getRanks(): Retrieves the player's ranks.
addRank(rankName): Adds a rank to the player.
removeRank(rankName): Removes a rank from the player.
getEffects(): Retrieves all active effects on the player.
addEffect(effectName, effectData): Adds a custom effect to the player.
removeEffect(effectName): Removes an effect from the player.
Conclusion
This guide provides a comprehensive overview of the structure and functionality of the Minecraft addon. Each script and component is detailed to aid developers in understanding and extending the project. For further customization or integration, developers can refer to the relevant sections in this guide to locate and modify specific features or behaviors within the addon.

This documentation should serve as a solid foundation for anyone looking to dive deep into customizing or extending the functionality of the Minecraft addon. If more details or additional sections are required, feel free to ask!