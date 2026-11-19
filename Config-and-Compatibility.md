# Config and Compatibility

## Config file

`config/overthought_vehicles.json` is written with the defaults the first time the game starts. A value missing from an older file keeps its default; a file that doesn't parse is left alone and logged, not replaced.

| Key | Default | What it does |
|-----|---------|--------------|
| `partWear` | 1.0 | Multiplies all part wear |
| `fuelUse` | 1.0 | Multiplies fuel use |
| `generatorOutput` | 1.0 | Multiplies generator output |
| `cableRate` | 250 | E per tick a cable carries |

## Other mods

- **Jade** and **WTHIT:** look at a vehicle to see its fuel or charge, body condition, worst part and mileage. Optional: without them the plugin simply doesn't load.
- **Energy:** cables, generators, the battery bank and machines use NeoForge's energy capability, so they connect to other mods' cables and machines.
- **Fluids:** pipes, tanks, the pumpjack and the tanker use NeoForge's fluid capability and connect to other mods' pipes and tanks. Fuels carry the common `c:` tags (`c:crude_oil`, `c:diesel`, `c:gasoline`, `c:fuels/…`).
- **Create:** petrol is a real fluid (`overthought_vehicles:petrol`), so Create's pipes and tanks can hold it through the same NeoForge fluid capability. Not yet tested in game against Create.

## Multiplayer

The mod is needed on both the server and the client. Vehicles, the workshop, crashes, sounds and lights have been tested with two players on one server.

## Languages

English and Turkish.
