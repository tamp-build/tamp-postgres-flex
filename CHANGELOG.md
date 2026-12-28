# Changelog

All notable changes to **Tamp.PostgresFlex** are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-28 - parameter verbs work; firewall-rule verbs need az 2.87.0

### Changed

- **Breaking on az 2.86.0 and earlier: `FirewallRuleCreate`, `FirewallRuleDelete` and `FirewallRuleList` now need az 2.87.0 or later** (#19). az 2.87.0 renamed the arguments of these commands: the rule went from `--rule-name` to `--name`, and the server from `--name` to `--server-name`. This package still emitted the old names, so all three verbs failed on every az since 2.87.0 (`unrecognized arguments: --rule-name ...`, or `the following arguments are required: --server-name/-s`). They now emit the new names.

  **After upgrading:** check `az --version` on your build agents and run `az upgrade` if it is below 2.87.0. On an older az these three verbs now fail with `unrecognized arguments`. If you cannot upgrade az, stay on 0.2.0 for them. No build script changes: `SetName` is still the server and `SetRuleName` the rule.

### Fixed

- **`ParameterSet` and `ParameterShow` work** (#18). They passed `--name` twice, once for the parameter and once for the server, and never `--server-name`, so az rejected every call with `(--server-name | --ids) are required`. Both verbs had been unusable since 0.1.0, on old and new az alike (checked with 2.83.0 and 2.94.1). The server is now passed as `--server-name`. No build script changes, and this fix does not depend on az 2.87.0.

### Added

- `PostgresFlexSettingsBase.ServerNameOption`, a protected virtual property naming the option that carries the server name. The default is `--name`, so settings classes of your own that derive from the base emit what they did before.

## [0.2.0] - 2026-11-20 - .NET 11 in, .NET 8 and .NET 9 out

### Changed

- **Multi-targets `net10.0;net11.0`** instead of `net8.0;net9.0;net10.0` ([ADR 0015](https://github.com/tamp-build/tamp/blob/main/docs/adr/0015-target-framework-strategy.md)). .NET 11 shipped 2026-11-10 and .NET 8 and .NET 9 reached end of support the same day; the rule is to add a TFM the day a release ships and drop one the day Microsoft ends its support. `global.json` pins SDK 11.0.100.

  **If you target `net8.0` or `net9.0`, stay on the previous version** — this one carries no assets your project can resolve.

- **`Tamp.*` pinned to 1.21.0**, which carries a SARIF fix worth knowing about if this project's output is read as evidence: before 1.21.0, a SARIF result whose scanner omitted `level` was read as `none` — the least severe value — instead of the declared `warning`, on every runtime before net11 ([tamp#166](https://github.com/tamp-build/tamp/issues/166)).

- **Publishing moved to nuget.org trusted publishing (OIDC).** The `tamp_nuget_api_key` org secret expired 2026-11-01 along with every other pre-2026-08-17 nuget.org key. The publish job now mints a short-lived key from its own OIDC token, so there is no long-lived credential to rotate or leak.

## [0.1.1] — 2026-09-27

### Added

- Package now ships XML documentation files (`.xml`) alongside the assembly, so consumers get IntelliSense and API docs. (Mirrors [tamp-build/tamp#3](https://github.com/tamp-build/tamp/pull/50).)


## [0.1.0] - 2026-05-13

### Added

- Initial release. Lifecycle (`Start`, `Stop`, `Restart`), introspection (`Show`, `List`),
  firewall-rule CRUD (`FirewallRuleCreate`, `FirewallRuleDelete`, `FirewallRuleList`),
  server-parameter operations (`ParameterSet`, `ParameterShow`), admin-password rotation
  (`UpdateAdminPassword`). Filed under TAM-177.

- `UpdateAdminPassword.Password` is `Secret`-typed and registered with the runner's
  redaction table.

- `List` uses subscription / resource-group scope rather than server scope (no `--name`
  required), since enumeration across servers is the typical use case.

- `FirewallRuleDelete.Yes` defaults to `true` so build scripts don't hang on the CLI's
  confirmation prompt.

### Notes

- Driven by Strata's adoption-wave gap list 2026-05-13. P2 priority, shipping in the
  same wave as `Tamp.AzureAppService` since both wrap thin `az` subsets.
