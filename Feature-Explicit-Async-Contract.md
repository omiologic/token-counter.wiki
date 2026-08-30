# Explicit async contract

**State:** `proposed`

A future adapter that genuinely requires asynchronous initialization or execution may need its own `AsyncTokenCounter` contract. Sync and async behavior should stay explicit rather than returning `number | Promise<number>` from one method.

The current JavaScript adapter is synchronous and local. Asynchrony must not become a way to conceal remote calls, runtime downloads, or unnecessary I/O.

## Source

- [Current synchronous contract](https://github.com/omiologic/token-counter/blob/main/src/token-counter.ts)
- [Possible async extension](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#public-contract)
- [Local-first architecture](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#2-local-first-and-offline)
