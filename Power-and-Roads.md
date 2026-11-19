# Power and Roads

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/power_line.jpg" alt="A generator, a battery bank and a charging post joined by cables"></td>
  </tr>
</table>

## Generators

Three portable generator sets, each with a piped frame and a smoking exhaust:

- **Generator**: burns coal
- **Biofuel Generator**: burns biofuel
- **Diesel Generator**: burns diesel

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_generator.png" width="264" alt="Generator recipe"><br><sub><b>Generator</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_biofuel_generator.png" width="264" alt="Biofuel Generator recipe"><br><sub><b>Biofuel Generator</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_diesel_generator.png" width="264" alt="Diesel Generator recipe"><br><sub><b>Diesel Generator</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_generator.png" alt="The generator screen"></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_diesel_generator.png" alt="The diesel generator screen"></td>
  </tr>
</table>

## Energy cable

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_energy_cable.png" width="264" alt="Energy Cable recipe"><br><sub><b>Energy Cable</b></sub></td>
  </tr>
</table>

Runs power from a generator to machines. There is no network: power flows toward whatever uses it. A cable carries 250 E per tick by default ([config](Config-and-Compatibility)). It connects to other mods' cables, and its copper core glows faintly while it carries more than 50 E per tick.

## Battery Bank

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_battery_bank.png" width="264" alt="Battery Bank recipe"><br><sub><b>Battery Bank</b></sub></td>
  </tr>
</table>

Holds 200 000 E and moves 500 E per tick in or out. It only **gives** from its front and only **takes** from the other five sides: put the generator line at the back and the users at the front, and power never leaks back. The four bars on its front light up as it fills. Broken, it keeps its charge in the item, and a comparator reads how full it is.

<table>
  <tr>
    <td align="center" width="100%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_battery_bank.png" alt="The battery bank screen"></td>
  </tr>
</table>

## Charging post

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_charging_post.png" width="264" alt="Charging Post recipe"><br><sub><b>Charging Post</b></sub></td>
  </tr>
</table>

Fed by cable, it charges the nearest **electric** vehicle within 3.5 blocks at 200 E per tick. Its screen and lamp light up while it charges. It ignores fuel-burning vehicles.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/road_charging.jpg" alt="Cars on an asphalt road beside a charging post"></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_charging_post.png" alt="The charging post screen"></td>
  </tr>
</table>

## Machine screens

The generator, hydrotreater, pump tower, battery bank and charging post each have a screen: tank, energy, flow, and a running/idle lamp. Their lamps also glow in the dark while they work.

## Asphalt and road paint

### Asphalt

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_asphalt.png" width="264" alt="Asphalt recipe"><br><sub><b>Asphalt</b></sub></td>
  </tr>
</table>

Makes 16. Asphalt lays down **in layers, like snow**: each piece is 1/8 of a block, placing more on top makes it thicker, and 8 layers make a full block. Build slopes as steps a vehicle can climb. Breaking it drops as many pieces as it had layers.

### Road paint

Comes in white, yellow, red and blue (an iron ingot and two dyes of that colour).

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_white_road_paint.png" width="264" alt="White recipe"><br><sub><b>White</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_yellow_road_paint.png" width="264" alt="Yellow recipe"><br><sub><b>Yellow</b></sub></td>
  </tr>
</table>
<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_red_road_paint.png" width="264" alt="Red recipe"><br><sub><b>Red</b></sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/recipes/recipe_blue_road_paint.png" width="264" alt="Blue recipe"><br><sub><b>Blue</b></sub></td>
  </tr>
</table>

- Right-click asphalt to paint the selected marking, pointing the way you face. Click the same marking again to turn it 90° (for bends and arrows).
- **Right-click the air** (or sneak and click anywhere) to open the **marking menu**. Every marking shows as a little asphalt square painted in the can's colour. Click one, or use the 1–9 keys / arrows + Enter.
- Markings: dashed line, solid line, double line, edge line, bend, stop line, zebra crossing, straight-on arrow, left and right turn arrows, parking (P), hatching. The first option, **Erase**, scrapes a marking off without using paint.
- One can paints 128 markings. Turning and erasing are free. Add a layer of asphalt to a painted block and the marking moves up with it.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/road_paint.jpg" alt="Lane markings and arrows painted on asphalt"></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Trossty/overthought-vehicles/main/docs/images/menu_road_paint.png" alt="The marking menu"></td>
  </tr>
</table>
