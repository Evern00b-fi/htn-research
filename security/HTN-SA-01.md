# HTN-SA-01 — HTND: one malformed network message could stop the node before the handshake

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| High (CVSS 3.1: 7.5) | HTND v1.0.0 to v2.18.1 | v2.18.2 | CVE-2026-162870 |

**What was wrong.** When HTND received a message of one particular type, the code that converts it into the
node's internal format called itself instead of the next step, endlessly. The Go runtime stops a program whose
call stack overflows, so the whole node exited. Incoming messages are converted before the node checks who sent
them or whether the message type belongs on that connection, so any computer that could open a connection to
the node could trigger it with one small message, repeatedly.

**Who was affected.** Every node that accepts incoming peer connections (the default) or has its RPC port
reachable by others. Funds, the chain and stored data were not affected; the node only stopped.

**Fix.** The converter now calls the correct function, and a test guards it
([commit](https://github.com/HoosatNetwork/HTND/commit/46497156c10bebb6b418d2bb82caf0d09c8de2dc),
[release v2.18.2](https://github.com/HoosatNetwork/HTND/releases/tag/v2.18.2)).

**Other projects.** HTND inherited this line from kaspad, where it was present in v0.9.0 to v0.12.17 and was
removed in 2024. Other projects built on that kaspad code should check the same function.

**What to do.** Upgrade to v2.19.0 or later.

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
