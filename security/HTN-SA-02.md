# HTN-SA-02 — HTND: the RPC interface listened on every network interface by default

| Severity | Affected | Fixed in | CVE |
|---|---|---|---|
| High (CVSS 3.1: 8.2) | HTND v1.0.0 to v2.18.1 | v2.18.2 | CVE-2026-162871 |

**What was wrong.** Without an explicit `--rpclisten` setting, HTND opened its RPC port on every network
interface, not only on the local machine. RPC has no password. The node guide also said that `--saferpc`
makes RPC local; it does not, it only turns off some commands. A node on a machine without a firewall therefore
offered its RPC interface to the whole internet.

**Who was affected.** Operators who did not set `--rpclisten` and had no firewall in front of the RPC port.
Wallets and funds were not exposed through this; the open interface could be
used to load the node or, without `--saferpc`, to run its administrative commands, such as shutting it down.

**Fix.** RPC now listens only on the local machine unless configured otherwise, and the guide, sample
configuration and service files were corrected
([commit](https://github.com/HoosatNetwork/HTND/commit/8bc25e0d9a3d6a9c23d5bf3dc776b9444a02d9c0),
[release v2.18.2](https://github.com/HoosatNetwork/HTND/releases/tag/v2.18.2)).

**Other projects.** kaspad, from which HTND is derived, has the same default up to its latest release
(v0.12.23); its developers consider it deprecated and plan no fix. Other projects built on kaspad should check
their RPC listen default.

**What to do.** Upgrade. If you set `--rpclisten` to a public address on purpose, keep the port behind a
firewall or allow-list and use `--saferpc`; from v2.18.3 also limit the allowed client
addresses with `--rpcallowip`.

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
