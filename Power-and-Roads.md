# Power and Roads

## Generators

Three portable generator sets, each with a piped frame and a smoking exhaust:

- **Generator**: burns coal
- **Biofuel Generator**: burns biofuel
- **Diesel Generator**: burns diesel

```
I C I      I = iron ingot,  C = copper ingot
C R C      R = block of redstone
I F I      F = furnace
```
(the coal generator)

## Energy cable

```
K C K      K = dried kelp,  C = copper ingot
```

Runs power from a generator to machines. There is no network: power flows toward whatever uses it. A cable carries 250 E per tick by default ([config](Config-and-Compatibility)). It connects to other mods' cables, and its copper core glows faintly while it carries more than 50 E per tick.

## Battery Bank

```
I C I      I = iron ingot,     C = copper ingot
R L R      R = block of redstone, L = lapis lazuli
I C I
```

Holds 200 000 E and moves 500 E per tick in or out. It only **gives** from its front and only **takes** from the other five sides: put the generator line at the back and the users at the front, and power never leaks back. The four bars on its front light up as it fills. Broken, it keeps its charge in the item, and a comparator reads how full it is.

## Charging post

```
I G I      I = iron ingot,  G = glass pane
C R C      C = copper ingot, R = redstone
I E I      E = energy cable
```

Fed by cable, it charges the nearest **electric** vehicle within 3.5 blocks at 200 E per tick. Its screen and lamp light up while it charges. It ignores fuel-burning vehicles.

## Machine screens

The generator, hydrotreater, pump tower, battery bank and charging post each have a screen: tank, energy, flow, and a running/idle lamp. Their lamps also glow in the dark while they work.

## Asphalt and road paint

### Asphalt

```
G S G      G = gravel
S T S      S = sand
G S G      T = tar (from the refinery)
```

Makes 16. Asphalt lays down **in layers, like snow**: each piece is 1/8 of a block, placing more on top makes it thicker, and 8 layers make a full block. Build slopes as steps a vehicle can climb. Breaking it drops as many pieces as it had layers.

### Road paint

Comes in white, yellow, red and blue (an iron ingot and two dyes of that colour).

- Right-click asphalt to paint the selected marking, pointing the way you face. Click the same marking again to turn it 90° (for bends and arrows).
- **Right-click the air** (or sneak and click anywhere) to open the **marking menu**. Every marking shows as a little asphalt square painted in the can's colour. Click one, or use the 1–9 keys / arrows + Enter.
- Markings: dashed line, solid line, double line, edge line, bend, stop line, zebra crossing, straight-on arrow, left and right turn arrows, parking (P), hatching. The first option, **Erase**, scrapes a marking off without using paint.
- One can paints 128 markings. Turning and erasing are free. Add a layer of asphalt to a painted block and the marking moves up with it.
