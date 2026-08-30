# Cross-runtime portability

**State:** `current`

The package exposes the same ESM counting contract to Node.js and browser consumers. The emitted code targets ES2022, supports Node.js 18 or newer, and is tested in a local headless browser with the same fixtures used by Node.

Runtime packaging may differ, but the count for the same text and encoding must not. Browser consumers currently bundle the package and its local encoding data into their application.

## Source

- [Package configuration](https://github.com/omiologic/token-counter/blob/main/package.json)
- [Browser test entry](https://github.com/omiologic/token-counter/blob/main/test/browser-parity-entry.mjs)
- [Browser test runner](https://github.com/omiologic/token-counter/blob/main/test/run-browser-tests.mjs)
