# Test Evidence Register — MetaTrader5-Phase1

**Last updated:** 2026-12-04  
**Primary transcript archive:** [README.md](../../README.md)  
**Companion summary:** [TEST_RESULTS.md](./TEST_RESULTS.md)

This register indexes the test evidence captured in the README transcript. It deliberately distinguishes repository records from local artifacts whose presence in Git has not been verified.

| Evidence item | Recorded artifact / output | Verification status |
|---|---|---|
| Pytest and coverage | Console output in README: 99 passed; 507 statements; 160 branches; 100.00% line/branch coverage | Transcript recorded |
| Live MT5 probe | Console output showing broker connection and 263 discovered symbols | Transcript recorded |
| 10-minute read test | Console output: 599 reads, 0 failures | Transcript recorded |
| 30-minute read/resource test | Console output: 1,795 reads, 0 failures; tracemalloc current/peak 5.58 MB | Transcript recorded |
| Two-hour continuous test | Console output for Hour 1 and Hour 2; cumulative 7,184 reads, 0 failures | Two hours accepted; six-hour target not completed |
| Manual client reconnect | Console output for one terminal interruption and subsequent reconnect | One manual scenario recorded |
| Terminal restart recovery | Corrected 20-cycle run and JSON filename mt5_recovery_20_cycles_20261204_173205.json | 20/20 PASS recorded; actual JSON file not independently verified in repository |
| Three-cycle network recovery | Console output: 3/3 PASS | Transcript recorded |
| 100-cycle network recovery | Console summary and filename mt5_network_recovery_100_20261204_174537.json | 100/100 PASS recorded; actual JSON file not independently verified in repository |

## Evidence preservation rules

1. Keep original console output and JSON reports unchanged whenever possible.
2. When adding a report artifact, include its exact relative repository path, test command, date/time, source commit, and test environment.
3. Do not label the configured six-hour test as a six-hour pass; the accepted evidence is two hours.
4. Keep the initial failed 20-cycle attempt in the historical record and mark the corrected 20/20 run as the accepted rerun.
5. Keep the 55.332-second cycle-95 recovery outlier visible.
6. Do not claim that a local JSON report is committed until its repository path is confirmed.
7. Update this register when new test evidence is generated; do not silently overwrite prior results.
