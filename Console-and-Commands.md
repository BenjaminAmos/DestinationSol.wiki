You can open the console by pressing `~` or `F1` on your keyboard.

# ChangeShip
This command changes the player's ship.
Arguments:
* `ShipID` - id of the ship you want to change to. in format `module:ship`

Usage: `changeShip [ShipID]` example: `changeShip core:imperialTiny`

# Die
This command instantly destroyes player's ship. It takes no arguments.

Usage: `die`

# Position
This command outputs the position of the hero.
Arguments:
* Format (optional) - specifies format of the outputed text. Possible values are:
  * `terse` - minimal format
  * `verbose` - intuitive, user-readable format
  * `bold` - a format designed for maximum visibility
  * `internal` - it is the default and is used by the engine itself

Usage: `position [format]` example: `position terse`

# Respawn
This command respawns player's ship. Player has to be already dead for it to do anything. It takes no arguments.

Usage: `respawn`

# GodMode
This command makes player's ship invincible or not invincible if it is already.

Usage: `godMode`

# Help
This command prints a list of all commands or detailed information on a specific one.

Usage: `help [command]`

# SetHealth
This command sets hero health to a value in an argument. It has to be between 0 and maximum health.

Usage: `setHealth [value]`