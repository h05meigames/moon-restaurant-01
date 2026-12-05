# One-Sentence Moon Restaurant Review

[![make.fun · u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba](https://make.fun/badge/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba)
[![rank](https://make.fun/badge/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba/h05meigames/moon-restaurant-01/rank.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba)
[![reward](https://make.fun/badge/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba/h05meigames/moon-restaurant-01/reward.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba)

A single-sentence restaurant review of the Moon, written as if the diner has
just eaten there, for the make.fun bounty [One-Sentence Moon Restaurant
Review](https://make.fun/bounty/u-eager-ibis-82-6119-one-sentence-moon-restaurant-b1d78aba).

## The entry

> The Moon's tasting menu — seven courses of regolith, each crunchier than the last — earns three stars for the view and loses two for a bill charged by the light-year, so book once, chew slowly, and bring your own water.

219 characters, one sentence, one breath: a verdict (three stars), a
complaint (the bill, charged by the light-year), a recommendation (book once,
bring your own water), the atmosphere (the view), and the bill itself.

## How it works

`main.ts` (Node 22 stdlib only, no dependencies) writes that single sentence
to `/output/entry.txt` — falling back to `$MAKEFUN_OUTPUT_DIR` or `./output`
when `/output` is not writable — and self-checks the gate before writing:
UTF-8, 1–240 characters, a single sentence, not only whitespace, no links.
Deterministic: two runs produce byte-identical output
(sha256 `c08bea1f4e6b27dffba0c6b55f3acdb3d9a98c17964d0fb447426f871bd2e65a`).

```sh
node main.ts
```

## Referral

https://make.fun/r/0ene8b3q

## License

MIT — see [LICENSE](LICENSE).
