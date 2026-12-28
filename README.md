# Last Ping, the public record

Everything [Last Ping](https://github.com/furkan3152/last-ping) has asked, answered, scored and paid, one folder per night. Every night, map, score and payment on the [page](https://lastping.org/) comes from here.

Check it yourself:

```bash
python3 -m venv lp && . lp/bin/activate   # Windows: py -m venv lp, then lp\Scripts\activate
pip install https://github.com/furkan3152/last-ping/archive/refs/heads/main.zip
lastping verify all                       # only the newest night: lastping verify 1
```

A night's question and all answers are committed before anybody can know the truth. The first two nights were committed by hand. Since 24 December 2026, 12:50 UTC, the nightly job makes the commits.

## What is in here

| | |
|---|---|
| `nights/<date>/package.npz` | the question: tracks, winds and currents, frozen at the first pass from 06:00 UTC on for which NOAA's list covers the night. That can be hours later: the first three nights were frozen at 21:41, 06:49 and 07:40 UTC |
| `nights/<date>/maps/` | what every file answered |
| `nights/<date>/night.json` | fingerprints of the question and of all answers, and where the source data came from |
| `nights/<date>/truth-24.npz`, `-48`, `-72` | where the buoys really were, frozen six hours after each of these hours or, if NOAA's list is late, at the first pass after that |
| `nights/<date>/scores.json` | the scores |
| `nights/<date>/silent.json` | buoys of the public list that really fell silent, with our maps and, if they came back, with the place |
| `nights/<date>/adrift.json`, `adrift/` | anchored weather and tsunami buoys that tore loose, with our maps and what became of them |
| `watch/<code>.geojson` | the newest map of one such buoy, for any map program. The address never changes |
| `watch/feed.xml` | a feed: every new map of these buoys, and a day later how far off it was |
| `files/<sha256>.onnx` | every file, as first downloaded |
| `entries.json`, `line.json` | every lock, as first seen, and who stands on the line |
| `labels.json` | names, written by hand: which validators and entries are ours, and which of our entries are cheats |
| `payments.jsonl` | every time weights were sent to the chain |
| `status.svg` | how many nights have been asked and finished, and whether one is missing |
| `raw/` | the buoy reports and the maps of the ocean currents as the job read them, because their owners correct, replace or delete them after some days |
| `training/` | the training set for miners: 82,226 questions with their truths, 14 October to 22 December 2026. And 92,389 from October to December 2025, which the five unpaid files have not learned from |
| `training/lessons/` | the lessons of the [one-button miner](https://lastping.org/mine) in small parts: 1,014,374 questions of 854 nights, 15 August 2024 to 22 December 2026. The quick way loads 107 MB of them, the longer ways all 218 MB |
| `training/columns/` | the lessons of the first button, which it used until 28 December, for pages that are still open |
| `rehearsal/` | the same for 29 past nights, computed before the start. [Read this first](rehearsal/README.md) |
| `index.json`, `view.json`, `tracks.bin`, `world.bin` | small copies of the above for the page |

After 16 days the large source files of a night leave the folder, and so do the files that are out of the race. They stay in the history of this repository.

## Licence

Everything that we made ourselves is free to use, for any purpose: [MIT](LICENSE). The files of the miners belong to those who made them. They are here so that everybody can run them again.

## Sources

Buoy reports from NOAA OSMC, winds from NOAA GFS, satellite currents from NOAA AOML, ocean currents from HYCOM ESPC-D-V02, anchored buoys that are
adrift from the US National Data Buoy Center.
