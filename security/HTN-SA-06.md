# HTN-SA-06 — Stratum bridge: repeated logins on one connection grew memory without limit

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| Medium | htn-stratum-bridge up to v1.8.0 | v1.8.1 | — |

**What was wrong.** A client could log in again and again on one connection with different worker names. Each
login added statistics entries that were never removed, so bridge memory and the metrics output grew for as long
as the connection stayed open.

**Who was affected.** Bridges reachable by untrusted miners. The node and funds were not affected.

**Fix.** The number of logins per connection is now limited
([commit](https://github.com/HoosatNetwork/htn-stratum-bridge/commit/5efe2ab52c331386c393dcb67e69019488608b85),
[release v1.8.1](https://github.com/HoosatNetwork/htn-stratum-bridge/releases/tag/v1.8.1)).

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
