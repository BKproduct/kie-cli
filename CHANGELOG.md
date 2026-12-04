# Changelog

All notable changes to this project are listed here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed
- The version flag in the goreleaser config used the short module name, so release builds did not set the version.

### Added
- GitHub Actions workflow: build, vet and test on every push to `main` and every pull request.

## [1.0.0] - 2026-11-17

### Added
- `kie-cli`: command-line client for the KIE.ai generation API (image and video jobs, status polling, credits, download links).
- `kie-mcp`: MCP server for AI agents, built from the same code.
- JSON output, field selection, dry runs and predictable exit codes.
- Agent skill file (`SKILL.md`).
