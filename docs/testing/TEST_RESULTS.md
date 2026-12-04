# Test Results — MetaTrader5-Phase1

**Record date:** 2026-12-04  
**Project:** MetaTrader5-Phase1  
**Repository:** [GOZARESH](https://github.com/Mohammad8917/GOZARESH)  
**Status:** Recorded test outcomes; this document does not constitute overall Phase 1 acceptance.

## Acceptance rules

- Record only outcomes supported by the captured test output.
- Keep the intended test duration distinct from the duration actually completed and accepted.
- Preserve failed attempts as historical evidence and clearly identify corrected reruns.
- Do not infer autonomous client reconnection from a test that restarts the terminal process.
- A PASS applies only to the named test and its tested conditions.

## Recorded results

| Test | Recorded outcome | Scope and qualification |
|---|---:|---|
| Pytest suite | **99/99 PASS** | Captured run: 99 tests passed in 2.91 s. |
| Line and branch coverage | **100.00%** | Captured report: 507 statements, 0 missed; 160 branches, 0 partial. This is coverage for the collected test suite, not proof that every real broker/network scenario is covered. |
| Live MT5 probe and symbol discovery | **PASS** | Live terminal/broker connection succeeded; 263 symbols were discovered. |
| 10-minute read test | **599 successful reads, 0 failures** | Captured run. |
| 30-minute read/resource test | **1,795 successful reads, 0 failures** | Captured run; no timestamp reversals. tracemalloc reported Python current/peak memory of 5.58 MB. Process Working Set changed from 34.23 MB to 15.97 MB (−18.26 MB). |
| Continuous stability test | **2 hours accepted: 7,184 successful reads, 0 failures** | The script was configured for 6 hours, but the run was stopped after 2 hours by agreement and those 2 hours were accepted. This is **not** a completed 6-hour test. |
| Manual MT5Client reconnect scenario | **PASS (one manual scenario)** | Terminal interruption was detected, client entered disconnected state, and reconnect succeeded after the terminal was reopened. This does not establish repeated autonomous reconnect reliability across all conditions. |
| Terminal restart recovery | **20/20 PASS** | Corrected automated run. A preceding attempt failed because the test used unsupported/non-read-only account_info; retain that failed attempt as superseded historical evidence. This test restarts the terminal process and is not equivalent to testing every internal client reconnect path. |
| Network recovery smoke test | **3/3 PASS** | Captured earlier run; firewall cleanup reported true. |
| Network recovery stress test | **100/100 PASS** | 100 completed, 100 passed, 0 failed; firewall cleanup true; resource guardrails passed. Recovery mean 5.64 s, median 5.231 s, minimum 3.209 s, maximum 55.332 s. |

## Notable observations

- Network recovery cycle 95 took **55.332 seconds** and still passed; the following cycle 96 recovered in 5.268 seconds. Preserve this outlier for investigation rather than hiding it in the average.
- Excluding cycle 95, the other 99 cycles averaged approximately 5.138 seconds, based on the recorded summary.
- In the 100-cycle run, sampled endpoint resource values were: Private Memory 78.6 MB to 82.9 MB (+4.27 MB), Handles 663 to 680 (+17), Threads 26 to 29 (+3). Peak increases among cycle samples were +5.422 MB Private Memory, +45 Handles, and +5 Threads.
- Resource readings in the 100-cycle test were sampled at cycle boundaries; they do not prove that no higher transient peak occurred between samples. tracemalloc was reported in the separate 30-minute test, not in the 100-cycle report.

## Overall interpretation

The listed tests provide strong positive evidence for the specific scenarios recorded above. They do **not** by themselves establish full Phase 1 acceptance, complete six-hour stability, exhaustive broker/network failure coverage, or all autonomous MT5Client reconnect behavior. Any remaining acceptance criteria must be tested separately.

## Evidence location and provenance

The detailed console transcripts are preserved in the repository's existing [README.md](../../README.md). The 100-cycle JSON report was reported at the local Windows path mt5_network_recovery_100_20261204_174537.json; its presence in this Git repository has not been verified, so it is not represented as a committed artifact here. The exact source-code commit used for every captured run was not established in the available transcript and is therefore left unspecified.
