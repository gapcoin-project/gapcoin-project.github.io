---
layout: post
author: Dejan Benko
title: The best fleet run - 5,463 candidates, one 34.51, and how far the tail really reaches
description: Every miner record log from our two-GPU host, measured against the Hardy-Littlewood four-parameter reference
date: 2026-12-06
category: mining
tags: technical feature
---

*Every number below comes from the miner's own record logs — 13 files,
29,169 candidates, 2026-09-19 to 2026-12-06 — and from the complete local
chain table. Nothing here is a simulation, and nothing is extrapolated except
where it says so.*

## What a record log is

When `gapminer_v2` finds a candidate that beats the work source's target it
appends one line with the gap, the merit, the start prime and the height it was
mined for; when the work source rules on it, a second line records the verdict.
Thirteen such files survive from the two-GPU host, including two long holes
(243 h in late October, 389 h in November) where nothing was logged at all, so
everything here is a **lower bound** on what the hardware produced.

Across those logs, **29,169 candidates** were found in 49.9 days of logged time.
Each candidate is a prime gap that beat a network difficulty of merit roughly
23.2 to 24.6 — that is the censoring threshold, and it is what makes the tail
analysis below possible: we know the boundary, so the shape above it can be fitted.

## The best run

One run stands out: **shift 738, 2026-10-19 17:12 → 10-28 13:02**, 8.8 days,
**5,463 candidates at 25.79/hour** (95 % CI 25.11–26.48, exact Poisson). 98.4 %
were accepted, 0.6 % rejected, 1.0 % lost as stale work. The rate is flat for
the whole eight days — there was no outage.

Its candidates were 994-bit numbers, about **299 decimal digits**, at a mean
`L = ln(start) = 688.7`.

![records_report on the best run: eight panels of rate, merit distribution, tail, gap-vs-merit and outcomes](/img/blog/fleet-best-run-shift738.png)

## The block

| property | value |
|---|---|
| merit | **34.5103** |
| gap | **23,758** |
| digits | 299 |
| found | 2026-10-23T03:00:04Z, 81.8 h into the run |
| block | height **2555397**, 2026-10-23 02:58:43 |
| previous best merit at this gap length | 26.7901 (2021-05-05, 386 digits) |
| improvement | **+7.7202** |

Merit is `gap / ln(start)`, so at 299 digits a gap of 23,758 scores 34.51. The
same gap length at 386 digits scores 26.79 — which is what the table held before
this block. Every candidate in these logs was re-verified from its own recorded
start prime rather than from the chain, and this one passes as a strict
consecutive-prime gap: both endpoints probable prime, all 11,878 odd numbers
between them composite.

One candidate the run **lost**: gap 19,966 at merit 28.9824 (300 digits), found
161.7 h in and above the table's 28.5814 by 0.40. The pool's work template
rotated between discovery and submission and it was recorded `stale` — never
submitted. It also verifies as a valid gap, and it is not on the chain anywhere.

## Was the record luck?

That is a question a candidate count can answer, because the tail is
exponential. For `k` draws above a threshold `m0` with scale `sigma`, the
median of the maximum sits where `S(m) = 1 - 0.5^(1/k)`. The tail fit is
conditional on `m >= m0`, so `k` is the count above that threshold, **4,788**
of the 5,463 candidates:

| assumed tail | median best | 5 % | 95 % |
|---|---:|---:|---:|
| ideal Hardy–Littlewood sieve, no cover (σ = 0.993) | 32.52 | 31.06 | 35.10 |
| this run, measured (σ = 1.219) | **34.52** | 32.73 | 37.69 |
| observed | **34.5103** | | |

The block sits **on the median of the fitted tail**, and 2.0 merit above what
the no-cover reference predicts; matching that from an HL-shaped tail would need
about **35,700** candidates, 7.5× this run, roughly 66 days at its rate. Taken
at face value that is evidence the cover enriches the far tail — but it is a
**comparison of two models on one sample**, not an attribution: nothing in one
run's own candidates can separate "the cover made this more likely" from "the
cover's tail happens to be fitted through this point". The controlled test needs
equal effort on two covers, which is a different experiment (see below).

## Against the four-parameter law

The reference is the Hardy–Littlewood expansion for a natural (uncovered) sieve,

    E(L, m) = c1(g)/L + c2(g)/L² + c3(g)/L³ + c4(g)/L⁴,    g = m·L

with `c1`, `c2` exact from the distributed coefficient database up to
`g = 90,090`, `c3` a power law fitted above it and `c4` fitted to the
tabulated rows. `sigma_nat = 1/(dE/dm)` is what primes alone would give;
`sigma_eff` is what the run measured. Everything is conditioned on the run's own
logged target, because the miner only reports above the difficulty of the moment.

Above `m0 = 23.7395` the observed curve leaves the natural line and stays above it:

| threshold | observed | HL expected | ratio |
|---|---:|---:|---:|
| 24.9585 | 1,798 | 1,396.4 | 1.29 |
| 26.1774 | 626 | 408.0 | 1.53 |
| 27.3964 | 240 | 119.3 | **2.01** |
| 28.6153 | 89 | 34.9 | **2.55** |
| 29.8343 | 26 | 10.2 | **2.56** |

The shape is a single exponential (Kolmogorov–Smirnov `D = 0.009` at `n = 4,788`
against a 95 % bound of 0.020), which is why one number, `sigma`, describes it.

![four panels: the best run against HL, the ratio per cover shape, sigma per shape, and the best-so-far curve against what the count predicts](/img/blog/fleet-hl-4param-compare.png)

## Which cover shape is better

Pooling every run by its shift, and normalising each file at its own target so
runs at different difficulty compare:

| shift | files | candidates | σ_eff | σ_nat | ×HL at m0+5 |
|---|---:|---:|---:|---:|---:|
| 509 (765-bit) | 5 | 11,261 | 1.171 | 0.990 | 2.19 |
| **720 (994-bit)** | 3 | 11,890 | **1.227** | 0.991 | 2.66 |
| 738 (994-bit) | 1 | 5,463 | 1.219 | 0.993 | 2.60 |

The 720-vs-509 gap is `0.056 ± 0.016` — **3.6 σ**, not a fluctuation. The two
994-bit cover shapes are statistically indistinguishable from each other, and
both carry a fatter tail than the 765-bit one. Natural primes do not: `sigma_nat`
is 0.987–0.993 in every case, so the size term is already divided out — what is
left is the cover.

That division is the reason to trust the comparison at all: the 509 runs are at
765 bits and the 720/738 runs at 994, so a raw tail scale would confound the
cover with the size. `sigma_nat` is the size-corrected reference, and
`σ_eff/σ_nat` is 1.18 for 509 against 1.24 for the 994-bit covers. Two runs of
different size cannot be compared any other way here, and the residue is what
the cover contributes.

## Records

Comparing each gap length's best candidate against the published table
(129,041 rows): **32 candidates beat it, and 29 are on chain under our address.**

| run | above table | on chain |
|---|---:|---:|
| shift 509, late November | 22 | 22 |
| shift 509, current | 7 | 7 |
| shift 720, mid November | 2 | 0 (both rejected) |
| shift 738, late October | 1 | 0 (stale) |

The four largest, all blocks:

| gap | merit | table before | delta | height | date | digits |
|---:|---:|---:|---:|---:|---|---:|
| 15,836 | 29.8918 | 26.5922 | **+3.2996** | 2576098 | 2026-12-02 | 231 |
| 17,346 | 32.7428 | 30.5822 | **+2.1606** | 2576877 | 2026-12-03 | 231 |
| 15,142 | 28.5732 | 27.3608 | **+1.2124** | 2576466 | 2026-12-02 | 231 |
| 16,302 | 30.7489 | 29.6700 | **+1.0789** | 2578173 | 2026-12-06 | 231 |

Note which configuration wins which race. The small 231-digit cover collected 22
table entries in four days; the large 299-digit cover collected one. That is
arithmetic, not a contradiction: for a *fixed gap length* a smaller `x` gives a
higher merit, so gap 15,836 at 231 digits scores 29.89 while the same gap at 299
digits scores 23.10 — below what the table already held. The *absolute* merit
record is a different quantity, set by the largest gap a cover can produce: the
994-bit cover reached gaps near 23,700, the 765-bit one tops out near 17,300.
Large covers chase the record; small sizes chase table entries.

## Toward merit 41.94

The chain record is 41.9388, set in 2017 and unbroken for nine years. At the
best run's fitted tail, and the rate of candidates **above `m0`** — 4,788 of
them in 211.8 h, that is 22.6/h — the mean time to see one candidate above it
is `exp((41.9388 − m0)/sigma) / rate`:

| σ | mean time |
|---:|---:|
| 0.993 (natural, no cover) | 460 years |
| **1.219 (measured)** | **15.4 years** |
| 1.30 | 6.1 years |
| 1.40 | 2.2 years |
| 1.60 | 5.3 months |

**Each +0.1 in `sigma` is worth about ×3 compute** at this operating point. The
cover already buys roughly 30× over nature, and a further 0.2 would buy another
×7 — a cheaper lever than 7× the GPUs, and one the measurements show is
reachable — the 994-bit covers already measured 1.22–1.23 while the
765-bit one measured 1.17.

## What this does not say

It is not a controlled measurement of cover gain: the log has no denominator for
all eligible work, so a ratio above the natural reference is *descriptive*, not
proof. The extrapolations above are single-run fits of an exponential tail — the
34.51 block shows the tail really does extend that far, but nothing here rules
out a cut-off above it. Read them as a ranking of levers, not as a schedule.

And the logs are not complete. Two multi-day holes have no record at all, so both
the candidate total and the record count are floors.
