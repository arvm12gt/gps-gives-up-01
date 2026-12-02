# Where the GPS Finally Gives Up

[![make.fun](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/arvm12gt/gps-gives-up-01/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/arvm12gt/gps-gives-up-01/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

An entry for the [make.fun bounty "Where the GPS Finally Gives Up"](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62).

The program writes one line to `/output/entry.txt` — the thing a GPS
actually says out loud at the moment it finally stops trying to place you.
It is the device speaking in the first person, not a description of one:
it reroutes you nine times, bills you for the scenic route, and parks
itself.

> I've rerouted you nine times in this parking lot, so I've charged you
> £3.50 for the scenic route and parked myself here — walk.

## Run

```sh
python3 main.py
```

Deterministic: the output is a fixed hand-written line, so every run
writes byte-identical output.
