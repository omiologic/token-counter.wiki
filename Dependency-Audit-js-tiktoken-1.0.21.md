# `js-tiktoken` 1.0.21 dependency audit

- Reviewed: 2026-08-30
- Decision: approved for adoption behind the package-owned adapter
- Runtime dependency: `js-tiktoken@1.0.21`
- Runtime transitive dependency: `base64-js@1.5.1`
- Lockfile: npm lockfile v3
- Unresolved adoption blockers: none

## Scope and provenance

The review covered npm metadata, published tarballs, the exact upstream source commit declared by npm, runtime dependency manifests, compiled JavaScript, TypeScript source, and bundled encoding modules.

| Package | Provenance | Integrity / source revision |
| --- | --- | --- |
| `js-tiktoken@1.0.21` | npm tarball `https://registry.npmjs.org/js-tiktoken/-/js-tiktoken-1.0.21.tgz`; upstream `https://github.com/dqbd/tiktoken` | npm integrity `sha512-biOj/6M5qdgx5TKjDnFT1ymSpM5tbd3ylwDtrQvFQSu0Z7bBYko2dF+W/aUkXUPuk6IVpRxk/3Q2sHOzGlS36g==`; git commit `4c8b748e07992c00386f3180af5c574b27b65139` |
| `base64-js@1.5.1` | npm tarball `https://registry.npmjs.org/base64-js/-/base64-js-1.5.1.tgz`; upstream `https://github.com/beatgammit/base64-js` | npm integrity `sha512-AKpaYlHn8t4SVbOHCy+b5+KKgvR4vrsD8vbvrbiQJps7fKDTkjkDry6ji0rUJjC0kzbNePLwzxq8iypo41qeWA==`; git commit `88957c9943c7e2a0f03cdf73e71d579e433627d3` |

The root manifest pins `js-tiktoken` exactly and uses an npm override to pin its declared `base64-js` range to `1.5.1`. The lockfile pins both tarball URLs and integrity values.

## Package scripts and dependency graph

`js-tiktoken` declares only `build` and `test`. `base64-js` declares only `build`, `lint`, `test`, and `unit`. Neither published package declares an install lifecycle hook.

```text
@omiologic/token-counter
└── js-tiktoken@1.0.21
    └── base64-js@1.5.1
```

Development build tools are not part of the tokenizer runtime graph.

## Bundled encoding data

The published `js-tiktoken` tarball contains JavaScript modules for all six advertised encodings. Rank payloads are embedded in those modules; normal initialization does not download rank data.

| Published ESM rank module | Bytes | SHA-256 |
| --- | ---: | --- |
| `cl100k_base.js` | 1,090,808 | `0e301a9c7f82e2353bc484be0149b2fb8a6db85d516620a34d06e587efe090bd` |
| `gpt2.js` | 545,324 | `1895031f2ae2257e4e0c7df144cf381b8643001e9957794e4905dba93dec0969` |
| `o200k_base.js` | 2,325,563 | `a9e8a0c1f332c58f1a9cef2f8d7be59b31bb4b42531a3a0a64d9ad3b3d19033b` |
| `p50k_base.js` | 545,821 | `197f696fd9bac22cc36abd75a1a4b4dc9c30c687d1865d82cce40371f8f42185` |
| `p50k_edit.js` | 545,865 | `62c89f2c8d0d7a249d09e5580dd651a88e09d13c9ea0855eadca0531c1a7fd9a` |
| `r50k_base.js` | 545,324 | `1895031f2ae2257e4e0c7df144cf381b8643001e9957794e4905dba93dec0969` |

Upstream generates rank sources during release and includes a generator that fetches source rank files. That generator and the documented dynamic-loading example are not present in the published runtime package and are not invoked by package scripts. Because the generated rank modules are not reconstructible from the declared commit alone, every upgrade must continue to audit and hash the published tarball.

## Prohibited-capability review

Static searches and manual review found:

- no HTTP, HTTPS, socket, WebSocket, or telemetry import in the published runtime;
- no `fetch`, `XMLHttpRequest`, `sendBeacon`, analytics, or dynamic download;
- no filesystem, process spawning, environment-variable, credential, or unrelated configuration access;
- no console logging, persistence API, or input recording; and
- only local rank parsing, text encoding/decoding, regular expressions, maps, typed arrays, and base64 conversion in the counting path.

One dependency behavior requires an adapter guard: `Tiktoken.encode()` can include a matched disallowed special-token substring in an error. The package adapter disables dependency-level special-token rejection for ordinary text and replaces other failures with content-free application-owned diagnostics.

## Browser and Node compatibility

The dependency publishes ESM and CommonJS entries and uses browser-standard primitives. The package emits ESM targeting ES2022, declares Node.js 18 or newer, and has no runtime-specific selection behavior.

## Verification evidence

The review used npm metadata and tarball inspection, upstream source review, static capability searches, hashes of published rank modules, clean installation, dependency-tree inspection, type checking, compilation, Node/browser tests, and denied-network counting checks.

The clean verification resolved `js-tiktoken@1.0.21` and `base64-js@1.5.1`. Type checking and compilation succeeded under Node.js 22.16.0 with npm 11.4.1. npm reported no known vulnerabilities at review time. The complete fixture suite later verified all six encodings against official `openai/tiktoken==0.14.0` in Node and browser environments.

## Upgrade checklist

Before changing either runtime version:

1. Inspect new npm metadata, provenance, integrity, package scripts, and the full runtime dependency graph.
2. Download with scripts disabled and review the exact published files, not only the upstream repository.
3. Compare runtime paths for network, filesystem, environment, telemetry, logging, persistence, and content-bearing errors.
4. Hash and inspect every bundled rank module; reject runtime rank downloads.
5. Update exact pins, transitive overrides, the lockfile, and the audit together.
6. Run clean-install, deterministic parity, Unicode, large-input, browser, Node, offline-denial, and public-output safety tests before adoption.
