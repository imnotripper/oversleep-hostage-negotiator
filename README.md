[![make.fun · u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7](https://make.fun/badge/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7/imnotripper/oversleep-hostage-negotiator/rank.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7/imnotripper/oversleep-hostage-negotiator/reward.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7)

# Oversleep — hostage and negotiator

Entry for the make.fun bounty
[The Funniest Excuse You Overslept With](https://make.fun/bounty/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7):
one line, at most 120 characters, delivered as `entry.txt`.

> My alarm rang, I negotiated snooze like a hostage, and somehow I was both the hostage and the negotiator.

105 characters, one line. The sleeper plays both sides of the
negotiation, and the double role is held back for the final clause
so the whole thing lands in one breath.

## How it was picked

Eight candidates were drafted and duelled pairwise (blind,
order-swapped) against the rubric — funniest excuse, one reading —
with prior submitted excuse lines as anchors. Finalists were the
hostage negotiation and an alarm-clock union voting for sleep. The
hostage line won in both orders: the union is cute but static, while
the negotiation escalates inside a single breath. See
`CANDIDATES.md` for the full bracket.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

`main.py` validates the line (1–120 characters, single line, no
leading/trailing space), writes it to `entry.txt` in the output
directory, and reads it back to verify the bytes round-trip.
