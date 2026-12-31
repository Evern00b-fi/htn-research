# HTN-SA-05 — Stratum bridge: one login message could stop the bridge

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| High (CVSS 3.1: 7.5) | htn-stratum-bridge V1.0.0 to v1.8.0 | v1.8.1 | CVE-2026-162876 |

**What was wrong.** The bridge shortened over-long miner addresses at a fixed byte position. That could cut a
multi-byte character in half. The broken text was then used as a label in the bridge's statistics, the
statistics library refused it with a panic, and nothing caught the panic, so the whole bridge exited. One login
message from any client that could reach the stratum port was enough.

**Who was affected.** Bridges whose stratum port was reachable by untrusted miners, for example public pool
endpoints. When the bridge stopped, every connected miner was disconnected. The node and funds were not affected.

**Fix.** Shortened addresses are accepted only if they are still valid, and a panic in one connection now drops
only that connection ([commit](https://github.com/HoosatNetwork/htn-stratum-bridge/commit/836bb34176839e16dcc0616fcd039698c448ad83),
[release v1.8.1](https://github.com/HoosatNetwork/htn-stratum-bridge/releases/tag/v1.8.1)).

**Other projects.** The original kaspa-stratum-bridge, from which this bridge is derived, appears to shorten
addresses the same way (found by reading its code, not tested). Bridges derived from it should check this code.

**What to do.** Upgrade to v1.9.0 or later.

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
