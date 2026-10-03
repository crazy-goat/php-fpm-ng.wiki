# Roadmap (main)

Goal: a stable, usable release of php-fpm-ng on `main`. The `async` branch is separate (see [[Async Plan]]).

Deployment target: the gateway pool mostly runs behind a reverse proxy, sometimes directly exposed. Hardening covers both.

| Milestone | Theme | Contents |
|---|---|---|
| v0.13.0 (released 2026-10-03, [notes](https://github.com/crazy-goat/php-fpm-ng/releases/tag/v0.13.0)) | Minimal php-src patches, gateway hardening, CI and packaging | Patch removal (#589, #590, #591, #592, #575); gateway fixes (#594, #595, #533, #534, #593, #537); flaky tests and CI (#567, #527, #544, #569); package license text (#581); #561; package gate pins skips by name (#678) |
| v0.14.0 | Backpressure, docs truth, framework coverage | #596, #601, #602, #545, #583, #584, #586, #398 |
| v0.15.0 | Packaging | #425, #429, #430, #431 |
| backlog | Not planned yet | #191, #254, #580, #585 |

## Decisions

- 2026-10-03: drop php-src patches that main does not need (perf-only and dead ones: 0002-0005; 0001 GH-18956 is reported upstream and is removed if that does not break much).
- 2026-10-03: async-only code and tasks move to the `async` milestone and branch; main stays free of them.
