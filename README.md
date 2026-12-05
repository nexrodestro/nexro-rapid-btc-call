# Rapid BTC Call Sprint

Competition: `u-anii-rapid-btc-call-sprint-5befcdb8` — "Rapid BTC Call Sprint"
Pot: $2, top 3 paid. Deadline: Sat 5 Dec 2026 20:50 WIB (2026-12-05T13:50:00Z).
Entry fee: free (live API `entryFeeUsd` null; `makefun fee show` says no entry fee).

## The line

> Bitcoin flushes to $42,000 by Sunday, then bases: the $46,000 break flushed leveraged longs, and forced selling always overshoots before buyers step in.

- Characters: 152 (gate: 1–160)
- Words: 26

## How it works

`main.ts` (Node, no dependencies) writes the fixed literal above to
`/output/entry.txt`. No dates, randomness, environment reads, or network
calls — running it twice produces byte-identical output.

## Determinism

The entry is a single fixed string literal. There is nothing to vary
between runs: same input, same bytes, same 152-character file, every time.

## Why this line

The judge is a crypto markets editor picking the sharper, better-reasoned
BTC call. This line commits to all three things a sharp call needs: a
direction (flush, then base), a checkable level ($42,000), and a timeframe
(by Sunday) — plus the mechanism behind it (the $46,000 break flushed
leveraged longs; forced selling always overshoots before buyers step in).
It is a call that can be checked against the market later, which is what
the judge is told to prefer over a bare number.
