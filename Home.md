This wiki will be expanded more in the future.  For now, it just contains usage.

## Usage

* Single-player:  `java -jar desktop-0.0-demo5.jar --single`
  * Client can be found here:  https://github.com/jmdisher/OctoberPlains/releases/tag/v0.0-demo5
  * NOTE:  Even single-player is technically running a multi-player server (which others can join) on port 5678
* Multi-player:  `java -jar desktop-0.0-demo5.jar --multi USER_NAME HOSTNAME PORT`
  * `USER_NAME` can be anything, but must be unique in a single server instance (this allows you to reconnect as the same user)
  * `HOSTNAME` can be a name or IP while `PORT` is just the port number
  * Server can be found here:  https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo5

## Controls

* arrow keys or WASD to move around
* space to jump (note that you can only jump if already on the ground)
* `I` to open/close inventory and crafting options
  * note that crafting options (top-left) are intentionally time-delayed but are faster in more sophisticated crafting stations
  * player inventory is top-right
  * the inventory on the ground is at the bottom
* left-click to break block (hold down to finish breaking)
* right-click in empty space to place selected block
* right-click on a crafting station to open its inventory and crafting interface
  * if the block requires fuel (like a furnace), press `F` to toggle between the inventory and fuel inventory
* hold `Q` to select the block 1 layer up, `Z` to select the block 1 layer down
