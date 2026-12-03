<p align="center"><img src="https://drive.google.com/file/d/1AWEkVnJH9A-j-cubSuGCdr8g-95x4VWT/view?usp=sharing" alt="SkyLedger" width="720"></p>

# SkyLedger (v0.7)

Flight tracking and airline operations for **Prepar3D (v4.5+), MSFS and FSX**.
Portable: unzip and run, no installer.

- `SkyLedger.exe` (64-bit): Prepar3D and Microsoft Flight Simulator
- `SkyLedger_x86.exe` (32-bit): FSX / FSX Steam Edition

Both programs share the same `Data` folder.

## Features
- **ACARS**: flight phases, engine start, OOOI, touchdown capture, exceedances, reports, KML export.
  The flight ends when the engines are shut down. Gates are looked up from OpenStreetMap and can be edited.
- **Runway awareness**: takeoff and landing runway, touchdown distance from the threshold
- **Maps**: OpenStreetMap tiles (cached) over an offline base map, airports, runways, live track; web map in the browser
- **Flight plans**: editor, schedule table, mass import/export (CSV, Excel, many .pln files or a folder)
- **Airlines**: independent companies with their own schedule, fleet, finances, reports and logbook
- **Fleet**: add and edit aircraft; hours, cycles and location update after every flight; transfers by ferry flight or ferry crew
- **Maintenance**: A, B and C checks per aircraft, maintenance centers at airports, check cost and downtime, maintenance log
- **Gates**: read from your simulator's scenery through the Little Navmap scenery database
- **Finance**: airline-style P&L per flight, ledger, monthly P&L, Excel export

## Documentation
The full user manual is in `docs/SkyLedger-User-Manual.pdf`.

4. Open the Actions tab and download the artifact `SkyLedger-portable` when the build is green.

Map data: OpenStreetMap contributors (tiles), Natural Earth (public domain), OurAirports (public domain).

Co-authored-by: Claude <noreply@anthropic.com>

## Third-Party Notices & Disclaimers

### Affiliation & Trademarks
SkyLedger is an independent project and is not affiliated with, endorsed, or sponsored by Microsoft Corporation or Lockheed Martin Corporation.

* *Microsoft Flight Simulator*, *Flight Simulator X (FSX)*, and *SimConnect* are trademarks of Microsoft Corporation.
* *Prepar3D* is a registered trademark of Lockheed Martin Corporation.

### Open-Source & Third-Party Libraries
This software bundles and relies on the following third-party libraries and SDK components:
* SimConnect SDK — © Microsoft Corporation / © Lockheed Martin Corporation
* ClosedXML & DocumentFormat.OpenXml — Licensed under the MIT License
* Newtonsoft.Json — © James Newton-King, licensed under the MIT License
* SixLabors.Fonts — Licensed under the Apache License 2.0
* System.Data.SQLite — Public Domain / SQLite License
* XLParser — Licensed under the MIT License

## Support & Feedback
Found a bug or have a feature request? Please open an issue on the [Issues](../../issues) tab.

## License
Copyright © 2026 Saba Hassani. All rights reserved. 
