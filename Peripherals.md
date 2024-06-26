# Turtle Upgrades
## Vortex Upgrade
TODO - recipe

This allows a turtle to communicate with any TARDIS through the vortex, as long as you have its UUID.

***

It adds many methods, [source code for these may provide more info](https://github.com/Duzos/aitcompute/blob/trunk/src/main/java/mc/duzo/aitcompute/common/peripheral/VortexPeripheral.java)

- `dematerialise(string uuid, boolean? autopilot)` -> dematerialise tardis
- `materialise(string uuid)` -> materialise tardis
- `setDestination(string uuid, int x, int y, int z, int dir, string? dim)` -> sets the destination of tardis
- `getPosition(string uuid)` -> return position in table of {x, y, z, dir, dim}
- `getDestination(string uuid)` -> return destination in table of {x, y, z, dir, dim}
- `getSpeed(string uuid)` -> return int speed of tardis
- `setSpeed(string uuid, int speed)` -> set speed of tardis
- `getFlightProgress(string uuid)` -> return 0-100 percentage based off flight progress
- `findTardisId()` -> return string uuid or empty. util method. place turtle inside tardis and run to get valid uuid


