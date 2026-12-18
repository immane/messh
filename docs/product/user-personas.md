# User Personas

Personas guide prioritization and acceptance tests. They are not marketing profiles; each lists
concrete workflows and product implications.

## 1. DevOps Engineer — "Maya"

- **Context:** Manages 40–200 Linux servers across environments; works from a laptop and occasionally
  from a bastion host.
- **Goals:** Connect quickly, keep hosts organized, reuse keys safely, run the same commands across
  environments, synchronize configuration between laptop and workstation.
- **Pain points:** Re-typing SSH config; clients that force cloud accounts; losing sessions when a
  window closes; unclear host key warnings.
- **Key workflows:** Host search and connect; persistent daemon sessions; jump hosts and local
  forwarding; SFTP edits; encrypted sync via GitHub Gist or WebDAV; snippets.
- **Product implications:** Fast keyboard-first navigation, reliable session detach/attach, clear
  known-hosts UX, import from OpenSSH config, transfer queue, non-sensitive export.

## 2. Backend Developer — "Sam"

- **Context:** Uses a terminal daily, edits remote files, runs test suites over SSH, uses an AI
  coding agent for diagnostics.
- **Goals:** Rich terminal workspace with splits and tabs; remote file editing that detects external
  changes; optional AI assistance for reading logs and inspecting configuration.
- **Pain points:** Copying logs manually into an AI chat; agents that ask for raw SSH keys; brittle
  remote editing that overwrites files.
- **Key workflows:** Dockview workspace with terminal + SFTP + nxa panel; snippet execution;
  authorized nxa remote inspection with command approval; remote edit with conflict detection.
- **Product implications:** Workspace persistence, SFTP safe replacement, scoped nxa capabilities,
  audit trail, prompt-injection resistance, file-diff approval UI.

## 3. Security-Conscious Systems Administrator — "Alex"

- **Context:** Runs regulated infrastructure; refuses to store keys in third-party clouds; reviews
  every outbound connection.
- **Goals:** Strong local encryption, explicit host verification, no silent credential exposure,
  auditable extension permissions, recoverable vault, offline operation.
- **Pain points:** SSH clients that silently disable host verification, plaintext config files,
  plugins with full shell access, opaque sync behavior.
- **Key workflows:** Vault initialization with recovery key; key rotation; backup and restore;
  changed-fingerprint rejection; extension permission review; local folder sync on encrypted disk;
  audit log review.
- **Product implications:** Host key changes always fail closed; no raw key APIs; capability-scoped
  extensions; structured audit log; no telemetry; clear limitations of device removal and memory
  zeroization.

## 4. Power User / Extension Developer — "Rin"

- **Context:** Customizes themes, keybindings, and layouts; builds automation around messh.
- **Goals:** Stable APIs, extension SDK, theme/workspace import/export, scriptable CLI with JSON
  output, predictable resource limits.
- **Pain points:** Unstable private interfaces, themes that execute code, unclear protocol versions.
- **Key workflows:** Write a declarative theme; build an out-of-process extension with a custom
  panel and command; script host/session operations with `messh --json`; run a mock nxa adapter.
- **Product implications:** Versioned APIs and manifests, theme schema validation, capability
  declarations, SDK documentation, deterministic CLI output.

## 5. Occasional User — "Jordan"

- **Context:** Connects to a handful of servers monthly; not an SSH expert.
- **Goals:** Understand host key prompts; store a password or key securely; remember hosts; recover
  from a forgotten vault password.
- **Pain points:** Cryptic fingerprints, losing access after forgetting a password, intimidating
  configuration.
- **Key workflows:** First-run setup; add host with password; inspect and accept a fingerprint;
  recovery key setup; restore on a new device; basic file download.
- **Product implications:** Plain-language security prompts with details, guided vault setup,
  recovery-key emphasis, sensible defaults, accessible UI, desktop and web interfaces.

## Priority Rules

When requirements conflict:

1. Security and data preservation (Alex, Jordan) take precedence over convenience.
2. Reliable core SSH and session behavior (Maya, Sam) takes precedence over secondary polish.
3. Extensibility and customization (Rin) must not weaken core security boundaries.
4. Accessibility and keyboard efficiency apply to all personas.
