# Composable package surface

**State:** `planned`

The intended package surface lets consumers choose a convenient default entry or import the dependency-independent core and JavaScript adapter separately from one versioned package. This avoids loading adapters a consumer did not select without creating multiple package lifecycles.

Today the package exposes one root entry. The next surface is expected to provide root, `/core`, and `/js` imports. A separate browser entry is useful only if it develops distinct behavior.

## Source

- [Current package exports](https://github.com/omiologic/token-counter/blob/main/package.json)
- [Current public exports](https://github.com/omiologic/token-counter/blob/main/src/index.ts)
- [Architecture contract](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#public-contract)
