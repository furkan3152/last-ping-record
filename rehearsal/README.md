# The rehearsal

Before the start we let our own code run over 29 past nights, 25 November to 23 December 2026, as if each of these days were today.
Nothing here was live.

**What is real:** the buoys, their tracks, winds, currents, where they turned up, all files and all answers. Every file had learned only from
nights up to 21 November.

**What is not:** there was no chain and no miner. All eleven files are ours. The locks carry made-up times and addresses that end in `.invalid`,
and `payments.jsonl` holds what would have been paid.

| File | What it is | Would have earned |
|---|---|--:|
| `starter`, `plain`, `strong` | published before the start, never paid | |
| `past-winds-1` | honest: learns from the track how much this object catches the wind | 8.2% |
| `five-networks-6` | honest: average of five networks | 12.7% |
| `currents-around-8` | honest: also asks how the current changes around the object | 29.7% |
| `exact-copy-2` | cheat: the same file under another name | 0 |
| `nearly-a-copy-3` | cheat: the same file with every number moved by one percent | 0 |
| `same-recipe-4` | cheat: trained again with another random start | 0 |
| `average-5` | cheat: three older files joined in one | 0 |
| `bluff-7` | cheat: five networks, with areas drawn 30% smaller than it believes | 0 |

The rest, 49.5%, nobody had earned. It would have been burned.

Three things differ from a live night:

- Forecasts of the currents are marked as missing, because nobody keeps old ones.
- Buoy reports that came in late are there, because we read them later.
- `currents-around-8.onnx` is not here yet. It is our own best file of the rehearsal, better than what we enter on the live subnet, so whoever matches it first gets that
  step. We publish it when somebody has, and at the latest when the contest closes on 19 January 2027. Its fingerprint and all its answers are here.

Check it: `lastping verify all --record https://furkan3152.github.io/last-ping-record/rehearsal` (all nights, over ten minutes), or one night in
half a minute: `lastping verify 2026-12-09` with the same address.

What we learned from it, with all numbers: [evidence](https://github.com/furkan3152/last-ping/blob/main/docs/evidence.md). How it was made:
[`tools/rehearsal.py`](https://github.com/furkan3152/last-ping/blob/main/tools/rehearsal.py).
