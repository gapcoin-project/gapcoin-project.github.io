---
layout: post
author: Dejan Benko
title: Where the merit tail ends - 2.6 million Gapcoin blocks measured against Poisson
description: The full chain history gives the merit tail slope directly, and it moves with height
date: 2026-12-06
category: mining
tags: technical feature
---

*This note uses the complete Gapcoin block history, 2,578,460 blocks from
2014-10-21 to 2026-12-06, as an empirical merit distribution. It is a
measurement of the chain we already have, not a simulation.*

## The question

A gap of merit `m` at height `x` has size `m*log(x)`. If prime gaps behaved
like a Poisson process, the number of gaps above `m*log(x)` would fall like
`exp(-m)`, that is like `10^(-0.434*m)`. Whether real primes do that, and over
what range, has been argued since Cramér and is still open; the empirical
evidence is thin above merit 30 because such gaps are rare.

Gapcoin is a distributed gap search that has been running for twelve years, so
it is a natural place to ask. One caution first: `gapchain` is **not** a gap
census. It holds only the gaps that won a block, that is those that beat the
difficulty at the moment they were found. It says nothing about how many gaps
of a given size exist per integer. What it can say is the *shape* of the tail
above the difficulty.

## Method

A block is won by the first gap that beats the difficulty, so the distribution
of the winning merit, conditional on being above the difficulty, is the
distribution of all gaps above it. Every difficulty in the chain is below
24.4, so counting rows with `merit >= t` for `t >= 24` is untruncated. Fitting

```
N(merit >= t) ~ 10^(-s*t)
```

gives `s` in decades per unit merit, with `s = 0.434` for Poisson.

## Result

Whole chain, 2,578,460 blocks:

| merit >= | blocks | ln ratio to the step 2 higher |
|---|---|---|
| 22 | 1,740,327 | - |
| 24 |   369,965 | 1.548 |
| 26 |    52,062 | 1.961 |
| 28 |     7,160 | 1.984 |
| 30 |       973 | 1.996 |
| 32 |       121 | 2.085 |
| 34 |        16 | 2.023 |
| 36 |         2 | 2.079 |

The local slopes are 0.426, 0.431, 0.433, 0.453, 0.439, 0.452 - flat at
**0.43 to 0.45 across four orders of magnitude in count**, and Poisson is
0.434. The tail of the merit distribution of real gap records is exponential
in the merit to within two percent.

## The interesting part: it moves with height

Split the chain by the size of the mined numbers:

| primedigits | blocks | slope, 24-26 | 26-28 | 28-30 |
|---|---|---|---|---|
| 60-100 | 2,384,468 | 0.436 | 0.444 | 0.450 |
| 100-200 | 65,403 | 0.441 | 0.446 | 0.393 |
| 200-400 | 128,581 | **0.361** | **0.372** | **0.386** |

The modern high-shift era, 200 to 400 digits, has a slope of about 0.37,
clearly below Poisson. A slope below 0.434 means the tail falls *more slowly*
than exponential: extreme merits, the ones that break records, are relatively
more common at higher digit counts than pure Poisson would suggest.

That is consistent with what a separate exhaustive census found at a much lower
height: at 1.33*10^20, over 21.6 million consecutive gaps, the same slope comes
out at **0.50**, and the void probability `V_X(h)/exp(-U)` there is 0.37 at
`U = 10`, well below 1. So the ratio of the real void probability to the
Poisson one is *not constant*: it is roughly 0.37 at 20 digits and rises with
height, while the local slope falls from 0.50 through 0.44 to 0.37. No single
power law describes the approach, which is exactly what a finite-height
correction predicts and what a constant-rate model does not.

## What this means for record hunting

Two things follow, both practical.

1. **The tail is exponential in the merit, so the cost of an extreme record
   grows like `10^(0.434*delta)` in samples.** Going from our best published
   merit, 34.51, to the chain's all-time record of 41.9388, set on 2017-10-02
   and unbeaten since, is 7.43 merit. At the measured high-shift slope of 0.37
   that is about 480 times more samples; at the classical 0.44 it is about
   1,860 times. The empirical chain figure is the sturdier one: exactly one gap
   at or above 41.94 in 2,578,460 blocks. With our own combined production of
   roughly 380 blocks a day, that is one event in about eighteen years.

2. **Records per gap *size* are three to four orders of magnitude cheaper than
   the all-time merit record.** They need a gap that beats the best known merit
   for its own length, which at 10^20 and above means merits in the low thirties
   rather than the low forties, and they come in days to weeks rather than
   years. If the goal is to add to the record tables, that is where the
   arithmetic lives.

## Data

The chain table, `gapchain.sqlite3`, holds one row per block with `height`,
`difficulty`, `primesps`, `shift`, `adder`, `startprime`, `gapsize`, `merit`,
`primedigits`, `date`, `time`, `payout_script`, `payout`. It is 880 MB and is
updated continuously. The queries above are plain SQL:

```sql
select merit, count(*) from gapchain where merit >= 24 group by merit;
select substr(date,1,4) y, max(merit) from gapchain group by y;
```

Blocks mined through the network are credited `Gapcoin` in the published gap
lists regardless of which miner found them, so the discoverer field says
nothing about who ran the hardware.
