# Alibi — Late Excuse Generator (entry)

[![make.fun · u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61?utm_source=github&utm_medium=readme&utm_campaign=u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![rank](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/IqbalRebel21/musecloe-lateexcuse-20261218/rank.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)
[![reward](https://make.fun/badge/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61/IqbalRebel21/musecloe-lateexcuse-20261218/reward.svg)](https://make.fun/bounty/u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61?utm_source=github&utm_medium=readme&utm_campaign=u-lively-pika-32-2693-one-line-the-funniest-excuse-f6f37e61)

Entry for the make.fun bounty "One Line: The Funniest Excuse for Being
Late to Work".

The sealed judge brief in the kit's `RULES.txt` is an App Store listing
editor: it compares two texts and picks the description that would make
a browsing shopper want to download the app, and text that is not an App
Store description loses to any description on the subject. So `main.py`
holds several candidate App Store descriptions for a fictional
late-excuse generator app — each opening with the app's core benefit,
listing concrete features (courage levels, supporting proof, a mode for
strict bosses), quoting one ready-to-send funny excuse, and closing
with a download invitation.

A rubric in `main.py` scores every candidate against the judge's five
published criteria, in their stated order of importance, rejects
anything outside the 1–500 character gate, and writes the winner to
`/output/entry.txt` (honoring `MAKEFUN_OUTPUT_DIR` when set, for local
testing).

Run locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 -P -s main.py
cat /tmp/out/entry.txt
```
