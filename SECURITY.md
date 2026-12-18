# Security Policy

## Reporting a Vulnerability

Do **not** open a public issue containing exploit details, credentials, private keys, vault files,
or unredacted terminal data.

Report vulnerabilities privately to the project maintainer using one of these channels, in order of
preference:

1. The repository hosting platform's private vulnerability reporting / security advisory feature.
2. Direct private contact with the maintainer through the repository's listed maintainer contact
   channel.

If no private channel is currently configured, open a minimal public issue asking the maintainer
to establish private contact, without disclosing technical details.

Include (redacted where necessary):

- Affected version/commit and interface (CLI, TUI, web, desktop, daemon, sync, extension, nxa).
- Description of the vulnerability and impacted security property.
- Reproduction steps or proof-of-concept using generated fixtures/test accounts only.
- Impact assessment and suggested fix if known.
- Whether the issue is already public or known to others.

Never include real passwords, private keys, passphrases, OAuth tokens, vault backups, or personal
host/terminal data.

## Scope

In scope: messh code, formats, protocols, daemon/IPC/web server, desktop wrapper, extension host,
sync machinery, docs scripts/tools, and release artifacts in this repository. Third-party
dependencies should be reported to their maintainers (and noted to messh if it affects messh);
provider services (GitHub, Google, WebDAV servers) are out of scope.

Security-sensitive areas include: vault cryptography and key handling; host-key verification;
credential handling/redaction; local IPC and loopback web auth (tokens, sessions, Origin/Host,
CSRF/CSP); session ownership and terminal stream/escape handling; SFTP path/symlink safety;
forwarding bind restrictions; sync encryption/merge/conflicts/rollback; extension permissions and
protocol isolation; nxa prompt-injection boundaries and approvals; supply chain/build/release
integrity.

## Handling Expectations

- Maintainer will acknowledge receipt privately, assess severity, and coordinate a fix and
  disclosure timeline with the reporter.
- Please allow reasonable time for investigation and remediation before public disclosure.
- Reporter credit will be offered unless anonymity is requested.
- No bug bounty or payment is promised unless separately announced in writing.
- Fixed vulnerabilities receive regression tests and a changelog entry; supported versions at beta
  are documented in release notes. Do not include secrets or exploit details in public release
  notes before users have a reasonable opportunity to update.

## Security Documentation

Design and threat model: [`docs/security/`](docs/security/). Known limitations:
[`docs/roadmap/known-limitations.md`](docs/roadmap/known-limitations.md). Contributing security
fixes: [`docs/development/contributing.md`](docs/development/contributing.md).
