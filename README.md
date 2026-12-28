# PS Flight ✈️

A flight simulator for Windows, written in PowerShell with embedded C#. Pick an airport on a real-world map, take off and fly.

## Features

- Interactive cockpit and external view with moving control surfaces and lights
- Map based on real-world data: terrain, water, buildings and airports
- Region download for offline flying
- Flight settings: time, weather, wind, fuel and weight
- Turkish and English user interface

## Installation

Requirements: Windows 10 or 11 (Windows PowerShell 5.1 and .NET Framework 4).

1. Download `PS Flight Kur.cmd` (the setup file).
2. Double-click it once. `PS Flight.exe` is created on your desktop. The setup messages are in Turkish.
3. Start the game from `PS Flight.exe`.

The app is not code-signed, so Windows or your antivirus may show a warning. An internet connection is needed to get map data.

## Controls

| Key | Action |
| --- | --- |
| M | Menu |
| Arrow keys | Pitch and roll |
| Z / X | Rudder |
| W / S | Throttle |
| B | Parking brake |
| V | Cockpit / external view |
| J / L / K | Rotate / reset external camera |
| Mouse | Cockpit switches and levers |

## Data sources

- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (via Geofabrik and Overpass)
- Satellite imagery: Esri World Imagery (© Esri and its data providers)
- Elevation: Copernicus DEM (© DLR e.V. and Airbus Defence and Space GmbH, provided under COPERNICUS by the European Union and ESA) and AWS Terrain Tiles
- Land cover: © ESA WorldCover project (CC BY 4.0), contains modified Copernicus Sentinel data
- Airports: [OurAirports](https://ourairports.com/data/)
- Weather: Open-Meteo and wttr.in

Each source is subject to its own terms of use.

## Notes

- This project was developed with the help of AI tools.
- Aircraft names and trademarks belong to their owners. This is not an official product.
- For entertainment only. Do not use it for real flight training or navigation.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).

© 2026 korayeyi
