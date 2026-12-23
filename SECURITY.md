# Security

**Do not report vulnerabilities in a public issue, here or in the Hoosat repositories.**

This repository contains no software that runs on a node. If you find a vulnerability in HTND, report it
privately through GitHub's private vulnerability reporting on the HTND repository:
<https://github.com/HoosatNetwork/HTND/security/advisories/new> (the "Report a vulnerability" button on its
Security tab). The stratum bridge repository has no such channel; use the HTND form for bridge issues as well,
or contact the Hoosat developers privately on the [Hoosat Discord](https://discord.gg/EE5ZcTeuj).

Security-sensitive findings from this work are reported privately to the Hoosat developers and are not described in
this repository. Each is published after a fix is released and a disclosure date is agreed with them.

## Published advisories

Fixed security issues, published after the fix was released and the disclosure was agreed with the Hoosat developers.

| ID | Issue | Severity | Fixed in |
|---|---|---|---|
| [HTN-SA-01](security/HTN-SA-01.md) | HTND: one malformed network message could stop the node before the handshake | High | HTND v2.18.2 |
| [HTN-SA-02](security/HTN-SA-02.md) | HTND: the RPC interface listened on every network interface by default | High | HTND v2.18.2 |
| [HTN-SA-03](security/HTN-SA-03.md) | HTND: one block with an invalid timestamp could stop the node | High | HTND v2.18.3 |
| [HTN-SA-04](security/HTN-SA-04.md) | HTND: a rarely used validation path ignored activated script rules (no practical impact) | Informational | HTND v2.18.2 |
| [HTN-SA-05](security/HTN-SA-05.md) | Stratum bridge: one login message could stop the bridge | High | bridge v1.8.1 |
| [HTN-SA-06](security/HTN-SA-06.md) | Stratum bridge: repeated logins on one connection grew memory without limit | Medium | bridge v1.8.1 |
| [HTN-SA-07](security/HTN-SA-07.md) | Stratum bridge: Go profiling pages were served on the metrics and health ports | Medium | bridge v1.8.1 |

**What to do:** run HTND v2.19.0 or later (required for the November 2026 network upgrade anyway) and stratum
bridge v1.9.0 or later. Both contain every fix on this list.

If something on these pages exposes information that should not be public, open an issue titled
"Please contact me" without details, and the author will get in touch privately.

_AI disclosure: prepared with AI assistance (Claude by Anthropic; cross-reviewed with OpenAI Codex)._
