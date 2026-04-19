# Software Quality And Performance Reference

Use this reference when the loop involves code quality, correctness, latency, throughput, memory use, reliability, or developer workflow.

## Boundaries

Default forbidden surface:

- Security checks
- Authentication and authorization behavior
- Production deployment settings
- Data migrations
- User data deletion paths

## Required Baseline

Record:

- Current test command and status
- Benchmark command and status, if optimizing performance
- Relevant inputs, fixtures, and environment details
- Existing behavior that must be preserved
- Representative workload, cache and warmup policy, and artifact paths

## Promotion Gates

- Relevant tests pass.
- Benchmark improves beyond expected noise.
- Repeated benchmark runs report median and tail values, such as p95, when applicable.
- No correctness regression in edge cases.
- Change is maintainable and scoped to the hypothesis.
- Observability or error behavior does not degrade.
- Microbenchmark gains count only if they improve the real path or the user accepts the microbenchmark as the target.

## Failure Patterns

- Microbenchmark improvement that does not affect the real path.
- Faster code that skips validation or error handling.
- Refactors that change behavior without explicit acceptance.
- Measurements taken with warm caches or stale outputs.
- Ignoring variance and reporting one lucky run.
- Changing benchmark inputs, cache state, or environment between baseline and candidate.
