# Orb - Pit Wall Strategy Manager

**An offline, self-hosted pit wall for endurance racing.** One laptop runs a small server. The race engineer works in a browser on that laptop, and any phone, tablet or TV on the same Wi-Fi sees the same screens, view-only. No internet at the track, no cloud account, no subscription.

Part of the Mullaloo Motorsport Engineering (MME) system. Orb works on its own with a keyboard, and connects to the MME in-car devices, **Agile** (GPS lap timer and driver dash) and **Sentinel** (brake, tyre temperature and pressure monitor), so laps, pit lane entries, flags and temperatures arrive by themselves.

![The Race tab during a 36-hour race: the call, fuel on board, the driver's stint, the next stop and the live track map](screenshots/race.png)

## What it does

Orb answers, every second, the questions a pit wall asks during a long race:

| Question | What Orb gives you |
|---|---|
| **Should the car stop now?** | One call, recomputed every second: STAY OUT, WINDOW OPEN, BOX IN 3 LAPS … NOTIFY DRIVER: BOX BOX |
| **How much fuel is in the car?** | A fuel model that learns the real burn from every fill and gauge reading, split into green-flag and Safety Car rates |
| **What is the plan to the flag?** | Stops, fuel loads and driver changes, kept legal against your series rules (stint limit, fuel stop minimum, mandatory stops, no refuelling under flags) |
| **What if there is a Safety Car?** | Six side-by-side scenarios that follow what really happened. Drag a stop or a Safety Car and the rest of the race re-plans live, with undo, redo and branches |
| **What about a red flag?** | The race is neutralised: the car is held until the restart, with no burn, no stint time and no stop planned inside it |
| **Do we have enough fuel at the track?** | A suggested fuel stock to bring, then the stock left against the fuel needed to finish, with an alert if it runs short |
| **Who does what at the next stop?** | Litres, jerry cans, the refuel crew by name and a step-by-step procedure for every fuel stop |
| **Who is fit to drive?** | Driver rotation, crew presence, rest and sleep, and alerts before anyone goes over their limits |
| **What happened?** | An append-only race log you can export, import on another laptop and replay through the whole app |
| **Can we prepare before race day?** | Save the weekend as a plan, rehearse it with the built-in simulator, and start a fresh copy on race day |
| **Where is the car?** | A live track map with turn numbers, pit lane and geofences, as a schematic or on satellite imagery that works offline |

## Screens

The screenshots come from Orb's demo: an invented team, Kestrel Racing, six hours into a 36-hour race. All names are made up.

| | |
|---|---|
| ![Race Plan: the stint table, fuel trace, fuel model and what-if](screenshots/race-plan.png) | ![Fuel Plan: the fuel stops on a timeline and the step-by-step procedure for one stop](screenshots/fuel-plan.png) |
| **Race Plan:** done, now and planned stints, with every stop inline | **Fuel Plan:** every fuel stop, its litres, cans, crew and procedure |
| ![Pit mode: the stop handshake, pit lane timers and the fuel stop](screenshots/pit-mode.png) | ![Scenarios: six what-if versions of the rest of the race](screenshots/scenarios.png) |
| **Pit mode:** each step of the stop confirmed by the geofence and by the engineer | **Scenarios:** six what-if versions of the rest of the race, side by side |
| ![Team: driver rotation, crew status and shifts](screenshots/team.png) | ![Garage display: the stop, refuel crew and driver change in big text](screenshots/garage.png) |
| **Team:** rotation, rest and shifts for drivers and crew | **Garage display:** the next stop in big text for a TV in the garage |

![Track card: the circuit with turn numbers, pit lane, pits and fuel area](screenshots/track-map.png)

## How it works

```mermaid
flowchart LR
    AG[Agile lap timer] <-->|Wi-Fi: WebSocket + HTTP| ORB[Orb server<br/>pit wall laptop]
    SE[Sentinel monitor] -->|Wi-Fi: HTTP, 1 Hz| ORB
    UDP[Other devices] -->|JSON over UDP| ORB
    ORB <-->|browser| ENG[Race engineer<br/>full control]
    ORB -->|browser, view-only| VIEW[Garage TV, phones, tablets]
```

- **Agile** sends laps, micro-sectors, live position and pit lane geofence events. Orb sends pit-board messages and race-control flags back to the driver's dash.
- **Sentinel** gives brake and tyre temperatures and tyre pressures, with warning and critical alarms on the pit wall.
- **Anything else** can send laps, flags, fuel readings, impacts and car issues as JSON over UDP: see [INTERFACE.md](INTERFACE.md).

## Highlights

- Runs offline on one Windows, macOS or Linux laptop (Node.js 18 or newer)
- Pit mode: every step of a stop (pit in, driver change, fuel on, fuel done, pit out) confirmed twice, by the GPS geofence and by the engineer, with timers against the regulation minimums
- Garage display: a big-text screen for the crew, showing the stop, the refuel crew and the driver change
- Stint debriefs written automatically for every finished stint
- Rules profiles for each series, so the plan stays legal
- Screen design follows control-room (ISA-101) practice

## Status

**In use.** Version 2.2.46. Ran the pit wall of a 36-hour endurance race (Collie, November 2026). Versions 2.2.38-2.2.46 came out of that race: see the [changelog](CHANGELOG.md).

## Documentation

| Document | Contents |
|---|---|
| [Interface](INTERFACE.md) | How devices connect to Orb, and the UDP input format |
| [Changelog](CHANGELOG.md) | Recent changes |

## Engineering repository

This is a public showcase. The engineering repository (source code and race data) is private, and is available to investors and partners under NDA. Ask through the contact below.

## Contact

Mullaloo Motorsport Engineering: [mullaloomotorsport.com](https://mullaloomotorsport.com), info@mullaloomotorsport.com

## Licence

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.

Earlier versions of Orb that were published under the GNU GPL v3 stay under that licence.

This repository is published automatically from the private engineering repository on each release. Please don't open pull requests here: use the contact above.
