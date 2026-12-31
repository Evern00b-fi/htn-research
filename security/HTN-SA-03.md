# HTN-SA-03 — HTND: one block with an invalid timestamp could stop the node

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| High (CVSS 3.1: 7.5) | HTND v2.0.0 to v2.18.2, and v1.8.2 | v2.18.3 | CVE-2026-162866 |

**What was wrong.** A block header carries a time stamp. HTND accepted any value from the network, including
negative and out-of-range ones. When the node then computed the block's hash, the code refused such a value and
stopped the program instead of rejecting the block. The hash is computed before any other check, so a connected
peer could stop the node with one malformed block that needed no mining work, repeatedly.

**Who was affected.** Every node with peer connections. Funds, the chain and stored data were not affected.
Releases v1.0.0 to v1.7.0 were not affected; the later v1.8.2 tag was.

**Fix.** Hashing handles every value again, and out-of-range timestamps are rejected when the message arrives
([commit](https://github.com/HoosatNetwork/HTND/commit/c550c2e778e8e4bcbdb232fc4e9c40f1c3d81bbf),
[release v2.18.3](https://github.com/HoosatNetwork/HTND/releases/tag/v2.18.3)).

**What to do.** Upgrade to v2.19.0 or later.

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
