# HTN-SA-04 — HTND: a rarely used validation path ignored activated script rules

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| Informational | HTND v2.18.0 to v2.18.1 | v2.18.2 | — |

**What was wrong.** One helper that checks transactions with some inputs unknown to the node used the script
rules of the original network, not the rules activated later. Once ML-DSA-44 signatures were active, a valid
transaction could have been judged differently on that path than on the normal one.

**Who was affected.** Nobody in practice: the path was reachable only in a special node state, and only after an
activation that no network had scheduled at the time.

**Fix.** [Commit](https://github.com/HoosatNetwork/HTND/commit/565dfbd49b75651cd3ef9a7271955b07ade213bb) in
[v2.18.2](https://github.com/HoosatNetwork/HTND/releases/tag/v2.18.2).

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
