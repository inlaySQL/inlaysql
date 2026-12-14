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

- generated: 2026-12-14T20:15:56Z
- commit: 73edb7e
- workflow: .github/workflows/benchmark.yml (schedule + manual)

## runner-points-repeat.txt

```
date:   2026-12-14T20:00:17Z
commit: 73edb7e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T195806Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T195929Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T195953Z.txt

metrics: 46; disagreeing by 10% or more across runs: 13

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  371.6%         max       56.40µs       55.80µs      265.37µs  SQLite (WAL, sync=NORMAL)
  119.5%         max       46.06ms       45.09ms      100.12ms  InlaySQL
  119.5%         max       46.06ms       45.09ms      100.12ms  InlaySQL
   92.3%         max       25.08µs       22.09µs       45.25µs  InlaySQL
   64.7%         max       79.71ms       53.49ms      105.07ms  SQLite (journal, sync=FULL, fullfsync)
   64.7%         max       79.71ms       53.49ms      105.07ms  SQLite (journal, sync=FULL, fullfsync)
   63.2%         p99        2.72ms        1.78ms        3.50ms  SQLite (journal, sync=FULL, fullfsync)
   63.2%         p99        2.72ms        1.78ms        3.50ms  SQLite (journal, sync=FULL, fullfsync)
   44.0%         max       13.68ms       10.76ms       16.78ms  InlaySQL (batched)
   30.3%         max       10.94ms       10.21ms       13.52ms  SQLite (WAL, sync=NORMAL)
   29.3%         max       92.88µs       74.33µs      101.59µs  SQLite (journal, sync=FULL, fullfsync)
   17.3%       ops/s        261289        236040        281267  InlaySQL (batched)
   13.7%      engine        97.49x        85.34x        98.67x  InlaySQL (batched) is faster than InlaySQL

--- median of all runs, in the layout run.sh printed ---


=== point workload: 20000 rows, 200000 lookups by primary key ===
(prepared statements on both sides; parse and plan happen once, outside the loop)

point write (one durable commit each)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                         2766   156.16µs   315.50µs     2.91ms    46.06ms
SQLite (journal, sync=FULL, fullfsync)           1344   660.52µs   788.81µs     2.72ms    79.71ms
SQLite (WAL, sync=NORMAL)                       64976     6.37µs     7.75µs    12.38µs    10.94ms
InlaySQL is 2.04x faster than SQLite (journal, sync=FULL, fullfsync)

batched write (many rows per commit)
engine                                          ops/s        p50        p95        p99        max
InlaySQL (batched)                             261289     1.82µs     2.17µs     4.30µs    13.68ms
InlaySQL                                         2766   156.16µs   315.50µs     2.91ms    46.06ms
SQLite (journal, sync=FULL, fullfsync)           1344   660.52µs   788.81µs     2.72ms    79.71ms
InlaySQL (batched) is 97.49x faster than InlaySQL

point read (by primary key)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                      2287873   400.00ns   481.00ns   591.00ns    25.08µs
SQLite (journal, sync=FULL, fullfsync)         170813     5.75µs     6.09µs     6.53µs    92.88µs
SQLite (WAL, sync=NORMAL)                      550155     1.73µs     1.98µs     2.16µs    56.40µs
InlaySQL is 13.50x faster than SQLite (journal, sync=FULL, fullfsync)
```

## runner-indexed-repeat.txt

```
date:   2026-12-14T20:14:32Z
commit: 73edb7e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T200017Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T200459Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T200945Z.txt

metrics: 42; disagreeing by 10% or more across runs: 24

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  263.0%         max      123.22µs       63.88µs      387.91µs  SQLite (journal, sync=FULL, fullfsync) (index)
  193.4%         max      111.20µs       41.01µs      256.02µs  SQLite (WAL, sync=NORMAL) (index)
  177.2%         p99       11.47µs       10.94µs       31.26µs  SQLite (WAL, sync=NORMAL) (index)
  153.5%         p99        3.96µs        3.92µs       10.00µs  SQLite (WAL, sync=NORMAL) (index)
  130.5%         p95        9.09µs        8.92µs       20.78µs  SQLite (WAL, sync=NORMAL) (index)
  111.1%         max       15.19µs       14.87µs       31.74µs  SQLite (WAL, sync=NORMAL) (index)
   88.9%         max       48.93µs       39.66µs       83.14µs  InlaySQL (B-tree index)
   43.8%         p95       10.70µs       10.41µs       15.10µs  InlaySQL (B-tree index)
   42.0%         max       19.71µs       18.06µs       26.34µs  SQLite (journal, sync=FULL, fullfsync) (index)
   41.1%         p99       14.49µs       13.17µs       19.13µs  InlaySQL (B-tree index)
   40.5%       ops/s        133666         81805        135918  SQLite (WAL, sync=NORMAL) (index)
   29.3%         p99        3.34µs        3.16µs        4.14µs  InlaySQL (B-tree index)
   25.1%         p50        9.45µs        9.23µs       11.60µs  InlaySQL (B-tree index)
   22.7%         p99       14.99µs       14.81µs       18.21µs  SQLite (journal, sync=FULL, fullfsync) (index)
   20.6%       ops/s        102711         83544        104683  InlaySQL (B-tree index)
   20.1%       ops/s       150.29x       123.95x       154.10x  InlaySQL (B-tree index) is faster than InlaySQL (no index: full scan)
   15.5%         max        4.85ms        4.15ms        4.90ms  InlaySQL (no index: full scan)
   15.0%         p50        7.29µs        7.12µs        8.21µs  SQLite (WAL, sync=NORMAL) (index)
   14.3%         p95        2.52µs        2.44µs        2.80µs  InlaySQL (B-tree index)
   12.4%         max       17.82µs       17.21µs       19.42µs  InlaySQL (B-tree index)
   11.8%         p99        1.53ms        1.46ms        1.64ms  InlaySQL (no index: full scan)
   11.4%       ops/s        370745        329690        371906  SQLite (WAL, sync=NORMAL) (index)
   11.3%         max        1.59ms        1.47ms        1.65ms  InlaySQL (no index: full scan)
   10.1%       ops/s       626.90x       568.83x       631.88x  InlaySQL (B-tree index) is faster than InlaySQL (no index: full scan)

--- median of all runs, in the layout run.sh printed ---


=== indexed lookup: 20000 rows, 200000 point lookups + 100 range queries (range size 50) by a non-key column ===
(the unindexed row is the same engine on the same rows with no index to use: a full scan, so its cost grows with --rows)

indexed point lookup (WHERE email = ?)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                              441748     2.18µs     2.52µs     3.34µs    48.93µs
InlaySQL (no index: full scan)                          706     1.42ms     1.46ms     1.64ms     4.85ms
SQLite (journal, sync=FULL, fullfsync) (index)       148967     6.40µs     7.53µs     8.15µs   123.22µs
SQLite (WAL, sync=NORMAL) (index)                    370745     2.34µs     3.66µs     3.96µs   111.20µs
InlaySQL (B-tree index) is 626.90x faster than InlaySQL (no index: full scan)

indexed range lookup (WHERE email >= ? AND email < ?, RANGE_SIZE=50)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                               102711     9.45µs    10.70µs    14.49µs    17.82µs
InlaySQL (no index: full scan)                          674     1.48ms     1.50ms     1.53ms     1.59ms
SQLite (journal, sync=FULL, fullfsync) (index)        88833    11.06µs    12.60µs    14.99µs    19.71µs
SQLite (WAL, sync=NORMAL) (index)                    133666     7.29µs     9.09µs    11.47µs    15.19µs
InlaySQL (B-tree index) is 150.29x faster than InlaySQL (no index: full scan)
```

## runner-joins-repeat.txt

```
date:   2026-12-14T20:15:37Z
commit: 73edb7e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T201432Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T201454Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T201515Z.txt

metrics: 74; disagreeing by 10% or more across runs: 22

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
   81.9%         p99        7.09µs        6.99µs       12.80µs  SQLite (journal, sync=FULL, fullfsync) (index)
   79.4%         p99        6.55µs        3.01µs        8.21µs  SQLite (WAL, sync=NORMAL) (index)
   58.1%         p99       12.87µs        7.76µs       15.24µs  InlaySQL
   53.2%        cold       12.87µs       12.04µs       18.88µs  SQLite (journal, sync=FULL, fullfsync) (index)
   53.1%         max       12.87µs       12.04µs       18.88µs  SQLite (journal, sync=FULL, fullfsync) (index)
   50.5%         max       24.65ms       15.91ms       28.37ms  SQLite (WAL, sync=NORMAL) (index)
   49.5%         p99       19.43ms       15.77ms       25.38ms  SQLite (WAL, sync=NORMAL) (index)
   35.7%         p99       12.78ms       12.63ms       17.19ms  InlaySQL
   33.3%        cold        9.48µs        6.55µs        9.71µs  SQLite (WAL, sync=NORMAL) (index)
   32.4%         max       64.32ms       49.76ms       70.62ms  SQLite (WAL, sync=NORMAL) (index)
   24.9%         p95       13.43µs       12.00µs       15.35µs  InlaySQL
   21.4%         p99       53.94ms       48.09ms       59.65ms  SQLite (WAL, sync=NORMAL) (index)
   17.8%         p50        9.80ms        9.50ms       11.24ms  InlaySQL
   15.0%         p99       21.63µs       21.60µs       24.85µs  InlaySQL
   14.5%         p95       10.02ms        9.26ms       10.71ms  InlaySQL
   12.6%     joins/s            95            87            99  InlaySQL
   12.3%         max      134.79µs      120.02µs      136.65µs  InlaySQL
   12.3%        cold      134.79µs      120.02µs      136.65µs  InlaySQL
   12.1%        cold       15.52ms       14.70ms       16.57ms  SQLite (WAL, sync=NORMAL) (index)
   11.2%         p99       11.09ms       10.59ms       11.83ms  InlaySQL
   10.4%         p95       11.33ms       11.16ms       12.34ms  InlaySQL
   10.1%         max        9.48µs        8.74µs        9.70µs  SQLite (WAL, sync=NORMAL) (index)

--- median of all runs, in the layout run.sh printed ---


=== joins: 20000 users, 160000 posts (8/user), 100 runs per query shape, LIMIT 10 ===
(PK inner: FROM posts JOIN users ON posts.user_id = users.id; secondary-index inner: FROM users JOIN posts ON posts.user_id = users.id — AHL-464's shape)

join, PK inner (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                121     33.66ms     7.91ms    10.02ms    11.09ms    33.66ms
SQLite (journal, sync=FULL, fullfsync) (index)           67     15.15ms    14.78ms    15.43ms    15.55ms    15.88ms
SQLite (WAL, sync=NORMAL) (index)                        66     15.52ms    15.31ms    16.62ms    19.43ms    24.65ms
InlaySQL is 1.88x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, PK inner, LIMIT 10 (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                             170834    47.99µs     5.17µs     7.23µs    12.87µs    47.99µs
SQLite (journal, sync=FULL, fullfsync) (index)       145164    12.87µs     6.72µs     6.78µs     7.09µs    12.87µs
SQLite (WAL, sync=NORMAL) (index)                    355047     9.48µs     2.71µs     2.75µs     6.55µs     9.48µs
InlaySQL is 1.19x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 95     64.70ms     9.80ms    11.33ms    12.78ms    64.70ms
SQLite (journal, sync=FULL, fullfsync) (index)           22     44.71ms    45.45ms    47.26ms    47.69ms    48.05ms
SQLite (WAL, sync=NORMAL) (index)                        22     45.29ms    45.98ms    47.23ms    53.94ms    64.32ms
InlaySQL is 3.91x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner, LIMIT 10 (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              98035   134.79µs     8.09µs    13.43µs    21.63µs   134.79µs
SQLite (journal, sync=FULL, fullfsync) (index)       109960    29.57µs     8.76µs     8.89µs    15.29µs    29.58µs
SQLite (WAL, sync=NORMAL) (index)                    224857    13.39µs     4.33µs     4.39µs     4.91µs    13.39µs
InlaySQL is 1.10x slower than SQLite (journal, sync=FULL, fullfsync) (index)
```

## runner-concurrency-repeat.txt

```
date:   2026-12-14T20:15:46Z
commit: 73edb7e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T201537Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T201540Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261214T201543Z.txt

metrics: 252; disagreeing by 10% or more across runs: 67

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  557.6%      lock.)        -3.30%       -10.90%         7.50%  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
  466.7%      lock.)         -0.01         -0.03          0.02  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
  200.0%      lock.)             0             0          0.01  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
  196.2%      lock.)        -5.30%       -12.40%        -2.00%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
  182.5%         max        3.66ms        3.38ms       10.06ms  SQLite (journal, sync=FULL, fullfsync)
  171.2%         p95      925.64µs      745.63µs     2330.00µs  SQLite (journal, sync=FULL, fullfsync)
  157.9%         max       13.17ms        7.84ms       28.63ms  SQLite (journal, sync=FULL, fullfsync)
  154.7%         max        6.29ms        2.94ms       12.67ms  SQLite (journal, sync=FULL, fullfsync)
  150.3%         p99        2.03ms        0.90ms        3.95ms  SQLite (journal, sync=FULL, fullfsync)
  139.1%         p95      607.72µs      434.90µs     1280.00µs  InlaySQL (parallel WAL regions)
  104.7%      lock.)        -8.50%       -15.20%        -6.30%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
  100.0%      lock.)         0.40%         0.40%         0.80%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   78.2%      lock.)        11.00%         4.40%        13.00%  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   78.2%      lock.)          0.14          0.14          0.25  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   75.0%      lock.)             0             0          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   74.1%      lock.)          0.03          0.01          0.03  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   72.3%         p99        2.20ms        1.82ms        3.41ms  SQLite (journal, sync=FULL, fullfsync)
   50.0%      lock.)             0             0             0  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   50.0%      lock.)          0.01          0.01          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   43.5%      lock.)         6.20%         3.90%         6.60%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   43.3%         p95        2.17ms        1.47ms        2.41ms  InlaySQL (parallel WAL regions)
   40.0%      lock.)          0.01             0          0.01  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   37.2%         max       10.16ms        9.39ms       13.17ms  InlaySQL (parallel WAL regions)
   35.6%      lock.)          0.09          0.09          0.12  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   34.9%      lock.)           151         149.4         202.1  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)

--- median of all runs, in the layout run.sh printed ---


=== concurrent writers: 200 transactions per writer, one row each, OS threads; levels [1, 2, 4, 8] ===
(InlaySQL writers flush separate WAL regions in parallel. SQLite's writers
still serialize at its file lock.)
  barriers: 1 writers, 200 normal flushes over 200 commits (    1 syncs/commit,    1 commits/sync)
  barrier cycle: 1 writers, 4297.3 barriers/s — fsync  0.22 ms, interval  0.23 ms, idle  0.03 ms (11.00% of the wall clock has no flush in flight); coordinator gather     0 post     0 gap  0.09 ms/barrier
  buckets: 1 writers, busy 46.4 ms over 200 commits — gate_wait 0.00%, gate_hold 18.30%, follower_wait 0.00%, gather_spin 0.00%, fsync 90.10%, post 0.10%, pre-gate residual -8.50% (202 gate waits, 0 racing holds)
  gate hold: 1 writers, 202 holds,  0.04 ms mean —              read  0.01 (748 calls), state     0 (0), wal     0 (200, 4.5 KiB),              data  0.01 (200, 15.7 KiB), of which extend  0.01 (2 extensions);              device  0.02 ms (39.70%), residual  0.03 ms (60.30%), 0 commit-point misses
  barriers: 2 writers, 250 normal flushes over 400 commits ( 0.62 syncs/commit,  1.6 commits/sync)
  barrier cycle: 2 writers, 3281.6 barriers/s — fsync  0.33 ms, interval   0.3 ms, idle  -0.01 ms (-3.30% of the wall clock has no flush in flight); coordinator gather  0.04 post     0 gap  0.08 ms/barrier
  buckets: 2 writers, busy   151 ms over 400 commits — gate_wait 3.30%, gate_hold 11.50%, follower_wait 34.60%, gather_spin 6.20%, fsync 52.30%, post 0.40%, pre-gate residual -5.30% (402 gate waits, 247 racing holds)
  gate hold: 2 writers, 402 holds,  0.04 ms mean —              read     0 (735 calls), state     0 (0), wal     0 (400,   5 KiB),              data  0.01 (400, 17.9 KiB), of which extend  0.01 (3 extensions);              device  0.01 ms (35.50%), residual  0.03 ms (64.50%), 1 commit-point misses
  barriers: 4 writers, 206 normal flushes over 800 commits ( 0.26 syncs/commit,  3.9 commits/sync)
  barrier cycle: 4 writers, 1223.3 barriers/s — fsync  0.51 ms, interval  0.82 ms, idle   0.3 ms (36.70% of the wall clock has no flush in flight); coordinator gather   0.2 post  0.01 gap  0.09 ms/barrier
  buckets: 4 writers, busy 668.5 ms over 800 commits — gate_wait 11.20%, gate_hold 8.00%, follower_wait 55.30%, gather_spin 6.20%, fsync 16.20%, post 0.20%, pre-gate residual 2.40% (803 gate waits, 601 racing holds)
  gate hold: 4 writers, 803 holds,  0.07 ms mean —              read  0.01 (2872 calls), state     0 (4), wal  0.01 (804, 10.5 KiB),              data  0.01 (800,   19 KiB), of which extend  0.01 (4 extensions);              device  0.02 ms (32.10%), residual  0.05 ms (67.90%), 3 commit-point misses
  barriers: 8 writers, 214 normal flushes over 1600 commits ( 0.13 syncs/commit, 7.51 commits/sync)
  barrier cycle: 8 writers,   621 barriers/s — fsync  1.02 ms, interval  1.61 ms, idle  0.59 ms (36.50% of the wall clock has no flush in flight); coordinator gather   0.5 post  0.02 gap  0.14 ms/barrier
  buckets: 8 writers, busy 2730.7 ms over 1600 commits — gate_wait 16.20%, gate_hold 4.40%, follower_wait 65.50%, gather_spin 3.90%, fsync 8.20%, post 0.10%, pre-gate residual 2.00% (1604 gate waits, 1400 racing holds)
  gate hold: 8 writers, 1604 holds,  0.07 ms mean —              read  0.01 (6411 calls), state     0 (8), wal  0.01 (1608, 11.3 KiB),              data  0.01 (1600, 19.7 KiB), of which extend  0.01 (6 extensions);              device  0.02 ms (28.70%), residual  0.05 ms (71.30%), 3 commit-point misses

engine                                    writers    commits/s    committed  conflicts        p50        p95        p99        max
InlaySQL (parallel WAL regions)                 1         4297          200       0.00%   144.18µs   282.06µs     1.05ms     7.02ms
InlaySQL (parallel WAL regions)                 2         5272          400       0.00%   237.52µs   607.72µs     4.11ms    10.16ms
InlaySQL (parallel WAL regions)                 4         4751          800       0.00%   461.00µs     2.17ms     8.63ms    26.42ms
InlaySQL (parallel WAL regions)                 8         4665         1600       0.00%   872.38µs     6.09ms    27.72ms    30.73ms
SQLite (journal, sync=FULL, fullfsync)          1         1305          200       0.00%   661.32µs   925.64µs     2.03ms     6.29ms
SQLite (journal, sync=FULL, fullfsync)          2         1468          400       0.00%   654.80µs   731.73µs   982.80µs     3.66ms
SQLite (journal, sync=FULL, fullfsync)          4         1447          800       0.00%   654.41µs   765.56µs     1.03ms     3.92ms
SQLite (journal, sync=FULL, fullfsync)          8         1391         1600       0.00%   665.39µs   832.98µs     2.20ms     13.17ms

InlaySQL at 8 writers does 1.09x the work of 1 writer, aborting 0.00% of transactions.
```

## runner-compare.txt

```
date:   2026-12-14T20:07:03Z
commit: 73edb7e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64
docker: 29.4.2
load:   override/unknown logical CPUs at start (max per CPU: off)


=== retrieval: 5000 docs, dim 128, 100 queries, top-10, seed 42 ===

                                       --- vector search ---     |    --- hybrid (vector + text) ---   
engine                              recall@k       p50       p95 |   agree       p50       p95    build
-------------------------------------------------------------------------------------------------------
InlaySQL (HNSW + BM25)                 1.000  139.00us  216.00us |   0.988  232.00us  283.00us     7.7s
DuckDB (exhaustive + fts BM25)         1.000   11.33ms   12.01ms |   0.965   24.45ms   29.38ms    51.4s
DuckDB (vss HNSW + fts BM25)           0.994   10.59ms   10.99ms |   0.957   24.02ms   29.81ms    52.6s
Meilisearch (arroy ANN + built-in ranking, RRF fused by this driver)     0.998    2.66ms    2.88ms |   0.418    8.95ms   12.28ms     3.1s
pgvector (HNSW + ts_rank)              0.987  369.00us  601.00us |   0.456   27.02ms   40.88ms     1.1s
pgvector (exhaustive + ts_rank)        0.999  992.00us    1.03ms |   0.465   27.85ms   41.97ms     0.4s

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
InlaySQL                                                              1221.9  191.00us  887.00us   17.69ms |   1252095.4    1.00us    1.00us    1.00us
InlaySQL (containerised, same volume class as MySQL/PostgreSQL)       1012.8  206.00us    1.00ms   20.64ms |   1210802.4    1.00us    1.00us    1.00us
MySQL 8 (innodb_flush_log_at_trx_commit=1, binlog disabled)           1273.3  247.00us  576.00us    9.90ms |      7899.3  106.00us  177.00us  223.00us
                                                                   commits-per-fsync: 20003/21713 = 0.92
PostgreSQL 17 (fsync=on, synchronous_commit=on)                       2682.9  156.00us  235.00us    1.05ms |     16491.6   49.00us   87.00us  105.00us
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
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    1      1161.3  355.00us  980.00us   12.75ms       0 |      5431.2   93.00us  136.00us  157.00us
                                                                                      commits-per-fsync: 2000/2000 = 1.00
                                                                                      commits-per-fsync (checkpoint-inclusive): 2013/2013 = 1.00
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    4      1734.7  809.00us    3.92ms   29.59ms       0 |      5697.5  204.00us  316.00us  396.00us
                                                                                      commits-per-fsync: 2010/580 = 3.47
                                                                                      commits-per-fsync (checkpoint-inclusive): 2014/584 = 3.45
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                   16      1501.2    2.80ms   26.08ms   45.88ms       0 |      1646.4  296.00us    1.59ms    3.97ms
                                                                                      commits-per-fsync: 2019/238 = 8.48
                                                                                      commits-per-fsync (checkpoint-inclusive): 2023/242 = 8.36
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     1      1140.2  250.00us  746.00us   17.56ms       0 |      4640.0  107.00us  173.00us  185.00us
                                                                                      commits-per-fsync: 2003/2202 = 0.91
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     4      4065.9  386.00us  743.00us    7.06ms       0 |      5224.0  191.00us  315.00us  380.00us
                                                                                      commits-per-fsync: 2003/1287 = 1.56
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)    16      2602.1  991.00us    2.27ms    4.45ms       0 |      1380.6  232.00us    2.25ms    4.52ms
                                                                                      commits-per-fsync: 2003/727 = 2.76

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

