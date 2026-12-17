# EFB-XP
### A cockpit tablet for X-Plane 12

EFB-XP is developed by **EFB-XP Inc.** It is built on code originally written by **Alpine Aviation**, used with Alpine Aviation's written
permission (see *Credits and licence*), with its own look, extra apps and a separate storage folder. It is not made or supported
by Alpine Aviation unless they say so.

## Editions

- **EFB-XP Standard** (freeware): everything in this document is in it today.
- **EFB-XP Premium** (paid): **not built yet.** There is no purchase or licence check in the code, so nothing is sold. This
  document will describe Premium features only once they exist and work.

> **Status.** The automated tests (screens, data parsing, the Local Connect server) pass on Linux. The plugin and the Windows
> installer have **not** been run in X-Plane, and no aircraft has been tested. Treat everything below as "built and unit-tested",
> not "proven in the sim".

## What it does

- **Cockpit tablet.** On an aircraft built for AviTab, EFB-XP takes the cockpit tablet's screen (the panel area the aircraft's
  `AviTab.json` describes). Aircraft without one get a floating, resizable window (also usable in VR):
  `Plugins > EFB-XP`, or the command `efbxp/toggle_tablet`. EFB-XP and AviTab cannot both own the tablet: if AviTab is installed,
  EFB-XP stays in its window.
- **Home screen.** Flight Dispatch card (route, callsign, aircraft, OFP READY, progress), a Zulu clock, a dock, an App Store.
- **Flight Plan / Dispatch.** Import your latest SimBrief plan (your SimBrief ID in Settings), with *Reload OFP* in Dispatch.
  Briefing, summary, navlog, weather, NOTAMs and the ATC flight plan follow the imported plan.
- **ToLiss aircraft apps.** Take-off Perf, Landing Perf and Weight & Balance show the figures in your SimBrief plan (runway
  analysis, load sheet against the limits). They are not a performance calculator: your MCDU's PERF page is the reference. No
  centre of gravity or CG envelope is shown, because there is no verified data for it.
- **Airports, charts, navaids, procedures, map, weather, checklists, notes, logbook, browser, media, ground services, ACARS
  (Hoppie CPDLC/PDC), VATSIM, games.** Inherited from XPTablet; see `docs/BUILD-AND-INTERNALS.md`.
- **Navigation data.** Settings > Data Sources shows whether X-Plane's default data or `Custom Data` is in use and its AIRAC
  cycle, read from the file header. EFB-XP does not update the AIRAC; use your provider's tool. External charts (for example
  Navigraph Charts in the browser) can be on a different cycle from the simulator's data.
- **Storage.** Everything is kept in `Output/EFB-XP`. Nothing is read from or written to XPTablet's folders, and settings are not
  migrated from it.

## Local Connect (phone or iPad on your Wi-Fi)

Off by default. Settings > Local Connect > enable, open the address shown on the device, enter the six-digit code shown in
X-Plane. Traffic is encrypted (TLS 1.2), limited to your local network, with repeated wrong codes blocked; paired devices can be
forgotten. Today the web page shows the flight overview and Dispatch as its own responsive screens, and the full tablet as a
picture you can touch. Other apps are not yet remote-native. Only pair devices you trust.

## Install

1. Extract the `EFB-XP` folder to `X-Plane 12/Resources/plugins/`.
2. Remove the `XPTablet` folder if you have it (two copies would fight over the tablet).
3. Start X-Plane, then `Plugins > EFB-XP`.

A Windows installer is being built; it has not passed its smoke test yet.

## Known limitations

No in-sim testing; ToLiss is the only family the performance apps are written for; no seat planner or CG; Local Connect is
only partly remote-native; no update channel (the original updater is switched off on purpose); macOS and Linux builds are not
checked.

## Credits and licence

Built on code originally written by Alpine Aviation, copyright (c) 2026 Alpine Aviation. EFB-XP is distributed under the written
permission Alpine Aviation gave EFB-XP Inc. (kept in `docs/PERMISSIONS.md`); where that permission is silent, XPTablet's own
licence (`LICENSE.txt`) applies. Alpine Aviation's notices and credits stay in every copy.

Copyright (c) 2026 EFB-XP Inc. for EFB-XP's own additions. Alpine Aviation's parts remain (c) Alpine Aviation. Third-party components
keep their own licences (`LICENSES.txt`). Navigraph, SimBrief, VATSIM, Hoppie, Windy and the other services belong to their owners.
