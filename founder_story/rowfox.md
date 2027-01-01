# The “shuffled” CSV that was actually sorted backwards

By Daniel Ramonfaur, maintainer of [Rowfox](https://github.com/danielfullsite/rowfox)

The most useful line in our CSV benchmark was the one that chose the order of the rows. In the [fixture generator](https://github.com/danielfullsite/rowfox/blob/2ddf7530d45e4ea722c6b919c2e601e417841b1f/lab/duckdb_duel.py), the case called `shuffled` counts down from the last row to the first. Every record moves, but the next key is predictable. The case called `random` uses a seeded permutation.

That distinction changed which implementation finished first.

I work on Rowfox, a Python tool for checking exported data against its source. A small example explains why we match by key. Say an export drops a $10 order and adds $10 to a different order. The total still balances. To explain the discrepancy, the checker has to tell you which order disappeared and which one changed. A sort during export should be harmless.

## A test where every correct answer was FAIL

We generated two million rows per CSV from repeated historical NOAA observations, assigned IDs and deliberately changed one numeric cell. For this test, all keys had to match. We expected exactly one changed row, zero additions and zero deletions. The [test harness](https://github.com/danielfullsite/rowfox/blob/2ddf7530d45e4ea722c6b919c2e601e417841b1f/lab/random_duel.py) also checked the two input digests. A fast run with the wrong counts would stop the experiment.

Here are the median elapsed times in milliseconds. We compiled the older scanner separately so both Rowfox versions could use the same Python wrapper.

| Candidate file order | Rowfox 0.7.2 | DuckDB, 4 threads | Rowfox 0.7.3 |
| --- | ---: | ---: | ---: |
| Reversed | 1,129 | 4,273 | 883 |
| Random permutation, seed 721 | 3,014 | 2,557 | 1,552 |

On reversed keys, the old scanner finished nearly four times as fast as our DuckDB adapter. With random keys, DuckDB finished 457 ms sooner. If we had stopped at the first row of that table, we would have missed the case worth optimizing.

## What changed

The new native scanner uses a bounded flat index and up to four workers to match large, disordered ASCII tables. It checks the actual keys when hashes collide and falls back to sorting if a lookup probes too many slots. We kept a regression case with 150 keys landing in the same bucket. Several things changed together, including parsing, so these timings cannot tell us how much each change contributed.

These were warm runs on one Linux host. We rotated execution order over three measurements after a warm-up. Reads and hashing counted. Process startup didn't. The DuckDB adapter used a validated DECIMAL(38,12) path suitable for the weather values. The [raw samples](https://github.com/danielfullsite/rowfox/blob/2ddf7530d45e4ea722c6b919c2e601e417841b1f/lab/random-results.json) and [reproduction steps](https://github.com/danielfullsite/rowfox/blob/2ddf7530d45e4ea722c6b919c2e601e417841b1f/lab/DUCKDB.md) cover this specific comparison.

My takeaway for anyone testing reconciliation code is to keep the records and expected errors fixed, then vary the order independently. Try a reversal, a seeded permutation and a file where only one batch arrives late. That last case is the one I'd like to measure next.
