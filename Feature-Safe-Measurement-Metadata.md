# Safe measurement metadata

**State:** `proposed`

A possible future result could return approved numeric and encoding metadata alongside the token count. This may help observability integrations while keeping input text, token arrays, provider accounting, pricing, and persistence policy outside the package.

The current numeric-only `count()` result remains preferred. A richer result should be added only when a real consumer needs it and the metadata can remain dependency-independent and content-safe.

## Source

- [Current contract](https://github.com/omiologic/token-counter/blob/main/src/token-counter.ts)
- [Possible contract extensions](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#public-contract)
- [Output-safety tests](https://github.com/omiologic/token-counter/blob/main/test/public-output.test.mjs)
