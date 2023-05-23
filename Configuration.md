The configuration file can be found in `zerodream_parking` folder, the file name is `config.lua`.

## debug
Enable or disable debug mode, useful for testing and find the issue.

| Value Type | Allow Value    | Default Value |
|------------|----------------|---------------|
| Boolean    | `true` `false` | `false`       |

## locale
Select which language you want to use in this script.

You can translate this script by adding a new language file in `locales` folder.

| Value Type | Allow Value    | Default Value |
|------------|----------------|---------------|
| String     | `en` `zh`      | `en`          |

## framework
Select which framework you are using

| Value Type | Allow Value                          | Default Value |
|------------|--------------------------------------|---------------|
| String     | `standalone` `esx` `esx1.9` `qbcore` | `standalone`  |

## stopEngine
Should the player stop the engine before parking cars?

| Value Type | Allow Value    | Default Value |
|------------|----------------|---------------|
| Boolean    | `true` `false` | `true`        |

## notOwnedCar
Can the player parking a vehicle he is not owned?

In standalone mode, it always allows.

| Value Type | Allow Value    | Default Value |
|------------|----------------|---------------|
| Boolean    | `true` `false` | `true`        |

## parkingCard
The item name of the parking card, can be any value.

| Value Type | Allow Value    | Default Value |
|------------|----------------|---------------|
| String     | `any`          | `parkingcard` |

## commands
Change the commands you want to use in game.

The `engineControl` and `parkingVehicle` value can be false to disable the commands.

| Table Key      | Value Type | Allow Value    | Default Value    | Description                          |
|----------------|------------|----------------|------------------| -------------------------------------|
| engineControl  | String     | `any`          | `enginecontrol`  | Command to control the engine on/off |
| parkingVehicle | String     | `any`          | `parkingvehicle` | Command to parking the cars          |
| findVehicle    | String     | `any`          | `findveh`        | Command to find your cars            |

## keyBinding
Change the key binds of the commands

| Table Key      | Value Type | Allow Value    | Default Value | Description                      |
|----------------|------------|----------------|---------------| ---------------------------------|
| engineControl  | String     | `any`          | `G`           | Key to control the engine on/off |
| parkingVehicle | String     | `any`          | `L`           | Key to parking the cars          |

## impound
The setting related to the impound system

| Table Key  | Value Type | Allow Value    | Default Value           |
|------------|------------|----------------|-------------------------|
| command    | String     | `any`          | `impound`               |
| job        | Table      | Table          | `{ 'police', 'admin' }` |

## parking
You can add a new parking zone by copy the default setting.

<details>
<summary>Click to view example</summary>

```lua
-- Parking id, should be unique, DO NOT USE 'global' AS PARKING ID
['parking_1']  = {
    -- Parking name
    name       = 'Parking 1',
    -- Parking position
    pos        = vec3(-320.1, -921.38, 30.0),
    -- The parking size
    size       = 50.0,
    -- Max cars can be parked in this parking
    maxCars    = 10,
    -- Allow vehicle class, can be find here: https://docs.fivem.net/natives/?_0x29439776AAA00A62 (use -1 means all, use , to separate multiple types)
    allowTypes = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 }, -- if you want to allow all class, change to { -1 },
    -- Parking fee per day in real life time
    parkingFee = 1000,
    -- Display notification?
    notify     = true,
    -- White list, can be identifier, ip and job name, player will not need to pay parking fee if they are in the whitelist
    whitelist  = {
        'identifier.steam:110000131d62281',
        'ip.127.0.0.1',
        'job.admin',
    },
    -- Black list of vehicle model
    blacklist  = {
        'adder',
        'banshee',
    },
},
```

</details>

| Table Key      | Value Type | Allow Value    | Default Value | Description                       |
|----------------|------------|----------------|---------------| ----------------------------------|
| name           | String     | `any`          | `Parking 1`   | The name of the parking           |
| pos            | Vector3    | Vector3        | /             | The position of the parking       |
| size           | Float      | `any`          | `50.0`        | The size of the parking           |
| maxCars        | Int        | `any`          | `10`          | How many cars can be parking here |
| allowTypes     | Table      | Table          | `{ -1 }`      | Allowed vehicle class [(More)](https://docs.fivem.net/natives/?_0x29439776AAA00A62) |
| parkingFee     | Int        | `any`          | `1000`        | Parking fees per day in real time |
| notify         | Boolean    | `true` `false` | `true`        | Should it display the help notify |
| whitelist      | Table      | Table          | /             | White list for parking free       |
| blacklist      | Table      | Table          | /             | Black list of vehicle models      |

## globalParking
You can enable global parking to allow players parking anywhere.

| Table Key      | Value Type | Allow Value    | Default Value | Description                       |
|----------------|------------|----------------|---------------| ----------------------------------|
| enable         | Boolean    | `true` `false` | `true`        | Enable or disable global parking  |
| maxCars        | Int        | `any`          | `10`          | How many cars can be parking here |
| allowTypes     | Table      | Table          | `{ -1 }`      | Allowed vehicle class [(More)](https://docs.fivem.net/natives/?_0x29439776AAA00A62) |
| distance       | Float      | `any`          | `50.0`        | The rendering distance of cars    |
| parkingFee     | Int        | `any`          | `1000`        | Parking fees per day in real time |
| whitelist      | Table      | Table          | /             | White list for parking free       |
| blacklist      | Table      | Table          | /             | Black list of vehicle models      |
