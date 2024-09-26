Basic usage of the OctoberPlains client (updated for `desktop-1.0-pre5` but should apply to other versions, just with a different name).

## Usage

* Single-player:  `java -jar desktop-1.0-pre5.jar --single`
  * Client can be found here:  https://github.com/jmdisher/OctoberPlains/releases/tag/v0.0-demo8
  * NOTE:  Even single-player is technically running a multi-player server (which others can join) on port 5678
* Multi-player:  `java -jar desktop-1.0-pre5.jar --multi USER_NAME HOSTNAME PORT`
  * `USER_NAME` can be anything, but must be unique in a single server instance (this allows you to reconnect as the same user)
  * `HOSTNAME` can be a name or IP while `PORT` is just the port number
  * Server can be found here:  https://github.com/jmdisher/OctoberProject/releases/tag/v1.0-pre5

## Controls

* arrow keys or WASD to move around
* space to jump (note that you can only jump if already on the ground)
* `I` to open/close inventory and crafting options
  * note that crafting options (top-left) are intentionally time-delayed but are faster in more sophisticated crafting stations
  * player inventory is top-right
  * the inventory on the ground is at the bottom
* `Esc` will close any open windows
* left-click to break block (hold down to finish breaking)
* left-click on another entity (player or creature) to attack it
* right-click in empty space to place selected block
* right-click on a crafting station to open its inventory and crafting interface
  * if the block requires fuel (like a furnace), press `F` to toggle between the inventory and fuel inventory
* right-click on a creature to use the item on it (currently only works with wheat used on cows to put them into "love mode")
* right-click on a block to use the selected item on it, where applicable (bucket on water, full bucket on air, fertilizer on crops, etc)
* hold `Q` to select the block 1 layer up, `Z` to select the block 1 layer down
* numbers `1` through `9` to select hotbar slot
  * when in inventory screen, click on an inventory item to select it in that hotbar slot
