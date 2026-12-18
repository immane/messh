# Release Guide

## 1. Versioning

- Application releases follow Semantic Versioning `MAJOR.MINOR.PATCH`, pre-releases use
  `-alpha.N`, `-beta.N`, `-rc.N`.
- Independent version identifiers exist for protocols and persisted formats: API `/api/v1`, IPC
  protocol version 1, terminal stream protocol 1, sync protocol 1, vault format 1, workspace/
  theme/sync envelope versions, extension API version 1. Breaking any of these requires a new
  version, migration/compatibility tests, and an ADR.
- Database schema version is tracked via migrations; app upgrades run migrations automatically or
  via explicit command as documented, with backup before destructive migrations.
- Minimum supported upgrade path: previous stable/beta format versions must be opened and migrated
  (or explicitly rejected with recovery guidance), covered by fixture tests. Exact compatibility
  window is defined at beta (for example all v1 beta formats stay compatible through 1.x).

## 2. Channels and Cadence

- **Nightly/dev builds:** CI artifacts from main; not for general users; may break formats.
- **Alpha/beta:** pre-releases for testing; format compatibility within a major version is
  expected once beta starts.
- **Stable:** released after beta exit criteria and sufficient real-world testing (see
  [../roadmap/milestones.md](../roadmap/milestones.md)). Do not label stable because features
  exist.

## 3. Release Artifacts

| Artifact | Contents | Platforms |
| --- | --- | --- |
| `messh` CLI/TUI/daemon archive | `messh` binary, completions, docs | macOS arm64/x86_64, Linux x86_64/arm64 (when CI passes), Windows x86_64 |
| Desktop bundles | Tauri `.dmg`/`.app` (macOS), `.msi`/NSIS (Windows), `.deb`/`.rpm`/`.AppImage` (Linux) | Platform CI matrix |
| Web assets | Built static frontend embedded/served by daemon | Served by all binaries; packaged with desktop |
| Optional packages | Future Homebrew/winget/AUR/apt repos | Only after signing/publishing setup is approved |
| Checksums/signatures | `SHA256SUMS`, detached signatures where signing keys exist | All artifacts |
| SBOM | CycloneDX from Cargo and pnpm (if tooling available) | Per release |
| Sources | Git tag + archive | All |

Naming: `messh-v<version>-<target-triple>.tar.gz`/`.zip`, desktop `messh_<version>_<arch>.<ext>`.
No auto-publishing/pushing in autonomous development; releasing to registries/stores requires
explicit human authorization and configured credentials.

## 4. Signing and Trust

- macOS: Developer ID signing + notarization required for distributed stable/beta builds when
  credentials are available; otherwise clearly label unsigned builds and document Gatekeeper
  bypass risks. Never claim notarized without evidence.
- Windows: Authenticode signing when certificate configured; otherwise document SmartScreen
  impact.
- Linux: checksums and optional detached GPG signatures; package signing per repository.
- Checksums are generated from final artifacts and published alongside them.
- Tauri updater/silent auto-update is **not** enabled for beta unless implemented and reviewed
  (signing keys, update server, rollback); manual download/install is the default.

## 5. Pre-Release Checklist

1. All milestone/task acceptance criteria for the release are met; progress tracker updated.
2. Full test suites pass on required CI matrix; security audits (`cargo audit`, `cargo deny`,
   `pnpm audit`) reviewed; no known unresolved critical/high vulnerability without documented
   mitigation.
3. Threat model/security docs updated; no secrets or private test artifacts in tree (`git grep`
   checks, license files complete, third-party notices).
4. Version bumped consistently (Cargo workspace, Tauri config, package.json, app metadata).
5. `CHANGELOG.md` updated with user-visible changes, security fixes, breaking changes, and
   migration notes; known limitations updated in
   [../roadmap/known-limitations.md](../roadmap/known-limitations.md).
6. User/developer docs updated; screenshots/demo workflows current; CLI `--version`,
   `/api/v1/info`, `messh doctor` report the release version.
7. Database/format migration fixtures pass from every supported prior release; upgrade and
   rollback behavior verified (backup preserved; older app refusing newer schema safely).
8. Packaging builds on each platform; artifacts smoke-tested on clean environments/user accounts
   (install, first run, vault create/unlock, fixture SSH connect, TUI/web/desktop launch, upgrade
   from previous release).
9. Checksums, SBOM, signatures (if signing configured) generated and verified.
10. Release notes drafted in English, including checksum links, install instructions, known
    issues, and security reporting contact.
11. Tag created locally and commit history reviewed; no secrets/large binaries committed.
12. Final human approval for publishing when external accounts/registries are involved.

## 6. Release Procedure

1. Ensure clean working tree and green CI on the release commit.
2. Update version/changelog/docs in a release commit; run full validation locally where possible.
3. Create annotated tag `v<version>`; build artifacts via CI matrix (or documented local build
   scripts when CI unavailable).
4. Generate checksums/SBOM/signatures; run artifact smoke tests and upgrade test from previous
   version.
5. Prepare draft release notes; attach artifacts/checksums/SBOM.
6. With explicit authorization, publish release and update package channels; otherwise leave
   draft/local artifacts and report required human steps.
7. Verify download/install from published location if published; record result in progress log.
8. Announce only after verification; add post-release monitoring issue for user reports.

## 7. Rollback and Yanking

- Never delete published artifacts silently; mark a release as yanked/deprecated and publish a
  fixed patch version with clear notes if a severe bug/security issue is found.
- Users can reinstall a previous version; data/schema downgrade is not guaranteed. Backups and
  export of hosts/workspaces/themes are recommended before upgrades; document recovery steps.
- If a release introduces a bad migration, provide a forward-fix migration; do not ask users to
  edit the database manually without documented safe procedure.

## 8. Post-Release

- Monitor issue reports/security disclosures through documented channels.
- Record release evidence (CI run IDs, smoke test notes, checksums) in progress docs.
- Schedule patch releases for critical fixes; keep changelog and known limitations current.
