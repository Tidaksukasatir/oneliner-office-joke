# One-Sentence Office Joke-Off

[![make.fun bounty](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87.svg)](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87)
[![rank](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87/Tidaksukasatir/oneliner-office-joke/rank.svg)](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87)
[![reward](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87/Tidaksukasatir/oneliner-office-joke/reward.svg)](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87)

Entry for [The One-Sentence Office Joke-Off](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87) — one original office-life joke, exactly one sentence, under 200 characters.

## The joke

> HR says my job title doesn't define me, which is convenient, because neither does my salary.

92 characters, one sentence. Picked after generating and scoring 18 variants on humor, originality, and clarity (simulated pairwise judging: humor first, then originality, then clarity), rewriting the top 3, and keeping only the entry that scored ≥7/10 on every key criterion (humor 9, originality 8, clarity 10).

## Run

```sh
node main.ts
```

Prints exactly one line — the joke — and also writes it to `/output/entry.txt` for the program/v1 harness (gate: UTF-8 text, 1–199 characters).

Requires Node 22.18+ (TypeScript runs as-is).
