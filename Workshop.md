# Workshop

Every vehicle has **24 parts** that wear, come off and go back on. A vehicle that has never hit anything still tires: what it needs then is not a hammer but a **diagnosis**.

## The Vehicle Lift

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_vehicle_lift.png" width="264" alt="Vehicle Lift recipe"><br><sub><b>Vehicle Lift</b></sub></td>
  </tr>
</table>

The lift raises a car so you can work underneath it. It has no window:

| Control | What it does |
|---------|--------------|
| Right-click | Flips the lever: up / down |
| Redstone | Holds it up while powered |

Drive onto it and raise it: the platform comes up under the car and lifts it with its wheels hanging free.

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/lift_car.jpg" alt="A car raised on the vehicle lift"></td>
  </tr>
</table>

**Body repairs only happen on a raised lift.** Right-clicking a damaged car with an iron ingot does nothing on the road; drive it to the garage. A lowered lift doesn't count either, because nobody can get under a car standing on its wheels.

Bikes go on the **Motorcycle Lift**, boats on the **Boat Cradle** and the plane on the **Aircraft Jack**.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_motorcycle_lift.png" width="264" alt="Motorcycle Lift recipe"><br><sub><b>Motorcycle Lift</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_boat_cradle.png" width="264" alt="Boat Cradle recipe"><br><sub><b>Boat Cradle</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_aircraft_jack.png" width="264" alt="Aircraft Jack recipe"><br><sub><b>Aircraft Jack</b></sub></td>
  </tr>
</table>

## The service screen

**Sneak and right-click** a vehicle (or click it with the **Diagnostic Clipboard**) to open the service window. The whole vehicle is on one page:

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_service.png" alt="The service screen"></td>
  </tr>
</table>

- **Left:** the parts in the order they come off. Indented parts sit under the one above them. The bar shows its condition: green → yellow → red; a part that isn't fitted is grey with `—`.
- **Right:** the selected part: what it does, its condition, what is in the way, and the state of the spare in your hand.
- **Remove** and **Fit** buttons.
- **Bottom:** engine temperature and why the vehicle won't go.

Parts come off in order. Brake pads sit behind the wheel, the disc behind the pads, the clutch behind the gearbox: to reach a part, everything on top of it has to come off first. A missing part is missing: a car without its driveshaft doesn't slow down, it doesn't go at all.

You can also work hands-on: click the part on the vehicle itself instead of in the menu.

## Wear

- Parts wear as you drive. Mileage counts in **kiloblocks** (1 kb = 1000 blocks), and only while the wheels are on the ground.
- Up to 50 000 blocks, every part wears up to 50 % faster as the mileage climbs. A part past half its life wears another 25 % faster on its own. Putting off a service costs more than the service.
- On asphalt, tyres and the steering rack wear 40 % slower.
- Each worn part shows itself on the road in its own way: the engine misfires, the brakes go soft, the car pulls to one side, it overheats.

## Part grades

The same part can be built at the Vehicle Workbench in three grades:

| Grade | Materials | Wear | Performance |
|-------|-----------|------|-------------|
| Economy | ×1 | ×1.70 | ×0.94 |
| Standard | ×2 | ×1.00 | ×1.00 |
| Performance | ×3 | ×0.55 | ×1.07 |

Cheap parts are cheap until they wear out the parts around them.

## The engine

A car's engine doesn't come out by hand, and the lift doesn't free it: it comes out from above with the **Engine Hoist**.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/engine_hoist.jpg" alt="The engine hoist over an open bonnet"></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/engine_stand.jpg" alt="An engine on the stand"></td>
  </tr>
</table>

1. Open the bonnet and take off the air filter, coils and spark plugs.
2. Place the hoist at the nose of the car, facing it, so the boom comes over the bonnet.
3. Click the hoist with an empty hand (or the engine, or **Remove** in the service screen): the engine comes up on the hook. A turbo comes off with it.
4. Sneak and click to swing the boom a quarter turn.
5. With the hook over an **Engine Stand**, click: the engine sits on the stand. Open it with the wrench and take out its insides one by one: **pistons**, **valves**, **head gasket** and **crankshaft**.

On vehicles without a bonnet (bikes, boats, the plane) the engine comes off on the lift as before.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_engine_hoist.png" width="264" alt="Engine Hoist recipe"><br><sub><b>Engine Hoist</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_engine_stand.png" width="264" alt="Engine Stand recipe"><br><sub><b>Engine Stand</b></sub></td>
  </tr>
</table>

Spare engine parts are made in a crafting table:

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/fine_parts.jpg" alt="Pistons, valves, a head gasket, a crankshaft and other engine parts"></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_pistons.png" width="264" alt="Pistons recipe"><br><sub><b>Pistons</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_valves.png" width="264" alt="Valves recipe"><br><sub><b>Valves</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_head_gasket.png" width="264" alt="Head Gasket recipe"><br><sub><b>Head Gasket</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_crankshaft.png" width="264" alt="Crankshaft recipe"><br><sub><b>Crankshaft</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_timing_belt.png" width="264" alt="Timing Belt recipe"><br><sub><b>Timing Belt</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_catalytic_converter.png" width="264" alt="Catalytic Converter recipe"><br><sub><b>Catalytic Converter</b></sub></td>
  </tr>
</table>

## Engines, fuels and tyres

Vehicles leave the factory with a certain engine, fuel and tyres, but you can swap them in the workshop.

| Engine | Top speed | Pull | Fuel use | Heat |
|--------|-----------|------|----------|------|
| Inline 4 | ×1.00 | ×1.00 | ×1.00 | ×1.00 |
| Inline 6 | ×1.12 | ×1.10 | ×1.25 | ×1.08 |
| V6 | ×1.15 | ×1.18 | ×1.35 | ×1.12 |
| V8 | ×1.30 | ×1.35 | ×1.70 | ×1.25 |

Each is built as **petrol** or **diesel**: eight engines. A diesel is a little slower (×0.92), pulls harder (×1.15), uses far less fuel (×0.72) and needs no spark plugs.

The ninth is the **electric motor**. Fitting one turns the tank into a battery: no filler cap, no spark plugs, filters or exhaust to check, and it charges at a [charging post](Power-and-Roads#charging-post).

## Diagnostic tools

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/garage_tools.jpg" alt="The diagnostic tools in a garage"></td>
  </tr>
</table>

| Tool | What it does |
|------|--------------|
| **OBD Tablet** | A chunky 3D workshop tablet. Hold it like a map: its screen shows the vehicle's fault codes (worst first), fuel, body and engine temperature, live. |
| **Compression Tester** | Screw it into a plug hole (spark plugs out, engine off) to test every cylinder. Worn rings, a blown head gasket and bent valves each give their own reading. |
| **Dynamometer** | Drive a car onto its rollers for a run: top speed, pull-away, stopping distance, whether it runs straight, oil, fluids, tyres and the timing belt. |
| **Drain Pan**, **Motor Oil**, **Brake Fluid** | Change the oil and top up the fluids. |
| **Tyre Pump** | Pump up soft tyres. |
| **Jumper Cables** | Start a vehicle with a flat battery. |
| **Wrench** | Opens crates and engines on the stand, and sets the wheel alignment. |
| **Toolbox** | A place to keep the tools. |

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_obd_scanner.png" width="264" alt="OBD Tablet recipe"><br><sub><b>OBD Tablet</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_compression_tester.png" width="264" alt="Compression Tester recipe"><br><sub><b>Compression Tester</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_dyno.png" width="264" alt="Dynamometer recipe"><br><sub><b>Dynamometer</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_drain_pan.png" width="264" alt="Drain Pan recipe"><br><sub><b>Drain Pan</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_motor_oil.png" width="264" alt="Motor Oil recipe"><br><sub><b>Motor Oil</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_brake_fluid.png" width="264" alt="Brake Fluid recipe"><br><sub><b>Brake Fluid</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_tyre_pump.png" width="264" alt="Tyre Pump recipe"><br><sub><b>Tyre Pump</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_jumper_cables.png" width="264" alt="Jumper Cables recipe"><br><sub><b>Jumper Cables</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_wrench.png" width="264" alt="Wrench recipe"><br><sub><b>Wrench</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_toolbox.png" width="264" alt="Toolbox recipe"><br><sub><b>Toolbox</b></sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_toolbox.png" alt="The toolbox screen"></td>
  </tr>
</table>

Some common fault codes:

| Code | Meaning | Look at |
|------|---------|---------|
| P0301–P0308 | Misfire on that cylinder | Spark plug, coil, injector, engine (compression); on a diesel, injector or engine |

## Damage

A vehicle has 20 points of body condition.

| Event | Damage |
|-------|--------|
| Full throttle, head on into a wall | ~8.5 |
| Half throttle, head on | ~2.9 |
| Full throttle, 45° glancing blow | ~0.5 |
| Full throttle, 30° glancing blow | none |
| A 10-block fall | 10.5 |
| Explosions, fire, angry mobs | their vanilla damage |
| A player hitting it | a dent |

Three full-throttle hits into a wall write a car off. **Where** you hit matters: the body zone that takes the hit is the one that dents, and a crash can puncture the tank. People inside get hurt too. A wrecked vehicle falls apart into scrap.

Repair the body with iron ingots on a raised [lift](#the-vehicle-lift).
