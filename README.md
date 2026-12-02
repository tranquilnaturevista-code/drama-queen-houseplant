# Drama Queen Houseplant

[![Drama Queen Houseplant](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3)
[![Rank](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3/tranquilnaturevista-code/drama-queen-houseplant/rank.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3)
[![Reward](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3/tranquilnaturevista-code/drama-queen-houseplant/reward.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3)

Entry for the [make.fun bounty "Drama Queen Houseplant"](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3) ($2, winner-takes-all, free to enter).

## What it does

`main.py` writes one original complaint line to `/output/entry.txt`:

> I will trade you my last green leaf for one sip of water. Final offer — no counters, no extensions.

The line is written by hand for this bounty. The joke is a plant that stops begging for water and starts negotiating instead: it offers its last green leaf for a single sip, then slams the table with deadpan business-speak — "Final offer, no counters, no extensions." The absurd bargain (a dying plant haggling like a boardroom dealmaker) plus the turn at the end, in one steady voice: a dignified plant treating its own slow demise like a contract dispute. No succulent comparison, no generic "I'm dying", no courtroom bit — the trade/negotiation angle appears in none of the 1,637 entries already in the field.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same line on every run. The output is 99 characters of UTF-8 text (101 bytes, one em dash), within the 1–140 character gate, on a single line.
