# Trusted and safe measurement

**State:** `current`

The fixture suite covers all supported encodings across empty, prose, source-code, structured, Unicode, emoji, mixed-language, special-token, and bounded large inputs. Expected counts are independently checked against the pinned official Python `tiktoken` reference.

Node and browser tests deny relevant runtime capabilities and verify that results, errors, logs, declarations, and exports do not expose input text or token arrays. This supports local preflight measurement, not provider billing parity.

## Source

- [Fixture provenance](https://github.com/omiologic/token-counter/blob/main/test/fixtures/README.md)
- [Known-answer fixtures](https://github.com/omiologic/token-counter/blob/main/test/fixtures/token-counts.json)
- [Parity tests](https://github.com/omiologic/token-counter/blob/main/test/parity.test.mjs)
- [Public-output tests](https://github.com/omiologic/token-counter/blob/main/test/public-output.test.mjs)
