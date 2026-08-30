# Local core

**State:** `current`

The core is the small application-owned token-counting contract. A consumer supplies text and receives a deterministic numeric preflight count through a synchronous interface without depending on tokenizer-specific public types.

It does not own provider calls, billing, pricing, secret scanning, logging, persistence, credentials, or network access. Provider-reported usage remains the source of billing truth.

## Source

- [Core contract](https://github.com/omiologic/token-counter/blob/main/src/token-counter.ts)
- [Public exports](https://github.com/omiologic/token-counter/blob/main/src/index.ts)
- [Architecture boundary](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#public-contract)
