# Test performance

Slow test and verification suites waste agent turns and tempt agents to skip checks. Keep every suite fast through profiling and targeted fixes while preserving full coverage, every assertion, and falsifiability (`docs/falsifiable-tests.md`).

## Steps

1. **Profile first.** Measure wall-clock time per suite, per file, and per phase (build, environment startup, page or fixture setup, waits, assertions), alongside host CPU load average versus core count. Done when the top wall-clock limiters are ranked from real timings rather than guesses from source.
2. **Cut the top limiters.** Work down the measured bottlenecks using the levers below, one verifiable change at a time. Keep every assertion, baseline, and behavioral guarantee intact; revert any shortcut that weakens a check or changes rendered behavior. Done when each targeted limiter drops in a focused benchmark.
3. **Tune concurrency without oversubscription.** Parallelize independent files, routes, or isolated browser context groups, bound workers so CPU load stays below core count, and schedule the longest suites, routes, or sweeps first (**LPT**) to eliminate long tails. Keep inner test concurrency off on real-time animation files when outer workers already fill the machine. Done when wall time drops while load average stays below core count and zero timing flakes appear.
4. **Prove the speedup.** Re-measure the full suite uncontended, verify every assertion and baseline still passes, and run modified browser or integration specs three times in a row with zero retries (`docs/falsifiable-tests.md`). Done when before/after wall times, load averages, and clean green results are recorded with zero dropped coverage.

## Levers

- **Lightest runtime per file**: default unit tests to the host runtime (such as Node) and opt into a DOM emulator or real browser only on files that need DOM or layout.
- **Build once per verify run**: when a combined verification script runs multiple suites against the production build, build once up front and share the artifact; keep standalone scripts self-building when invoked alone.
- **Event-driven waits**: replace fixed `waitForTimeout` sleeps and coarse `networkidle` waits with waits on the app's own signals (in-flight request quiet, transition or animation lifecycle listeners that exit early when nothing moves, navigation commit plus a ready flag).
- **Match app thresholds**: align harness settle checks with the exact condition the app uses (visibility ratio, reveal attribute, ready event) so setup never burns timeouts waiting on an unreachable state.
- **In-page loops and coarse fake clocks**: move tight frame-sampling or DOM-inspection loops into one in-page evaluation instead of repeated IPC round-trips, cache computed styles, and advance fake clocks in coarse steps (within the code's frame-delta clamp) to fast-forward timers instead of waiting in real time.
- **Drop O(N²) harness queries**: look up the target control or index directly instead of rescanning the full page or accessibility tree per control, and skip hidden or inert elements.
- **Lossless fast paths**: compare raw buffers (`Buffer.equals`) before decoding images, and skip a redundant confirmation screenshot when the first capture already matches the pinned baseline (falling back to the full stability check on any mismatch or update).
