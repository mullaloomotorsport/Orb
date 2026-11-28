# Orb - Changelog

Changes that matter to users of Orb, newest first.

## 2.2.38-2.2.46 (November 2026): lessons from the 36-hour Collie race

- **Security:** other web pages open on the pit wall laptop can no longer control Orb. The server only accepts Orb's own pages.
- **Lap count matches official timing:** pit lane laps are counted where the pit lane bypasses the timing line, laps can be recounted, and lap times show to the thousandth.
- **Stint laps and limit time** on the Now card: how many laps the driver can still do before the stint limit, and when it falls.
- **Repairs on the timeline:** a stop with a repair shows as its own band, with its length.
- **Fuel every N drivers:** plan a fuel stop every 2 drivers (one tank for two stints), or any other pattern.
- Fixes: car state after a stop keyed in late; correcting the driver after a stop; changing the next driver once a stop is pinned.

## 2.2.24-2.2.37: more robust with Agile

- **The plan burns what your tanks really burned,** measured full to full, Safety Cars included.
- **Taking the fuel off a stop moves it to the next stop** instead of creating a pointless fuel-only stop.
- **A Safety Car no longer calls BOX NOW:** the engineer decides whether to stop under caution.
- **Agile restarts handled:** Orb keeps its own lap count, counts the laps lost while Agile restarts, and logs every link loss and return.
- **One pit visit is one stop,** even when the car state flickers in the pit lane.
- Refuel crew changeable from the Race tab.
- Fixes for the car state getting stuck when Agile's live stream stalls or Orb reconnects.

## 2.2.13-2.2.23: planning and the track map

- **Satellite track map** that works offline, aligned to Agile's reference lap and turned to fill the card.
- **Scenario undo and redo** (up to 50 changes), and branches to compare.
- **Red flag** neutralises the race everywhere in the plan.
- **Fuel stock** for the weekend: what to bring, and what is left against what is needed.
- **Saved plans:** prepare a weekend days early and start a fresh copy on race day.
- User manual rebuilt.

## 2.2.0-2.2.12

- **Fuel Plan** tab with a step-by-step procedure, cans and crew for every fuel stop.
- Two-signal stop handshake: GPS geofence and engineer.
- Automatic stint debriefs.
- Movable cards on the Race and Car tabs.
- New name: Orb - Pit Wall Strategy Manager. The in-car devices are now called Agile and Sentinel.

## 2.1 and 2.0

- Draggable scenarios that re-plan live, the lap countdown before a stop, stop gates and the Collie Motorplex track preset.
- Interface redesigned following control-room (ISA-101) practice.
