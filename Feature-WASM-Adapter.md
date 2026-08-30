# WASM adapter

**State:** `proposed`

An optional WASM adapter may help large workloads if measurements show a meaningful performance or memory benefit over the JavaScript adapter. It would remain behind the application-owned counting boundary and require independent parity and supply-chain evidence.

No WASM adapter exists today. Any future binary and loader must be explicitly selected and locally hosted or bundled; the package must not introduce hidden runtime downloads.

## Source

- [Adapter architecture](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#js-tiktoken-adapter)
- [Local-first architecture](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#2-local-first-and-offline)
- [Current JavaScript adapter](https://github.com/omiologic/token-counter/blob/main/src/adapters/js-tiktoken.ts)
