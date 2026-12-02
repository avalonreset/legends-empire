# Changelog

Notable changes to claude-empire are recorded here using
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) categories and
[Semantic Versioning](https://semver.org/). Git history retains the detailed
implementation record for older releases.

## [Unreleased]

## [0.4.4] - 2026-12-02

- Ship top-level `cto-legends.com` module spec and agent governance README links, and standardize release artifact checksums.

## [0.4.3] - 2026-11-22

- Sync vendored `cto-legends` router skill pin (`69ddc4f68faa`), enforce LF line endings via `.gitattributes`, and standardize release artifact checksums.

## [0.4.2] - 2026-11-21

Public release. Ships the Seven Provinces starter framework (`Work`, `Money`, `Craft`, `Home`, `People`, `Self`, `Ambition`) inside `templates/vault/wiki/` and refreshes the README and outlined Legends Font SVG design cards.

### Added

- Added the Seven Provinces starter pages (`wiki/work/Work.md`, `wiki/money/Money.md`, `wiki/craft/Craft.md`, `wiki/home/Home.md`, `wiki/people/People.md`, `wiki/self/Self.md`, and `wiki/ambition/Ambition.md`) to `templates/vault/wiki/` and `_BOOTSTRAP_COMMON_PATHS`, each pre-structured with `## The Map` and `## The Blueprint` and indexed in `templates/vault/wiki/index.md`.
- Added `scripts/render_cards.py` and the outlined Legends Font SVG design card suite under `assets/cards/r1/`.

### Changed

- Refreshed `README.md` around plain-english vault operations, the shipped Seven Provinces starter framework, source-cited research intake, instant vault search, ontology fact queries, and vault stewardship.

## [0.4.1] - 2026-11-21

Public release. Health pass over 0.4.0 plus multi-vendor entry checks, ontology and lint performance hardening, and native Windows test isolation.

### Added

- Added `steward entry-audit` to audit multi-vendor entry harnesses (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md`, and configured `~/...` shims): `@path` import chains (depth cap 8, cycle-safe, 64-file cap, 256 KiB per-file cap, contained per origin, UNC/device/`.env`/junction targets rejected), core reachability, cross-harness SHA-256 parity, encoding and C0 control bytes, and `forbidden_paths`.
- Added byte budget checks (`budget.surface_bytes_exceeded`, `budget.entry_chain_exceeded`, `entry.shim_oversize`), `fresh_until` frontmatter expiry (`freshness.expired_fresh_until`), a 14-day default freshness window for `role: hot`, and dated-state leak detection in `role: core` notes (`freshness.state_leak_in_core`).
- Added deterministic law checks (`law.expired_directive`, `law.duplicate_block`, and validated-regex `law.value_conflict`) across entry-chain files and opt-in `law_paths`.
- Added `steward digest` (`legends.vault-steward.digest/v1` plus a digest.md of 1024 bytes or less) with atomic writes and non-ratcheting high-severity regression detection, plus `templates/legends-temporal/steward-digest.jobs.json` and `examples/steward-overlay.multivendor.json`.
- Added a compact `snapshot.json` (`legends.vault-steward.snapshot/v1`) on `steward scan --out`, raised the `--baseline` JSON cap to 64 MiB, and added `--as-of YYYY-MM-DD` to `scan`, `entry-audit`, and `digest`.
- Added `stat_fingerprint` and an exclusions-aware `config_sha256` to `.vault-meta/ontology/index.json`; `ontology resolve`, `need`, `ask`, and `bench` now reuse a fresh index without re-reading note bodies.

### Changed

- `default.json` `skip_dir_names` now includes `backups`, `_runtime`, `_third-party`, `.backup`, and `.cache`; dead findings config keys were removed.
- `note.unreadable` is `high` on entrypoints, surfaces, and targets of 10 or more unresolved links, and reports the UTF-8 decode byte offset.
- Ontology index findings (`ontology_duplicate_entity_id`, `ontology_certified_without_value`, `frontmatter_nested_unsupported`) are now surfaced by `legends_vault_steward` observe, with a bounded, contained index read.
- The `knowledge/stewardship` pack is `0.2.2`: shelves carry required frontmatter, use PATH-independent `python -m cto_legends --home <home> handoff ...` guidance, document native Windows NTFS transaction support, and pass `lint --strict` (`duplicate_basenames` exempts `index` alongside `_index`).
- Docs, recipes, and starter ontology templates use PATH- and CWD-independent router invocations, document mandatory `--generated-at` and the derived `.vault-meta/ontology/bundles/` cache, align limits (150 writes per batch, 148 knowledge pack files, Home v0.7.2), and route contribution and security links to `avalonreset/legends-empire` while preserving upstream attribution.
- `release gates --execute --gate <id>` exit status is scoped to the selected gate; the retired `templates` subcommand is hidden from `scripts/wiki-mode.py --help`; `scripts/read-hot-cache.sh` recognizes `.claude-empire.json` and `CLAUDE_EMPIRE_HOT_CACHE_MAX_BYTES`.
- `claude_empire/__main__.py` and `legends_vault_steward/__main__.py` set `sys.dont_write_bytecode`, and `legends_vault_steward` is covered by installed-tree boundary verification.
- `law.value_conflict` `conflict_keys` are validated by a shared stdlib regex AST check that rejects nested quantifiers, alternation inside repeated groups, and backreferences; `duplicate_block_entry_only` must be a boolean.

### Fixed

- Vault lint (`_walk_files`) applies `--exclude` before `lstat()`/`stat()` and records per-entry `OSError` as `lint.unreadable_path` in `read_errors` instead of aborting (for example on `WinError 1920`).
- NTFS junctions can no longer escape the vault in `claude_empire/lint_engine.py` or `scripts/allocate-address.sh`.
- stdout and stderr are reconfigured to UTF-8 with replacement across `claude_empire`, `legends_vault_steward`, and `scripts/*.py`; a `UnicodeEncodeError` in the steward CLI exits `10`, not `11`.
- `ontology certify --class owner` verifies and pins `.raw/`, `bank:`, and `note:` preconditions on notes with existing `certified_evidence`, reads `--digest` through confined `read_vault_regular`, and enforces `--note-paths` scope.
- Flat `ontology.roots` normalization and standalone Home `profile.json` (`legends.home-ready-profile/v1`) root resolution moved into `ontology_grammar.resolve_scope()`.
- `ontology bench` evaluates `expected_exit`, boolean `expect_halt`, and unresolved queries; `ontology propose` no-op runs keep prior proposal bundles.
- `hook_adapter.stop_status()` builds journal paths from the transactions directory on native Windows, so incomplete or corrupt journals are reported instead of silently skipped.
- All 15 Windows-native Python test suite failures and the Git Bash `test_wiki_lock.sh` failure are fixed (explicit Git Bash resolution, `WinError 1314` symlink sub-check guards with junction fallbacks, restored `windows_fs.os_proxy.scandir` in `test_ledgers.py`); 15 previously skipped Windows tests now run.
- `legends_vault_steward` path validation rejects mixed-slash UNC prefixes, NT `??` device path prefixes, NTFS alternate data stream colons, trailing dots or spaces, and `CONIN$`/`CONOUT$` before containment checks.
- `steward digest` keeps `high` severity on entry-chain `law.*` findings: duplicate `law.*` entries from the observe pass are dropped and deduplication key collisions keep the higher severity.
- `ontology need` without `--as-of` evaluates `review_after` against today on a cached `index.json`; `.vault-meta/ontology` and hook transaction directories refuse junctions and reparse points.
- `docs/AGENT-RECIPE.md` and `docs/ontology.md` list only CLI flags that exist.
- `lint` no longer stalls on large vaults: `_Resolver` precomputes a slash-boundary suffix index and caches `without_link_suffix` per target, and a fresh cached `.vault-meta/ontology/index.json` is reused (otherwise the index is rebuilt in memory without writing `.vault-meta`). On a 1,713-page, 17,094-link vault, lint completes in about 3 minutes instead of stalling past 9.
- `lint` filters `ontology_findings` by active `--exclude` patterns and records ontology configuration or read failures in `configuration_errors` and `read_errors` instead of swallowing exceptions.
- `steward digest` preserves `harness` in `merge_and_dedupe_findings()` and `high_key()`, keys multi-fact ontology findings per fact/detail so distinct conflicts on one note trigger regressions, and collapses `freshness.expired_fresh_until` order-independently across `observe` and `entry-audit`.
- `steward entry-audit` supports `core_by_reference: true` for unfenced prose entry files (enforcing strict path boundaries, symlink refusal, UTF-8/C0 encoding, `fresh_until`, and 256 KiB per-file limits on the referenced core); `empire.json` skips `archive` and registers optional `fleet/Core.md` and `HOT.md` surfaces (normalizing overlay surface paths); `examples/steward-overlay.multivendor.json` uses `primary_branch` in `conflict_keys`.
- Standalone test scripts no longer leak `CLAUDE_EMPIRE_VAULT` at import time, and `tests/test_setup_wrappers.py` isolates `CLAUDE_EMPIRE_VAULT` in subprocess environments so `python -m unittest discover -s tests -p "test_*.py"` passes cleanly in a shared Windows process.

### Erratum (0.4.0)

- The 0.4.0 notes overstated `legends_vault_steward` ontology integration. In 0.4.0, observe() only inspected pre-built `.vault-meta/ontology/index.json` facts for conflict and stale states and did not surface the index findings listed above. 0.4.1 adds that.

## [0.4.0] - 2026-11-14

### Added

- Added the Ontology Engine (`claude_empire/ontology.py`, `claude_empire/ontology_grammar.py`) providing answerable vault queries over structured entities and flat frontmatter facts, with strict frontmatter parsing (byte-for-byte UTF-8 BOM, uniform `\n` or `\r\n` line endings, and exact preservation of protected non-ontology frontmatter blocks and markdown body bytes).
- Added `operation_type: "ontology"` transaction bundles with Exact Differential Replacement (EDR) enforcement: mutations may only update declared ontology keys, while verifying evidence pins and owner review digests.
- Added deterministic prerequisite fact gating via `claude-empire ontology need` with strict exit code precedence (`12` conflict > `11` missing > `13` stale > `10` draft > `0` certified).
- Added sub-millisecond entity and alias resolution via `claude-empire ontology resolve` (`0` found, `3` ambiguous, `4` not found) using NFKC and casefold normalization.
- Added secret-like value detector and zero-leak redaction preventing raw API keys, bearer tokens, PEM blocks, or passwords from appearing in derived `.vault-meta/ontology/index.json` indexes or CLI stdout, allowing explicit `secret-ref:<file>.env#<VAR>` pointers.
- Added automated proposal generation via `claude-empire ontology propose` (bounded to `<= 150` writes per transaction batch) and certification bundles via `claude-empire ontology certify`.
- Qualified AI Marketing Hub Home `v0.7.1` and `v0.7.2` shared-root compatibility pins, archiving `v0.7.0` and confirming zero new top-level namespace collisions against Empire-owned paths.
- Added disclosure safety release gate (`claude_empire/disclosure.py`, `release disclosure`) scanning git history, text files, and release ZIP archives against sensitive credentials, phone numbers, and private term denylists.
- Integrated ontology findings (`ontology_duplicate_entity_id`, `ontology_certified_without_value`, `frontmatter_nested_unsupported`) into `claude_empire/lint_engine.py` and `legends_vault_steward`.
- Added user documentation in `docs/ontology.md`, starter templates in `templates/vault/wiki/meta/start-here-ontology.md`, and deterministic sample bakery in `examples/sample-vault/`.

### Fixed

- Fixed Windows handle cleanup race in `claude_empire/transaction.py` (`remove_operation`) by closing `backups_fd` before removing transaction runtime directories, eliminating `[WinError 145] The directory is not empty` during rollback and conflict recovery.

## [0.3.5] - 2026-11-11

### Added

- Added `docs/router-provenance.json` recording the vendored `skills/cto-legends/SKILL.md` SHA-256 digest and source router commit pin, enforced by `scripts/check_release.py` and included in `config/release-allowlist.json`.
- Expanded `docs/AGENT-RECIPE.md` to document `capture adapters`, `capture external-plan`, `capture queue list|enqueue|claim|complete|fail|resume|recover`, `extension dragonscale`, `hook session-start`, `hook stop`, `release gates`, `home-adapter compose`, and `home-adapter install`.

### Changed

- Hardened HTTP transport across `scripts/download-public-url.py`, `scripts/contextual-prefix.py`, `scripts/rerank.py`, and `scripts/tiling-check.py` with `urllib.request.ProxyHandler({})`, non-redirecting `HTTPRedirectHandler` openers, IPv4/IPv6 DNS resolution checks rejecting link-local (`169.254.0.0/16`, `fe80::/10`), unspecified, multicast, and non-global targets, bounded response reads (`MAX_RESPONSE_BYTES + 1`), and canonical `legends-empire/0.3.5` `User-Agent` headers.
- Routed `scripts/contextual-prefix.py`, `scripts/bm25-index.py`, `scripts/rerank.py`, `scripts/tiling-check.py`, and `claude_empire/legacy_lock.py` through `claude_empire.windows_fs.os_proxy` on native Windows 11 so `dir_fd` operations, atomic cache replacement, and descriptor cleanup run natively without `NotImplementedError` or double-close `EBADF` exceptions, and added all four script test suites to the `windows-latest` CI matrix.
- Aligned `MAX_FILES` in `claude_empire/knowledge.py` (`148` files plus 2 pack state files) and `MAX_TRANSACTION_WRITES` in `claude_empire/transaction.py` (`150`) with the `BATCH_SIZE <= 150` Windows Defender anti-ransomware transaction batch ceiling.
- Added symlink/reparse-point refusal (`O_NOFOLLOW` / ancestor chain checks), Windows Controlled Folder Access output checks, and bounded file reads across `scripts/download-public-url.py`, `scripts/bm25-index.py`, `scripts/rerank.py`, `scripts/tiling-check.py`, `scripts/read-hot-cache.sh`, `claude_empire/home_profile.py`, and `legends_vault_steward`.
- Replaced the inline `python -c "import yaml"` probe in `claude_empire/home_adapter.py` with `importlib.util.find_spec("yaml")` for the active interpreter and validated `--native-python` paths as absolute, non-symlink executable files outside the vault and module roots.
- Replaced deprecated `datetime.utcnow()` in `scripts/tiling-check.py` with timezone-aware `datetime.now(timezone.utc)` and upgraded `scripts/check_release.py` to enforce router provenance and single-backtick Markdown hygiene.

## [0.3.4] - 2026-11-05

### Added

- Added `docs/AGENT-RECIPE.md` with complete CLI/workflow tables (`claude-empire.py`, `legends-vault-stewardship`, `knowledge-packs`, `home-adapter`) and explicit Windows Defender, EDR, and anti-ransomware operating guardrails.
- Added `scripts/check_release.py`, `THIRD_PARTY_NOTICES.md`, `assets/manifest.json`, and metadata-stripped `assets/banner.png` (`4096x1024`) and `assets/preview.png` (`1024x256`).

### Changed

- Added explicit Windows Defender, EDR, and anti-ransomware guardrails to `AGENTS.md` and updated `README.md` top badges to the 3-badge house layout.
- Pinned `actions/checkout` and `actions/setup-python` by full 40-character commit SHA across `.github/workflows/contract.yml` and `.github/workflows/test.yml`, and removed duplicate `.github/ISSUE_TEMPLATE/*.md` and root `CODEOWNERS` files.
- Stripped PNG authoring metadata chunks from `assets/cover.png` and removed hidden-console process creation flags from Windows filesystem unit tests.

## [0.3.3] - 2026-11-04

### Changed

- Lowered `BATCH_SIZE` in `claude_empire/home_install.py` from `400` to `150` files per atomic transaction batch to stay well below Windows Defender bulk NTFS rename heuristic thresholds while preserving multi-batch Home installation semantics.
- Removed legacy pre-router `scripts/compact-skill-descriptions.ps1` script and added it to the forbidden skill-registration surface checks in `tests/test_release_surface.py`.
- Clarified `scripts/wiki-mode.py templates` help and error guidance to direct agents to `scripts/claude-empire.py knowledge` for methodology knowledge packs.

## [0.3.2] - 2026-10-10

### Fixed

- Valid rolled-back transaction history no longer blocks new operations after
  a vault crosses operating systems. Journal paths, hashes, backup contents and
  security metadata remain validated; terminal history is never replayed,
  removed or rewritten.
- Incomplete foreign transactions and retries of foreign operation IDs still
  require their original backend. This patch does not apply POSIX permissions
  on Windows or Windows security descriptors on POSIX.

## [0.3.1] - 2026-10-09

### Added

- Native Windows transaction backend for local NTFS vaults, using retained
  handles and relative NT filesystem operations, process-lifetime root locks,
  private runtime ACLs, and the existing journal/recovery workflow.
- Native permission descriptors are included in reviewed plans and journals;
  replacement and rollback preserve supported existing owner/group/DACL state,
  and permission drift is refused.
- Verified complete transaction history remains readable after a vault crosses
  operating systems. Incomplete recovery and explicit replay still require the
  operation's original backend; foreign security metadata is never applied.
- Native Windows knowledge attachment and the shared Python transaction
  workflows no longer require WSL. Reparse-point, network and non-NTFS storage
  remain unsupported for native mutation. Windows recovery covers process
  interruption; POSIX directory-fsync power-loss guarantees are not claimed.

### Fixed

- Runtime JSON reads verify bytes even when a same-size edit shares the same
  filesystem timestamp.
- Native process-liveness checks use query-only Windows APIs rather than
  Windows `os.kill(pid, 0)`.

## [0.3.0] - 2026-10-01

### Added

- Optional Home adapter: inspect a separately obtained native Home workspace,
  preview and attach a reference-only binding, discover bindings, check native
  project readiness, and detach without deleting business records.
- Digest-pinned Home v0.5.2 contract/scripts, explicit native interpreter support,
  workspace-only onboarding, existing-project routing and reviewed transactions.
- No mandatory Home dependency, bundled licensed methods, automatic installation,
  automatic root instruction rewrites, or changes to standalone Empire defaults.
- Original shared-root Home-ready scaffolds for standalone Empire: canonical
  Project Manager records, company records and brand packages, always draft until
  selected evidence and methods are validated. Existing business facts are reused.
- Explicit reviewed private-source headless installation with inventory-bound
  batches and completion verification; optional exact-provenance root instruction
  composition enables a shared-root binding without granting arbitrary drift.

## [0.2.4] - 2026-10-01

### Added

- Offline, read-only provider evidence verification and intake planning for the
  DataForSEO and Firecrawl v1 contracts, with explicit workspace selection,
  bounded reads, manifest/raw/note integrity and provider state checks.
- Portable evidence-bank and reviewed capture-to-knowledge guidance. No provider
  calls, automatic promotion, staging writes or alternate transaction engine.
- Stewardship reference pack 0.2.1 with the evidence admission playbook.

## [0.2.3] - 2026-09-29

### Fixed

- Name the maintenance capability **vault stewardship**, with invocation alias
  `legends-vault-stewardship`, in the installed recipe and onboarding. Agents
  explicitly announce selection for vault cleanup,
  project review and Markdown session continuity, then verify readiness and work.
- Document direct named invocation through the catalog alias while retaining
  one Empire installation. No separate package, registered skill or user vault.
- Engine behavior and the stewardship knowledge pack remain unchanged.

## [0.2.2] - 2026-09-29

### Fixed

- Check filesystem permission support before transaction note writes. Filesystems
  that cannot retain required file modes fail with an actionable error; strict
  content and permission verification remains intact.
- Clarify that WSL transaction writes require a POSIX-capable filesystem or a
  DrvFS mount with metadata enabled. Native Windows remains preview-only.

## [0.2.1] - 2026-09-29

### Fixed

- Recognize the historical `claude-obsidian` transaction journal and result
  schema names while retaining recovery validation. Existing pre-rebrand vaults
  can perform new transactions without rewriting their historical journals.
- Add recovery regressions for historical terminal and interrupted transactions
  and malformed journal/result rejection. The stewardship knowledge pack stays
  at 0.2.0 because its Markdown and manifest are unchanged.

## [0.2.0] - 2026-09-29

### Added

- Vault stewardship inside `legends-empire`: a read-only inventory and evidence
  engine for links, configured freshness, project records and session handoffs.
- Stable finding identities, full Markdown snapshots, bounded review agendas,
  baseline comparison and unexpected-change detection for repair campaigns.
- An attachable Markdown stewardship knowledge pack with ontology, playbooks,
  record templates and verification standards. Preview and apply use existing
  Empire transactions; updates detect edited references and preserve user work.
- Generic and opt-in portable Empire scan profiles, synthetic examples and
  transaction campaign tests. No additional registered skill or service.

### Fixed

- Release ZIPs include the authoritative VERSION and module identity files,
  the stewardship engine's configuration data and the knowledge pack.

### Scope

- Native Windows supports inspection and previews; transactional writes use
  WSL or POSIX and supported `wiki/` paths. No automated truth judgment, live
  session control, Plane synchronization or full seven-province starter.

## [0.1.1] - 2026-09-25 (Router-native contract patch)

Post-reset patch: the hermetic suite, contract probes, release builder, and
docs now assert the router-native surface instead of the removed per-module
skill registrations. No behavior change to the memory tools.

### Fixed

- `contracts --check-only` is valid again: `config/capabilities.json`
  contracts exactly the one registered skill (`cto-legends`, read-only,
  no writes), and `config/product-contract.json` host and installation
  paths point at the vendored router copy instead of the deleted
  per-host skill installer and plugin manifest.
- `package validate` accepts the `VERSION` file as the version authority
  when no plugin manifest ships; the public marketplace template tracks it.
- Release builder includes the approved README banner hash and no longer
  injects a marketplace manifest for the removed plugin distribution.
- Tests assert the router-native surface (skills allowlist, module
  identity files, README agent block, forbidden set); assertions tied to
  removed skill paths updated, everything else kept.

### Removed

- IDE skill-dispatcher rules (`.cursor/rules/`, `.windsurf/rules/`),
  `docs/AGENTS-MATRIX.md` (host notes folded into the install guide),
  per-module `agents/` definitions, and the per-host skill installer
  references from docs and contributor templates.

## [0.1.0] - 2026-09-25 (Router-native generation reset)

Contract reset: single registered skill (`cto-legends`, vendored pinned copy
at `skills/cto-legends/SKILL.md`), per-module skill registrations removed,
authoritative version `0.1.0` via `VERSION`. No behavior change to the memory
tools beyond the registration surface.

### Removed

- Per-module `skills/*` registrations, `agents/` definitions,
  `.claude-plugin/` manifest, `GEMINI.md` shim, and per-host skill installer
  scripts (`scripts/setup-multi-agent.*`, `scripts/mirror-agent-skills.ps1`).

## [3.0.0] - 2026-09-24 (Legends Empire rebrand cut)

Breaking rename, no behavior change. Product identity moves from Obsidian to
Empire; Obsidian-the-app references (vaults, markdown, bases) are unchanged.
Upstream pin stays `AgriciDaniel/claude-obsidian` v2.2.0.

### Changed

- Skill slug `skills/legends-obsidian` moves to `skills/legends-empire`.
- Operator script `scripts/claude-obsidian.py` moves to
  `scripts/claude-empire.py`.
- Python package `claude_obsidian` moves to `claude_empire`.
- Vault config file `.claude-obsidian.json` moves to `.claude-empire.json`.
- Environment moves from `CLAUDE_OBSIDIAN_*` to `CLAUDE_EMPIRE_*`
  (`CLAUDE_EMPIRE_VAULT`, `CLAUDE_EMPIRE_SESSION_CONTEXT`).
- Per-harness rule files move to `codex-empire`, `claude-empire`, and
  `legends-empire` variants.
- Repository is `avalonreset/legends-empire` (the old
  `avalonreset/legends-obsidian` URL redirects).
- Retired names recorded in `skills/legends-empire/SKILL.md`.

## [2.3.0] - 2026-09-15 (Legends Obsidian house cut)

Muse joins as a P0 host. No upstream change; upstream pin stays
`AgriciDaniel/claude-obsidian` v2.2.0.

### Added

- `scripts/setup-multi-agent.sh --host muse`: per-skill symlinks into
  `~/.agents/skills` (shared user-skill root, Codex-compatible).
- Muse rows in `docs/AGENTS-MATRIX.md` support tiers, host table, and
  verify table. Router skill lists Muse as agent-agnostic.
- Capability contract for the `legends-obsidian` brand router in
  `config/capabilities.json` (tier core, transaction none). Closes the
  `unregistered_skill` contracts error.

## [2.2.0] - 2026-09-11 (Legends Obsidian house cut)

House speech cut of upstream `AgriciDaniel/claude-obsidian` **v2.2.0**
(`32ac5a02c4e082e4a5628ca810776375e134708e`, zip SHA-256
`6207f8aff60366adb441f4311e542fed42ef1edec1b303e78ee215cec8b64ffa`).

### Added

- Spoken brand **Legends Obsidian** (`LEGENDS.md`, `skills/legends-obsidian`,
  `docs/AGENTS-MATRIX.md`, `.codex-plugin/plugin.json`).
- Windows installer `bin/setup-multi-agent.ps1` (also copied to `scripts/`)
  for Grok, Codex, and Claude per-skill junctions.
- Unix installer `--host grok` plus Codex dual-write into `~/.codex/skills`
  and `~/.agents/skills`.
- `--all-vault` retrieval over the selected vault's canonical Markdown spine (areas,
  decisions, fleet, inbox, meta, people, projects, sops, wiki, root entry
  notes). Excludes `inbox/assets/` and `meta/history/`.

### Changed

- Plugin name `claude-obsidian` → `legends-obsidian`. Capability version stays
  `2.2.0`. Internal Python package remains `claude_obsidian`.
- Setup bash scripts follow upstream: `scripts/setup-*.sh` (not `bin/`).
- Product checkout is tooling, separate from the explicitly selected vault.

### Platform boundary

Native Windows supports inspection and dry runs. Transaction apply requires
WSL or a supported POSIX host; do not bypass the transaction protocol.

## [2.2.0] - 2026-09-10

Backlog triage: lint scoping, lock recovery, host validation, the `bin/`
to `scripts/` move for claude.ai plugin distribution, a single page-type
vocabulary, gitignore-aware link resolution, and a ZCode host adapter.

### Added

- `docs/windows-wsl.md`: a "Claude Code hooks and python3 on Windows" section
  and a platform-support-matrix row documenting that hooks require an
  interpreter reachable as `python3` on `PATH`, with native Windows setup
  notes for the python.org installer and the Microsoft Store alias stub.
- `hooks/README.md` and `README.md`: a stated minimum Claude Code
  requirement (a current release; the exec-form `args` command hook and the
  `compact` `SessionStart` matcher need it), linking to the Claude Code hooks
  contract.
- A repeatable `lint --exclude GLOB` CLI flag and a matching
  `lint_vault(..., exclude=...)` engine parameter scope specific paths (for
  example a `wiki/scratchpad/` folder) out of page, link-resolution, orphan,
  frontmatter, empty-section, and stale-index scanning. The same glob list
  may be set vault-side via an `exclude` (or `exclude_globs` /
  `excluded_paths`) array in `.vault-meta/lint.json`, `lint-allowlist.json`,
  or `wiki-lint.json`; CLI and vault-config patterns are combined. The
  report's new `summary.excluded_paths` count reports how many walked files
  were dropped.
- `claude_obsidian/page_schema.py` declares the page-type vocabulary once,
  separating every valid `type` value from the subset the methodology router can
  file. `wiki-mode.py` derives its accepted types from it instead of
  keeping a fifth hand-maintained copy.
- `question` is routable in all four modes, with a `questions_folder` generic
  setting that defaults to `wiki/questions/`. Note the asymmetry: only `generic`
  routes it through a configurable folder key; `para` places questions under
  `resources_folder + "questions/"`, matching how that mode treats its siblings.
- `wiki-mode.py route` now exits `6` for a valid-but-unroutable page type and
  keeps `4` for an unknown one. The two are different problems with different
  fixes, so a script branching on `$?` can tell them apart: not only a human
  reading stderr.

### Changed

- `ATTRIBUTION.md` now credits the contributor designs behind the reranker task
  prefixes (PR #77, maartengoet) and the BM25 fallback order fix (PR #62,
  vinsocci) that v2.0.0 adopted.
- The five setup shell scripts (`setup-dragonscale.sh`, `setup-mode.sh`,
  `setup-multi-agent.sh`, `setup-retrieve.sh`, `setup-vault.sh`) moved from
  the top-level `bin/` directory to `scripts/`. claude.ai rejects any plugin
  that ships a top-level `bin/` directory (it is reserved for the plugin's
  Bash `PATH`); this repository never relied on that PATH behavior, so the
  only change is the invocation path, for example `bash bin/setup-mode.sh`
  becomes `bash scripts/setup-mode.sh`. Update any local scripts, aliases, or
  CI that reference the old `bin/` paths. `RELEASE_MANIFEST.json` and
  `SHA256SUMS` are refreshed at release time.
- ZCode host adapter (`--host zcode`) for portable, user-level skill discovery
  into `~/.zcode/skills/`, with a `ZCODE.md` instruction pointer.

### Fixed

- `wiki-mode.py route` rejected `question`, `comparison`, `overview`, `meta`, and
  `fold` (five of the nine page types WIKI.md documents) and did so through a
  bare exit with no message, so a typo and a valid-but-unroutable type were
  indistinguishable. Rejections now explain which case applies.
- The frontmatter reference no longer restates a shorter type list that omitted
  `session` and `fold`, and the save skill no longer names `synthesis`/`decision`
  types that no other source declares.
- The scaffolded vault's `.obsidian/app.json` now pins Obsidian's "New link
  format" setting to `absolute`. It was previously left unset, defaulting to
  Obsidian's own "shortest path when possible": links created through
  Obsidian's UI under that default resolve fine inside Obsidian but are
  unresolvable (or, once a second file shares a basename, silently wrong) to
  every other link-touching part of the product, which all resolve wikilinks
  by exact vault-relative path with no fuzzy resolution: resync scripts, the
  terminology linker, and lint's dead/ambiguous-link detection.
- The repository root `.gitignore` now ignores `.mcp.json`, matching the vault
  template and the install guide, which treat a project-scope MCP config as a
  potential credential carrier. Suggested by PR #44.
- `stop_status` now reads transaction journals up to the package's existing
  8 MiB runtime JSON bound, so large valid journals are not misreported as
  unreadable. Unsafe or unreadable journals now require manual inspection, and
  recovery advice is scoped to journals with a recognized recoverable state.
- `checkpoint` now honors Git's false values for `core.filemode`. Git ignores
  working-tree executable-bit differences in that mode, so checkpoint keeps
  strict content verification while skipping executable-mode comparison.
- Anthropic contextual-prefix responses now have a 256 KiB read cap in addition
  to the existing timeout, preventing an oversized response from consuming
  unbounded memory. Response-body read failures, invalid UTF-8, excessive JSON
  nesting, and malformed response shapes fail closed.
- `tests/test_contextual_prefix.py` and `tests/test_wiki_mode.py` no longer
  crash on native Windows before their assertions finish running. Both print
  `→` in test labels; Windows' default `cp1252` console encoding raised
  `UnicodeEncodeError` on the first such print. Both files now reconfigure
  stdout to UTF-8 on startup, guarded so a captured/redirected runner without
  a `reconfigure`-capable stdout still runs.
- `capture.py`'s public-host validator now rejects hex-dotted, octal-dotted,
  and short-form loopback spellings (`0x7f.0.0.1`, `0177.0.0.1`, `127.1`,
  `0x7f.0x0.0x0.0x1`) that `ipaddress.ip_address()` does not parse and that
  previously fell through to only a single-label check. Mirrors the existing
  numeric-label rejection in the source-ledger URL canonicalizer.
- Twelve `SKILL.md` files that link into `skills/wiki/references/` now state
  that a `../wiki/references/` link resolves relative to the skill's own
  directory under `$PRODUCT_ROOT`, never the selected vault's `wiki/`
  directory. Package validation now flags any such link missing that anchor
  sentence.
- Lint no longer walks dot-prefixed directories (`.raw/` ingest archives,
  `.claude/` agent worktrees, Obsidian's own `.trash/`, and similar) by
  default, matching Obsidian's own indexer. Previously a duplicated or
  archived page under a dot-prefixed folder became a real link-resolution
  candidate, turning a single healthy `[[Wikilink]]` into a spurious
  `ambiguous_targets` (and, on index pages, `stale_index_entries`) finding.
- `--force-stale-lock` can now reap a mutation lock or capture queue lock
  younger than `--stale-after` when the recorded owner PID is confirmed dead
  on the same host. It still never reaps a live same-host owner before
  `--stale-after` elapses and still keeps the age gate for a foreign-host or
  unresolvable owner. Both `recover` help texts now describe this precisely.
- Reading transaction runtime files now tolerates an external mtime-only
  touch (for example a sync client refreshing metadata) by re-reading once
  and accepting the content only if the bytes are identical to the first
  read. Any size, inode, device, or mode change, and any content change
  during the read, still fails closed with `CORRUPT_RUNTIME_STATE`.
- Lint link resolution no longer reports a wikilink as ambiguous when the
  extra candidates are gitignored files (for example a compiled binary whose
  name shadows a page, such as `bin/env8oy` next to `wiki/projects/env8oy.md`).
  A new pure-Python `.gitignore` evaluator (`claude_obsidian/gitignore.py`)
  reads only `.gitignore` files inside the vault root, excluding
  `.git/info/exclude`, global excludes, or a `git` subprocess, keeping
  reports deterministic and process-free. Gitignored files remain valid link
  targets when they are the only candidate, so no new dead links are
  introduced; ambiguity among only-gitignored candidates is still reported.
  This unblocks `checkpoint` runs that previously failed `LINT_FAILED`
  whenever a build artifact existed.

## [2.1.1] - 2026-08-26

Legacy migration safety and clearer Windows and WSL support guidance.

### Added

- `docs/windows-wsl.md`: platform support matrix and WSL troubleshooting for
  native Windows users, covering Microsoft's diagnostic flow for unconfirmed
  `wsl --status` hangs, approval-hash environment binding,
  and filesystem identity requirements. Linked from the README, install
  guide, compound vault guide, and the wiki skill's transaction reference.

### Changed

- The `UNSUPPORTED_PLATFORM` refusal message now points to
  `docs/windows-wsl.md` for users whose WSL setup is itself misbehaving.
- Windows and WSL troubleshooting now routes unconfirmed hangs through
  Microsoft's diagnostic flow without asserting an unsupported cause.

### Fixed

- Legacy migration and adoption no longer fail when a manifest source key is a
  valid batch label rather than a file. Unresolved labels are preserved as
  unreviewed manual sources without inventing payload mappings or hashes.
  Apply now rejects a reviewed migration if a legacy locator's file state
  changes or becomes unsafe before the transaction writes.
- Migration and adoption keep read-only source observations separate from the
  1,024-write recovery limit, preserving valid legacy manifests with larger
  source sets.
- Git-backed release and checkpoint fixtures now ignore machine-wide hooks and
  commit-signing settings, keeping the hermetic suite offline and deterministic.

## [2.1.0] - 2026-07-31

Native Windows compatibility.

### Fixed

- Native Windows no longer crashes with `AttributeError: os.O_DIRECTORY` on
  every vault command. Read-only inspection and dry-runs (`transaction
  inspect`, `migrate`/`init`/`adopt`/`capture` previews) now work natively
  with real equivalent safety checks: path-based casefold-alias auditing,
  lstat-based vault identity, and symlink/junction rejection.
- File reads in the transaction core now force binary mode (`O_BINARY`), so
  CRLF content is hashed byte-exactly on Windows instead of producing false
  `CONTENT_HASH_MISMATCH`/`EXPECTED_HASH_MISMATCH` failures.
- CLI output is always UTF-8, fixing `UnicodeEncodeError` crashes when
  redirecting output containing non-ASCII titles on Windows (cp1252 consoles).
- Retrieval no longer returns zero results for vaults with CRLF line endings:
  the chunker, index, and retriever now hash page bodies byte-identically
  (previously `read_text` newline normalization made every chunk look stale).
- Under a held mutation lock, a vault whose on-disk name differs only by case
  from the spelling used on the command line is no longer misreported as its
  own portable alias on case-insensitive filesystems (APFS; the lock layer
  never runs on native Windows); the descriptor-pinned vault object is
  recognized as itself. Inspect-time auditing keeps the stricter shipped
  behavior, since an absent init root on a case-insensitive volume cannot
  distinguish itself from an alien sibling.

### Changed

- Vault mutation on hosts without directory-descriptor confinement (native
  Windows) is refused before any side effect with a new
  `UNSUPPORTED_PLATFORM` validation error (exit 2, previously a generic
  `LOCK_FAILED` exit 1 or a traceback), and `init --apply` no longer creates
  an abandoned empty vault directory on refused platforms.
- New transaction write destinations are validated against
  portable-filesystem rules on every platform: Windows-reserved device names
  (`CON`, `NUL`, ...), `:<>|?*"` characters, and trailing dots/spaces are
  rejected with `UNPORTABLE_WRITE_PATH` so an approved plan means the same
  thing everywhere. Reads, retrieval indexing, and journal recovery of
  pre-existing files with such names are intentionally unaffected.
- Degraded-mode path walks now reject Windows directory junctions and mount
  points in addition to symlinks.
- File permission bits feeding plan hashes are normalized to `0o644` on
  Windows, keeping inspect output deterministic.
- Added a `.gitattributes` that disables line-ending translation so checkouts
  hash identically on every platform.
- CI gained a `windows-smoke` job exercising the portable Python surface and
  the new Windows compatibility suite on `windows-latest`.
- Replaced the animated README hero with the selected static PNG cover while
  preserving the warm orbital style.

## [2.0.0] - 2026-07-30

Reliability and evidence refoundation.

### Added

- Standard-library `claude_obsidian` core with fail-closed vault selection,
  recoverable operation transactions, crash recovery, exact changed-path
  manifests, and explicit Git checkpoints.
- Deterministic Obsidian linting, product and capability contracts, portable
  package validation, source and claim ledgers, and additive legacy migration.
- Dry-run-first `init`, `adopt`, methodology configuration, source capture,
  extension setup, and public artifact build and audit commands.
- Offline-first content-addressed capture and durable queues. Image, PDF, and
  EPUB support is metadata-only unless a separately configured adapter is
  explicitly approved.
- Reproducible clean-Git ZIP builder with manifests, checksums, deterministic
  executable modes, and defenses for secrets, private paths, live-vault state,
  symlinks, traversal, collisions, unreviewed binaries, and hostile archives.
- Artifact-only marketplace generation: development source keeps a reviewed
  catalog template under `config/`; release build injects it only into the
  distribution-clean root and verifies that the promoted tree can rebuild.
- Deterministic templates and sample vault, Linux and macOS CI, root-isolation
  tests, concurrency and failure-injection coverage, and automatic test
  discovery.
- Adversarial regression coverage for symlink and parent-swap escapes, stale
  approvals, signed credential URLs, provenance violations, staged Git state,
  checkpoint interruption, and transaction finalization windows.

### Changed

- Rebuilt the README around the product promise, compounding loop, real vault
  examples, concise onboarding, trust architecture, and honest capability
  boundaries.
- Adopted the warm orbital cover system, added the selected metadata-stripped
  static PNG cover, preserved the Obsidian screenshots, and aligned the
  self-contained SVG architecture diagrams to the new style.
- All 15 skills now use canonical two-field Agent Skills frontmatter and one
  host-neutral operation contract.
- Parallel ingestion and research workers are draft-only. One orchestrator
  inspects and applies the complete knowledge operation.
- Query and lint are read-only. Persistence and repairs are separate reviewed
  operations.
- Claude hooks are bounded SessionStart and Stop adapters. Stop reports recovery
  state; SessionStart context injection requires the explicit
  `CLAUDE_OBSIDIAN_SESSION_CONTEXT=1` opt-in. Neither mutates knowledge or Git.
- Setup and installation helpers default to previews, use selected user vaults,
  avoid plugin-cache state, and preserve existing configuration.
- Portable installation creates directly discoverable per-skill links at each
  host's current skill root, and executable skills resolve product helpers by
  absolute installed paths rather than the user-vault working directory.
- Retrieval now removes stale chunks, invalidates derived indexes, deduplicates
  before top-K, confines paths, uses task-specific Nomic prefixes, and restores
  the complete BM25 result when reranking cannot be trusted. Query size and
  result counts are bounded; invalid limits and oversized queries fail with
  nonzero, actionable usage errors.
- CJK retrieval now normalizes Unicode input and indexes bounded character
  n-grams so Japanese, Chinese, Korean, Bopomofo, and mixed-width queries can
  overlap longer documents; legacy derived indexes fail closed with rebuild
  guidance.
- Optional semantic reranking defaults to the multilingual Nomic v2 MoE model,
  uses Ollama's current single-input embed API, supports explicit model
  selection with exact tag semantics, and retains deterministic BM25 order when
  the selected local model is unavailable.
- Public release scanning rejects recognizable personal email addresses while
  retaining only reserved example domains and GitHub-generated noreply
  identities for fixtures and provenance; SSH clone locators and numeric
  package-version specifiers are not misclassified as email addresses.
- Product source, user vaults, deterministic templates, and public artifacts
  are explicit separate roles.
- Distributable setup references now follow the same transaction, privacy,
  plugin-review, TLS, and evidence boundaries as the skills.
- Dry-run/apply workflows are bound to exact canonical, vault-specific plan
  hashes. Transaction targets use no-follow vault-relative writes and unlinks,
  reserve product/runtime namespaces, and enforce declared workflow scopes;
  provenance contracts are enforced during inspect, apply, lint, and checkpoint.
- Explicit checkpoints now construct and verify Git objects through a temporary
  index, update refs by compare-and-swap, and recover from a durable pending
  record without consuming unrelated staged or intent-to-add state. Content and
  executable modes must both match the transaction result.
- Capability readiness now distinguishes configured workflows from genuine
  behavioral verification; schema/self-checks cannot promote a capability.
- Provenance identities now collapse RFC-equivalent IPv6, IDN, Unicode/IRI,
  default-port, dot-segment, and percent-encoding URL spellings before source
  independence is counted; malformed/non-scalar forms fail closed.
- Zettelkasten routing now combines its UTC microsecond prefix with a UUIDv4
  nonce, preventing rapid or concurrent preview collisions without allocator
  writes. Legacy format metadata is normalized through reviewed mode changes,
  overlong UTF-8 components are hash-suffixed within the 255-byte portability
  floor, and existing timestamp-only filenames remain valid.

### Removed

- Duplicate command mirrors and generic PostToolUse or PostCompact behavior.
- Direct shared writes, automatic Git commits, and per-file locks from the
  supported mutation path.
- Unsupported comparative, performance, and capability claims from current
  product documentation.
- Root contributor-vault Obsidian snippets from the public artifact; the
  project-owned deterministic template snippet remains.

### Compatibility

- Existing vaults remain readable. Migration is additive, idempotent, and
  preserves the legacy raw manifest byte-for-byte.
- `scripts/wiki-lock.sh` remains a deprecated v1 compatibility helper only.
- Product tools never publish, push, tag, or mutate public collaboration state
  without owner approval.

## [1.9.2] - 2026-05-27

- Added bounded local prompt-cache statistics to explicitly approved
  contextual-prefix API calls.
- Hardened explicit path handling and expanded hermetic contextual-prefix tests.

## [1.9.1] - 2026-05-18

- Hardened legacy lock path confinement, transport probes, cache warnings, and
  remote Ollama consent.
- Added operator-facing single-tenant threat-model documentation.

## [1.9.0] - 2026-05-18

- Added the 10-stage OBSERVE, OBSERVE, LISTEN, THINK, CONNECT, CONNECT, FEEL,
  ACCEPT, CREATE, GROW reasoning skill.
- Added repository contribution, security, issue, pull-request, and CI
  foundations.

## [1.8.2] - 2026-05-18

- Preserved manual transport overrides and hardened mode routing, input
  sanitization, and local vault selection.
- Expanded verifier and retrieval tests.

## [1.8.0] - 2026-05-17

- Added optional Generic, LYT, PARA, and Zettelkasten methodology modes.
- Added deterministic path routing and non-destructive mode configuration.

## [1.7.2] - 2026-05-17

- Added Unicode-aware BM25 tokenization and retrieval failure hardening.
- Improved cache locking, progress reporting, and invalid-input diagnostics.

## [1.7.1] - 2026-05-17

- Made contextual-prefix egress explicit and added a read-only verifier role.
- Hardened transport JSON handling and legacy retrieval failure recovery.

## [1.7.0] - 2026-05-17

- Added optional contextual retrieval, BM25, local reranking, transport
  detection, and a legacy multi-writer compatibility layer.
- Added the `wiki-cli` and `wiki-retrieve` skills.

## [1.6.0] - 2026-04-24

- Added opt-in boundary-first autoresearch and its deterministic graph scorer.

## [1.5.1] - 2026-04-24

- Hardened vault path confinement and aligned DragonScale rollout metadata.

## [1.5.0] - 2026-04-24

- Added opt-in fold, deterministic-address, and semantic-tiling prototypes.
- Added the initial test harness and extension setup helpers.

## [1.4.3] - prior

- Earlier project history remains available in Git.
