# FlightPlanner

Ever wondered why planes don't just fly in a straight line? FlightPlanner is a Java desktop app that plans a flight route across a map full of mountains, wind and storms. You drag the start and end points, pick how much risk you're OK with, and the app finds a path around the bad weather (or straight through it, if you ask for the fastest route).

🎥 **[Watch the demo video](https://go.screenpal.com/watch/cO6XIgnxSiT)**

## Features
- **Three route options:**
  - **Fastest Path** gets there in the least time but doesn't care about danger.
  - **Safest Path** avoids danger as much as possible, even if the trip gets longer.
  - **Recommended Path** is the fastest route that stays out of high-danger areas (falling back to the safest route if no such path exists).
- **Map lenses** that switch what you see on the map:
  - **Wind:** arrows show direction, and arrow length shows strength.
  - **Precipitation:** shading shows how heavy the rain or snow is.
  - **Danger:** combines everything into one color scale, from no shading (no danger) through green, yellow and red up to purple (the most dangerous).
- **Stats mode:** enter an aircraft model, max speed and cruise speed, then look up any cell's elevation, wind speed, wind direction, temperature, chance of precipitation and weather intensity.
- **A new world every run:** the app generates the terrain randomly each time you launch it, so no two maps look the same.

## How to run
You need [Java](https://adoptium.net/) (JDK 21 or newer, since the code uses `Math.clamp`) installed.

```bash
git clone https://github.com/XbladeCoding/FlightPlanner.git
cd FlightPlanner
javac *.java
java Main
```

From the home screen, pick **Map** to plan a route or **Stats** to look at the data. Click **Home** at any time to go back to the menu.

## How it works
- **Terrain:** `ArrayGen` builds a 64 x 64 elevation map by stacking several layers of random noise (big hills plus smaller bumps), which makes it look surprisingly natural. It then calculates wind from the shape of that terrain.
- **Weather and danger:** `ArrayGen` also generates precipitation, intensity and temperature for every cell (colder at higher elevations). `Weather` combines them into a danger score, and the danger peaks in two places: around -5°C (icing) and in heavy, warm storms (thunderstorms, basically).
- **Path finding:** `PathFinder` runs Dijkstra's algorithm over the grid. Mountains above 2000 m count as walls. The "cost" of each step depends on the route option: travel time (adjusted for wind and the plane's speed) for Fastest, and the danger score for Safest.
- **UI:** `UserInterface` handles everything you see, including the map, the draggable endpoints and the animated buttons (built with Java Swing).

## Files
| File | What it does |
|---|---|
| `Main.java` | Starts the app |
| `UserInterface.java` | All the screens and the map |
| `PathFinder.java` | Route calculation (Dijkstra) |
| `ArrayGen.java` | Random terrain and wind generation |
| `Weather.java`, `Wind.java` | Weather data for each cell |
| `Plane.java`, `Route.java` | Aircraft stats and route data |

## License
[MIT](LICENSE)
