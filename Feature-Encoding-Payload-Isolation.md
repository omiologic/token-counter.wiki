# Encoding payload isolation

**State:** `planned`

The intended capability lets a consumer targeting one encoding avoid carrying unrelated tokenizer vocabularies. Encoding data can be much larger than the wrapper, especially for browser and CDN use.

The current adapter makes all supported encodings available through one dependency path. Reproducible bundle analysis must first prove whether public encoding subpaths, internal chunks, or another stable boundary can isolate payloads without exposing brittle dependency internals.

## Source

- [Current adapter](https://github.com/omiologic/token-counter/blob/main/src/adapters/js-tiktoken.ts)
- [Supported encodings](https://github.com/omiologic/token-counter/blob/main/src/token-counter.ts)
- [Package configuration](https://github.com/omiologic/token-counter/blob/main/package.json)
