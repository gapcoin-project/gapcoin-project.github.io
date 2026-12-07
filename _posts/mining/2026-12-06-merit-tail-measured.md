---
layout: post
author: Dejan Benko
title: Where the merit tail ends - 2.6 million Gapcoin blocks, and what they can and cannot measure
description: The chain's winning blocks have a Poisson-like merit tail, and the CRT covers flatten it
date: 2026-12-06
category: mining
tags: technical feature
---

*This note uses the complete Gapcoin block history, 2,578,631 blocks from
2014-10-21 to 2026-12-06, as an empirical merit distribution. It is a
measurement of the chain we already have, not a simulation — and, as the
second half says plainly, it is a measurement of what miners found, not of
primes.*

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
of a given size exist per integer — and, as the last two sections show, nothing
directly about primes either, because a winning gap was found by a particular
CRT cover, and the covers changed over the years.

## Method

A block is won by the first found gap that beats the difficulty, so above the
difficulty the recorded set is the whole found set above it. The sample is
therefore **truncated**: a gap with a merit below the difficulty of its moment
is absent, not rare. Counting `N(merit >= t)` is unbiased only when `t` is at
or above the largest difficulty the chain ever applied.

That number is measurable, because the table stores each block's difficulty: the
maximum over all 2,578,631 blocks is **24.878**. So every threshold here starts
at 26, comfortably above it. Counting from 24 — as an earlier version of this
note did — silently includes eras whose difficulty exceeded 24, whose gaps
between 24 and the difficulty were never recorded. (The stored difficulty
carries about 0.01 of rounding, which is why the margin is a full merit unit
rather than 0.13.)

Fitting

```
N(merit >= t) ~ 10^(-s*t)
```

gives `s` in decades per unit merit, with `s = 0.434` for Poisson.

## The whole chain

| merit >= | blocks | slope over the next two merit units |
|---|---:|---:|
| 26 | 52,078 | 0.431 |
| 28 | 7,162 | 0.433 |
| 30 | 973 | 0.453 |
| 32 | 121 | 0.439 |
| 34 | 16 | 0.452 |
| 36 | 2 | — count too small |

The slopes are **0.43 to 0.45 across four orders of magnitude in count**, and
Poisson is 0.434. Over this range the merit distribution of the chain's winning
gaps is exponential in the merit to within about two percent. Above merit 36
there are two blocks and then one, so nothing past that line is a measurement
any more.

## The cover shapes the tail

Split the chain by the size of the mined numbers — which is `2^(shift+256)`, and
the shift is also what identifies the cover:

| cover | shifts | digits | blocks | 26–28 | 28–30 | 30–32 |
|---|---|---|---:|---:|---:|---:|
| non-CRT | 16–99 | 82–107 | 2,396,953 | **0.445** ±0.003 | **0.451** ±0.008 | 0.495 ±0.024 |
| CRT 500s | 501–584 | 228–253 | 68,311 | **0.369** ±0.007 | 0.396 ±0.017 | 0.412 ±0.044 |
| CRT 700s | 700–799 | 288–318 | 19,486 | **0.350** ±0.009 | 0.347 ±0.020 | 0.318 ±0.042 |

The errors are Poisson on the counts, so these are real separations rather than
noise:

* **non-CRT against CRT:** `0.445 − 0.369 = 0.076 ± 0.008`, about **10 σ**. The
  CRT era's tail is distinctly flatter than the non-CRT era's.
* **500s against 700s:** `0.369 − 0.350 = 0.019 ± 0.011`, about
  **1.7 σ**. Two different CRT covers at two different sizes are, as far as
  this data goes, the same.

A flatter tail means the extremes fall away more slowly. Relative to the same
count at merit 26, a gap of merit 41 is about `10^(0.07 × 15) ≈ 11` times more
likely from a 0.37-slope cover than from a 0.44-slope one. That is the whole
reason to run a tuned cover.

## What this cannot separate

Cover and size are **not independent** in this chain, and this is the part that
an earlier version of this note got wrong:

| | blocks at 200 digits or fewer | blocks above 200 digits |
|---|---:|---:|
| shift < 100 (non-CRT) | 2,396,953 | **0** |
| shift ≥ 400 (CRT) | 29 | 128,760 |

Nobody mined a 200-digit number without a large shift, and essentially nobody
mined a small number with one — **all 128,760 blocks above 200 digits** come
from shifts ≥ 400. So the 0.445-to-0.369 drop is "the CRT era against the older
small-shift era", and it is equally consistent with two readings: the covers
changed, or the numbers grew. Nothing in this table can tell them apart. It is
not a height trend; it is a joint change of cover, size and era, and the honest
statement is that the chain alone cannot resolve which of the three is
responsible.

Two things do help a little.

First, the 700-class covers are *also* CRT covers, at a larger size. Going from the
500s to the 700s — same family, more digits — moves the slope by only
`0.019 ± 0.011`. So where the size term can be varied inside one cover family,
it is small. That is weak evidence that the big jump belongs to the cover
rather than to the size.

Second, a completely independent measurement points the same way. The miner's
own record logs give the merit tail scale directly: over 5,463 candidates from a
738-shift cover the fitted scale is `sigma_eff = 1.219` against the
Hardy–Littlewood no-cover value `sigma_nat = 0.993`, a factor of **0.82** in
slope terms. From the chain, CRT against non-CRT is `0.369 / 0.445 =` **0.83**.
Two datasets that share nothing — one counts blocks, the other counts candidates
above the difficulty — land within one percent of each other. That is a
coincidence of comparable covers, not a proof, but it is the kind of agreement
worth recording.

## And the height?

The genuine height information is elsewhere, and it is not in this table. An
exhaustive census — **all** gaps in a range, no cover, no difficulty, no
truncation — at `1.33 × 10^20` over 21.6 million consecutive gaps gives a slope
of **0.50**, above Poisson. A cover-free measurement is the only kind that can
speak about primes rather than about miners, and the chain, by construction,
cannot be one.

So the three numbers must not be lined up as a height series:

| measurement | what it counts | slope |
|---|---|---:|
| census at 1.33 × 10^20 | every gap, no cover | 0.50 |
| chain, non-CRT era (82–107 digits) | gaps that won a block | 0.445 |
| chain, CRT era (228–318 digits) | gaps that won a block | 0.35–0.37 |

They measure different populations. What can be said is narrower and still
useful: a cover-free census at low height sits above Poisson, and CRT covers at
high height sit below it — in the direction the cover predicts, with the caveat
that the cover and the height moved together.

## What this means for record hunting

Two things follow, both practical.

1. **The tail is exponential in the merit, so the cost of an extreme record
   grows like `10^(s*delta)` in samples.** Going from our best published merit,
   34.51, to the chain's all-time record of 41.9388, set on 2017-10-02 and
   unbeaten since, is 7.43 merit. At the CRT-era slope of 0.37 that is about 560
   times more samples; at the classical 0.44 it is about 1,860 times. The
   empirical chain figure is the sturdier one: exactly one gap at or above 41.94
   in 2.58 million blocks. With our own combined production of roughly 380
   blocks a day, that is one event in about eighteen years.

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
select max(difficulty) from gapchain;                                   -- 24.878
select merit, count(*) from gapchain where merit >= 26 group by merit;
select count(*) from gapchain where shift < 100 and primedigits > 200;  -- 0
select count(*) from gapchain where shift >= 400 and primedigits > 200; -- 128,760
```

The middle two are the truncation and the confound, one line each.

Blocks mined through the network are credited `Gapcoin` in the published gap
lists regardless of which miner found them, so the discoverer field says
nothing about who ran the hardware.
