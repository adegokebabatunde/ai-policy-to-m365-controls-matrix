# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- DLP policy starter mapped from Full-enforcement rows
- AUP enforceability scoring rubric

<!-- On release: rename the heading below to "## [1.1.0] - YYYY-MM-DD" using the merge date. -->
## [1.1.0] - Unreleased

### Added
- `agent-coverage/` module: Agent Enforcement Coverage Assessment for AI agent workflows
- Workflow scoping rule, business-critical step criteria, seven assessment areas, five gates, and a rule-derived approval outcome (`agent-coverage/method.md`)
- Coverage status vocabulary mapped to the existing Full / Partial / Advisory modes, with two module-specific values, `None` and `Not assignable` (`agent-coverage/status-vocabulary.md`)
- Evidence collection guidance: assessor roles, log locations, correlation, test safety, troubleshooting, and a 90-day evidence-expiry rule (`agent-coverage/evidence-collection.md`)
- Traffic path reference with Microsoft Learn links, last-validated dates, and validation depth (`agent-coverage/traffic-paths.md`)
- Read-only KQL and Microsoft Graph reference queries, not executed (`agent-coverage/reference-queries.md`)
- Templates: coverage register, transaction trace, residual gap log, approval record, and allowed values
- Fictional worked example covering one agent across two assessment passes
- Pointer in `matrix/enforcement-modes.md` to the module-specific values
- `release-notes-v1.1.0.md`

### Changed
- README: status, problem statement, audience, included files, mapping model, quick start pointer, repository structure, limitations, and roadmap updated for the agent coverage module

## [1.0.0] - 2026-06-09

### Added
- Core policy-to-control matrix (`policy-to-control-matrix.csv`)
- Enforcement-mode definitions (Full / Partial / Advisory)
- Microsoft 365 control catalog
- Public-safe policy statement library
- Architecture, examples, FAQ, and workshop methodology docs
- Full open-source scaffolding (LICENSE, CONTRIBUTING, SECURITY, templates, CI)
