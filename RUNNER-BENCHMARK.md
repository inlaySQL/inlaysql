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

- generated: 2026-12-07T14:38:13Z
- commit: 4b7dd2b
- workflow: .github/workflows/benchmark.yml (schedule + manual)

## runner-points-repeat.txt

```
date:   2026-12-07T14:11:44Z
commit: 4b7dd2b
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T140902Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T141055Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T141120Z.txt

metrics: 46; disagreeing by 10% or more across runs: 14

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   95.0%         max       29.71µs       17.74µs       45.95µs  InlaySQL
   79.7%         max       85.70µs       25.23µs       93.50µs  SQLite (WAL, sync=NORMAL)
   39.1%         max        4.53ms        3.48ms        5.25ms  SQLite (WAL, sync=NORMAL)
   29.7%         max       12.58ms        9.27ms       13.00ms  InlaySQL
   29.7%         max       12.58ms        9.27ms       13.00ms  InlaySQL
   21.6%         p95        3.98µs        3.42µs        4.28µs  InlaySQL (batched)
   19.0%         p99        6.49µs        5.29µs        6.52µs  InlaySQL (batched)
   18.9%         max       12.80ms       12.32ms       14.74ms  SQLite (journal, sync=FULL, fullfsync)
   18.9%         max       12.80ms       12.32ms       14.74ms  SQLite (journal, sync=FULL, fullfsync)
   18.4%         p99        3.21µs        2.86µs        3.45µs  SQLite (WAL, sync=NORMAL)
   17.0%         max       97.05µs       92.76µs      109.25µs  SQLite (journal, sync=FULL, fullfsync)
   15.3%         max       10.91ms       10.80ms       12.47ms  InlaySQL (batched)
   11.2%         p99        1.52ms        1.40ms        1.57ms  SQLite (journal, sync=FULL, fullfsync)
   11.2%         p99        1.52ms        1.40ms        1.57ms  SQLite (journal, sync=FULL, fullfsync)

--- median of all runs, in the layout run.sh printed ---


=== point workload: 20000 rows, 200000 lookups by primary key ===
(prepared statements on both sides; parse and plan happen once, outside the loop)

point write (one durable commit each)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                         3221   234.14µs   480.49µs     1.26ms    12.58ms
SQLite (journal, sync=FULL, fullfsync)           1314   706.88µs   977.09µs     1.52ms    12.80ms
SQLite (WAL, sync=NORMAL)                       79680     9.09µs    11.09µs    19.88µs     4.53ms
InlaySQL is 2.43x faster than SQLite (journal, sync=FULL, fullfsync)

batched write (many rows per commit)
engine                                          ops/s        p50        p95        p99        max
InlaySQL (batched)                             192294     2.98µs     3.98µs     6.49µs    10.91ms
InlaySQL                                         3221   234.14µs   480.49µs     1.26ms    12.58ms
SQLite (journal, sync=FULL, fullfsync)           1314   706.88µs   977.09µs     1.52ms    12.80ms
InlaySQL (batched) is 58.96x faster than InlaySQL

point read (by primary key)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                      1336351   692.00ns   791.00ns   842.00ns    29.71µs
SQLite (journal, sync=FULL, fullfsync)         127716     7.69µs     7.82µs    10.43µs    97.05µs
SQLite (WAL, sync=NORMAL)                      373204     2.60µs     2.68µs     3.21µs    85.70µs
InlaySQL is 10.65x faster than SQLite (journal, sync=FULL, fullfsync)
```

## runner-indexed-repeat.txt

```
date:   2026-12-07T14:36:18Z
commit: 4b7dd2b
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T141144Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T141950Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T142804Z.txt

metrics: 42; disagreeing by 10% or more across runs: 16

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  103.4%         p95       21.20µs       17.27µs       39.19µs  InlaySQL (B-tree index)
   83.8%         max       49.63µs       30.03µs       71.60µs  SQLite (WAL, sync=NORMAL) (index)
   75.6%         p99       30.51µs       24.49µs       47.56µs  InlaySQL (B-tree index)
   67.6%         max       31.57µs       27.95µs       49.29µs  InlaySQL (B-tree index)
   64.8%         max       66.16µs       45.74µs       88.62µs  InlaySQL (B-tree index)
   62.3%         max        2.84ms        2.69ms        4.46ms  InlaySQL (no index: full scan)
   43.9%         max       60.92µs       46.19µs       72.91µs  SQLite (journal, sync=FULL, fullfsync) (index)
   39.3%         p99       17.09µs       16.64µs       23.35µs  SQLite (WAL, sync=NORMAL) (index)
   29.1%         p95       20.63µs       20.58µs       26.58µs  SQLite (journal, sync=FULL, fullfsync) (index)
   29.0%       ops/s       133.88x       127.24x       166.07x  InlaySQL (B-tree index) is faster than InlaySQL (no index: full scan)
   27.3%       ops/s         51140         47132         61068  InlaySQL (B-tree index)
   20.1%         p50       16.48µs       15.83µs       19.14µs  InlaySQL (B-tree index)
   18.7%         p99        2.78ms        2.69ms        3.21ms  InlaySQL (no index: full scan)
   18.4%         p99       28.20µs       25.90µs       31.08µs  SQLite (journal, sync=FULL, fullfsync) (index)
   17.6%         max       28.58µs       27.25µs       32.28µs  SQLite (journal, sync=FULL, fullfsync) (index)
   16.7%         max       24.40µs       21.88µs       25.96µs  SQLite (WAL, sync=NORMAL) (index)

--- median of all runs, in the layout run.sh printed ---


=== indexed lookup: 20000 rows, 200000 point lookups + 100 range queries (range size 50) by a non-key column ===
(the unindexed row is the same engine on the same rows with no index to use: a full scan, so its cost grows with --rows)

indexed point lookup (WHERE email = ?)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                              236500     4.13µs     4.46µs     7.15µs    66.16µs
InlaySQL (no index: full scan)                          408     2.44ms     2.49ms     2.63ms     4.55ms
SQLite (journal, sync=FULL, fullfsync) (index)       108639     8.68µs    10.38µs    14.74µs    60.92µs
SQLite (WAL, sync=NORMAL) (index)                    247971     3.52µs     5.45µs     5.83µs    49.63µs
InlaySQL (B-tree index) is 579.63x faster than InlaySQL (no index: full scan)

indexed range lookup (WHERE email >= ? AND email < ?, RANGE_SIZE=50)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                               51140    16.48µs    21.20µs    30.51µs    31.57µs
InlaySQL (no index: full scan)                          370     2.69ms     2.73ms     2.78ms     2.84ms
SQLite (journal, sync=FULL, fullfsync) (index)        54758    17.74µs    20.63µs    28.20µs    28.58µs
SQLite (WAL, sync=NORMAL) (index)                     76518    12.67µs    15.21µs    17.09µs    24.40µs
InlaySQL (B-tree index) is 133.88x faster than InlaySQL (no index: full scan)
```

## runner-joins-repeat.txt

```
date:   2026-12-07T14:37:50Z
commit: 4b7dd2b
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T143618Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T143649Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T143719Z.txt

metrics: 74; disagreeing by 10% or more across runs: 24

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  142.0%         p99        4.90µs        4.86µs       11.82µs  SQLite (WAL, sync=NORMAL) (index)
   60.9%         p99       20.63µs       20.33µs       32.90µs  InlaySQL
   56.5%        cold       22.03µs       14.38µs       26.83µs  SQLite (journal, sync=FULL, fullfsync) (index)
   52.3%         p99       37.20µs       24.95µs       44.39µs  InlaySQL
   29.2%         max       11.26µs        8.92µs       12.21µs  SQLite (WAL, sync=NORMAL) (index)
   29.1%         max       22.35µs       20.47µs       26.97µs  SQLite (WAL, sync=NORMAL) (index)
   29.0%         max       32.13µs       25.55µs       34.88µs  SQLite (journal, sync=FULL, fullfsync) (index)
   29.0%        cold       32.13µs       25.55µs       34.88µs  SQLite (journal, sync=FULL, fullfsync) (index)
   25.8%        cold       11.26µs        8.92µs       11.82µs  SQLite (WAL, sync=NORMAL) (index)
   23.8%         p99       17.80µs       14.38µs       18.61µs  SQLite (journal, sync=FULL, fullfsync) (index)
   20.2%         max       23.74µs       22.03µs       26.83µs  SQLite (journal, sync=FULL, fullfsync) (index)
   18.3%        cold       20.47µs       18.61µs       22.35µs  SQLite (WAL, sync=NORMAL) (index)
   17.7%         p95       11.59µs       10.96µs       13.01µs  InlaySQL
   16.0%        cold       49.19µs       46.26µs       54.13µs  InlaySQL
   16.0%         max       49.19µs       46.26µs       54.13µs  InlaySQL
   15.5%         p50       13.78ms       11.90ms       14.04ms  InlaySQL
   14.7%     joins/s            68            66            76  InlaySQL
   14.4%         p99       17.25µs       16.13µs       18.62µs  SQLite (WAL, sync=NORMAL) (index)
   14.2%         p95       14.62ms       13.53ms       15.61ms  InlaySQL
   14.1%     joins/s            71            70            80  InlaySQL
   14.1%         p50       13.80ms       12.39ms       14.33ms  InlaySQL
   13.2%         p99       16.23ms       14.46ms       16.61ms  InlaySQL
   10.0%         max       87.85ms       83.04ms       91.86ms  InlaySQL
   10.0%        cold       87.85ms       83.04ms       91.86ms  InlaySQL

--- median of all runs, in the layout run.sh printed ---


=== joins: 20000 users, 160000 posts (8/user), 100 runs per query shape, LIMIT 10 ===
(PK inner: FROM posts JOIN users ON posts.user_id = users.id; secondary-index inner: FROM users JOIN posts ON posts.user_id = users.id — AHL-464's shape)

join, PK inner (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 71     51.06ms    13.78ms    14.79ms    15.36ms    51.06ms
SQLite (journal, sync=FULL, fullfsync) (index)           35     28.53ms    28.78ms    29.44ms    30.40ms    31.36ms
SQLite (WAL, sync=NORMAL) (index)                        35     28.41ms    28.63ms    28.83ms    31.44ms    31.53ms
InlaySQL is 2.32x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, PK inner, LIMIT 10 (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              97650    49.19µs     9.39µs    11.59µs    20.63µs    49.19µs
SQLite (journal, sync=FULL, fullfsync) (index)       102474    22.03µs     9.47µs     9.70µs    17.80µs    23.74µs
SQLite (WAL, sync=NORMAL) (index)                    224527    11.26µs     4.31µs     4.45µs     4.90µs     11.26µs
InlaySQL is 1.03x slower than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 68     87.85ms    13.80ms    14.62ms    16.23ms    87.85ms
SQLite (journal, sync=FULL, fullfsync) (index)           12     81.02ms    80.36ms    82.32ms    83.32ms    86.12ms
SQLite (WAL, sync=NORMAL) (index)                        12     80.11ms    80.39ms    82.36ms    83.12ms    83.77ms
InlaySQL is 6.06x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner, LIMIT 10 (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              63849   133.97µs    13.56µs    17.07µs    37.20µs   133.97µs
SQLite (journal, sync=FULL, fullfsync) (index)        78366    32.13µs    12.40µs    12.67µs    21.92µs    32.13µs
SQLite (WAL, sync=NORMAL) (index)                    133273    20.47µs     7.21µs     7.40µs    17.25µs    22.35µs
InlaySQL is 1.21x slower than SQLite (journal, sync=FULL, fullfsync) (index)
```

## runner-concurrency-repeat.txt

```
date:   2026-12-07T14:38:00Z
commit: 4b7dd2b
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T143750Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T143753Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261207T143756Z.txt

metrics: 252; disagreeing by 10% or more across runs: 45

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  190.6%         max        5.55ms        3.32ms       13.90ms  SQLite (journal, sync=FULL, fullfsync)
  137.9%         max        6.30ms        3.89ms       12.58ms  InlaySQL (parallel WAL regions)
  105.8%         max        1.89ms        1.87ms        3.87ms  InlaySQL (parallel WAL regions)
   67.0%         max        7.39ms        5.58ms       10.53ms  InlaySQL (parallel WAL regions)
   52.0%      lock.)             5             5           7.6  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   50.0%      lock.)          0.15          0.12           0.2  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   50.0%      lock.)         0.20%         0.20%         0.30%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   46.0%         p99        2.26ms        1.23ms        2.27ms  InlaySQL (parallel WAL regions)
   45.0%         p99        1.91ms        1.40ms        2.26ms  SQLite (journal, sync=FULL, fullfsync)
   43.7%      lock.)           0.1          0.08          0.13  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   38.5%      lock.)          0.21          0.17          0.25  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   34.9%         max        4.64ms        3.63ms        5.25ms  SQLite (journal, sync=FULL, fullfsync)
   32.9%         p99      923.80µs      916.37µs     1220.00µs  InlaySQL (parallel WAL regions)
   32.4%         p99        4.84ms        4.07ms        5.64ms  InlaySQL (parallel WAL regions)
   32.0%         p95        1.22ms        1.12ms        1.51ms  InlaySQL (parallel WAL regions)
   31.4%         max       13.32ms       11.07ms       15.25ms  InlaySQL (parallel WAL regions)
   26.4%      lock.)        11.00%         8.90%        11.80%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   26.3%         p99        1.56ms        1.51ms        1.92ms  SQLite (journal, sync=FULL, fullfsync)
   25.0%      lock.)             0             0          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   21.7%      lock.)        45.20%        36.10%        45.90%  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   21.5%         p99        1.77ms        1.55ms        1.93ms  SQLite (journal, sync=FULL, fullfsync)
   21.3%      lock.)         8.90%         8.40%        10.30%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   19.9%         p99        1.66ms        1.52ms        1.85ms  SQLite (journal, sync=FULL, fullfsync)
   19.5%      lock.)        11.80%        10.40%        12.70%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   17.9%         p95        1.11ms        0.95ms        1.15ms  SQLite (journal, sync=FULL, fullfsync)

--- median of all runs, in the layout run.sh printed ---


=== concurrent writers: 200 transactions per writer, one row each, OS threads; levels [1, 2, 4, 8] ===
(InlaySQL writers flush separate WAL regions in parallel. SQLite's writers
still serialize at its file lock.)
  barriers: 1 writers, 200 normal flushes over 200 commits (    1 syncs/commit,    1 commits/sync)
  barrier cycle: 1 writers, 3699.6 barriers/s — fsync  0.17 ms, interval  0.27 ms, idle   0.1 ms (35.10% of the wall clock has no flush in flight); coordinator gather     0 post     0 gap  0.15 ms/barrier
  buckets: 1 writers, busy 53.9 ms over 200 commits — gate_wait 0.00%, gate_hold 25.70%, follower_wait 0.00%, gather_spin 0.00%, fsync 65.70%, post 0.20%, pre-gate residual 8.90% (202 gate waits, 0 racing holds)
  gate hold: 1 writers, 202 holds,  0.07 ms mean —              read  0.01 (748 calls), state     0 (0), wal     0 (200, 4.5 KiB),              data  0.01 (200, 15.7 KiB), of which extend  0.01 (2 extensions);              device  0.03 ms (38.30%), residual  0.04 ms (61.70%), 0 commit-point misses
  barriers: 2 writers, 224 normal flushes over 400 commits ( 0.56 syncs/commit, 1.79 commits/sync)
  barrier cycle: 2 writers, 2118.2 barriers/s — fsync  0.29 ms, interval  0.47 ms, idle  0.21 ms (45.20% of the wall clock has no flush in flight); coordinator gather   0.1 post     0 gap  0.15 ms/barrier
  buckets: 2 writers, busy 220.1 ms over 400 commits — gate_wait 4.60%, gate_hold 17.20%, follower_wait 26.30%, gather_spin 11.00%, fsync 28.00%, post 0.40%, pre-gate residual 11.80% (402 gate waits, 200 racing holds)
  gate hold: 2 writers, 402 holds,  0.09 ms mean —              read  0.01 (963 calls), state     0 (0), wal     0 (400,   5 KiB),              data  0.01 (400, 17.9 KiB), of which extend  0.01 (3 extensions);              device  0.03 ms (32.70%), residual  0.06 ms (67.30%), 1 commit-point misses
  barriers: 4 writers, 215 normal flushes over 800 commits ( 0.27 syncs/commit, 3.73 commits/sync)
  barrier cycle: 4 writers, 1168.6 barriers/s — fsync  0.37 ms, interval  0.86 ms, idle  0.49 ms (57.20% of the wall clock has no flush in flight); coordinator gather  0.32 post  0.01 gap  0.16 ms/barrier
  buckets: 4 writers, busy 733.6 ms over 800 commits — gate_wait 17.40%, gate_hold 11.70%, follower_wait 42.30%, gather_spin 9.50%, fsync 11.00%, post 0.30%, pre-gate residual 7.90% (803 gate waits, 605 racing holds)
  gate hold: 4 writers, 803 holds,  0.11 ms mean —              read  0.01 (2857 calls), state     0 (4), wal  0.01 (804, 10.5 KiB),              data  0.01 (800,   19 KiB), of which extend  0.01 (4 extensions);              device  0.03 ms (30.80%), residual  0.07 ms (69.20%), 3 commit-point misses
  barriers: 8 writers, 211 normal flushes over 1600 commits ( 0.13 syncs/commit, 7.62 commits/sync)
  barrier cycle: 8 writers, 664.7 barriers/s — fsync  0.47 ms, interval   1.5 ms, idle  1.03 ms (68.50% of the wall clock has no flush in flight); coordinator gather   0.8 post  0.03 gap  0.23 ms/barrier
  buckets: 8 writers, busy 2522.9 ms over 1600 commits — gate_wait 25.30%, gate_hold 7.20%, follower_wait 50.50%, gather_spin 6.70%, fsync 4.00%, post 0.20%, pre-gate residual 6.00% (1603 gate waits, 1398 racing holds)
  gate hold: 8 writers, 1603 holds,  0.12 ms mean —              read  0.01 (6478 calls), state     0 (8), wal  0.01 (1608, 11.3 KiB),              data  0.01 (1600, 19.7 KiB), of which extend  0.01 (6 extensions);              device  0.03 ms (28.10%), residual  0.08 ms (71.90%), 3 commit-point misses

engine                                    writers    commits/s    committed  conflicts        p50        p95        p99        max
InlaySQL (parallel WAL regions)                 1         3700          200       0.00%   220.23µs   416.87µs   923.80µs     1.89ms
InlaySQL (parallel WAL regions)                 2         3613          400       0.00%   479.94µs   704.22µs     2.26ms     6.30ms
InlaySQL (parallel WAL regions)                 4         4338          800       0.00%   823.75µs     1.22ms     4.84ms     7.39ms
InlaySQL (parallel WAL regions)                 8         5034         1600       0.00%     1.38ms     3.05ms     6.69ms    13.32ms
SQLite (journal, sync=FULL, fullfsync)          1         1329          200       0.00%   692.17µs   936.39µs     1.56ms     3.80ms
SQLite (journal, sync=FULL, fullfsync)          2         1283          400       0.00%   717.75µs     0.99ms     1.66ms     5.55ms
SQLite (journal, sync=FULL, fullfsync)          4         1233          800       0.00%   723.48µs     1.11ms     1.91ms    12.42ms
SQLite (journal, sync=FULL, fullfsync)          8         1279         1600       0.00%   727.95µs     1.01ms     1.77ms     4.64ms

InlaySQL at 8 writers does 1.36x the work of 1 writer, aborting 0.00% of transactions.
```

## runner-compare.txt

```
date:   2026-12-07T14:18:06Z
commit: 4b7dd2b
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64
docker: 29.4.2
load:   override/unknown logical CPUs at start (max per CPU: off)


=== retrieval: 5000 docs, dim 128, 100 queries, top-10, seed 42 ===

                                       --- vector search ---     |    --- hybrid (vector + text) ---   
engine                              recall@k       p50       p95 |   agree       p50       p95    build
-------------------------------------------------------------------------------------------------------
InlaySQL (HNSW + BM25)                 1.000  188.00us  283.00us |   0.988  310.00us  388.00us     3.2s
DuckDB (exhaustive + fts BM25)         1.000   12.92ms   13.92ms |   0.965   30.66ms   39.02ms    56.1s
DuckDB (vss HNSW + fts BM25)           0.992   11.21ms   15.92ms |   0.959   29.17ms   33.18ms    57.7s
Meilisearch (arroy ANN + built-in ranking, RRF fused by this driver)     0.998    3.04ms    3.29ms |   0.418   10.19ms   13.68ms     3.8s
pgvector (HNSW + ts_rank)              0.987  446.00us  535.00us |   0.457   35.03ms   51.77ms     1.4s
pgvector (exhaustive + ts_rank)        0.999    1.25ms    1.50ms |   0.465   35.98ms   53.24ms     0.5s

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
InlaySQL                                                              4263.6  183.00us  362.00us  707.00us |   1013980.5    1.00us    1.00us    1.00us
InlaySQL (containerised, same volume class as MySQL/PostgreSQL)       4085.7  193.00us  371.00us  979.00us |   1004920.6    1.00us    1.00us    1.00us
MySQL 8 (innodb_flush_log_at_trx_commit=1, binlog disabled)           3650.3  261.00us  365.00us  575.00us |      6743.3  129.00us  205.00us  256.00us
                                                                   commits-per-fsync: 20003/20788 = 0.96
PostgreSQL 17 (fsync=on, synchronous_commit=on)                       6345.7  149.00us  216.00us  282.00us |     14227.5   63.00us   97.00us  123.00us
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
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    1      2449.6  325.00us  498.00us    1.22ms       0 |      4780.9  109.00us  165.00us  199.00us
                                                                                      commits-per-fsync: 2000/2000 = 1.00
                                                                                      commits-per-fsync (checkpoint-inclusive): 2012/2012 = 1.00
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    4      3001.2  896.00us    1.22ms    4.75ms       0 |      5061.8  171.00us  309.00us  382.00us
                                                                                      commits-per-fsync: 2008/590 = 3.40
                                                                                      commits-per-fsync (checkpoint-inclusive): 2016/598 = 3.37
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                   16      1742.4    3.04ms    7.93ms   13.63ms       0 |      1487.4  346.00us    1.32ms    3.66ms
                                                                                      commits-per-fsync: 2014/206 = 9.78
                                                                                      commits-per-fsync (checkpoint-inclusive): 2028/220 = 9.22
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     1      3041.7  250.00us  331.00us  554.00us       0 |      4235.1  118.00us  197.00us  256.00us
                                                                                      commits-per-fsync: 2003/2093 = 0.96
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     4      5181.3  375.00us  611.00us    1.02ms       0 |      4207.5  185.00us  218.00us  265.00us
                                                                                      commits-per-fsync: 2003/1322 = 1.52
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)    16      2294.9  766.00us    1.92ms    3.87ms       0 |      1281.2  264.00us    1.63ms    4.54ms
                                                                                      commits-per-fsync: 2003/1079 = 1.86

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

