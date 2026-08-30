# Audited JavaScript adapter

**State:** `current`

`JsTiktokenCounter` provides OpenAI-compatible counting behind the core contract. It uses exactly pinned `js-tiktoken` code and locally bundled encoding data while keeping dependency types and content-bearing dependency diagnostics out of the public API.

Dependency adoption and upgrades require renewed source, package-script, dependency, bundled-data, network, filesystem, environment, telemetry, and parity review.

## Source

- [Adapter](https://github.com/omiologic/token-counter/blob/main/src/adapters/js-tiktoken.ts)
- [Adapter tests](https://github.com/omiologic/token-counter/blob/main/test/js-tiktoken.test.mjs)
- [[Dependency-Audit-js-tiktoken-1.0.21|js-tiktoken 1.0.21 audit]]
