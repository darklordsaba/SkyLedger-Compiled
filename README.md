

# SkyLedger Compiled Version (v0.7)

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

## Installation & SimConnect Setup

> [!IMPORTANT]
> SimConnect Files Not Included  
> Due to SDK licensing restrictions, SkyLedger does not bundle proprietary SimConnect .dll files. Before running the app, you must copy the required file(s) from your own simulator installation into the exact folders shown below.

### Step 1: Extract SkyLedger
Download SkyLedger-vX.X.X.zip from the [Releases](../../releases) page and extract the entire folder to your PC (e.g., C:\Games\SkyLedger).

---

### Step 2: Add Your Simulator's SimConnect Files

> [!NOTE]
> Microsoft Flight Simulator (MSFS 2020 / 2024)  
> 1. Open your MSFS SDK folder: MSFS SDK\SimConnect SDK\lib\ *(and lib\managed\)*  
> 2. Copy **SimConnect.dll and Microsoft.FlightSimulator.SimConnect.dll**  
> 3. Paste them into **SkyLedger\Sims\MSFS\** *(confirm exact subfolder name)*.

> [!TIP]
> Lockheed Martin Prepar3D (v4 / v5 / v6)  
> 1. Open your main Prepar3D installation folder (e.g., C:\Program Files\Lockheed Martin\Prepar3D v5\)  
> 2. Copy **LockheedMartin.Prepar3D.SimConnect.dll**  
> 3. Paste it directly into your main **SkyLedger\** root folder.

> [!WARNING]
> Microsoft Flight Simulator X (FSX / FSX: Steam Edition)  
> 1. Open your FSX installation directory under SDK\Core Utilities Kit\SimConnect SDK\LegacyInterfaces\FSX-XPACK\  
> 2. Double-click and run **SimConnect.msi** to install the system runtime.  
> 3. *(If your setup also requires the local DLL)* Copy **SimConnect.dll into SkyLedger\Sims\FSX\** *(confirm exact subfolder name)*.

---

### Step 3: Verify Your Folder Structure
Once completed, your SkyLedger directory should look like this (green + lines indicate the files you added):

SkyLedger/
├── Data/
├── Sims/
│   ├── MSFS/
+ │   │   ├── SimConnect.dll                          (Required for MSFS)
+ │   │   └── Microsoft.FlightSimulator.SimConnect.dll (Required for MSFS)
│   └── FSX/
+ │       └── SimConnect.dll                          (If required for FSX)
├── x64/
├── x86/
├── SkyLedger.exe
├── SkyLedger.exe.config
├── Newtonsoft.Json.dll
├── System.Data.SQLite.dll
+ └── LockheedMartin.Prepar3D.SimConnect.dll          (Required for Prepar3D)
### Step 4: Launch
1. Start your flight simulator and load into a flight.
2. Double-click **SkyLedger.exe** to connect.

## Support & Feedback
Found a bug or have a feature request? Please open an issue on the [Issues](../../issues) tab.

## License
Copyright © 2026 Saba Hassani. All rights reserved. 
