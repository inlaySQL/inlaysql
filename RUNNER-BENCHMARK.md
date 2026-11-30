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

- generated: 2026-11-30T14:42:38Z
- commit: 029932e
- workflow: .github/workflows/benchmark.yml (schedule + manual)

## runner-points-repeat.txt

```
date:   2026-11-30T14:23:36Z
commit: 029932e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1018-aws x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T142146Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T142304Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T142320Z.txt

metrics: 46; disagreeing by 10% or more across runs: 15

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
 1282.2%         max        2.58ms        1.69ms       34.77ms  SQLite (journal, sync=FULL, fullfsync)
 1282.2%         max        2.58ms        1.69ms       34.77ms  SQLite (journal, sync=FULL, fullfsync)
   83.3%         max       18.00µs       17.07µs       32.06µs  InlaySQL
   62.8%         max       78.59µs       32.80µs       82.15µs  SQLite (journal, sync=FULL, fullfsync)
   61.1%         max       18.54µs       18.24µs       29.56µs  SQLite (WAL, sync=NORMAL)
   30.5%         p99      520.19µs      508.74µs      667.59µs  SQLite (journal, sync=FULL, fullfsync)
   30.5%         p99      520.19µs      508.74µs      667.59µs  SQLite (journal, sync=FULL, fullfsync)
   29.6%         max        2.97ms        2.12ms        3.00ms  SQLite (WAL, sync=NORMAL)
   18.0%         p50      199.86µs      164.50µs      200.39µs  InlaySQL
   18.0%         p50      199.86µs      164.50µs      200.39µs  InlaySQL
   15.1%         max       45.63ms       39.55ms       46.42ms  InlaySQL
   15.1%         max       45.63ms       39.55ms       46.42ms  InlaySQL
   15.0%       ops/s          2627          2605          3000  InlaySQL
   15.0%       ops/s          2627          2605          3000  InlaySQL
   14.2%      engine       102.71x        90.55x       105.11x  InlaySQL (batched) is faster than InlaySQL

--- median of all runs, in the layout run.sh printed ---


=== point workload: 20000 rows, 200000 lookups by primary key ===
(prepared statements on both sides; parse and plan happen once, outside the loop)

point write (one durable commit each)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                         2627   199.86µs   413.73µs     4.78ms    45.63ms
SQLite (journal, sync=FULL, fullfsync)           2879   344.13µs   389.66µs   520.19µs     2.58ms
SQLite (WAL, sync=NORMAL)                      188200     3.38µs     4.10µs     7.18µs     2.97ms
InlaySQL is 1.03x faster than SQLite (journal, sync=FULL, fullfsync)

batched write (many rows per commit)
engine                                          ops/s        p50        p95        p99        max
InlaySQL (batched)                             271652     1.95µs     2.38µs     3.27µs     8.78ms
InlaySQL                                         2627   199.86µs   413.73µs     4.78ms    45.63ms
SQLite (journal, sync=FULL, fullfsync)           2879   344.13µs   389.66µs   520.19µs     2.58ms
InlaySQL (batched) is 102.71x faster than InlaySQL

point read (by primary key)
engine                                          ops/s        p50        p95        p99        max
InlaySQL                                      1793043   507.00ns   637.00ns   716.00ns    18.00µs
SQLite (journal, sync=FULL, fullfsync)         377283     2.58µs     2.69µs     2.89µs    78.59µs
SQLite (WAL, sync=NORMAL)                      942620     1.01µs     1.10µs     1.20µs    18.54µs
InlaySQL is 4.77x faster than SQLite (journal, sync=FULL, fullfsync)
```

## runner-indexed-repeat.txt

```
date:   2026-11-30T14:41:09Z
commit: 029932e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1018-aws x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T142336Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T142916Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T143527Z.txt

metrics: 42; disagreeing by 10% or more across runs: 9

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  185.2%         max        2.64ms        2.57ms        7.46ms  InlaySQL (no index: full scan)
  182.0%         max       97.00µs       47.19µs      223.75µs  InlaySQL (B-tree index)
  142.7%         max       43.96µs       32.99µs       95.73µs  SQLite (WAL, sync=NORMAL) (index)
   95.0%         max       96.56µs       28.54µs      120.29µs  SQLite (journal, sync=FULL, fullfsync) (index)
   52.0%         max       23.54µs       12.06µs       24.30µs  SQLite (WAL, sync=NORMAL) (index)
   37.4%         p99       19.68µs       19.21µs       26.58µs  InlaySQL (B-tree index)
   21.6%         p99       12.09µs       10.16µs       12.77µs  SQLite (WAL, sync=NORMAL) (index)
   17.0%         p95       13.82µs       13.75µs       16.10µs  InlaySQL (B-tree index)
   13.0%         max       21.54µs       21.07µs       23.88µs  SQLite (journal, sync=FULL, fullfsync) (index)

--- median of all runs, in the layout run.sh printed ---


=== indexed lookup: 20000 rows, 200000 point lookups + 100 range queries (range size 50) by a non-key column ===
(the unindexed row is the same engine on the same rows with no index to use: a full scan, so its cost grows with --rows)

indexed point lookup (WHERE email = ?)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                              336652     2.85µs     3.26µs     4.94µs    97.00µs
InlaySQL (no index: full scan)                          589     1.70ms     1.72ms     1.74ms     2.64ms
SQLite (journal, sync=FULL, fullfsync) (index)       283579     3.30µs     4.20µs     4.56µs    96.56µs
SQLite (WAL, sync=NORMAL) (index)                    514219     1.69µs     2.76µs     3.03µs    43.96µs
InlaySQL (B-tree index) is 570.72x faster than InlaySQL (no index: full scan)

indexed range lookup (WHERE email >= ? AND email < ?, RANGE_SIZE=50)
engine                                                ops/s        p50        p95        p99        max
InlaySQL (B-tree index)                               79320    11.97µs    13.82µs    19.68µs    27.99µs
InlaySQL (no index: full scan)                          545     1.83ms     1.85ms     1.86ms     1.87ms
SQLite (journal, sync=FULL, fullfsync) (index)       109427     8.74µs    10.10µs    13.59µs    21.54µs
SQLite (WAL, sync=NORMAL) (index)                    132521     7.17µs     8.62µs    12.09µs    23.54µs
InlaySQL (B-tree index) is 146.35x faster than InlaySQL (no index: full scan)
```

## runner-joins-repeat.txt

```
date:   2026-11-30T14:42:22Z
commit: 029932e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1018-aws x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T144109Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T144134Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T144158Z.txt

metrics: 74; disagreeing by 10% or more across runs: 15

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  163.5%         p99        2.41µs        2.39µs        6.33µs  SQLite (WAL, sync=NORMAL) (index)
  119.0%         p99        4.89µs        4.85µs       10.67µs  SQLite (WAL, sync=NORMAL) (index)
   75.0%         p99        8.40µs        4.21µs       10.51µs  SQLite (journal, sync=FULL, fullfsync) (index)
   65.3%         max        6.51µs        5.96µs       10.21µs  SQLite (WAL, sync=NORMAL) (index)
   43.7%         p99       27.72µs       23.06µs       35.18µs  InlaySQL
   40.1%         max       11.42µs       10.28µs       14.86µs  SQLite (WAL, sync=NORMAL) (index)
   25.9%         max       10.50µs       10.22µs       12.94µs  SQLite (journal, sync=FULL, fullfsync) (index)
   20.5%         p95       15.41µs       13.74µs       16.90µs  InlaySQL
   19.5%        cold       47.83µs       38.97µs       48.30µs  InlaySQL
   19.5%         max       47.83µs       38.97µs       48.30µs  InlaySQL
   15.9%         p95        9.07µs        7.65µs        9.09µs  InlaySQL
   10.9%         p99       13.16µs       12.60µs       14.04µs  SQLite (journal, sync=FULL, fullfsync) (index)
   10.8%        cold      125.54µs      118.51µs      132.06µs  InlaySQL
   10.8%         max      125.54µs      118.51µs      132.06µs  InlaySQL
   10.8%        cold       10.67µs       10.28µs       11.42µs  SQLite (WAL, sync=NORMAL) (index)

--- median of all runs, in the layout run.sh printed ---


=== joins: 20000 users, 160000 posts (8/user), 100 runs per query shape, LIMIT 10 ===
(PK inner: FROM posts JOIN users ON posts.user_id = users.id; secondary-index inner: FROM users JOIN posts ON posts.user_id = users.id — AHL-464's shape)

join, PK inner (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 99     41.33ms     9.72ms     9.92ms    10.09ms    41.33ms
SQLite (journal, sync=FULL, fullfsync) (index)           54     18.38ms    18.36ms    18.47ms    18.61ms    18.73ms
SQLite (WAL, sync=NORMAL) (index)                        54    18.36ms    18.37ms    18.49ms    19.26ms    19.26ms
InlaySQL is 1.84x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, PK inner, LIMIT 10 (FROM posts JOIN users ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                             134376    47.83µs     6.61µs     9.07µs    24.06µs    47.83µs
SQLite (journal, sync=FULL, fullfsync) (index)       258457    10.50µs     3.71µs     3.84µs     8.40µs    10.50µs
SQLite (WAL, sync=NORMAL) (index)                    458236     6.33µs     2.08µs     2.20µs     2.41µs     6.51µs
InlaySQL is 1.96x slower than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                                 86     60.87ms    11.13ms    11.21ms    11.67ms    60.87ms
SQLite (journal, sync=FULL, fullfsync) (index)           18     55.13ms    54.45ms    55.20ms    55.30ms    55.70ms
SQLite (WAL, sync=NORMAL) (index)                        18     54.83ms    54.25ms    54.85ms    55.17ms    55.64ms
InlaySQL is 4.69x faster than SQLite (journal, sync=FULL, fullfsync) (index)

join, secondary-index inner, LIMIT 10 (FROM users JOIN posts ON posts.user_id = users.id)
engine                                              joins/s       cold        p50        p95        p99        max
InlaySQL                                              81874   125.54µs    10.24µs    15.41µs    27.72µs   125.54µs
SQLite (journal, sync=FULL, fullfsync) (index)       166684    14.04µs     5.77µs     6.05µs    13.16µs    14.52µs
SQLite (WAL, sync=NORMAL) (index)                    239758    10.67µs     4.06µs     4.27µs     4.89µs    11.42µs
InlaySQL is 2.00x slower than SQLite (journal, sync=FULL, fullfsync) (index)
```

## runner-concurrency-repeat.txt

```
date:   2026-11-30T14:42:27Z
commit: 029932e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1018-aws x86_64

runs:   3
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T144222Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T144224Z.txt
        /home/runner/work/inlaysql/inlaysql/bench/results/20261130T144225Z.txt

metrics: 252; disagreeing by 10% or more across runs: 72

Widest disagreement first. A figure listed here is not worth quoting to
three digits: the machine moved it further than that between runs. A `max`
column is one unlucky sample and is expected here; a `p50` or an ops/s
figure is the measurement itself, and swinging is what it is not supposed
to do.

  spread      column        median           min           max  row
  833.4%         p99        3.86ms        3.61ms       35.78ms  InlaySQL (parallel WAL regions)
  449.7%         max        7.65ms        5.12ms       39.52ms  InlaySQL (parallel WAL regions)
  412.3%      lock.)          0.23          0.22          1.19  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
  215.2%         p95        1.71ms        1.53ms        5.21ms  InlaySQL (parallel WAL regions)
  162.9%      lock.)         3.50%         3.30%         9.00%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
  106.9%      lock.)        1522.5        1506.2        3133.5  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
  100.0%      lock.)             1             0             1  gate hold: writers, holds, ms mean — read (<v> calls), state (<v>), wal (<v>, KiB), data (<v>, KiB), of which extend (<v> extensions); device ms (<v>), residual ms (<v>), commit-point misses
   94.5%      lock.)          0.88          0.86          1.69  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   92.4%         p99      462.64µs      339.52µs      767.23µs  SQLite (journal, sync=FULL, fullfsync)
   73.3%         max      636.59µs      563.42µs     1030.00µs  SQLite (journal, sync=FULL, fullfsync)
   73.1%         p95      335.60µs      328.17µs      573.53µs  SQLite (journal, sync=FULL, fullfsync)
   71.7%      lock.)         6.00%         2.00%         6.30%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   68.9%         max     1090.00µs      408.57µs     1160.00µs  SQLite (journal, sync=FULL, fullfsync)
   66.7%      lock.)         0.30%         0.20%         0.40%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   61.1%      lock.)        73.20%        29.50%        74.20%  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   60.8%      lock.)          0.07          0.06          0.11  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   53.1%   commits/s          8182          4054          8398  InlaySQL (parallel WAL regions)
   52.1%      lock.)         7.30%         3.50%         7.30%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   50.6%     writers         0.85x         0.44x         0.87x  InlaySQL at writers does the work of writer, aborting of transactions.
   50.2%      lock.)        1140.4         592.8        1165.3  barrier cycle: writers, barriers/s — fsync ms, interval ms, idle ms (<v> of the wall clock has no flush in flight); coordinator gather post gap ms/barrier
   50.0%      lock.)         0.20%         0.10%         0.20%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   47.0%      lock.)         8.30%         4.50%         8.40%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   46.2%      lock.)        27.30%        15.10%        27.70%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)
   40.7%         p99      509.50µs      362.96µs      570.08µs  SQLite (journal, sync=FULL, fullfsync)
   39.6%      lock.)        47.20%        47.10%        65.80%  buckets: writers, busy ms over commits — gate_wait, gate_hold, follower_wait, gather_spin, fsync, post, pre-gate residual (<v> gate waits, racing holds)

--- median of all runs, in the layout run.sh printed ---


=== concurrent writers: 200 transactions per writer, one row each, OS threads; levels [1, 2, 4, 8] ===
(InlaySQL writers flush separate WAL regions in parallel. SQLite's writers
still serialize at its file lock.)
  barriers: 1 writers, 200 normal flushes over 200 commits (    1 syncs/commit,    1 commits/sync)
  barrier cycle: 1 writers, 9586.8 barriers/s — fsync  0.06 ms, interval   0.1 ms, idle  0.05 ms (47.70% of the wall clock has no flush in flight); coordinator gather     0 post     0 gap  0.08 ms/barrier
  buckets: 1 writers, busy 20.8 ms over 200 commits — gate_wait 0.00%, gate_hold 36.40%, follower_wait 0.00%, gather_spin 0.00%, fsync 53.10%, post 0.30%, pre-gate residual 10.10% (202 gate waits, 0 racing holds)
  gate hold: 1 writers, 202 holds,  0.04 ms mean —              read     0 (748 calls), state     0 (0), wal     0 (200, 4.5 KiB),              data  0.01 (200, 15.7 KiB), of which extend     0 (2 extensions);              device  0.01 ms (30.40%), residual  0.03 ms (69.60%), 0 commit-point misses
  barriers: 2 writers, 232 normal flushes over 400 commits ( 0.58 syncs/commit, 1.72 commits/sync)
  barrier cycle: 2 writers, 5140.4 barriers/s — fsync  0.08 ms, interval   0.2 ms, idle  0.11 ms (54.80% of the wall clock has no flush in flight); coordinator gather  0.05 post     0 gap  0.07 ms/barrier
  buckets: 2 writers, busy 88.1 ms over 400 commits — gate_wait 6.00%, gate_hold 23.90%, follower_wait 19.60%, gather_spin 13.30%, fsync 23.00%, post 0.30%, pre-gate residual 13.30% (402 gate waits, 205 racing holds)
  gate hold: 2 writers, 402 holds,  0.05 ms mean —              read  0.01 (1026 calls), state     0 (1), wal     0 (401, 7.6 KiB),              data  0.01 (400, 17.9 KiB), of which extend     0 (3 extensions);              device  0.01 ms (27.70%), residual  0.04 ms (72.30%), 1 commit-point misses
  barriers: 4 writers, 216 normal flushes over 800 commits ( 0.27 syncs/commit, 3.71 commits/sync)
  barrier cycle: 4 writers, 2316.7 barriers/s — fsync  0.14 ms, interval  0.43 ms, idle  0.29 ms (67.10% of the wall clock has no flush in flight); coordinator gather  0.19 post     0 gap   0.1 ms/barrier
  buckets: 4 writers, busy 369.3 ms over 800 commits — gate_wait 20.90%, gate_hold 13.90%, follower_wait 36.70%, gather_spin 11.40%, fsync 8.50%, post 0.20%, pre-gate residual 8.70% (803 gate waits, 599 racing holds)
  gate hold: 4 writers, 803 holds,  0.06 ms mean —              read  0.01 (2851 calls), state     0 (4), wal     0 (804, 10.5 KiB),              data  0.01 (800,   19 KiB), of which extend     0 (4 extensions);              device  0.02 ms (29.40%), residual  0.04 ms (70.60%), 3 commit-point misses
  barriers: 8 writers, 223 normal flushes over 1600 commits ( 0.14 syncs/commit, 7.21 commits/sync)
  barrier cycle: 8 writers, 1140.4 barriers/s — fsync  0.23 ms, interval  0.88 ms, idle  0.64 ms (73.20% of the wall clock has no flush in flight); coordinator gather   0.5 post  0.01 gap  0.15 ms/barrier
  buckets: 8 writers, busy 1522.5 ms over 1600 commits — gate_wait 27.30%, gate_hold 8.30%, follower_wait 47.20%, gather_spin 7.30%, fsync 3.50%, post 0.20%, pre-gate residual 6.00% (1604 gate waits, 1414 racing holds)
  gate hold: 8 writers, 1604 holds,  0.08 ms mean —              read  0.01 (6581 calls), state     0 (8), wal  0.01 (1608, 11.7 KiB),              data  0.01 (1600, 20.4 KiB), of which extend     0 (6 extensions);              device  0.02 ms (27.10%), residual  0.06 ms (72.90%), 3 commit-point misses

engine                                    writers    commits/s    committed  conflicts        p50        p95        p99        max
InlaySQL (parallel WAL regions)                 1         9587          200       0.00%    90.77µs   156.67µs   412.87µs     1.18ms
InlaySQL (parallel WAL regions)                 2         8931          400       0.00%   196.57µs   303.95µs   814.76µs     2.18ms
InlaySQL (parallel WAL regions)                 4         8581          800       0.00%   418.89µs   636.64µs     2.01ms     3.67ms
InlaySQL (parallel WAL regions)                 8         8182         1600       0.00%   845.32µs     1.71ms     3.86ms     7.65ms
SQLite (journal, sync=FULL, fullfsync)          1         3238          200       0.00%   300.00µs   335.60µs   462.64µs   1090.00µs
SQLite (journal, sync=FULL, fullfsync)          2         3300          400       0.00%   303.77µs   333.08µs   509.50µs   910.56µs
SQLite (journal, sync=FULL, fullfsync)          4         3517          800       0.00%   274.14µs   347.00µs   461.54µs   636.59µs
SQLite (journal, sync=FULL, fullfsync)          8         3311         1600       0.00%   302.33µs   336.79µs   523.02µs   920.14µs

InlaySQL at 8 writers does 0.85x the work of 1 writer, aborting 0.00% of transactions.
```

## runner-compare.txt

```
date:   2026-11-30T14:28:40Z
commit: 029932e
dirty:  no
rustc:  rustc 1.100.1 (20ddd0171 2026-11-25)
host:   Linux 7.0.0-1020-azure x86_64
docker: 29.4.2
load:   override/unknown logical CPUs at start (max per CPU: off)


=== retrieval: 5000 docs, dim 128, 100 queries, top-10, seed 42 ===

                                       --- vector search ---     |    --- hybrid (vector + text) ---   
engine                              recall@k       p50       p95 |   agree       p50       p95    build
-------------------------------------------------------------------------------------------------------
InlaySQL (HNSW + BM25)                 1.000   97.00us  197.00us |   0.988  175.00us  219.00us     3.4s
DuckDB (exhaustive + fts BM25)         1.000    9.79ms   13.74ms |   0.965   21.92ms   25.63ms    44.7s
DuckDB (vss HNSW + fts BM25)           0.993    8.79ms    9.87ms |   0.957   21.04ms   26.25ms    44.3s
Meilisearch (arroy ANN + built-in ranking, RRF fused by this driver)     0.999    2.36ms    3.39ms |   0.418    7.60ms    9.38ms     2.5s
pgvector (HNSW + ts_rank)              0.988  222.00us  447.00us |   0.457   21.09ms   32.05ms     0.9s
pgvector (exhaustive + ts_rank)        0.999  751.00us    1.07ms |   0.465   22.31ms   33.97ms     0.3s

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
InlaySQL                                                              2387.3  167.00us  388.00us    2.79ms |   1427474.5    1.00us    1.00us    1.00us
InlaySQL (containerised, same volume class as MySQL/PostgreSQL)       2530.0  165.00us  384.00us    2.89ms |   1407150.6    1.00us    1.00us    1.00us
MySQL 8 (innodb_flush_log_at_trx_commit=1, binlog disabled)           4741.7  195.00us  256.00us  497.00us |     12334.8   74.00us  100.00us  136.00us
                                                                   commits-per-fsync: 20003/22064 = 0.91
PostgreSQL 17 (fsync=on, synchronous_commit=on)                       7603.7  127.00us  163.00us  217.00us |     26657.1   34.00us   45.00us   60.00us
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
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    1      2464.5  228.00us  380.00us    1.14ms       0 |      7086.0   74.00us   88.00us   95.00us
                                                                                      commits-per-fsync: 2000/2000 = 1.00
                                                                                      commits-per-fsync (checkpoint-inclusive): 2012/2012 = 1.00
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                    4      2888.6  656.00us    1.59ms   20.00ms       0 |      6754.3  109.00us  205.00us  561.00us
                                                                                      commits-per-fsync: 2008/563 = 3.57
                                                                                      commits-per-fsync (checkpoint-inclusive): 2015/570 = 3.54
InlaySQL (server, its own MySQL wire — inlaysql serve --mysql)                   16      1835.9    2.32ms   13.35ms   44.16ms       0 |      1841.5  251.00us    1.34ms    3.19ms
                                                                                      commits-per-fsync: 2018/257 = 7.85
                                                                                      commits-per-fsync (checkpoint-inclusive): 2023/262 = 7.72
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     1      3845.4  190.00us  309.00us  577.00us       0 |      6508.4   75.00us   88.00us   95.00us
                                                                                      commits-per-fsync: 2003/2232 = 0.90
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)     4      6874.6  313.00us  553.00us  809.00us       0 |      6299.7  132.00us  235.00us  405.00us
                                                                                      commits-per-fsync: 2003/1267 = 1.58
MySQL 8 (server-to-server, innodb_flush_log_at_trx_commit=1, binlog disabled)    16      2898.4  541.00us    1.80ms    2.96ms       0 |      1661.0  116.00us  839.00us    3.18ms
                                                                                      commits-per-fsync: 2003/1125 = 1.78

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

