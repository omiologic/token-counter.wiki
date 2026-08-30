# Browser worker offload

**State:** `proposed`

Browser consumers with proven main-thread pressure may eventually move large token-counting workloads into an optional worker. The worker would retain deterministic counts, explicit asynchronous behavior, content-free errors, and no telemetry or persistence.

No worker exists today, and current bounded browser fixtures complete on the main thread. Worker support should wait for measured demand because it adds another asset lifecycle and another boundary through which model-bound text passes.

## Source

- [Browser verification](https://github.com/omiologic/token-counter/blob/main/test/run-browser-tests.mjs)
- [Large fixtures](https://github.com/omiologic/token-counter/blob/main/test/fixtures/token-counts.json)
- [Security invariants](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#security-invariants)
