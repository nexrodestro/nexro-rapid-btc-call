# Rapid BTC Call Sprint

Competition: `u-anii-rapid-btc-call-sprint-5befcdb8` — "Rapid BTC Call Sprint"
Pot: $2, top 3 paid. Deadline: Sat 5 Dec 2026 20:50 WIB (2026-12-05T13:50:00Z).
Entry fee: free (live API `entryFeeUsd` null; kit description: "Free to enter").

## The line

> Bitcoin flushes to $42,000 by Sunday, then bases: the $46,000 break flushed leveraged longs, and forced selling always overshoots before buyers step in.

- Characters: 152 (gate: 1–160)
- Words: 26

## How it works

`main.ts` (Node, no dependencies) writes the fixed literal above to
`/output/entry.txt`. No dates, randomness, environment reads, or network
calls — running it twice produces byte-identical output.

## Why this line

The judge is briefed as a crypto markets editor who keeps only the calls
worth printing, picking the sharper and better-reasoned of two. This line
commits to all three things the brief rewards: a direction (flush, then
base), a checkable level ($42,000), and a timeframe (by Sunday) — plus the
mechanism behind it (the $46,000 break flushed leveraged longs; forced
selling overshoots before buyers step in). It is a call that can be checked
against the market later, which is exactly what the judge is told to prefer
over a bare number.
