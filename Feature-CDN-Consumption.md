# CDN consumption

**State:** `planned`

The intended distribution path allows static sites, demos, and playgrounds to load exact-version immutable ESM artifacts through a CDN using the same logical package surface as npm consumers. Selected assets should be independently cacheable, with integrity metadata where supported.

CDN distribution does not change the local-first boundary. The library must not fetch tokenizer code or encoding data implicitly, and security-sensitive consumers must be able to vendor or bundle the same artifacts locally. Floating `latest` URLs are not recommended for production.

## Source

- [Local-first architecture](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md#2-local-first-and-offline)
- [Package configuration](https://github.com/omiologic/token-counter/blob/main/package.json)
- [Dependency policy](https://github.com/omiologic/token-counter/blob/main/README.md#dependency-policy)
