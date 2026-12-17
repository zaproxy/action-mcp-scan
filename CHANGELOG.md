# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]
### Changed
- Update dependencies.

## [0.1.0] - 2026-05-21

### Added

- Initial release: scan an MCP (Model Context Protocol) server with the ZAP Automation Framework.
- Auto-installs the ZAP `mcp` add-on in the container at runtime.
- Runs `mcp-import`, passive scan, active scan, and emits JSON/HTML/Markdown reports.
- For full control over the AF plan, use [`zaproxy/action-af`](https://github.com/zaproxy/action-af) instead.


[Unreleased]: https://github.com/zaproxy/action-mcp-scan/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/zaproxy/action-mcp-scan/compare/af75e7274953f6b3c080fee3d31b45edaeb3ffe9...v0.1.0
