# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.0.22] - 2026-12-24

- TAG: [v1.0.22][1.0.22t]
- COVERAGE: 100.00% -- 85/85 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 31/31 branches in 5 files
- 75.00% documented

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

- kettle-jem-template-20261025-001 - Duel performance regression guards: the
  Perf workflow compares each pull request, each push to main, and, on a
  schedule, the last release, and `rake duel` compares local changes, with
  the benchmarks in `duel/`.
- kettle-jem-template-20261214-001 - Templating now adds new template defaults to `patterns` and `license_eye.dependency_licenses` in `.structuredmerge/kettle-jem.yml`, keeps project-added items, and drops only items the template itself removed (tracked under `config_defaults` in `.structuredmerge/kettle-jem.lock`). Empty `.github/FUNDING.yml` platform values (`open_collective`, `ko_fi`, `liberapay`, `buy_me_a_coffee`) are filled from configured funding values; existing values are never overwritten.

### Changed

- [kc] kettle-jem/template: updated 64 project files since the last release:
  - code and tests (2)
  - configuration (2)
  - dependencies (25)
  - documentation (2)
  - other (8)
  - workflows (25)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

- kettle-jem-template-20261215-001 - Default CI platforms to Linux for projects without a platform selection; macOS and Windows can be enabled in kettle-jem configuration.
- kettle-jem-template-20261216-002 - Duel performance regression guards are now enabled by default for `full`-profile gems (opt out with `workflows.duel: false`), seeding a starter `duel/boot_duel.rb` (`duel_process` using `code:` for Duel 0.4.0+) when no `duel/**/*_duel.rb` benchmarks exist yet; existing projects with custom `duel_process` benchmarks should rename `ruby:` to `code:` for Duel 0.4.0.

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

- kettle-jem-template-20261210-001 - Updated `.github/workflows/perf.yml` to pass HEAD's exact version-file Ruby (`steps.baseline.outputs.head_ruby`) to `setup-ruby-flash`, preventing Duel `c.ruby = :version_file` mismatches from floating minor caches or `mise.toml` task lines.

- kettle-jem-template-20261216-001 - `README.md` templating removes a stale duplicate `## 🦷 FLOSS Funding` section (with its dangling `OPENCOLLECTIVE-ORGANIZATIONS:END` marker and duplicate `[kettle-readme-backers]` reference) left by kettle-jem 8.0.0, and separates headings glued to a closing HTML tag so they are recognized.
- kettle-jem-template-20261217-001 - Copyright notices (`LICENSE.md` and related files) collapse author name aliases from kettle-jem's packaged defaults even when this project's `.structuredmerge/kettle-jem.yml` predates them, removing duplicate holder lines for the same person.
- kettle-jem-template-20261222-001 - `.gitignore` now ignores `Gemfile.local.lock` unanchored at any depth so local-path Bundler lockfiles in standalone gems and monorepo subgems are not accidentally committed.
- kettle-jem-template-20261223-001 - Ignore Combustion internal application test logs.

- Fixed `require "rspec/stubbed_env"` failing with `undefined method "shared_context" for module RSpec` when rspec-core was not already loaded (e.g. minimal bundles such as the Duel perf harness); the shared-context config now requires rspec-core explicitly.

## [1.0.21] - 2026-12-05

- TAG: [v1.0.21][1.0.21t]
- COVERAGE: 100.00% -- 84/84 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 31/31 branches in 5 files
- 75.00% documented

### Changed

- [kc] kettle-jem/template: updated 21 project files since the last release:
  - code and tests (1)
  - workflows (20)

## [1.0.20] - 2026-12-05

- TAG: [v1.0.20][1.0.20t]
- COVERAGE: 100.00% -- 84/84 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 31/31 branches in 5 files
- 75.00% documented

### Changed

- [kc] kettle-jem/template: updated 70 project files since the last release:
  - code and tests (3)
  - configuration (1)
  - dependencies (31)
  - documentation (3)
  - other (9)
  - workflows (23)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.
- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false` and `Jitujoshi71/soft-fail`) so macOS runner starvation does not turn the Current MRI badge red.

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

### Fixed

- kettle-jem-template-20261204-003 - Replaced safe navigation (`spec&.version`) in `gemfiles/modular/style_local.gemfile` with Ruby 2.0-compatible guard clauses so RuboCop-LTS no longer reports `Lint/Syntax` errors on projects targeting Ruby < 2.3.

## [1.0.19] - 2026-11-15

- TAG: [v1.0.19][1.0.19t]
- COVERAGE: 100.00% -- 84/84 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 31/31 branches in 5 files
- 75.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 19 project files:
  - dependencies (19)

- [kc] kettle-jem/template: updated 16 project files:
  - code and tests (2)
  - dependencies (4)
  - documentation (1)
  - other (1)
  - workflows (8)

## [1.0.18] - 2026-11-09

- TAG: [v1.0.18][1.0.18t]
- COVERAGE: 100.00% -- 84/84 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 31/31 branches in 5 files
- 75.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 27 project files:
  - configuration (1)
  - dependencies (26)

- [kc] kettle-jem/template: updated 53 project files:
  - code and tests (2)
  - dependencies (18)
  - documentation (1)
  - other (4)
  - workflows (28)

## [1.0.17] - 2026-10-13

- TAG: [v1.0.17][1.0.17t]
- COVERAGE: 100.00% -- 84/84 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 31/31 branches in 5 files
- 75.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 37 project files:
  - configuration (1)
  - dependencies (36)
- [kc] kettle-jem/template: updated 21 project files:
  - code and tests (4)
  - dependencies (2)
  - documentation (2)
  - other (2)
  - workflows (11)

### Fixed

- Re-stubbing the same ENV key across examples no longer raises "message expectation ... has already been invoked and cannot be modified further": ENV accessors are stubbed with one block-backed receive per accessor reading a mutation ledger, instead of per-key .with(key) expectations that collide after invocation (observed as a seed-dependent failure on kettle-dev's jruby-9.2 CI lane)

## [1.0.16] - 2026-10-01

- TAG: [v1.0.16][1.0.16t]
- COVERAGE: 100.00% -- 94/94 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 19 project files:
  - dependencies (19)

- [kc] kettle-jem/template: updated 4 project files:
  - code and tests (2)
  - dependencies (1)
  - other (1)

## [1.0.15] - 2026-09-30

- TAG: [v1.0.15][1.0.15t]
- COVERAGE: 100.00% -- 94/94 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 21 project files:
  - dependencies (21)

- [kc] kettle-jem/template: updated 38 project files:
  - code and tests (3)
  - dependencies (3)
  - other (2)
  - workflows (30)

## [1.0.14] - 2026-09-11

- TAG: [v1.0.14][1.0.14t]
- COVERAGE: 100.00% -- 94/94 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 18 project files:
  - dependencies (18)

- [kc] kettle-jem/template: updated 21 project files:
  - code and tests (2)
  - dependencies (18)
  - other (1)

## [1.0.13] - 2026-08-12

- TAG: [v1.0.13][1.0.13t]
- COVERAGE: 100.00% -- 94/94 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Changed

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- Prepare project for kettle-jem templates: updated 19 project files across dependencies (19).

- Apply kettle-jem templates: updated 9 project files across code and tests (2), configuration (1), dependencies (2), documentation (1), other (3).

- Prepare project for kettle-jem templates: updated 4 project files across dependencies (4).

- Apply kettle-jem templates: updated 1 project file across code and tests (1).

### Fixed

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

## [1.0.12] - 2026-07-31

- TAG: [v1.0.12][1.0.12t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Added

### Fixed

- kettle-jem-template-20260729-003 - Old-Ruby gems below the VersionGem runtime
  floor now get managed minimal `version.rb` files and anonymous-loader version
  specs without adding `version_gem`.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so packaged template assets are included
  even when the gemspec is loaded from another working directory.

## [1.0.11] - 2026-07-28

- TAG: [v1.0.11][1.0.11t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Fixed

- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.

## [1.0.10] - 2026-07-28

- TAG: [v1.0.10][1.0.10t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Fixed

- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.

## [1.0.9] - 2026-07-28

- TAG: [v1.0.9][1.0.9t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 100.00% documented

### Added

- Documentation linting now has its generated `yard-lint` dependency and severity config available in the local bundle.

- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.

- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

### Fixed

- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.

- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.

## [1.0.8] - 2026-07-25

- TAG: [v1.0.8][1.0.8t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 80.00% documented

### Changed

- kettle-jem-template-20260725-002 - Generated gemspec templates now include
  `anonymous_loader` as a development dependency, and version specs use it to
  execute generated `version.rb` files for coverage without redefining package
  constants. Managed version specs are removed when `version_gem` is disabled
  or incompatible with the project's runtime Ruby floor.

## [1.0.7] - 2026-07-25

- TAG: [v1.0.7][1.0.7t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 19/19 branches in 5 files
- 80.00% documented

### Changed

- kettle-jem-template-20260716-002 - Generated gemspec manifests now ship fewer
  repository-only files by default to reduce downstream distro packaging churn.
- kettle-jem-template-20260720-002 - Generated development Gemfiles now use the
  released `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260720-003 - Generated StructuredMerge Git diff driver
  config now uses the installed `smorg-rb` Ruby driver name.
- kettle-jem-template-20260720-005 - Generated README Support & Community rows
  now include a RubyForum help badge.
- kettle-jem-template-20260725-001 - Generated JRuby and TruffleRuby workflow
  files now run when pull request head branches start with `feature/release`,
  so release CI monitoring does not report intentionally skipped engine
  workflows as failures.

### Fixed

- Added branch coverage for hash accessor stubbing edge cases so the suite meets
  its 100% branch coverage release threshold.

## [1.0.6] - 2026-07-02

- TAG: [v1.0.6][1.0.6t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 84.21% -- 16/19 branches in 5 files
- 80.00% documented

### Fixed

- Package configured license files in gem release file lists.

- Avoid duplicate generated appraisal declarations for stdlib gems already
  supplied by the modular `x_std_libs` gemfiles.

## [1.0.5] - 2026-06-27

- TAG: [v1.0.5][1.0.5t]
- COVERAGE: 100.00% -- 95/95 lines in 5 files
- BRANCH COVERAGE: 84.21% -- 16/19 branches in 5 files
- 80.00% documented

### Added

- `stub_env_hash_accessors` opt-in helper for stubbing `ENV.to_hash` and
  `ENV.to_h` with a mixed real, stubbed, and hidden environment hash.
- More documentation
- Release notifications to Galtzo FLOSS Discord
  - Join: https://discord.gg/3qme4XHNKN
- REEK list of things to work on (for devs)
- More binstubs (for devs)
- `Version` module, with backwards compatibility for deprecated `VERSION` constant

### Fixed

- Bad links in documentation
- Compat with Ruby 1.8.7, and 1.9.0
- Rake tasks (for dev)

## [1.0.4] - 2025-08-04

- TAG: [v1.0.4][1.0.4t]
- COVERAGE: 100.00% -- 73/73 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 10/10 branches in 5 files
- 85.71% documented

### Added

- Discord notifications for CI, issues, pulls, etc

### Changed

- Ownership transfer from pboling to galtzo-floss
- gemspec metadata (homepage, funding, etc)

## [1.0.3] - 2025-07-28

- TAG: [v1.0.3][1.0.3t]
- COVERAGE: 100.00% -- 73/73 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 10/10 branches in 5 files
- 85.71% documented

### Added

- More documentation
- Tracking maintainability and coverage with QLTY.sh
- Documentation site
  - https://rspec-stubbed-env.galtzo.com

### Changed

- gemspec metadata

## [1.0.2] - 2025-05-06

- TAG: [v1.0.2][1.0.2t]
- COVERAGE: 100.00% -- 73/73 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 10/10 branches in 5 files
- 85.71% documented

### Added

- `hide_env`
  - `include_context "with hidden env", "FOO"`
- Allow providing the env key/value pairs to be stubbed to `include_context` (@darhazer)
  - `include_context "with stubbed env", "FOO" => "is bar"`
- Security policy (SECURITY.md)
- Random ordering of test suite
- 20 year signing cert expires 2045-04-29
- dev container config for development
- Added appraisals to test on many supported Rubies
  - Ruby 2.3+, including head
  - JRuby 9.1+, including head
  - Truffleruby 22.3+, including head
- Added CITATION.cff
- Upgraded Code of Conduct based on Contributor Covenant v2.1
- New pattern for loading version.rb in gemspec allows (real) 100% code coverage

## [1.0.1] - 2023-04-01

- TAG: [v1.0.1][1.0.1t]

### Added

- support for values_at (@darhazer)
- support for symbol keys (@hosamaly)
- Structured gemfiles
- Rubocop with standard, gradual, & more
- Releases are now signed
- Releases now have checksums

### Changed

- Required ruby version in gemspec >= 1.8.7
  - not bumping major version, because this was already the de-facto minimum
- TravisCI => GitHub Actions
- CODE_OF_CONDUCT.md upgraded to v2.0
- Moved from master to main default branch

### Fixed

- README Badges (CI status)

## [1.0.0] - 2018-10-06

- TAG: [v1.0.0][1.0.0t]

### Added

- negated matchers
- rubocop config

<!-- Contributors (alphabetically) -->
[@darhazer]: https://github.com/darhazer
[@hosamaly]: https://github.com/hosamaly

[Unreleased]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.22...HEAD
[1.0.22]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.21...v1.0.22
[1.0.22t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.22
[1.0.21]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.20...v1.0.21
[1.0.21t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.21
[1.0.20]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.19...v1.0.20
[1.0.20t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.20
[1.0.19]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.18...v1.0.19
[1.0.19t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.19
[1.0.18]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.17...v1.0.18
[1.0.18t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.18
[1.0.17]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.16...v1.0.17
[1.0.17t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.17
[1.0.16]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.15...v1.0.16
[1.0.16t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.16
[1.0.15]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.14...v1.0.15
[1.0.15t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.15
[1.0.14]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.13...v1.0.14
[1.0.14t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.14
[1.0.13]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.12...v1.0.13
[1.0.13t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.13
[1.0.12]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.11...v1.0.12
[1.0.12t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.12
[1.0.11]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.10...v1.0.11
[1.0.11t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.11
[1.0.10]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.9...v1.0.10
[1.0.10t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.10
[1.0.9]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.8...v1.0.9
[1.0.9t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.9
[1.0.8]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.7...v1.0.8
[1.0.8t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.8
[1.0.7]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.6...v1.0.7
[1.0.7t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.7
[1.0.6]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/v1.0.5...v1.0.6
[1.0.6t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.6
[1.0.5]: https://gitlab.com/galtzo-floss/rspec-stubbed_env/-/compare/v1.0.4...v1.0.5
[1.0.5t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.5
[1.0.4]: https://gitlab.com/galtzo-floss/rspec-stubbed_env/-/compare/v1.0.3...v1.0.4
[1.0.4t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.4
[1.0.3]: https://gitlab.com/galtzo-floss/rspec-stubbed_env/-/compare/v1.0.2...v1.0.3
[1.0.3t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.3
[1.0.2]: https://gitlab.com/galtzo-floss/rspec-stubbed_env/-/compare/v1.0.1...v1.0.2
[1.0.2t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.2
[1.0.1]: https://gitlab.com/galtzo-floss/rspec-stubbed_env/-/compare/v1.0.0...v1.0.1
[1.0.1t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.1
[1.0.0]: https://github.com/galtzo-floss/rspec-stubbed_env/compare/a3055964517c159bf214712940982034b75264be...v1.0.0
[1.0.0t]: https://github.com/galtzo-floss/rspec-stubbed_env/releases/tag/v1.0.0
