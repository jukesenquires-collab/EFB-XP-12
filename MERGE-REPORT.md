# EFB-XP combined tree: merge report (2026-12-16)

Base: main 4c7ab59 (text files normalised to LF: the bundle's source had Windows line endings and its patches did not,
which is why none of the patches applied to it directly).

## PRs merged, in order
#2 storage, #3 remote client, #8 Windows controller/installer, #7 W&B notice (clean) | #9 CPDLC IDs, #13 SimBrief ETA test (clean) |
#4 docs, #6 AIRAC source, #10 nearest airport, #11 VATSIM feed, #12 METAR, #5 tablet discovery (conflicts, merged by hand:
CMake test targets kept from both sides; plugin.cpp keeps #2's EFB-XP.json name list plus #5's foundConfig; README kept, then rewritten).

## Fixes added on top
1. aptdat.cpp: a datum_lat/datum_lon of exactly 0 was treated as "no datum", so airports on the equator or prime meridian were never
   indexed. This was the real cause of #10's failing Ubuntu test. Now a number is required, not a non-zero value.
2. tests/navdata_test.cpp, tests/aptdat_test.cpp: std::string + fs::path::preferred_separator does not compile with MSVC
   (a wide character). Replaced with '/'. Likely cause of #6's Windows build failure (not reproduced here: no Windows).
3. build.yml: the installer smoke test used PowerShell's & on a GUI program, which does not wait, so the checks ran before Setup
   had started. Now Start-Process -Wait. Likely cause of #8's smoke-test failure (not reproduced here).
4. EFB-XP-Setup.iss.in: AppPublisher no longer says "Alpine Aviation".
5. README.md rewritten to match LICENSE.txt and what is actually implemented. The old README is docs/BUILD-AND-INTERNALS.md.

## Verified here (Linux, this tree)
CTest 9/9: tablet_screens, navigation_data_cycle, efb_storage_namespace, remote_endpoint_validation, airport_data_index,
vatsim_feed_parsing, metar_response_validation, aircraft_tablet_compatibility_discovery, local_connect_server.

## Not verified
Windows build and installer (fixes above are untested), macOS, the Local Connect browser E2E, X-Plane, any aircraft, iPad.

## Behaviour change to know about
#2 stores everything in Output/EFB-XP and does not migrate from XPTablet: settings, notes, logbook and paired devices start fresh.

## Later changes (same day)
- Home screen: the page dots are replaced by [<]  PAGE n / m  [>] (dimmed at the first/last page, hidden with one page).
- Product name: the user-agent, plugin description and in-app credit no longer say XPTablet. Alpine Aviation's credit stays (in-app, README,
  LICENSE.txt) until the ownership/permission paperwork is recorded in docs/PERMISSIONS.md. Names other software relies on (the
  `xptablet/` datarefs and command aliases that WXPlane/XGSE look for, the config file names read for compatibility) are unchanged.
