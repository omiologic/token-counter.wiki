# Additional adapters

**State:** `proposed`

The core contract can support future tokenizer implementations for concrete non-OpenAI-compatible needs without changing consumer-facing counting semantics. Possible examples include Hugging Face or provider-specific local estimators.

Only the audited `js-tiktoken` adapter exists today. Additional adapters should be demand-led, separately selectable, locally operable, and supported by their own deterministic parity and supply-chain evidence. The package should not become a universal provider or model catalog.

## Source

- [Core contract](https://github.com/omiologic/token-counter/blob/main/src/token-counter.ts)
- [Current adapter](https://github.com/omiologic/token-counter/blob/main/src/adapters/js-tiktoken.ts)
- [Future-adapter architecture](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#future-adapters)
- [Dependency policy](https://github.com/omiologic/token-counter/blob/main/README.md#dependency-policy)
