# Orb - Interface

Orb 2.2.46. How devices and screens connect to Orb.

## Screens

Orb serves its web app on port 8080 of the pit wall laptop.

| Address | Who | Role |
|---|---|---|
| `http://localhost:8080` | The pit wall laptop | Engineer: full control |
| `http://<laptop-ip>:8080` | Any phone, tablet or TV on the same network | View-only |

The server accepts browser connections only from Orb's own pages.

## Devices Orb reads

Set each device's address in Orb's **Setup** tab. The laptop must be on the same network as the devices.

| Device | How Orb connects | What it gives |
|---|---|---|
| **Agile** lap timer | WebSocket to the device, plus HTTP for lap times and the track map | Laps, micro-sectors, live position, car state from the pit lane geofences (pit entry, pits, fuel bay, pit exit) |
| **Sentinel** monitor | HTTP, polled once a second | Brake and tyre temperatures, tyre pressures and Sentinel's threshold bands |

Orb sends to Agile:

- **Pit-board messages** (up to 15 characters), shown on the driver's dash for 5 s.
- **Race-control flags** (yellow, safety car, red), latched on the dash until Orb clears them.

The device side of each link is documented with the device: [Agile interface](https://github.com/mullaloomotorsport/Agile/blob/main/INTERFACE.md), [Sentinel interface](https://github.com/mullaloomotorsport/Sentinel/blob/main/INTERFACE.md).

## UDP input

Any other device or tool can feed Orb as JSON over UDP, port 47800 by default, one JSON object per datagram. Turn the UDP input on in **Setup**.

| `t` | Fields | Meaning |
|---|---|---|
| `lap` | `n` lap number, `ms` lap time, `pitted` (bool) | A completed lap |
| `carstate` | `cs`: `RUNNING`, `PIT ENTRY`, `PITS`, `PIT EXIT`, `FUELLING` | Where the car is |
| `flag` | `flag`: `GREEN`, `YELLOW`, `DOUBLE YELLOW`, `SC`, `FCY`, `RED` | Race-control flag |
| `fuel` | `litres` | A fuel reading |
| `impact` | `g`, `lat`, `lon` | An impact |
| `issue` | `cat`, `sev` (`warn` …), `text` | A car issue for the log |

Examples:

```json
{"t":"lap","n":12,"ms":91234,"pitted":false}
{"t":"carstate","cs":"PITS"}
{"t":"flag","flag":"SC"}
{"t":"fuel","litres":32.5}
{"t":"issue","cat":"engine","sev":"warn","text":"Oil temp high"}
```

## Race files

A race weekend exports as one `.orb.json` file that another Orb laptop can import and replay. The race log can also be exported as CSV.

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.
