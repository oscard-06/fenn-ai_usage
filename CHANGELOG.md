# Changelog

All notable changes to AI Usage are listed here. Versions follow [Semantic Versioning](https://semver.org).

## [1.0.1] - 2026-12-10

### Fixed

- **Connect AI layout & copyable instructions**: Wrapped the provider picker, guide links, and setup controls inside the available panel width so instruction text wraps cleanly without right-edge clipping and the **Link token** button always stays visible. Added one-click **Copy** buttons for CLI commands (`claude`, `/login`, `codex login`, `gh auth login`) and full setup instructions.
- **Claude OAuth authentication (`re-auth` fix)**:
  - Sent the required `User-Agent: claude-code/<version>` and `Content-Type: application/json` headers on `api.anthropic.com/api/oauth/usage` requests so valid Claude Code OAuth tokens are no longer rejected or aggressively rate-limited.
  - Added credential discovery for `CLAUDE_CONFIG_DIR`, `~/.config/claude/.credentials.json`, and Windows Credential Manager alongside `~/.claude/.credentials.json`, and fixed `expiresAt` parsing for both seconds and milliseconds timestamps.
  - Normalised pasted tokens (stripping quotes, `Bearer ` prefixes, or extracting `claudeAiOauth.accessToken` from pasted credentials JSON), cleared inputs reliably after linking, and surfaced clear guidance when a browser `sessionKey` (`sk-ant-sid…`) or `setup-token` is used.

## [1.0.0] - 2026-11-26

### Added

- Initial public release: live AI usage limits for Claude, ChatGPT, Antigravity, Gemini, OpenRouter, GitHub Copilot, and custom JSON endpoints on Fenn's taskbar and floating notch.

[1.0.1]: https://github.com/oscard-06/fenn-ai_usage/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/oscard-06/fenn-ai_usage/releases/tag/v1.0.0
