# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security

## [2.0.0] - 2024-11-04

### Added
- Initial standalone release of Relentless MCP Server
- MCP (Model Context Protocol) server implementation
- Integration with Relentless CMS API
- Notion database validation
- Support for reading and writing to Notion via Relentless API
- Tools:
  - `relentless_get_all_items` - Get all items from an API endpoint
  - `relentless_get_item` - Get a single item by slug
  - `relentless_insert_row` - Insert a new row into Notion database
  - `relentless_validate_schema` - Validate data against Notion database schema
- Comprehensive README with installation and usage instructions
- Example Claude Desktop configuration
- TypeScript support with type definitions

### Changed
- Moved from monorepo to standalone package
- Updated repository URL to standalone repo

[Unreleased]: https://github.com/pranayaryal/relentless-mcp/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/pranayaryal/relentless-mcp/releases/tag/v2.0.0
