# @omiologic/token-counter

Portable, local-first token measurement for JavaScript and TypeScript applications.

The package owns a small counting contract while audited adapters handle model-specific tokenization. Counting stays offline, input text is not logged or persisted, and local results are preflight measurements rather than provider billing truth.

## Wiki

- [[Features]] — current, planned, and proposed capabilities
- [[Dependency-Audits]] — reviewed tokenizer dependencies and upgrade evidence
- [Source repository](https://github.com/omiologic/token-counter)
- [Architecture](https://github.com/omiologic/token-counter/blob/main/ARCHITECTURE.md)

## Current status

The initial synchronous `js-tiktoken` implementation, deterministic encoding selection, Node/browser parity suite, offline verification, and content-safe output checks are implemented locally. The package remains private and has no selected release version.
