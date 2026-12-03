# JCGEAgentInterface Changelog
All notable changes to this project will be documented in this file.
Releases use semantic versioning as in 'MAJOR.MINOR.PATCH'.

## [0.3.2] - 2026-12-03
### Added
- `JCGEOptimize` discovery and guidance for running model-defined policy searches through `jcge_run_experiment`.

### Changed
- Refresh `JCGEBlocks` to v0.1.8, `JCGERuntime` to v0.1.7, and `JCGEExamples` to v0.2.2. Example discovery now includes `StandardCGEPolicyOptimization`.

## [0.3.1] - 2026-09-22
### Changed
- Refresh the released `JCGEExamples` dependency to v0.2.1 so dynamic example discovery includes `GTAP7MCP`.

## [0.3.0] - 2026-09-21
### Added
- MCP tools for source-data guidance (`jcge_import_data_guide`) and discovery of installed reference examples (`jcge_list_examples`).
- `JCGEImportData` and `JCGEExamples` as released MCP-server dependencies.
- Catalog entries for multi-region trade and closure support, inventory conventions, and reusable auxiliary-quantity blocks.
- Equation-rendering controls for block or equation grouping, expanded or family views, closure-condition roles, definitions, and LaTeX width.

### Changed
- Modeling, calibration, solver, and reporting guidance now covers source-neutral data preparation, calibrated start-residual diagnostics, equation report mappings, and physical satellite outputs.
- Package, MCP, and service documentation now describes the expanded agent surface and its model-owned boundaries.

## [0.2.0] - 2026-09-16
### Added
- A typed `ModelAdapter` contract for model metadata, compatibility, construction, calibration, named scenarios and experiments, indicators, and reporters.
- MCP tools for model readiness, declared calibration and checks, named scenarios and experiments, model reporters, and session-scoped provenance.
- Structured study provenance with model/package versions, supplied inputs or parameters, solver/check/report metadata, and ordered record IDs.
- Compatibility, parameter, calibration-input, transport-safety, legacy-registration, and MCP lifecycle test coverage.

### Changed
- Registered-model discovery now reports declared capabilities, compatibility assessment, and the active model while retaining the legacy model-name field.
- Model documentation now covers adapter integration, the lifecycle workflow, provenance retention, and the MCP tool surface.

## Change entries
Added: For new features that have been added.
Changed: For changes in existing functionality.
Deprecated: For once-stable features removed in upcoming releases.
Removed: For features removed in this release.
Fixed: For any bug fixes.
Security: For vulnerabilities.

## [0.1.1] - 2026-05-27
### Added
- Standard MCP JSON-RPC stdio transport with `initialize`, `tools/list`, `tools/call`, and `ping` support.
- MCP tools for JCGE capability discovery, block discovery, block descriptions, model-development guidance, package status, package updates, model loading, solving, validation, rendering, and result export.
- JCGEBlocks dependency for live block catalog discovery and CGE model-building guidance.
- JCGECalibrate dependency and calibration guidance for canonical CSV inputs, SAM loading, starting values, calibration parameters, labeled containers, and currently available helpers.
- Formulation, solver, and reporting guidance tools covering equality systems, inequalities, MCP/complementarity formulations, solver selection, diagnostics, and generated equation reporting.
- Package-status and dry-run/apply package-update actions for released JCGE packages in the active Julia environment.
- Dockerfile, MCP `server.json`, and GitHub Actions workflow for GHCR image publication and MCP Registry publication on future version tags.

### Changed
- `list_packages` now reports both registered agent models and installed/loaded JCGE package versions.
- `render_equations` now delegates to the broader `render_model` action while preserving the existing action name.
- Documentation now describes the agent workflow, MCP server, block discovery, Docker image shape, and MCP registry release process.

## [0.1.0] - 2026-01-22
### Added
- MCP-style request/response schema with validation helpers.
- Handler registry and request dispatch utilities.
- AgentContext registry for model references, last spec, and last result.
- Server entry point with stdio, HTTP, and WebSocket transports.
- Built-in actions for listing models, loading models, solving, rendering equations, and exporting results.
- Basic tests and documentation scaffolding for the agent interface.
