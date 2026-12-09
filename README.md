[![Best Excuse Wins](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9.svg)](https://make.fun/c/u-cukimbekk-best-excuse-wins-ff0b70e9)
[![Rank](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/Erwinsays12/makefun-best-excuse-wins/rank.svg)](https://make.fun/c/u-cukimbekk-best-excuse-wins-ff0b70e9)
[![Reward](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/Erwinsays12/makefun-best-excuse-wins/reward.svg)](https://make.fun/c/u-cukimbekk-best-excuse-wins-ff0b70e9)

# Best Excuse Wins

A program that writes one killer line: the funniest excuse for missing a deadline.

Entry for the [Best Excuse Wins](https://make.fun/c/u-cukimbekk-best-excuse-wins-ff0b70e9) competition on [make.fun](https://make.fun/).

## What it does

`main.py` writes a single sentence — the funniest excuse for missing a deadline — to `/output/entry.txt`. The line was chosen by an internal tournament: 24 candidate excuses across 8 humour mechanisms, a uniqueness screen to drop stock excuses, then head-to-head rounds judged against the competition's published rubric, with the semi-finals and final re-judged three times each in shuffled order.

The winning line:

> My toddler renamed the final draft 'poop_final_FINAL_v2' and honestly, the name was the most accurate part.

One concrete scene plus one sharp, self-owning twist — specific, sayable out loud, and tight at 107 characters, inside the competition's 1–140 character gate.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

Deterministic: no clock, no network, no randomness — every run writes the same line.

## License

MIT — see [LICENSE](LICENSE).
