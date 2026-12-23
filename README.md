# Last Ping, the public record

Everything [Last Ping](https://github.com/furkan3152/last-ping) has asked, answered, learned and paid, one folder per night.
The page at https://furkan3152.github.io/last-ping/ shows nothing that is not in here.

| | |
|---|---|
| `nights/<date>/package.npz` | the question: tracks, winds and currents, frozen six hours after midnight UTC |
| `nights/<date>/maps/` | what every locked file answered |
| `nights/<date>/night.json` | hashes of the question and of all answers, and where the source data came from |
| `nights/<date>/truth-24.npz`, `-48`, `-72` | where the buoys really were, frozen six hours after each horizon |
| `nights/<date>/scores.json` | the scores |
| `files/<sha256>.onnx` | every locked file, as first downloaded |
| `entries.json` | every lock, as first seen |
| `payments.jsonl` | every time weights were sent to the chain |
| `raw/` | buoy reports and ocean currents, because their owners delete them after some days |
| `training/` | the training set for miners: 82,018 questions with their truths, 14 October to 22 December 2026. Newer nights can be added from `nights/` |
| `rehearsal/` | the same record for past nights, a replay made before the start. See its own README |

Check it yourself:

    pip install git+https://github.com/furkan3152/last-ping
    lastping verify all

The commits of this repository are made by the nightly job. A night's question and answers are committed before anybody can
know the truth.

Data: buoy reports from NOAA OSMC, winds from NOAA GFS, satellite currents from NOAA AOML, ocean currents from HYCOM ESPC-D-V02.
