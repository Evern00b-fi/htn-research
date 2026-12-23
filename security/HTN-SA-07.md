# HTN-SA-07 — Stratum bridge: Go profiling pages were served on the metrics and health ports

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| Medium | htn-stratum-bridge up to v1.8.0 | v1.8.1 | — |

**What was wrong.** The bridge included Go's built-in profiling pages, which answer on the same ports as the
metrics and health checks. Those ports listen on every interface in the default configuration. Anyone who could
reach them could read internal runtime details and request CPU-heavy profiles.

**Who was affected.** Bridges whose metrics or health port was reachable from outside. The node and funds were
not affected.

**Fix.** The profiling pages were removed
([commit](https://github.com/HoosatNetwork/htn-stratum-bridge/commit/c12183ebf6ce1bfaa630e6ccd02252491a7751ad),
[release v1.8.1](https://github.com/HoosatNetwork/htn-stratum-bridge/releases/tag/v1.8.1)).

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
