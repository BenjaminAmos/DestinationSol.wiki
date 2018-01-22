Abilities are special actions that a ship in Destination Sol can perform. There are several types of abilities. This guide will show you the different kinds of abilities that can be added to your ship via the JSON file associated with it.

# Slow Motion
This ability slows down time. It has three attributes
- type: "sloMo" -- This tells the game that this ability is Slow Motion
- factor: This can be any number below one. It is a multiplier for the speed of time in the game. So, a factor of 0.5 slows time down to half it's previous speed
- rechargeTime: The amount of time (seconds) that it takes to recharge this ability

The JSON attribute for this ability looks like this:
```JSON
"ability": {
    "type": "sloMo",
    "factor": 0.5,
    "rechargeTime": 4
}
```

# Teleportation
This ability teleports the user. It also has three attributes.
- type: "teleport" -- This tells the game that this ability is Teleportation
- angle: This can be any number from 180 to -180. It indicates at which angle your ship should teleport away
- rechargeTime: The amount of time (seconds) that it takes to recharge this ability

The JSON attribute for this ability looks like this:
```JSON
"ability": {
    "angle": 120,
    "rechargeTime": 4,
    "type": "teleport"
}
```

# Knock Back
This ability sends out a concussive wave from the player that knocks back all objects within range. This one has 3 attributes as well

- type: "knockback" -- This tells the game that this ability is Knock Back
- force: The amount of power to give the concussive wave
- rechargeTime: The amount of time (seconds) that it takes to recharge this ability

The JSON attribute for this ability looks like this:
```JSON
"ability": {
    "type": "knockBack",
    "force": 150,
    "rechargeTime": 10
}
```