# Battle for Middle-earth II rebuild: progress

How much of the original game (version 1.06) has been rebuilt as source code that compiles back to the same machine code. Measured automatically after every change; nobody edits this page.

Measured **20 December 2026**. The code figures describe commit [`89de97c47204`](https://github.com/Open-BFME/BFME2-Rebuild/commit/89de97c47204b528a9e7ff12f8b458999c2085b6) (20 December 2026, 14:28 UTC); the build checks run every day.

![Progress](progress.svg)

## The figures

![The four figures](detail.svg)

**Byte match**: `█████████░░░░░░░░░░░` 44.0% (2,787,327 of 6,333,397 bytes)  
How much of the original game's code, by size, our source code compiles back to byte for byte.

**Linking**: `█████████████░░░░░░░` 66.0% (8,639 of 13,096 names)  
How many of the names the game needs to be assembled into one program our source already provides.
Measured by the daily build of commit [`bba88260cbfd`](https://github.com/Open-BFME/BFME2-Rebuild/commit/bba88260cbfd8a0c3351ea3ed5a510ab91a2d601) (19 December 2026), which can be newer or older than the commit the other figures describe.

**Code proven**: `██████░░░░░░░░░░░░░░` 32.0% (2,028,787 of 6,333,397 bytes)  
How much of the code, by size, is byte-matched and also confirmed at every place it refers to other code or data, so the match cannot be a coincidence.

**Finished functions**: `███████░░░░░░░░░░░░░` 33.8% (14,061 of 41,563 functions)  
Functions that are proven, sit in a properly named source file, and belong to a class declared in a final header. Counted in functions, not bytes: small functions are often finished first, so this figure can be ahead of the byte figures.

## Does the rebuilt game run?

Nightly build of commit [`bba88260cbfd`](https://github.com/Open-BFME/BFME2-Rebuild/commit/bba88260cbfd8a0c3351ea3ed5a510ab91a2d601) (19 December 2026): Compiles; the game run is not live yet (3,242 of 3,242 source files compile, 1,016 of them match the original completely).

- Starts: not run yet
- Reaches the main menu: not run yet
- Plays a skirmish: not run yet
- Equals the original game: not run yet
- Saves and loads: not run yet

## By part of the game

Byte match, by size, in each part of the source tree, largest part first.

| Part | Byte match | Bar |
| --- | ---: | --- |
| Game engine: GameLogic | 41.5% (630,662 of 1,520,457 bytes) | `████████░░░░░░░░░░░░` |
| Game libraries | 64.6% (707,177 of 1,094,874 bytes) | `█████████████░░░░░░░` |
| Game engine: GameClient | 36.9% (314,355 of 851,114 bytes) | `███████░░░░░░░░░░░░░` |
| Platform layer: W3DDevice | 34.3% (182,465 of 531,547 bytes) | `███████░░░░░░░░░░░░░` |
| Game engine: Common | 52.3% (161,578 of 308,657 bytes) | `██████████░░░░░░░░░░` |
| Game engine: GameNetwork | 59.6% (129,500 of 217,464 bytes) | `████████████░░░░░░░░` |
| GameSpy SDK (online library) | 100.0% (105,336 of 105,372 bytes) | `████████████████████` |
| Platform layer: MilesAudioDevice | 6.5% (4,187 of 64,798 bytes) | `█░░░░░░░░░░░░░░░░░░░` |
| Lua 4.0.1 (scripting library) | 96.9% (61,576 of 63,532 bytes) | `███████████████████░` |
| FESL (EA online library) | 7.2% (3,051 of 42,125 bytes) | `█░░░░░░░░░░░░░░░░░░░` |
| STLport 4.6 (C++ library) | 86.4% (28,029 of 32,452 bytes) | `█████████████████░░░` |
| nbench (benchmark library) | 78.1% (20,540 of 26,290 bytes) | `████████████████░░░░` |
| zlib 1.1.4 (compression library) | 100.0% (23,719 of 23,719 bytes) | `████████████████████` |
| ppmalloc 1.26.11 (memory allocator) | 1.0% (147 of 14,445 bytes) | `░░░░░░░░░░░░░░░░░░░░` |
| LZHL 1.0 (compression library) | 99.7% (7,125 of 7,150 bytes) | `████████████████████` |
| Platform layer: Win32Device | 65.3% (1,790 of 2,742 bytes) | `█████████████░░░░░░░` |
| Not yet placed in a named file | 30.7% (406,090 of 1,322,102 bytes) | `██████░░░░░░░░░░░░░░` |
| Not yet assigned to any file | 0.0% (0 of 104,557 bytes) | `░░░░░░░░░░░░░░░░░░░░` |

Provisional class declarations still in use (files under `include/Draft/` that some source file includes): 48. Each should become a final header.

## Clean scoreboard

Byte-matched functions whose name comes from an allowlisted evidence family (`N:ledger`, `X:retail PE exports`, `X:proven`, `S:strong`, `L:vendored=`) and has no placeholder shape, split by proof and by placement. The four cells are disjoint and add up to the total. Descriptive (`D:`) names are left out. Policy version 1, checker `8adf605152d6`.

**Clean matched**: `███████░░░░░░░░░░░░░` 33.4% (2,115,271 of 6,333,397 bytes), 14,904 functions

| Cell | Clean matched |
| --- | ---: |
| Proven, in a named file | 20.3% (1,282,627 of 6,333,397 bytes), 9,620 functions |
| Proven, in `src/unk/` | 4.3% (269,610 of 6,333,397 bytes), 2,453 functions |
| Not yet proven, in a named file | 8.0% (506,863 of 6,333,397 bytes), 2,378 functions |
| Not yet proven, in `src/unk/` | 0.9% (56,171 of 6,333,397 bytes), 453 functions |
| Subtotal proven | 24.5% (1,552,237 of 6,333,397 bytes), 12,073 functions |
| Subtotal not yet proven | 8.9% (563,034 of 6,333,397 bytes), 2,831 functions |

Adjusted for emission forcers: historical (nightly bba88260cbfd): not applied to this commit (the retained reference-base projection is not complete and bound). Historical is the normal case; the figure above is unadjusted.

Ceiling of the allowlisted, placeholder-free functions: 63.8% (4,043,503 of 6,333,397 bytes), 19,765 functions (62.2% (3,936,397 of 6,333,397 bytes), 19,673 functions in the 3,241 files the state measures).

Since commit `2cd9418792bb`: 2 functions entered, 0 left, 0 changed proof, 0 changed placement, 0 changed both.

Partial-match drift, in tenths of a percent: 0 lost against the activation snapshot, 0 against each function's best since the last reset. Pull-request holds and refusals: unavailable (only landed commits are measured here).

Functions the original program exports by name: 425 owned by address (35,436 bytes; 266 matched), 419 by their exact name, of 1,964 exports at 1,396 addresses.

Class data members: 0 named from the reviewed table of 22,969 (0.00%; table present), 3,021 still named by their offset, 19,948 with a descriptive name not yet verified.

`include/Draft/` headers: 48 in use as the pull-request check counts them; 46 included directly from outside `include/Draft/`, 2 reached only through other Drafts, 1,858 unused (deferred retirements).

## Over time

![Progress over time](history.svg)

| Commit | Date | Byte match | Linking | Proven | Finished |
| --- | --- | ---: | ---: | ---: | ---: |
| [`89de97c47204`](https://github.com/Open-BFME/BFME2-Rebuild/commit/89de97c47204b528a9e7ff12f8b458999c2085b6) | 20 December 2026, 14:28 UTC | 44.01% | 65.97% (build `bba8826`) | 32.03% | 33.83% |
| [`2cd9418792bb`](https://github.com/Open-BFME/BFME2-Rebuild/commit/2cd9418792bbdd380b80494d670a6e1727896f92) | 20 December 2026, 07:22 UTC | 44.01% | 65.97% (build `bba8826`) | 32.03% | 33.82% |
| [`685c2da60cfb`](https://github.com/Open-BFME/BFME2-Rebuild/commit/685c2da60cfbe4c1b13a5466e7406ffe98a22366) | 20 December 2026, 07:21 UTC | 44.01% | 65.97% (build `bba8826`) | 32.03% | 33.82% |
| [`19e7ea852ad3`](https://github.com/Open-BFME/BFME2-Rebuild/commit/19e7ea852ad3cb269a7be9ecae77d99c6b5c58df) | 20 December 2026, 01:37 UTC | 44.00% | 65.97% (build `bba8826`) | 32.03% | 33.82% |
| [`e38f97b5a5ac`](https://github.com/Open-BFME/BFME2-Rebuild/commit/e38f97b5a5ace688962ab4a891b0aae216268065) | 20 December 2026, 01:34 UTC | 44.00% | 65.97% (build `bba8826`) | 32.03% | 33.82% |
| [`9fcb4ec7a053`](https://github.com/Open-BFME/BFME2-Rebuild/commit/9fcb4ec7a053dd764563661cca8119d4a5bec9d8) | 20 December 2026, 01:31 UTC | 44.00% | 65.97% (build `bba8826`) | 32.03% | 33.82% |
| [`bba88260cbfd`](https://github.com/Open-BFME/BFME2-Rebuild/commit/bba88260cbfd8a0c3351ea3ed5a510ab91a2d601) | 19 December 2026, 10:19 UTC | 44.00% | 65.97% | 32.03% | 33.82% |
| [`a3ece2baa176`](https://github.com/Open-BFME/BFME2-Rebuild/commit/a3ece2baa1760724e541c24f15f6138c7831436c) | 19 December 2026, 10:19 UTC | 44.00% | 65.99% (build `90b010b`) | 32.03% | 33.82% |
| [`2a9513b9729f`](https://github.com/Open-BFME/BFME2-Rebuild/commit/2a9513b9729f5d01348396b777b7aeb5cef94187) | 19 December 2026, 07:41 UTC | 44.00% | 65.99% (build `90b010b`) | 32.03% | 33.82% |
| [`14f1e92bbca1`](https://github.com/Open-BFME/BFME2-Rebuild/commit/14f1e92bbca1c0deab436e1136d4f72e471bdfa1) | 19 December 2026, 07:39 UTC | 44.00% | 65.99% (build `90b010b`) | 32.03% | 33.82% |
| [`f2df6f392e8f`](https://github.com/Open-BFME/BFME2-Rebuild/commit/f2df6f392e8f6813d03e2a559fcbb92881a19ce8) | 19 December 2026, 07:19 UTC | 44.00% | 65.99% (build `90b010b`) | 32.03% | 33.82% |
| [`4b51b2d18744`](https://github.com/Open-BFME/BFME2-Rebuild/commit/4b51b2d1874439c60c6032cc47d758a9fddf70a6) | 19 December 2026, 07:16 UTC | 44.00% | 65.99% (build `90b010b`) | 32.03% | 33.82% |
| [`9336924f3cef`](https://github.com/Open-BFME/BFME2-Rebuild/commit/9336924f3cef95f569d4e1bb0e8dcb785b0d3c21) | 18 December 2026, 22:44 UTC | 44.00% | 65.99% (build `90b010b`) | 32.03% | 33.82% |
| [`90b010b700de`](https://github.com/Open-BFME/BFME2-Rebuild/commit/90b010b700defe7e033c54f1d9f153f5484415b2) | 18 December 2026, 20:35 UTC | 44.00% | 65.99% | 32.03% | 33.82% |
| [`be13714e87bc`](https://github.com/Open-BFME/BFME2-Rebuild/commit/be13714e87bcebbccf780de545c13acf20c88c99) | 18 December 2026, 15:10 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`eac2ed5044eb`](https://github.com/Open-BFME/BFME2-Rebuild/commit/eac2ed5044ebdf2594b11b97af6d0a84ae20b15b) | 18 December 2026, 15:08 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`935ca232ef7c`](https://github.com/Open-BFME/BFME2-Rebuild/commit/935ca232ef7c106e81c0f5d5ba89b2bb4fa378b2) | 18 December 2026, 15:04 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`bb6dc17358ae`](https://github.com/Open-BFME/BFME2-Rebuild/commit/bb6dc17358aed8459b21bc325f6df3501229cc3f) | 18 December 2026, 14:12 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`a93263e1d745`](https://github.com/Open-BFME/BFME2-Rebuild/commit/a93263e1d7454e328175d71e083d6d403b0cc539) | 18 December 2026, 11:30 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`ee3a10f94561`](https://github.com/Open-BFME/BFME2-Rebuild/commit/ee3a10f94561c07f5e3269ca868503d4fd5c7383) | 18 December 2026, 11:20 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`f916e835653e`](https://github.com/Open-BFME/BFME2-Rebuild/commit/f916e835653ef7068069139195bdca8b904f50a1) | 18 December 2026, 11:17 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`68b519c7369c`](https://github.com/Open-BFME/BFME2-Rebuild/commit/68b519c7369cc37607b68ef4056dc1341ebeb6bd) | 18 December 2026, 11:14 UTC | 44.00% | 65.97% (build `3152b04`) | 32.03% | 33.82% |
| [`3782cc8fcd8d`](https://github.com/Open-BFME/BFME2-Rebuild/commit/3782cc8fcd8d3c9a476523a6957999be15f0bd0b) | 18 December 2026, 10:53 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`a0987c3c9f5a`](https://github.com/Open-BFME/BFME2-Rebuild/commit/a0987c3c9f5ac40102c9a04f2ad148a70f40ef0b) | 18 December 2026, 10:50 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`cd173c592a27`](https://github.com/Open-BFME/BFME2-Rebuild/commit/cd173c592a27a9f52632a5fba8121cbecdd4f80f) | 18 December 2026, 10:38 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`aea3ee03812f`](https://github.com/Open-BFME/BFME2-Rebuild/commit/aea3ee03812f7e3b7e3df2131db24ded88cd7560) | 18 December 2026, 10:09 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`2857c925080d`](https://github.com/Open-BFME/BFME2-Rebuild/commit/2857c925080de9bc2b4e84a71c86490f9f19c061) | 18 December 2026, 08:28 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`8c3f8131552e`](https://github.com/Open-BFME/BFME2-Rebuild/commit/8c3f8131552eafb7ab88ba3f141825284327d9bd) | 18 December 2026, 08:19 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`8ce19a7e2ea5`](https://github.com/Open-BFME/BFME2-Rebuild/commit/8ce19a7e2ea5f76e7d5af2ed05d02d5b09971e56) | 18 December 2026, 07:36 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |
| [`cbc68051137f`](https://github.com/Open-BFME/BFME2-Rebuild/commit/cbc68051137f464243ec7e6503b49b065bcb2fa1) | 18 December 2026, 07:18 UTC | 44.00% | 65.97% (build `3152b04`) | 32.02% | 33.82% |

How each figure is computed, with its exact formula: [ci/progress/README.md](https://github.com/Open-BFME/BFME2-Rebuild/blob/main/ci/progress/README.md).
