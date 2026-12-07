---
layout: page
title: Downloads
description: Links to downloadable resources
category: gapcoin
tags: feature downloads
---

<h3 class="ui teal header">Gapcoin wallets</h3>

- **Gapcoin Core 2606** — the current wallet, a rebase onto Riecoin Core 2606
  (Bitcoin Core 31.x) with a descriptor wallet, hard-coded nodes and a much
  faster initial sync. Binaries: [Windows x64](https://gapcoin.club/Downloads/gapcoin-0378045cb82a-win64.zip)
  ([setup](https://gapcoin.club/Downloads/gapcoin-0378045cb82a-win64-setup.exe)),
  [Linux x64](https://gapcoin.club/Downloads/gapcoin-0378045cb82a-x86_64-linux-gnu.tar.gz),
  [Linux arm64](https://gapcoin.club/Downloads/gapcoin-0378045cb82a-aarch64-linux-gnu.tar.gz);
  source at [PrimesClub/Gapcoin](https://github.com/PrimesClub/Gapcoin).
  Please read the [upgrade notes](https://gapcoin.club/) first:
  the data folder moves to `~/.gapcoin2606`, the wallet format changes, and the
  chain should be re-downloaded from scratch. To move funds, generate a legacy
  address in 2606 with `getnewaddress "" legacy` (`G...`, not `gap1...`) and send
  from the old wallet to it.
- [v0.9.2rev wallet binaries](https://github.com/gapcoin-project/gapcoin/releases/tag/v0.9.2-rev2) (Linux and Windows)
- [v0.16.3 wallet binaries](https://github.com/gapcoin-project/gapcoin-core/releases) (Windows and OSX)

<h3 class="ui teal header">GapMiner</h3>

- **gapminer_v2** — the current development miner (CRT cover, GPU Fermat and
  bitmap sieve, fused CUDA pipeline, `gap_hunt` record-hunting mode, and an
  independent phase-0 census scanner). Source, build instructions and the full
  CLI reference: [benxy031/Gap_miner_v2](https://github.com/benxy031/Gap_miner_v2).
- [rev5 CPU/CRT binaries](https://github.com/gapcoin-project/GapMiner/releases/tag/crt-rev5.1) (Windows and Linux)
- [rev4 GPU binaries](https://github.com/gapcoin-project/GapMiner/releases/tag/gapminer-rev4) (Windows and Linux)

<h3 class="ui teal header">Prime gap data</h3>

*last updated 2021-03-23*

- A zipped (106K) CSV of the [1093 Gapcoin entries](/static-data/allgaps-gapcoin.csv.zip) in the prime gap list - columns: gapsize, ismax, primecat, isfirst, primecert, discoverer,year, merit, primedigits, startprime - see the Mersenne forum Prime Gap Search group’s [“Prime gap record data fields”](https://primegap-list-project.github.io/prime-gap-record-data-fields/) for a detailed characterisation of the fields representing prime gap record data.

- A zipped (90M) CSV of the [***entire*** Gapcoin prime gap data](/static-data/gapcoin-gaps-0-1394093-2021-03-16.csv.zip) (blocks 0-1394093) - columns: height, difficulty, shift, adder, startprime, gapsize, merit, primedigits, date - as reported by the Gapcoin client’s `getblock <blockhash>` RPC/API call.

<h3 class="ui teal header">Contributed tuned Chinese Remainder Theorem (aka “crt”) files</h3>

-  pdazzl’s [crt-22m-0416s](/static-data/crt/pdazzl/crt-22m-0416s.txt)

-  pdazzl’s [crt-22m-0512s](/static-data/crt/pdazzl/crt-22m-0512s.txt)

-  pdazzl’s [crt-22m-1024s](/static-data/crt/pdazzl/crt-22m-1024s.txt)

<h3 class="ui teal header">Contributed increased merit (28) Chinese Remainder Theorem (aka “crt”) files, new range</h3>
Current status of [Wizz’s increased target merit crt contributions](https://github.com/wizz13150/GapcoinStuff/tree/main/crtwizz/crtwizz-m28)

<h3 class="ui teal header">Contributed standard Chinese Remainder Theorem (aka “crt”) files, extended range for merit 22</h3>
For details of construction parameter settings see [Creating Chinese Remainder Theorem (crt) files](/mining/creating-crt-files/)

Current status of [Wizz’s improved crt contributions](https://github.com/wizz13150/GapcoinStuff/tree/main/crtwizz/crtwizz-m22)

- wizz’ [crt-22m-0064s.txt](/static-data/crt/wizz/crt-22m-0064s.txt)
- wizz’ [crt-22m-0077s.txt](/static-data/crt/wizz/crt-22m-0077s.txt)
- wizz’ [crt-22m-0096s.txt](/static-data/crt/wizz/crt-22m-0096s.txt)
- wizz’ [crt-22m-0122s.txt](/static-data/crt/wizz/crt-22m-0122s.txt)
- wizz’ [crt-22m-0128s.txt](/static-data/crt/wizz/crt-22m-0128s.txt)
- wizz’ [crt-22m-0147s.txt](/static-data/crt/wizz/crt-22m-0147s.txt)
- wizz’ [crt-22m-0154s.txt](/static-data/crt/wizz/crt-22m-0154s.txt)
- wizz’ [crt-22m-0160s.txt](/static-data/crt/wizz/crt-22m-0160s.txt)
- wizz’ [crt-22m-0166s.txt](/static-data/crt/wizz/crt-22m-0166s.txt)
- wizz’ [crt-22m-0173s.txt](/static-data/crt/wizz/crt-22m-0173s.txt)
- wizz’ [crt-22m-0179s.txt](/static-data/crt/wizz/crt-22m-0179s.txt)
- wizz’ [crt-22m-0186s.txt](/static-data/crt/wizz/crt-22m-0186s.txt)
- wizz’ [crt-22m-0192s.txt](/static-data/crt/wizz/crt-22m-0192s.txt)
- wizz’ [crt-22m-0200s.txt](/static-data/crt/wizz/crt-22m-0200s.txt)
- wizz’ [crt-22m-0224s.txt](/static-data/crt/wizz/crt-22m-0224s.txt)
- wizz’ [crt-22m-0232s.txt](/static-data/crt/wizz/crt-22m-0232s.txt)
- wizz’ [crt-22m-0248s.txt](/static-data/crt/wizz/crt-22m-0248s.txt)
- wizz’ [crt-22m-0272s.txt](/static-data/crt/wizz/crt-22m-0272s.txt)
- wizz’ [crt-22m-0280s.txt](/static-data/crt/wizz/crt-22m-0280s.txt)
- wizz’ [crt-22m-0288s.txt](/static-data/crt/wizz/crt-22m-0288s.txt)
- wizz’ [crt-22m-0312s.txt](/static-data/crt/wizz/crt-22m-0312s.txt)
- wizz’ [crt-22m-0339s.txt](/static-data/crt/wizz/crt-22m-0339s.txt)
- wizz’ [crt-22m-0346s.txt](/static-data/crt/wizz/crt-22m-0346s.txt)
- wizz’ [crt-22m-0352s.txt](/static-data/crt/wizz/crt-22m-0352s.txt)
- wizz’ [crt-22m-0373s.txt](/static-data/crt/wizz/crt-22m-0373s.txt)
- wizz’ [crt-22m-0384s.txt](/static-data/crt/wizz/crt-22m-0384s.txt)
- wizz’ [crt-22m-0392s.txt](/static-data/crt/wizz/crt-22m-0392s.txt)
- wizz’ [crt-22m-0400s.txt](/static-data/crt/wizz/crt-22m-0400s.txt)
- wizz’ [crt-22m-0408s.txt](/static-data/crt/wizz/crt-22m-0408s.txt)
- wizz’ [crt-22m-0440s.txt](/static-data/crt/wizz/crt-22m-0440s.txt)
- wizz’ [crt-22m-0448s.txt](/static-data/crt/wizz/crt-22m-0448s.txt)
- wizz’ [crt-22m-0456s.txt](/static-data/crt/wizz/crt-22m-0456s.txt)
- wizz’ [crt-22m-0472s.txt](/static-data/crt/wizz/crt-22m-0472s.txt)
- wizz’ [crt-22m-0496s.txt](/static-data/crt/wizz/crt-22m-0496s.txt)
- wizz’ [crt-22m-0520s.txt](/static-data/crt/wizz/crt-22m-0520s.txt)
- wizz’ [crt-22m-0528s.txt](/static-data/crt/wizz/crt-22m-0528s.txt)
- wizz’ [crt-22m-0536s.txt](/static-data/crt/wizz/crt-22m-0536s.txt)
- wizz’ [crt-22m-0544s.txt](/static-data/crt/wizz/crt-22m-0544s.txt)
- wizz’ [crt-22m-0555s.txt](/static-data/crt/wizz/crt-22m-0555s.txt)
- wizz’ [crt-22m-0565s.txt](/static-data/crt/wizz/crt-22m-0565s.txt)
- wizz’ [crt-22m-0576s.txt](/static-data/crt/wizz/crt-22m-0576s.txt)
- wizz’ [crt-22m-0584s.txt](/static-data/crt/wizz/crt-22m-0584s.txt)
- wizz’ [crt-22m-0608s.txt](/static-data/crt/wizz/crt-22m-0608s.txt)
- wizz’ [crt-22m-0640s.txt](/static-data/crt/wizz/crt-22m-0640s.txt)
- wizz’ [crt-22m-0672s.txt](/static-data/crt/wizz/crt-22m-0672s.txt)
- wizz’ [crt-22m-0704s.txt](/static-data/crt/wizz/crt-22m-0704s.txt)
- wizz’ [crt-22m-0736s.txt](/static-data/crt/wizz/crt-22m-0736s.txt)
- wizz’ [crt-22m-0768s.txt](/static-data/crt/wizz/crt-22m-0768s.txt)
- wizz’ [crt-22m-0800s.txt](/static-data/crt/wizz/crt-22m-0800s.txt)
- wizz’ [crt-22m-0832s.txt](/static-data/crt/wizz/crt-22m-0832s.txt)
- wizz’ [crt-22m-0864s.txt](/static-data/crt/wizz/crt-22m-0864s.txt)
- wizz’ [crt-22m-0896s.txt](/static-data/crt/wizz/crt-22m-0896s.txt)
- wizz’ [crt-22m-0928s.txt](/static-data/crt/wizz/crt-22m-0928s.txt)
- wizz’ [crt-22m-0992s.txt](/static-data/crt/wizz/crt-22m-0992s.txt)
