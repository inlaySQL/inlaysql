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

- generated: 2026-11-23T14:06:37Z
- commit: 39ee539
- workflow: .github/workflows/benchmark.yml (schedule + manual)

## runner-points-repeat.txt

```
date:   2026-11-23T13:38:05Z
commit: 39ee539
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T133534Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T133725Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T133745Z.txt

metrics: 46; disagreeing by 10% or more across runs: 8

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
 1267.7%         max       67.31µs       64.43µs      917.75µs  SQLite (journal, sync=FULL, fullfsync)
  106.7%         max       35.38µs       18.93µs       56.69µs  InlaySQL
   60.6%         max        5.63ms        2.36ms        5.77ms  SQLite (journal, sync=FULL, fullfsync)
   60.6%         max        5.63ms        2.36ms        5.77ms  SQLite (journal, sync=FULL, fullfsync)
   52.7%         max       43.30µs       25.39µs       48.19µs  SQLite (WAL, sync=NORMAL)
   11.8%         p95      351.63µs      330.71µs      372.22µs  InlaySQL
   11.8%         p95      351.63µs      330.71µs      372.22µs  InlaySQL
   10.3%         max       12.97ms       12.31ms       13.65ms  InlaySQL (batched)

--- median of all runs, in the layout run.sh printed ---


=== point workload: 20000 rows, 200000 lookups by primary key ===
(prepared statements on both sides; parse and plan happen once, outside the loop)

point write (one durable commit each)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                         4027   198.40µs   351.63µs     1.05ms     5.69ms
SQLite (journal, sync=FULL, fullfsync)           1771   550.17µs   654.27µs   817.45µs     5.63ms
SQLite (WAL, sync=NORMAL)                       71856    10.94µs    12.90µs    21.84µs     2.63ms
InlaySQL is 2.23x faster than SQLite (journal, sync=FULL, fullfsync)

batched write (many rows per commit)
engine                                          ops/s        p50        p95        p99        max
InlaySQL (batched)                             175952     3.16µs     3.76µs     7.18µs    12.97ms
InlaySQL                                         4027   198.40µs   351.63µs     1.05ms     5.69ms
SQLite (journal, sync=FULL, fullfsync)           1771   550.17µs   654.27µs   817.45µs     5.63ms
InlaySQL (batched) is 42.40x faster than InlaySQL

point read (by primary key)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                      1340885   681.00ns   851.00ns     1.01µs    35.38µs
SQLite (journal, sync=FULL, fullfsync)         100815     9.72µs    10.20µs    14.84µs    67.31µs
SQLite (WAL, sync=NORMAL)                      337594     2.84µs     3.14µs     3.48µs    43.30µs
InlaySQL is 13.32x faster than SQLite (journal, sync=FULL, fullfsync)
```

## runner-indexed-repeat.txt

```
date:   2026-11-23T14:04:47Z
commit: 39ee539
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T133805Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T134656Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T135553Z.txt

metrics: 42; disagreeing by 10% or more across runs: 8

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   80.0%         max       23.96µs       21.78µs       40.94µs  SQLite (WAL, sync=NORMAL) (index)
   46.3%         max       77.42µs       61.31µs       97.18µs  SQLite (journal, sync=FULL, fullfsync) (index)
   38.2%         p95       16.84µs       16.38µs       22.82µs  SQLite (WAL, sync=NORMAL) (index)
   37.6%         p99       21.73µs       17.96µs       26.13µs  SQLite (WAL, sync=NORMAL) (index)
   34.4%         p50       13.24µs       13.21µs       17.77µs  SQLite (WAL, sync=NORMAL) (index)
   26.3%       ops/s         73498         54598         73942  SQLite (WAL, sync=NORMAL) (index)
   25.0%         max       52.12µs       44.94µs       57.96µs  InlaySQL (B-tree index)
   13.3%         max        5.49ms        5.47ms        6.20ms  InlaySQL (no index: full scan)

--- median of all runs, in the layout run.sh printed ---


=== indexed lookup: 20000 rows, 200000 point lookups + 100 range queries (range size 50) by a non-key column ===
(the unindexed row is the same engine on the same rows with no index to use: a full scan, so its cost grows with --rows)

indexed point lookup (WHERE email = ?)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                              212282     4.57µs     5.14µs     7.63µs    52.12µs
InlaySQL (no index: full scan)                          378     2.64ms     2.68ms     2.79ms     5.49ms
SQLite (journal, sync=FULL, fullfsync) (index)        87926    10.73µs    13.18µs    19.48µs    77.42µs
SQLite (WAL, sync=NORMAL) (index)                    213942     3.94µs     6.77µs     7.33µs    45.85µs
InlaySQL (B-tree index) is 558.82x faster than InlaySQL (no index: full scan)

indexed range lookup (WHERE email >= ? AND email < ?, RANGE_SIZE=50)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                               51824    19.00µs    21.25µs    28.69µs    30.84µs
InlaySQL (no index: full scan)                          349     2.86ms     2.91ms     2.94ms     2.94ms
SQLite (journal, sync=FULL, fullfsync) (index)        49288    19.71µs    23.14µs    29.41µs    30.62µs
SQLite (WAL, sync=NORMAL) (index)                     73498    13.24µs    16.84µs    21.73µs    23.96µs
InlaySQL (B-tree index) is 148.63x faster than InlaySQL (no index: full scan)
```

## runner-joins-repeat.txt

```
date:   2026-11-23T14:06:20Z
commit: 39ee539
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T140447Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T140518Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T140549Z.txt

metrics: 74; disagreeing by 10% or more across runs: 22

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  158.6%         p99        5.26µs        5.13µs       13.47µs  SQLite (WAL, sync=NORMAL) (index)
   56.9%         p99       13.94µs       12.76µs       20.69µs  InlaySQL
   44.6%         p95       14.72µs       14.68µs       21.25µs  SQLite (journal, sync=FULL, fullfsync) (index)
   38.2%         max       28.72µs       22.41µs       33.39µs  SQLite (journal, sync=FULL, fullfsync) (index)
   38.2%        cold       28.72µs       22.41µs       33.39µs  SQLite (journal, sync=FULL, fullfsync) (index)
   32.8%         p99       23.74µs       23.32µs       31.10µs  SQLite (journal, sync=FULL, fullfsync) (index)
   31.6%         p95        7.86µs        7.86µs       10.34µs  SQLite (WAL, sync=NORMAL) (index)
   28.0%         max       66.96µs       52.64µs       71.42µs  InlaySQL
   28.0%        cold       66.96µs       52.64µs       71.42µs  InlaySQL
   23.9%         p99       42.07µs       34.86µs       44.90µs  InlaySQL
   21.1%         max       35.48µs       32.80µs       40.28µs  SQLite (journal, sync=FULL, fullfsync) (index)
   21.1%        cold       35.48µs       32.80µs       40.28µs  SQLite (journal, sync=FULL, fullfsync) (index)
   16.7%        cold      148.68µs      127.01µs      151.78µs  InlaySQL
   16.7%         max      148.68µs      127.01µs      151.78µs  InlaySQL
   13.0%        cold       21.73µs       19.72µs       22.54µs  SQLite (WAL, sync=NORMAL) (index)
   13.0%         max       21.73µs       19.72µs       22.54µs  SQLite (WAL, sync=NORMAL) (index)
   11.7%         p95       14.59ms       14.07ms       15.78ms  InlaySQL
   11.1%     joins/s            72            69            77  InlaySQL
   11.0%         p99       16.40µs       16.09µs       17.89µs  SQLite (WAL, sync=NORMAL) (index)
   10.9%         max       85.42ms       85.16ms       94.47ms  SQLite (journal, sync=FULL, fullfsync) (index)
   10.8%         p95       15.27ms       14.20ms       15.85ms  InlaySQL
   10.1%         p50       13.34ms       12.49ms       13.84ms  InlaySQL

--- median of all runs, in the layout run.sh printed ---


=== joins: 20000 users, 160000 posts (8/user), 100 runs per query shape, LIMIT 10 ===
(PK inner: FROM posts JOIN users ON posts.user_id = users.id; secondary-index inner: FROM users JOIN posts ON posts.user_id = users.id — AHL-464's shape)

join, PK inner (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 72     55.68ms    13.34ms    14.59ms    16.24ms    55.68ms
SQLite (journal, sync=FULL, fullfsync) (index)           36     27.44ms    27.86ms    28.11ms    28.93ms    30.47ms
SQLite (WAL, sync=NORMAL) (index)                        35     28.06ms    28.21ms    28.46ms    29.24ms    29.79ms
InlaySQL is 2.01x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, PK inner, LIMIT 10 (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                             103388    66.96µs     8.89µs    11.42µs    13.94µs    66.96µs
SQLite (journal, sync=FULL, fullfsync) (index)        86516    28.72µs    11.25µs    11.42µs    20.49µs    28.72µs
SQLite (WAL, sync=NORMAL) (index)                    211918    12.70µs     4.58µs     4.71µs     5.26µs    12.70µs
InlaySQL is 1.19x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 68     92.49ms    13.80ms    15.27ms    16.16ms    92.49ms
SQLite (journal, sync=FULL, fullfsync) (index)           12     83.16ms    82.93ms    84.54ms    85.10ms    85.42ms
SQLite (WAL, sync=NORMAL) (index)                        12     82.70ms    82.61ms    84.08ms    84.64ms    84.82ms
InlaySQL is 5.79x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner, LIMIT 10 (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              61873   148.68µs    13.95µs    18.89µs    42.07µs   148.68µs
SQLite (journal, sync=FULL, fullfsync) (index)        67644    35.48µs    14.16µs    14.72µs    23.74µs    35.48µs
SQLite (WAL, sync=NORMAL) (index)                    128368    21.73µs     7.36µs     7.86µs    16.40µs    21.73µs
InlaySQL is 1.10x slower than SQLite (journal, sync=FULL, fullfsync) (index)
```

## runner-concurrency-repeat.txt

```
date:   2026-11-23T14:06:28Z
commit: 39ee539
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T140620Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T140623Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261123T140625Z.txt

metrics: 252; disagreeing by 10% or more across runs: 42

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   84.4%         max       11.38ms       10.28ms       19.88ms  InlaySQL (parallel WAL regions)
   51.0%      lock.)           5.1             5           7.6  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   49.2%      lock.)          0.19          0.12          0.22  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   33.6%      lock.)          0.11           0.1          0.14  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   33.3%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   29.4%         max        1.43ms        1.27ms        1.69ms  SQLite (journal, sync=FULL, fullfsync)
   28.8%         p95        1.08ms        0.96ms        1.27ms  InlaySQL (parallel WAL regions)
   28.6%      lock.)          0.21           0.2          0.26  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   25.9%      lock.)          0.05          0.05          0.07  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   25.1%         max        1.79ms        1.69ms        2.14ms  InlaySQL (parallel WAL regions)
   25.0%      lock.)         0.40%         0.30%         0.40%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   25.0%      lock.)             0             0          0.01  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   22.7%      lock.)           0.4          0.37          0.46  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   22.2%         max        5.32ms        4.42ms        5.60ms  InlaySQL (parallel WAL regions)
   22.0%      lock.)          0.08          0.08           0.1  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   21.4%      lock.)        2492.8        2168.7        2701.3  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   20.6%         p50      381.75µs      369.91µs      448.73µs  InlaySQL (parallel WAL regions)
   19.9%         p99        5.77ms        5.23ms        6.38ms  InlaySQL (parallel WAL regions)
   19.0%         max        1.21ms        1.09ms        1.32ms  SQLite (journal, sync=FULL, fullfsync)
   18.9%         p99      859.35µs      823.14µs      985.18µs  InlaySQL (parallel WAL regions)
   18.7%      lock.)           162         156.9         187.2  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   18.2%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   17.5%         p99      830.27µs      781.57µs      926.88µs  SQLite (journal, sync=FULL, fullfsync)
   16.7%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   16.7%      lock.)          0.02          0.02          0.03  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier

--- median of all runs, in the layout run.sh printed ---


=== concurrent writers: 200 transactions per writer, one row each, OS threads; levels [1, 2, 4, 8] ===
(InlaySQL writers flush separate WAL regions in parallel. SQLite's writers
still serialize at its file lock.)
  barriers: 1 writers, 200 normal flushes over 200 commits (    1 syncs/commit,    1 commits/sync)
  barrier cycle: 1 writers, 4628.5 barriers/s — fsync  0.11 ms, interval  0.22 ms, idle   0.1 ms (47.70% of the wall clock has no flush in flight); coordinator gather     0 post     0 gap  0.16 ms/barrier
  buckets: 1 writers, busy 43.1 ms over 200 commits — gate_wait 0.00%, gate_hold 35.10%, follower_wait 0.00%, gather_spin 0.00%, fsync 53.00%, post 0.40%, pre-gate residual 11.80% (202 gate waits, 0 racing holds)
  gate hold: 1 writers, 202 holds,  0.07 ms mean —              read  0.01 (748 calls), state     0 (0), wal     0 (200, 4.5 KiB),              data  0.01 (200, 15.7 KiB), of which extend  0.01 (2 extensions);              device  0.03 ms (39.10%), residual  0.04 ms (60.90%), 0 commit-point misses
  barriers: 2 writers, 204 normal flushes over 400 commits ( 0.51 syncs/commit, 1.96 commits/sync)
  barrier cycle: 2 writers, 2492.8 barriers/s — fsync  0.19 ms, interval   0.4 ms, idle  0.21 ms (54.60% of the wall clock has no flush in flight); coordinator gather  0.11 post     0 gap  0.19 ms/barrier
  buckets: 2 writers, busy   162 ms over 400 commits — gate_wait 5.50%, gate_hold 20.80%, follower_wait 22.50%, gather_spin 14.20%, fsync 23.30%, post 0.50%, pre-gate residual 14.00% (402 gate waits, 199 racing holds)
  gate hold: 2 writers, 402 holds,  0.08 ms mean —              read  0.01 ( 997 calls), state     0 (0), wal  0.01 (400, 5.1 KiB),              data  0.01 (400, 17.9 KiB), of which extend  0.01 (3 extensions);              device  0.03 ms (34.00%), residual  0.05 ms (66.00%), 1 commit-point misses
  barriers: 4 writers, 209 normal flushes over 800 commits ( 0.26 syncs/commit, 3.85 commits/sync)
  barrier cycle: 4 writers, 1256.7 barriers/s — fsync  0.25 ms, interval   0.8 ms, idle  0.55 ms (68.70% of the wall clock has no flush in flight); coordinator gather  0.38 post  0.01 gap  0.16 ms/barrier
  buckets: 4 writers, busy 658.8 ms over 800 commits — gate_wait 19.50%, gate_hold 13.80%, follower_wait 37.50%, gather_spin 12.00%, fsync 8.00%, post 0.40%, pre-gate residual 8.80% (803 gate waits, 597 racing holds)
  gate hold: 4 writers, 803 holds,  0.11 ms mean —              read  0.01 (2870 calls), state     0 (4), wal  0.01 (804, 10.5 KiB),              data  0.01 (800,   19 KiB), of which extend  0.01 (4 extensions);              device  0.04 ms (31.60%), residual  0.08 ms (68.40%), 3 commit-point misses
  barriers: 8 writers, 212 normal flushes over 1600 commits ( 0.13 syncs/commit, 7.58 commits/sync)
  barrier cycle: 8 writers, 696.7 barriers/s — fsync  0.33 ms, interval  1.44 ms, idle   1.1 ms (76.90% of the wall clock has no flush in flight); coordinator gather  0.87 post  0.02 gap  0.23 ms/barrier
  buckets: 8 writers, busy 2420.3 ms over 1600 commits — gate_wait 29.00%, gate_hold 8.30%, follower_wait 46.20%, gather_spin 7.80%, fsync 3.00%, post 0.20%, pre-gate residual 5.50% (1604 gate waits, 1393 racing holds)
  gate hold: 8 writers, 1604 holds,  0.12 ms mean —              read  0.01 (6477 calls), state     0 (8), wal  0.01 (1608, 11.4 KiB),              data  0.01 (1600, 19.7 KiB), of which extend  0.01 (6 extensions);              device  0.04 ms (28.20%), residual  0.09 ms (71.80%), 3 commit-point misses

engine                                    writers    commits/s    committed  conflicts        p50        p95        p99        max
InlaySQL (parallel WAL regions)                 1         4629          200       0.00%   184.42µs   311.41µs   859.35µs     1.79ms
InlaySQL (parallel WAL regions)                 2         4912          400       0.00%   381.75µs   511.70µs     1.32ms     3.21ms
InlaySQL (parallel WAL regions)                 4         4814          800       0.00%   749.32µs     1.08ms     3.67ms     5.32ms
InlaySQL (parallel WAL regions)                 8         5243         1600       0.00%     1.34ms     2.37ms     5.77ms    11.38ms
SQLite (journal, sync=FULL, fullfsync)          1         1766          200       0.00%   551.80µs   638.60µs   783.60µs     1.18ms
SQLite (journal, sync=FULL, fullfsync)          2         1739          400       0.00%   565.36µs   637.11µs   775.24µs     1.21ms
SQLite (journal, sync=FULL, fullfsync)          4         1712          800       0.00%   571.34µs   662.30µs   784.41µs     1.43ms
SQLite (journal, sync=FULL, fullfsync)          8         1713         1600       0.00%   567.90µs   670.00µs   830.27µs     1.47ms

InlaySQL at 8 writers does 1.13x the work of 1 writer, aborting 0.00% of transactions.
```

## runner-compare.txt

```
date:   2026-11-23T13:41:55Z
commit: 39ee539
dirty:  no
rustc:  rustc 1.100.0 (0ef1bc386 2026-11-09)
host:   Linux 7.0.0-1020-azure x86_64
docker: 29.4.2
load:   override/unknown logical CPUs at start (max per CPU: off)


=== retrieval: 5000 docs, dim 128, 100 queries, top-10, seed 42 ===

                                       --- vector search ---     |    --- hybrid (vector + text) ---   
engine                              recall@k       p50       p95 |   agree       p50       p95    build
-------------------------------------------------------------------------------------------------------
InlaySQL (HNSW + BM25)                 1.000   95.00us  188.00us |   0.988  165.00us  206.00us     3.3s
DuckDB (exhaustive + fts BM25)         1.000    8.78ms   10.24ms |   0.965   19.31ms   23.56ms    40.2s
DuckDB (vss HNSW + fts BM25)           0.992    7.92ms    9.31ms |   0.962   17.38ms   21.29ms    40.9s
Meilisearch (arroy ANN + built-in ranking, RRF fused by this driver)     0.997    1.92ms    2.61ms |   0.418    5.98ms    7.11ms     2.5s
pgvector (HNSW + ts_rank)              0.987  199.00us  352.00us |   0.456   22.01ms   36.06ms     0.8s
pgvector (exhaustive + ts_rank)        0.999  690.00us  740.00us |   0.465   21.02ms   32.31ms     0.3s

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
InlaySQL                                                              2380.6  151.00us  338.00us    3.31ms |   1687922.0    1.00us    1.00us    1.00us
InlaySQL (containerised, same volume class as MySQL/PostgreSQL)       2646.1  157.00us  321.00us    2.99ms |   1625237.4    1.00us    1.00us    1.00us
MySQL 8 (innodb_flush_log_at_trx_commit=1, binlog disabled)           4887.4  188.00us  270.00us  467.00us |     12908.8   73.00us   94.00us  116.00us
                                                                   commits-per-fsync: 20003/22012 = 0.91
PostgreSQL 17 (fsync=on, synchronous_commit=on)                       6810.4  139.00us  182.00us  299.00us |     27766.4   33.00us   42.00us   57.00us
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
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    1      2463.9  223.00us  382.00us    1.11ms       0 |      7573.7   68.00us   85.00us   99.00us
                                                                                      commits-per-fsync: 2000/2000 = 1.00
                                                                                      commits-per-fsync (checkpoint-inclusive): 2012/2012 = 1.00
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    4      3128.0  592.00us    1.47ms   20.51ms       0 |      8257.0  109.00us  162.00us  248.00us
                                                                                      commits-per-fsync: 2006/575 = 3.49
                                                                                      commits-per-fsync (checkpoint-inclusive): 2014/583 = 3.45
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                   16      2063.7    1.91ms   17.18ms   44.11ms       0 |      2246.7  205.00us    1.15ms    3.69ms
                                                                                      commits-per-fsync: 2013/237 = 8.49
                                                                                      commits-per-fsync (checkpoint-inclusive): 2020/244 = 8.28
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     1      4089.0  186.00us  234.00us  482.00us       0 |      7041.7   70.00us   86.00us  100.00us
                                                                                      commits-per-fsync: 2003/2263 = 0.89
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     4      8010.1  272.00us  470.00us  625.00us       0 |      6330.7   92.00us  119.00us  364.00us
                                                                                      commits-per-fsync: 2003/1233 = 1.62
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)    16      3094.3  495.00us    1.96ms    3.18ms       0 |      1883.7  134.00us    1.24ms    3.19ms
                                                                                      commits-per-fsync: 2003/1111 = 1.80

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

