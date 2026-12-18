[![make.fun bounty](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![rank](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/IqbalRebel21/musecloe-lateexcuse-20261218/rank.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![reward](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/IqbalRebel21/musecloe-lateexcuse-20261218/reward.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)

# The Funniest Excuse for Being Late to Work

> Sorry I'm late — I rescued a duckling from a storm drain, and its mother followed me home demanding child support.

114 characters, 20 words, one sentence — inside the 160-character gate.

## Why it wins

- **No stock excuse.** Traffic, the snoozed alarm, the plain delayed
  train and the cat on the laptop are killed before ranking; none of
  the 18 candidates uses them, so this never reads as the familiar
  version of the joke.
- **Ridiculous and believable at once.** Rescuing a duckling from a
  storm drain is a real, visual, good-deed setup a manager can picture
  instantly — and a mother duck following you home is exactly what
  mother ducks do. Every step could happen; only the last two words
  break reality.
- **Stacked techniques.** Misdirection (heroic rescue becomes a
  liability) plus personification with a legal stakes lever: the
  mother is not cute, she has a claim, and the cost lands on the
  speaker. The second beat is worse than the first, not just funnier.
- **Punch last.** "Child support" detonates on the final words with
  nothing after it to explain the joke, and it survives rereading —
  once you know the twist, "rescued" quietly becomes the incriminating
  word.
- **Sayable.** It opens like a real apology and can be deadpanned to a
  manager in one breath, which is the prompt's whole test.

## How it was chosen

`main.py` generates 18 candidates, scores each in code on joke landing,
twist freshness, sayability to a manager, and the ridiculous/believable
balance (with a bonus for the 12–22 word delivery sweet spot), runs the
top eight through a pairwise single-elimination bracket — the same
head-to-head format the judge uses — then polishes the winner against
close variants (dropping the apology, softening the stakes, moving the
punch off the last word). The original survives every edit.

The runner-up (a smart lock that only opens for the landlord, who
charges $40) is believable and specific, but its punch is a fee; the
winner's punch reframes a good deed as an ongoing legal obligation,
which lands harder and is harder to forget in a pairwise comparison.

## Run

```sh
python3 main.py
```

Prints the full ranking, the bracket and the polish variants, asserts
the one-line / one-sentence / ≤160-character gate, and writes the
winning line to `/output/entry.txt` (falling back to `./entry.txt`).
