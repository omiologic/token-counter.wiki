# Deterministic selection

**State:** `current`

Consumers can select a supported encoding directly or resolve an exact provider/model pair through a small local registry. Explicit encoding wins, exact model mapping comes next, and a caller-provided fallback is used only when selection cannot otherwise resolve.

Unknown, partial, or case-mismatched inputs fail safely. The registry does not guess, fetch a model catalog, perform routing, or include pricing and capability data.

## Source

- [Descriptor contract](https://github.com/omiologic/token-counter/blob/main/src/token-counter.ts)
- [Selection registry](https://github.com/omiologic/token-counter/blob/main/src/registry.ts)
- [Registry tests](https://github.com/omiologic/token-counter/blob/main/test/registry.test.mjs)
