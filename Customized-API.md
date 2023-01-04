In this script, you can implement your custom API to fit it to your needs.

There are two API files you can modify: `client/api.lua` and `server/api.lua`.

## `Client` GetVehicleExtraData
This function is used to get the vehicle extra data, you can use this to store extra data (such as fuel) for the vehicle to the database.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| vehicle   | Int  | `12345` |

**Return:** Table (Vehicle extra data)

## `Client` SetVehicleExtraData

This function is used to set the vehicle extra data that return from the database.

| Arguments | Type  | Example        |
| --------- | ----- | -------------- |
| vehicle   | Int   | `12345`        |
| data      | Table | `{fuel = 100}` |

## `Client` SendNotification

This function is used to send notifications

| Arguments | Type   | Example        |
| --------- | ------ | -------------- |
| message   | String | `Hello World!` |

## `Server` GetPlayerJob

Get a player job name, can be used in a role play server.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| player    | Int  | `10`    |

**Return:** String (Player job name)

## `Server` GetPlayerNickname

Get a player nickname or game name.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| player    | Int  | `10`    |

**Return:** String (Player nickname)

## `Server` GetPlayerMoney

Get a player cash or bank account.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| player    | Int  | `10`    |

**Return:** Int (Player money or bank account)

## `Server` RemovePlayerMoney

This function will remove players money when they pay for the parking fees.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| player    | Int  | `10`    |
| amount    | Int  | `1000`  |

## `Server` IsPlayerHaveParkingCard

Check if player have parking card item, player will not need to pay the parking fees if he has a parking card.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| player    | Int  | `10`    |

**Return:** Boolean (Is player have parking card)

## `Server` GetIdentifierById

This function is used to get the player identifier, it will be executed when the player joins the game.

| Arguments | Type | Example |
| --------- | ---- | ------- |
| player    | Int  | `10`    |

**Return:** String (Player's identifier, such as steam id)

## `Server` IsWhiteListPlayer

This function is used to check if the player is in the whitelist of the parking.

| Arguments | Type   | Example     |
| --------- | ------ | ----------- |
| parking   | String | `parking_1` |
| player    | Int    | `10`        |

**Return:** Boolean (Is player in whitelist)

## `Server` IsBlackListCar

This function is used to check if the car is in the blacklist.

| Arguments | Type   | Example      |
| --------- | ------ | ------------ |
| parking   | String | `parking_1`  |
| model     | Int    | `1879135757` |

**Return:** Boolean (Is car in blacklist)

## `Server` IsAllowType

This function is used to check if the car is in the allowed class list.

| Arguments    | Type   | Example      |
| ------------ | ------ | ------------ |
| parking      | String | `parking_1`  |
| vehicleClass | Int    | `1`          |

**Return:** Boolean (Is allow vehicle type)

## `Server` IsOwnedVehicle

This function is used to check if the car is owned by the player.

| Arguments | Type   | Example   |
| --------- | ------ | --------- |
| player    | Int    | `10`      |
| plate     | String | `ABC 123` |

**Return:** Boolean (Is owned car)

## `Server` SendNotification

This function is used to send notifications to the player.

| Arguments | Type   | Example        |
| --------- | ------ | -------------- |
| player    | Int    | `10`           |
| message   | String | `Hello World!` |

## `Server` OnVehicleStored

This function will be trigger after the player stored a car.

| Arguments | Type   | Example     |
| --------- | ------ | ----------- |
| player    | Int    | `10`        |
| parking   | String | `parking_1` |
| plate     | String | `ABC 123`   |

## `Server` OnVehicleDrive

This function will be trigger after the player drive out a car.

| Arguments | Type   | Example     |
| --------- | ------ | ----------- |
| player    | Int    | `10`        |
| parking   | String | `parking_1` |
| plate     | String | `ABC 123`   |

## `Server` OnVehicleImpounded

This function will be trigger after a car impounded by the police/admin.

| Arguments | Type   | Example     |
| --------- | ------ | ----------- |
| player    | Int    | `10`        |
| parking   | String | `parking_1` |
| plate     | String | `ABC 123`   |

## `Server` IsAllowedParking

This function is used to check if a player can be parking cars here.

You can do any logic check here, such as if the player has enough levels, has the correct job, etc.

| Arguments | Type   | Example     |
| --------- | ------ | ----------- |
| player    | Int    | `10`        |
| parking   | String | `parking_1` |
| plate     | String | `ABC 123`   |

**Return:** Table (Is allowed to park)

```lua
{
    -- Allowed to park here?
    allowed = false,
    -- Message will return to the player
    message = "You cannot park here because you are not the police.",
}
```

## `Server` IsAllowedDrive

This function is used to check if a player can drive out a car from this parking.

You can do any logic check here, such as if the player has enough permissions, has the correct job, etc.

| Arguments | Type   | Example     |
| --------- | ------ | ----------- |
| player    | Int    | `10`        |
| parking   | String | `parking_1` |
| plate     | String | `ABC 123`   |

```lua
{
    -- Allowed to drive out car?
    allowed = false,
    -- Message will return to the player
    message = "You cannot drive your car because you are not the police.",
}
```
