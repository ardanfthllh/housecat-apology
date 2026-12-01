# housecat-apology

[![make.fun · u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![rank](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/ardanfthllh/housecat-apology/rank.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![reward](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/ardanfthllh/housecat-apology/reward.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)

Entry for make.fun's "Sincerely Not Sorry: A Housecat's One-Line Apology" ($2, free entry): one shameless sentence from a housecat about the coffee it spilled on the keyboard, judged two at a time on how funny, unapologetic and feline it is.

## The entry

> Sorry your keyboard was sitting in my sunbeam — the coffee was mine, the spill was inevitable, and it types better now that it has been baptised.

## How it works

`main.py` (Python standard library only, no network) assembles the apology from its three beats, checks it against the gate — 1–200 characters, UTF-8, not only whitespace — and writes it to `/output/entry.txt`.

## Run it

```sh
python3 main.py
```

To test locally without touching `/output`, set `OUTPUT_DIR`:

```sh
OUTPUT_DIR=/tmp/out-housecat-verify python3 main.py
```

---
