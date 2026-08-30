# Dependency audits

Tokenizer dependencies receive model-bound text and are treated as low-privilege components. Each runtime dependency version must be pinned exactly and reviewed before adoption or upgrade.

| Dependency | Reviewed | Result |
| --- | --- | --- |
| [[Dependency-Audit-js-tiktoken-1.0.21|js-tiktoken 1.0.21]] | 2026-08-30 | Approved behind the package-owned adapter |

An audit covers published artifacts, provenance, package scripts, the runtime dependency graph, bundled encoding data, network and filesystem behavior, environment access, telemetry, content-bearing errors, browser/Node compatibility, and upgrade verification.
