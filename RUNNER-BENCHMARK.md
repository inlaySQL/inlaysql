# Runner benchmarks — trend tracking, not published figures

Machine: a GitHub-hosted `ubuntu-latest` runner (4 shared vCPUs, Docker
for the container rows). These numbers are **not** the published
benchmarks — those come from load-gated runs on a quiet machine, per
`BENCHMARK.md` and `PERF.md` §4's A/A floor, which a shared runner
cannot meet. What these runs are for: catching regressions between
runner generations and across commits, on one consistent (if modest)
machine class, for free.

Read two of these against each other, never one of them against
`BENCHMARK.md`. A run-to-run swing under 20% on this machine class is
noise, not signal.

- generated: 2026-11-16T12:28:44Z
- commit: c96db6f
- workflow: .github/workflows/benchmark.yml (schedule + manual)

## runner-points-repeat.txt

```
date:   2026-11-16T12:02:13Z
commit: c96db6f
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1019-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T115933Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T120126Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T120150Z.txt

metrics: 46; disagreeing by 10% or more across runs: 11

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   78.4%         max      123.02µs       36.12µs      132.52µs  SQLite (WAL, sync=NORMAL)
   68.0%         max       47.13µs       30.28µs       62.33µs  InlaySQL
   49.5%         max        3.17ms        3.11ms        4.68ms  SQLite (WAL, sync=NORMAL)
   30.8%         p99        3.38µs        3.21µs        4.25µs  SQLite (WAL, sync=NORMAL)
   25.5%         max        8.26ms        6.29ms        8.40ms  InlaySQL
   25.5%         max        8.26ms        6.29ms        8.40ms  InlaySQL
   16.4%         max        6.58ms        5.78ms        6.86ms  SQLite (journal, sync=FULL, fullfsync)
   16.4%         max        6.58ms        5.78ms        6.86ms  SQLite (journal, sync=FULL, fullfsync)
   13.5%         p99      951.00ns      942.00ns     1070.00ns  InlaySQL
   11.3%         p99        1.42ms        1.29ms        1.45ms  SQLite (journal, sync=FULL, fullfsync)
   11.3%         p99        1.42ms        1.29ms        1.45ms  SQLite (journal, sync=FULL, fullfsync)

--- median of all runs, in the layout run.sh printed ---


=== point workload: 20000 rows, 200000 lookups by primary key ===
(prepared statements on both sides; parse and plan happen once, outside the loop)

point write (one durable commit each)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                         3349   240.01µs   437.57µs     1.30ms     8.26ms
SQLite (journal, sync=FULL, fullfsync)           1394   671.17µs   910.00µs     1.42ms     6.58ms
SQLite (WAL, sync=NORMAL)                       79182     9.29µs    11.19µs    20.01µs     3.17ms
InlaySQL is 2.31x faster than SQLite (journal, sync=FULL, fullfsync)

batched write (many rows per commit)
engine                                          ops/s        p50        p95        p99        max
InlaySQL (batched)                             172801     3.01µs     3.61µs     6.62µs    15.58ms
InlaySQL                                         3349   240.01µs   437.57µs     1.30ms     8.26ms
SQLite (journal, sync=FULL, fullfsync)           1394   671.17µs   910.00µs     1.42ms     6.58ms
InlaySQL (batched) is 51.59x faster than InlaySQL

point read (by primary key)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                      1316032   701.00ns   822.00ns   951.00ns    47.13µs
SQLite (journal, sync=FULL, fullfsync)         124147     7.88µs     8.22µs    11.28µs    63.63µs
SQLite (WAL, sync=NORMAL)                      361259     2.66µs     2.90µs     3.38µs   123.02µs
InlaySQL is 10.69x faster than SQLite (journal, sync=FULL, fullfsync)
```

## runner-indexed-repeat.txt

```
date:   2026-11-16T12:26:55Z
commit: c96db6f
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1019-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T120213Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T121031Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T121843Z.txt

metrics: 42; disagreeing by 10% or more across runs: 16

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   98.3%         max       38.22µs       35.16µs       72.72µs  SQLite (WAL, sync=NORMAL) (index)
   59.2%         max       54.49µs       50.10µs       82.37µs  SQLite (journal, sync=FULL, fullfsync) (index)
   43.1%         max        2.81ms        2.78ms        3.99ms  InlaySQL (no index: full scan)
   42.3%         p99        2.81ms        2.77ms        3.96ms  InlaySQL (no index: full scan)
   42.2%         max       23.61µs       23.11µs       33.08µs  SQLite (WAL, sync=NORMAL) (index)
   38.3%         max       28.51µs       27.35µs       38.27µs  InlaySQL (B-tree index)
   33.9%         max       28.75µs       28.43µs       38.17µs  SQLite (journal, sync=FULL, fullfsync) (index)
   31.5%         p99       21.22µs       21.20µs       27.89µs  SQLite (WAL, sync=NORMAL) (index)
   24.5%         p95       18.98µs       17.99µs       22.64µs  InlaySQL (B-tree index)
   23.1%         max       49.12µs       46.99µs       58.35µs  InlaySQL (B-tree index)
   21.6%         p99       28.29µs       26.80µs       32.91µs  SQLite (journal, sync=FULL, fullfsync) (index)
   18.9%         p99       26.33µs       24.62µs       29.60µs  InlaySQL (B-tree index)
   12.2%       ops/s         58699         52296         59485  InlaySQL (B-tree index)
   12.0%         p50       16.47µs       16.34µs       18.32µs  InlaySQL (B-tree index)
   11.6%       ops/s       159.87x       143.44x       162.00x  InlaySQL (B-tree index) is faster than InlaySQL (no index: full scan)
   10.9%         max        7.69ms        6.92ms        7.76ms  InlaySQL (no index: full scan)

--- median of all runs, in the layout run.sh printed ---


=== indexed lookup: 20000 rows, 200000 point lookups + 100 range queries (range size 50) by a non-key column ===
(the unindexed row is the same engine on the same rows with no index to use: a full scan, so its cost grows with --rows)

indexed point lookup (WHERE email = ?)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                              228740     4.26µs     4.65µs     7.64µs    49.12µs
InlaySQL (no index: full scan)                          410     2.43ms     2.49ms     2.56ms     7.69ms
SQLite (journal, sync=FULL, fullfsync) (index)       107736     8.75µs    10.54µs    14.37µs    54.49µs
SQLite (WAL, sync=NORMAL) (index)                    244048     3.55µs     5.58µs     6.04µs    38.22µs
InlaySQL (B-tree index) is 558.64x faster than InlaySQL (no index: full scan)

indexed range lookup (WHERE email >= ? AND email < ?, RANGE_SIZE=50)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                               58699    16.47µs    18.98µs    26.33µs    28.51µs
InlaySQL (no index: full scan)                          365     2.73ms     2.77ms     2.81ms     2.81ms
SQLite (journal, sync=FULL, fullfsync) (index)        54908    17.69µs    20.84µs    28.29µs    28.75µs
SQLite (WAL, sync=NORMAL) (index)                     76372    12.58µs    15.80µs    21.22µs    23.61µs
InlaySQL (B-tree index) is 159.87x faster than InlaySQL (no index: full scan)
```

## runner-joins-repeat.txt

```
date:   2026-11-16T12:28:26Z
commit: c96db6f
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1019-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T122655Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T122725Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T122756Z.txt

metrics: 74; disagreeing by 10% or more across runs: 17

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   52.0%         p99       15.77µs        8.24µs       16.44µs  SQLite (WAL, sync=NORMAL) (index)
   49.9%         p99        9.03µs        5.10µs        9.61µs  SQLite (WAL, sync=NORMAL) (index)
   46.3%         p99       28.57µs       24.44µs       37.66µs  InlaySQL
   34.7%         p95       18.50µs       17.64µs       24.06µs  InlaySQL
   24.6%        cold       19.46µs       17.46µs       22.24µs  SQLite (journal, sync=FULL, fullfsync) (index)
   22.3%         p99       20.91µs       19.85µs       24.52µs  InlaySQL
   21.5%         max       19.46µs       18.05µs       22.24µs  SQLite (journal, sync=FULL, fullfsync) (index)
   20.8%         max       12.53µs        9.99µs       12.59µs  SQLite (WAL, sync=NORMAL) (index)
   20.4%        cold       41.29µs       40.94µs       49.36µs  InlaySQL
   20.4%         max       41.29µs       40.94µs       49.36µs  InlaySQL
   13.0%         max       28.33µs       27.06µs       30.75µs  SQLite (journal, sync=FULL, fullfsync) (index)
   13.0%        cold       28.33µs       27.06µs       30.75µs  SQLite (journal, sync=FULL, fullfsync) (index)
   10.8%         p99       13.93ms       13.72ms       15.23ms  InlaySQL
   10.3%         p50       11.51ms       11.43ms       12.61ms  InlaySQL
   10.2%        cold      123.01µs      113.28µs      125.80µs  InlaySQL
   10.2%         max      123.01µs      113.28µs      125.80µs  InlaySQL
   10.0%        cold        9.61µs        9.03µs        9.99µs  SQLite (WAL, sync=NORMAL) (index)

--- median of all runs, in the layout run.sh printed ---


=== joins: 20000 users, 160000 posts (8/user), 100 runs per query shape, LIMIT 10 ===
(PK inner: FROM posts JOIN users ON posts.user_id = users.id; secondary-index inner: FROM users JOIN posts ON posts.user_id = users.id — AHL-464's shape)

join, PK inner (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 83     51.44ms    11.51ms    13.08ms    13.93ms    51.44ms
SQLite (journal, sync=FULL, fullfsync) (index)           35     28.11ms    28.37ms    28.62ms    29.10ms    31.38ms
SQLite (WAL, sync=NORMAL) (index)                        35     28.17ms    28.44ms    28.66ms    29.68ms    29.91ms
InlaySQL is 2.19x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, PK inner, LIMIT 10 (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              99407    41.29µs     9.41µs    11.30µs    20.91µs    41.29µs
SQLite (journal, sync=FULL, fullfsync) (index)       102416    19.46µs     9.48µs     9.66µs    17.46µs    19.46µs
SQLite (WAL, sync=NORMAL) (index)                    221897     9.61µs     4.32µs     4.46µs     9.03µs     12.53µs
InlaySQL is 1.04x slower than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 73     82.90ms    12.79ms    14.44ms    15.34ms    82.90ms
SQLite (journal, sync=FULL, fullfsync) (index)           12     81.78ms    81.80ms    83.46ms    84.26ms    84.33ms
SQLite (WAL, sync=NORMAL) (index)                        12     81.83ms    82.20ms    82.52ms    83.02ms    84.89ms
InlaySQL is 5.69x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner, LIMIT 10 (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              63953   123.01µs    13.78µs    18.50µs    28.57µs   123.01µs
SQLite (journal, sync=FULL, fullfsync) (index)        77871    28.33µs    12.53µs    12.84µs    21.96µs    28.33µs
SQLite (WAL, sync=NORMAL) (index)                    132342    16.11µs     7.33µs     7.53µs    15.77µs    16.43µs
InlaySQL is 1.25x slower than SQLite (journal, sync=FULL, fullfsync) (index)
```

## runner-concurrency-repeat.txt

```
date:   2026-11-16T12:28:35Z
commit: c96db6f
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1019-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T122827Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T122829Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261116T122832Z.txt

metrics: 252; disagreeing by 10% or more across runs: 57

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  165.1%         max        3.18ms        2.85ms        8.10ms  SQLite (journal, sync=FULL, fullfsync)
  115.6%         p99        1.73ms        1.05ms        3.05ms  SQLite (journal, sync=FULL, fullfsync)
   51.0%      lock.)           5.1             5           7.6  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   50.9%         max        9.51ms        8.72ms       13.56ms  InlaySQL (parallel WAL regions)
   45.7%         max        5.36ms        2.91ms        5.36ms  SQLite (journal, sync=FULL, fullfsync)
   39.1%      lock.)          0.17          0.12          0.19  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   36.5%      lock.)          0.05          0.05          0.07  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   36.3%         p99        3.00ms        2.88ms        3.97ms  InlaySQL (parallel WAL regions)
   31.4%      lock.)           0.1          0.08          0.11  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   28.6%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   28.6%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   28.2%      lock.)          0.08          0.08           0.1  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   25.0%      lock.)             0             0          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   25.0%      lock.)         0.40%         0.40%         0.50%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   23.7%      lock.)          0.24          0.21          0.27  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   22.4%         p99        5.66ms        5.00ms        6.27ms  InlaySQL (parallel WAL regions)
   21.1%      lock.)          0.19          0.18          0.22  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   21.1%         p99        1.42ms        1.21ms        1.51ms  SQLite (journal, sync=FULL, fullfsync)
   21.1%         p95      890.15µs      872.22µs     1060.00µs  SQLite (journal, sync=FULL, fullfsync)
   21.1%         p95      391.67µs      357.28µs      439.80µs  InlaySQL (parallel WAL regions)
   20.7%      lock.)         5.80%         4.70%         5.90%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   20.6%         max        5.30ms        4.42ms        5.51ms  SQLite (journal, sync=FULL, fullfsync)
   20.0%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   19.8%      lock.)        10.10%         9.60%        11.60%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   19.7%      lock.)        13.20%        10.70%        13.30%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)

--- median of all runs, in the layout run.sh printed ---


=== concurrent writers: 200 transactions per writer, one row each, OS threads; levels [1, 2, 4, 8] ===
(InlaySQL writers flush separate WAL regions in parallel. SQLite's writers
still serialize at its file lock.)
  barriers: 1 writers, 200 normal flushes over 200 commits (    1 syncs/commit,    1 commits/sync)
  barrier cycle: 1 writers, 3922.1 barriers/s — fsync  0.16 ms, interval  0.26 ms, idle   0.1 ms (38.70% of the wall clock has no flush in flight); coordinator gather     0 post     0 gap  0.15 ms/barrier
  buckets: 1 writers, busy 50.9 ms over 200 commits — gate_wait 0.00%, gate_hold 27.50%, follower_wait 0.00%, gather_spin 0.00%, fsync 62.10%, post 0.30%, pre-gate residual 10.10% (202 gate waits, 0 racing holds)
  gate hold: 1 writers, 202 holds,  0.07 ms mean —              read  0.01 (748 calls), state     0 (0), wal     0 (200, 4.5 KiB),              data  0.01 (200, 15.7 KiB), of which extend  0.01 (2 extensions);              device  0.03 ms (38.40%), residual  0.04 ms (61.60%), 0 commit-point misses
  barriers: 2 writers, 225 normal flushes over 400 commits ( 0.56 syncs/commit, 1.78 commits/sync)
  barrier cycle: 2 writers, 2171.6 barriers/s — fsync  0.24 ms, interval  0.46 ms, idle  0.19 ms (46.40% of the wall clock has no flush in flight); coordinator gather   0.1 post     0 gap  0.17 ms/barrier
  buckets: 2 writers, busy 191.7 ms over 400 commits — gate_wait 5.80%, gate_hold 17.20%, follower_wait 25.80%, gather_spin 11.10%, fsync 27.40%, post 0.40%, pre-gate residual 13.20% (402 gate waits, 204 racing holds)
  gate hold: 2 writers, 402 holds,  0.08 ms mean —              read  0.01 (941 calls), state     0 (0), wal     0 (400, 5.1 KiB),              data  0.01 (400, 17.9 KiB), of which extend  0.01 (3 extensions);              device  0.03 ms (33.40%), residual  0.05 ms (66.60%), 1 commit-point misses
  barriers: 4 writers, 212 normal flushes over 800 commits ( 0.27 syncs/commit, 3.79 commits/sync)
  barrier cycle: 4 writers, 1185.6 barriers/s — fsync  0.32 ms, interval  0.84 ms, idle  0.52 ms (62.00% of the wall clock has no flush in flight); coordinator gather  0.35 post  0.01 gap  0.16 ms/barrier
  buckets: 4 writers, busy 696.7 ms over 800 commits — gate_wait 17.00%, gate_hold 12.20%, follower_wait 40.60%, gather_spin 10.40%, fsync 9.70%, post 0.30%, pre-gate residual 8.40% (803 gate waits, 598 racing holds)
  gate hold: 4 writers, 803 holds,  0.11 ms mean —              read  0.01 (2864 calls), state     0 (4), wal  0.01 (804, 10.5 KiB),              data  0.01 (800,   19 KiB), of which extend  0.01 (4 extensions);              device  0.03 ms (31.00%), residual  0.07 ms (69.00%), 3 commit-point misses
  barriers: 8 writers, 208 normal flushes over 1600 commits ( 0.13 syncs/commit, 7.71 commits/sync)
  barrier cycle: 8 writers, 681.9 barriers/s — fsync  0.41 ms, interval  1.47 ms, idle  1.05 ms (71.50% of the wall clock has no flush in flight); coordinator gather  0.83 post  0.03 gap  0.23 ms/barrier
  buckets: 8 writers, busy 2427.9 ms over 1600 commits — gate_wait 26.40%, gate_hold 7.60%, follower_wait 49.60%, gather_spin 7.10%, fsync 3.70%, post 0.20%, pre-gate residual 5.90% (1603 gate waits, 1399 racing holds)
  gate hold: 8 writers, 1603 holds,  0.12 ms mean —              read  0.01 (6463 calls), state     0 (8), wal  0.01 (1608, 11.4 KiB),              data  0.01 (1600, 19.7 KiB), of which extend  0.01 (6 extensions);              device  0.03 ms (27.60%), residual  0.08 ms (72.40%), 3 commit-point misses

engine                                    writers    commits/s    committed  conflicts        p50        p95        p99        max
InlaySQL (parallel WAL regions)                 1         3922          200       0.00%   216.21µs   391.67µs   851.72µs     1.79ms
InlaySQL (parallel WAL regions)                 2         4156          400       0.00%   454.53µs   627.63µs     1.66ms     3.23ms
InlaySQL (parallel WAL regions)                 4         4555          800       0.00%   790.88µs     1.39ms     3.00ms     5.74ms
InlaySQL (parallel WAL regions)                 8         5220         1600       0.00%     1.36ms     2.51ms     5.66ms     9.51ms
SQLite (journal, sync=FULL, fullfsync)          1         1463          200       0.00%   653.53µs   817.08µs   1020.00µs     2.28ms
SQLite (journal, sync=FULL, fullfsync)          2         1409          400       0.00%   666.80µs   878.26µs     1.42ms     5.30ms
SQLite (journal, sync=FULL, fullfsync)          4         1378          800       0.00%   659.32µs   890.15µs     1.73ms     3.18ms
SQLite (journal, sync=FULL, fullfsync)          8         1424         1600       0.00%   665.78µs   862.04µs     1.36ms     5.36ms

InlaySQL at 8 writers does 1.34x the work of 1 writer, aborting 0.00% of transactions.
```

## runner-compare.txt

```
date:   2026-11-16T12:08:54Z
commit: c96db6f
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1019-azure x86_64
docker: 29.4.2
load:   override/unknown logical CPUs at start (max per CPU: off)


=== retrieval: 5000 docs, dim 128, 100 queries, top-10, seed 42 ===

                                       --- vector search ---     |    --- hybrid (vector + text) ---   
engine                              recall@k       p50       p95 |   agree       p50       p95    build
-------------------------------------------------------------------------------------------------------
InlaySQL (HNSW + BM25)                 1.000  178.00us  294.00us |   0.988  301.00us  369.00us     5.2s
DuckDB (exhaustive + fts BM25)         1.000   11.49ms   14.42ms |   0.966   28.51ms   33.70ms    50.0s
DuckDB (vss HNSW + fts BM25)           0.992   10.00ms   10.21ms |   0.960   27.42ms   33.41ms    50.6s
Meilisearch (arroy ANN + built-in ranking, RRF fused by this driver)     0.998    3.45ms    5.21ms |   0.418   10.59ms   12.34ms     3.9s
pgvector (HNSW + ts_rank)              0.987  378.00us  524.00us |   0.456   34.55ms   51.58ms     1.3s
pgvector (exhaustive + ts_rank)        0.999    1.08ms    1.20ms |   0.465   35.11ms   52.83ms     0.4s

recall@k is measured against exhaustive cosine similarity — an objective answer.
`agree` is overlap with InlaySQL's reference fusion (exact vector + exact BM25).
It is an agreement measure, not a quality score: an engine that ranks text with a
different function scores lower without being worse. Read the latencies as the result.

The hybrid columns are not measuring the same amount of work. InlaySQL fuses inside
one SQL statement; the baselines have no fusion operator, so their driver runs two
queries and combines the ranks in Python. That is what using them for hybrid search
costs today, which is the comparison worth making — but it is not one query against
one query.

  InlaySQL (HNSW + BM25): one process, no server; embeddings are hashed bag-of-words, so text and vector agree and hybrid means something — easier for ANN than the random vectors in the `vectors` suite
  DuckDB (exhaustive + fts BM25): in-process, no server; exhaustive scan, so any recall shortfall is tie-breaking, not approximation; plan: sequential scan
  DuckDB (vss HNSW + fts BM25): in-process; approximate index, like-for-like against InlaySQL's HNSW; plan: HNSW index scan
  Meilisearch (arroy ANN + built-in ranking, RRF fused by this driver): client/server: latency includes a round trip; single ANN configuration, no exhaustive-scan option in the search API; text ranked by Meilisearch's own rule chain, not BM25; hybrid fusion is this driver's own RRF (common.rrf), not Meilisearch's built-in semanticRatio blend, so every engine in this comparison is fused the same way
  pgvector (HNSW + ts_rank): client/server: latency includes a round trip; approximate index, like-for-like vs ours; plan: HNSW index scan
  pgvector (exhaustive + ts_rank): client/server: latency includes a round trip; exhaustive, so a recall shortfall is tie-breaking; text ranked by ts_rank_cd, not BM25; plan: sequential scan


=== OLTP: 20000 rows, 200000 lookups by primary key, seed 42 ===

                                                                 --- write (durable, one row/commit) --- |      --- read (point lookup) ---      
engine                                                           write ops/s      p50      p95      p99 |  read ops/s      p50      p95      p99
------------------------------------------------------------------------------------------------------------------------------------------------
InlaySQL                                                              1567.4  501.00us  634.00us    1.26ms |   1046941.1    1.00us    1.00us    1.00us
InlaySQL (containerised, same volume class as MySQL/PostgreSQL)       1523.7  511.00us  717.00us    1.49ms |   1061378.2    1.00us    1.00us    1.00us
MySQL 8 (innodb_flush_log_at_trx_commit=1, binlog disabled)           2974.9  310.00us  459.00us  748.00us |      8166.1  112.00us  166.00us  233.00us
                                                                   commits-per-fsync: 20003/21867 = 0.91
PostgreSQL 17 (fsync=on, synchronous_commit=on)                       4794.6  199.00us  266.00us  374.00us |     17704.5   50.00us   78.00us  103.00us
                                                                   commits-per-fsync: 20005/20001 = 1.00

Every row here is configured for real durability — fsync on every commit — matched
as closely as each engine allows. See bench/README.md for the exact settings and the
cases that could not be made genuinely comparable.

MySQL and PostgreSQL are servers reached over the compose network: every number here
includes a client/server round trip that InlaySQL, a library in the caller's own
process, does not pay. That asymmetry biases every server row toward looking slower
than it would be over a faster transport than a Docker bridge.

InlaySQL is measured twice. The first row runs on the host and fsyncs to the real
disk — F_FULLFSYNC on macOS, a genuine barrier — exactly like the points suite. The
second, containerised row runs inside this same compose network, off the same Linux
build docker/test.sh produces, with its database file on a named Docker volume of the
same class postgres-oltp-data and mysql-oltp-data are, so its fsync crosses whatever
boundary theirs does. That is what makes the *containerised* row comparable to the
MySQL/PostgreSQL rows, and the gap between the two InlaySQL rows is a direct
measurement, on this machine, of what that virtualised fsync costs.

What this does and does not prove: comparable is not the same as hardware-durable —
on Docker Desktop for macOS/Windows none of the three server rows' commits are proven
durable to the platter, only to whatever the virtualised disk promises, and every
engine here now pays that same promise rather than two of the three paying it and one
not. What does not disappear: InlaySQL stays in-process even in its own container, so
it still does not pay the socket round trip MySQL and PostgreSQL do — read the
containerised row as the fsync asymmetry removed, not the transport asymmetry, which
is structural. See bench/README.md for the full accounting.

  InlaySQL: in-process, no server, so this number pays no client/server round trip the MySQL/ PostgreSQL rows do; one durable commit per statement (no batching), matched to MySQL's innodb_flush_log_at_trx_commit=1 and PostgreSQL's fsync=on / synchronous_commit=on rows here; measured on the host filesystem, so its fsync is whatever barrier the host honours — see bench/README.md for the full durability rationale, the containerised row below it, and the asymmetries that remain
  InlaySQL (containerised, same volume class as MySQL/PostgreSQL): runs inside the same compose network and off the same docker/Dockerfile image as MySQL and PostgreSQL, and its database file lives on a named Docker volume like theirs rather than a host bind mount, so its fsync crosses the same virtualised-disk boundary theirs does; still in-process, so it pays no client/server round trip — that asymmetry is structural and remains. Compare against the host InlaySQL row to see what the virtualised fsync itself costs on this machine — see bench/README.md
  MySQL 8 (innodb_flush_log_at_trx_commit=1, binlog disabled): client/server over the compose network: every number here includes a round trip InlaySQL does not pay; autocommit, so every statement is its own durable transaction, matched to InlaySQL's non-batched write and to the points suite's SQLite journal/sync=FULL/fullfsync row — see bench/README.md. commit_stats is the delta of Handler_commit/Innodb_os_log_fsyncs bracketing the write phase; at one connection expect ~1.0 (nothing to batch with) — see SCOREBOARD.md §6
  PostgreSQL 17 (fsync=on, synchronous_commit=on): client/server over the compose network: every number here includes a round trip InlaySQL does not pay; autocommit, so every statement is its own durable transaction, matched to InlaySQL's non-batched write and to the points suite's SQLite journal/sync=FULL/fullfsync row — see bench/README.md. commit_stats is the delta of pg_stat_database.xact_commit/pg_stat_wal.wal_sync bracketing the write phase; at one connection expect ~1.0 (nothing to batch with) — see SCOREBOARD.md §6


=== server-to-server: 20000 rows, 200000 lookups by primary key, seed 42 — mysql.connector on both sides ===

                                                                                    --- write (durable, one row/commit) ---         |      --- read (point lookup) ---      
engine                                                                         conn write ops/s      p50      p95      p99 retries |  read ops/s      p50      p95      p99
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    1      1261.7  648.00us  901.00us    1.52ms       0 |      5199.1   99.00us  129.00us  143.00us
                                                                                      commits-per-fsync: 2000/2000 = 1.00
                                                                                      commits-per-fsync (checkpoint-inclusive): 2013/2013 = 1.00
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    4      1931.6    1.26ms    1.84ms    9.93ms       0 |      5438.3  110.00us  259.00us  321.00us
                                                                                      commits-per-fsync: 2008/663 = 3.03
                                                                                      commits-per-fsync (checkpoint-inclusive): 2015/670 = 3.01
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                   16      1426.8    3.50ms   17.80ms   45.69ms       0 |      1468.7  289.00us    1.47ms    3.37ms
                                                                                      commits-per-fsync: 2014/181 = 11.13
                                                                                      commits-per-fsync (checkpoint-inclusive): 2022/189 = 10.70
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     1      2396.3  306.00us  417.00us  798.00us       0 |      4755.9  104.00us  146.00us  175.00us
                                                                                      commits-per-fsync: 2003/2168 = 0.92
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     4      4893.8  473.00us  819.00us    1.17ms       0 |      4881.5  138.00us  325.00us    1.04ms
                                                                                      commits-per-fsync: 2003/1220 = 1.64
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)    16      2310.9  988.00us    2.81ms    4.65ms       0 |      1470.0  119.00us  941.00us    2.92ms
                                                                                      commits-per-fsync: 2003/917 = 2.18

This is the row bench/README.md calls the missing apples-to-apples number: InlaySQL
here is never a library call, it is `inlaysql serve --mysql`, reached over the compose
network by the same mysql.connector client code path that reaches MySQL above — every
number in this table, on every row, pays an identical socket round trip.

What still is not comparable, even here. inlaysql-server is thread-per-connection, one
OS thread and one Database handle per connection with no thread pool; MySQL schedules
connections onto a bounded worker pool — a structural difference in what adding a
connection costs each engine, not a tuning gap, so read a widening gap at the higher
concurrency level that way rather than as a regression. Both sides share one user and
one password as configured here, and on both sides that is this benchmark's own setup:
InlaySQL has accounts, GRANT/REVOKE and per-table privileges in the database file, and
neither engine's grant system is exercised here. Neither side negotiates TLS either,
though both could — InlaySQL's server runs with --plaintext-network on the compose
bridge, because a TLS handshake measured against MySQL's plaintext socket would be
measuring the wrong thing. PostgreSQL has no row here on purpose — InlaySQL has no
PostgreSQL-wire server to put on the other end of one. See bench/README.md.

`retries` counts a write this engine rolled back and retried on its own
first-committer-wins conflict response (MySQL error 1213) rather than one that failed;
disjoint id ranges per connection should keep this at zero, and a nonzero count is
reported rather than folded into the ops/s figure.

  InlaySQL (server, its own MySQL wire — inlaysql serve --mysql): client/server over the compose network, mysql.connector on both sides of this table — the same client library and code path drives MySQL and InlaySQL here, so this is the one OLTP row where every engine pays an identical socket round trip; each connection is a spawned process in this driver, with its own prepared statement and autocommit session, one durable commit per row; concurrency levels are disjoint contiguous id/key ranges per connection, not a shared queue. See bench/README.md's Server-to-server section for the concurrency-model difference that remains even so, for the credential and TLS choices this harness makes on both sides, and for why PostgreSQL has no row in this table. Where present, commit_stats is the delta of each engine's own commit/fsync counters bracketing that level's write phase — the commits-per-fsync instrument, SCOREBOARD.md §6: a ratio rising with concurrency says group commit is amortising fsyncs across writers, not just that throughput moved. For MySQL: Handler_commit/Innodb_os_log_fsyncs (Handler_commit, not Com_commit, which never moves under autocommit-implicit writes — see mysql_driver.py). For inlaysql-server (live as of 2026-08-31, closing this section's former instrument gap): commits/fsyncs/commits_per_fsync are Inlaysql_normal_commit_tickets/Inlaysql_normal_commit_flushes (excludes checkpoint-triggered flushes, the like-for-like pair against MySQL's); commits_all/fsyncs_all/commits_per_fsync_all are the checkpoint-inclusive Inlaysql_commit_tickets/Inlaysql_commit_flushes, reported alongside in case the two diverge materially — see global_status's docstring and SCOREBOARD.md.
  MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled): client/server over the compose network, mysql.connector on both sides of this table — the same client library and code path drives MySQL and InlaySQL here, so this is the one OLTP row where every engine pays an identical socket round trip; each connection is a spawned process in this driver, with its own prepared statement and autocommit session, one durable commit per row; concurrency levels are disjoint contiguous id/key ranges per connection, not a shared queue. See bench/README.md's Server-to-server section for the concurrency-model difference that remains even so, for the credential and TLS choices this harness makes on both sides, and for why PostgreSQL has no row in this table. Where present, commit_stats is the delta of each engine's own commit/fsync counters bracketing that level's write phase — the commits-per-fsync instrument, SCOREBOARD.md §6: a ratio rising with concurrency says group commit is amortising fsyncs across writers, not just that throughput moved. For MySQL: Handler_commit/Innodb_os_log_fsyncs (Handler_commit, not Com_commit, which never moves under autocommit-implicit writes — see mysql_driver.py). For inlaysql-server (live as of 2026-08-31, closing this section's former instrument gap): commits/fsyncs/commits_per_fsync are Inlaysql_normal_commit_tickets/Inlaysql_normal_commit_flushes (excludes checkpoint-triggered flushes, the like-for-like pair against MySQL's); commits_all/fsyncs_all/commits_per_fsync_all are the checkpoint-inclusive Inlaysql_commit_tickets/Inlaysql_commit_flushes, reported alongside in case the two diverge materially — see global_status's docstring and SCOREBOARD.md.

```

