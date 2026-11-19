# Fuel

## Filling up

Vehicles leave the crate with a full tank. Each vehicle has its own tank size, in litres:

| Vehicle | Tank |
|---------|------|
| Sedan, Classic Sedan | 50 L |
| Muscle Car | 61 L |
| Off-Roader | 66 L |
| Pickup Truck, Tow Truck | 80 L |
| Tanker Truck | 200 L |
| Scooter | 8 L |
| Sport Bike | 18 L |

How fast it burns depends on speed, throttle, slope and load. A parked, empty vehicle burns nothing. The item's tooltip shows the tank and a rough range.

To fill up, hold a **Jerry Can** or the **fuel pump's nozzle** to the vehicle's **filler cap** and **hold right-click**. Fuel flows while you hold it, and stops when you let go, look away, the tank is full or the can is empty.

- **Drawing fuel out:** hold an **empty** jerry can to the filler cap and the flow runs the other way. This is how you take back the wrong fuel, or carry fuel to a vehicle stranded on the road.
- **Wrong fuel:** petrol in a diesel (or the other way round) and the engine won't run. Draw it out.
- **Leaking tank:** a crash can puncture the tank. It leaks until it is patched in the workshop.

## The fuel pump

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_fuel_pump.png" width="264" alt="Fuel Pump recipe"><br><sub><b>Fuel Pump</b></sub></td>
  </tr>
</table>

Two blocks tall. It has no window; what a right-click does depends on what you hold:

| In hand | What happens |
|---------|--------------|
| Full jerry can | Empties it into the pump |
| Empty jerry can | Fills it from the pump |
| Empty hand | Takes the **nozzle** off its hook; the hose follows you |
| Nozzle | Hangs it back up |

The nozzle goes back to the pump on its own if you walk more than 6 blocks away.

## Making fuel

Fuel takes **electricity** (see [Power and Roads](Power-and-Roads)). There are two routes:

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/fuel_line.jpg" alt="A production line of pumpjacks, refineries and generators"></td>
  </tr>
</table>

```
fossil:  oil deposit → pumpjack → crude oil → refinery → raw petrol / raw diesel → hydrotreater → petrol / diesel
bio:     organic matter → refinery → biomass → refinery → biofuel
```

### Oil deposits

Underground all over the Overworld, roughly one every 14 chunks between the deepest layer and y=48, lies a lens of **oil deposit** stone a few blocks wide. A black, smoking **oil seep** on the surface right above gives it away. The **Seismic Survey Kit** tells you how much oil is under you and how deep, or which way the nearest deposit lies.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_seismic_survey.png" width="264" alt="Seismic Survey Kit recipe"><br><sub><b>Seismic Survey Kit</b></sub></td>
  </tr>
</table>

### Pumpjack

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_pumpjack.png" width="264" alt="Pumpjack recipe"><br><sub><b>Pumpjack</b></sub></td>
  </tr>
</table>

A 1 × 3 × 3 machine. Place its wellhead over a deposit (on the seep is fine). It finds the shallowest deposit block below it, up to two blocks to the side. Each deposit block gives **1000 mB** of crude oil and then turns back into plain stone, so a deposit runs dry and the pumpjack has to move.

It pumps **10 mB per tick** for **8 E per tick** and pushes crude oil into anything it touches: a refinery next to it, another mod's pipe, or a tanker's hose. Right-click with an empty hand to see its tank, the reserve left below and its energy.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/pumpjack.jpg" alt="A pumpjack"></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_pumpjack.png" alt="The pumpjack screen"></td>
  </tr>
</table>

### Refinery

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_fuel_refinery.png" width="264" alt="Refinery recipe"><br><sub><b>Refinery</b></sub></td>
  </tr>
</table>

A 4 × 4 plant, 6 blocks tall: boiler house, control room, crude tank, a distillation column, a stripper column and a brick chimney. Click any part of it to open its window. It turns crude oil into **raw petrol** and **raw diesel**, and organic matter into **biofuel**. Every time it cracks crude oil it also leaves **tar**, which you need for [asphalt](Power-and-Roads#asphalt-and-road-paint).

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/refinery.jpg" alt="The refinery"></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_refinery.png" alt="The refinery screen"></td>
  </tr>
</table>

### Hydrotreater

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_hydrotreater.png" width="264" alt="Hydrotreater recipe"><br><sub><b>Hydrotreater</b></sub></td>
  </tr>
</table>

Cleans raw petrol and raw diesel into fuel a pump will take. It also accepts a raw jerry can held to it, emptying it into its input tank.

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_hydrotreater.png" alt="The hydrotreater screen"></td>
  </tr>
</table>

### Moving fuel

- **Fuel Pipe:** runs from the hydrotreater to the pump. There is no network: each pipe looks after its own level. It connects to other mods' pipes and tanks.
- **Fuel Tank:** feeds the line, shows its level from outside, and a comparator reads it.
- **Fuel Valve:** one way, fast, and closed by redstone. Use it to say "fill this first" in a line.
- **Fuel Drum:** a barrel to store fuel in.
- **Tanker Truck:** carries eight buckets of any fluid and fills from or empties into machines with its hose.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_fuel_pipe.png" width="264" alt="Fuel Pipe recipe"><br><sub><b>Fuel Pipe</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_fuel_tank.png" width="264" alt="Fuel Tank recipe"><br><sub><b>Fuel Tank</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_fuel_valve.png" width="264" alt="Fuel Valve recipe"><br><sub><b>Fuel Valve</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_fuel_drum.png" width="264" alt="Fuel Drum recipe"><br><sub><b>Fuel Drum</b></sub></td>
  </tr>
</table>

## Fuel quality

The refinery can fill a jerry can with raw fuel straight away; the can is then marked **raw** (red in the tooltip). Vehicles run on it, but a tank full of raw fuel wears the engine three times and the spark plugs four times as fast. The pump won't take raw fuel. When the tank runs empty the contamination is gone too.

Fuels use the common `c:` tags (`c:crude_oil`, `c:diesel`, `c:gasoline`, `c:fuels/…`), so other mods' pipes and tanks recognise them.
