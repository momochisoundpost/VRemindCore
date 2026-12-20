# Changelog

All notable changes to `VRemindCore` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- **License:** Relicense `VRemindCore` from the standard MIT License to the **MIT + NO CLAUDE License (`MITNC-1.0`)**.
- **Agent Workflow Docs:** Updated `docs/AGENTS.md` and `README.md` to reflect the updated model stack (Gemini Neon for brainstorming, Gemini Carbon for planning, Gemini Helium / Hydrogen or Gemma 4 for execution) and preference for open-weight or ethical non-Anthropic models.

## [1.1.0] - 2026-12-18

### Added
- **Kick Stream Provider (`KickStreamProvider` & `KickResponseParser`):**
  - Supports Kick's official Public API v1 (`api.kick.com/public/v1/channels`) with optional BYO OAuth 2.1 `KickCredentials` (`id.kick.com/oauth/token`) and a per-credential single-flight `KickTokenCache` actor with automatic `401` retry.
  - Falls back to Kick's keyless public web endpoint (`kick.com/api/v2/channels/<slug>`) when no credentials are provided.
  - Keeps `AppSettings.swift` untouched (no secrets persisted in plaintext JSON).
- **Rumble Stream Provider (`RumbleStreamProvider` & `RumblePageParser`):**
  - Keyless HTML scraping for both `rumble.com/c/<name>` and `rumble.com/user/<name>` namespaces, checking `/livestreams` first with a single `404` fallback to the base channel URL.
  - Balanced tag-depth card scanner handles nested `<div>` elements cleanly without truncating live/upcoming stream cards.
  - Classifies Cloudflare challenges and HTTP `403`/`429`/`5xx` responses as `.unrecognized` so cached stream history is never clobbered.
- **Multi-Platform Identity & Registry:**
  - Added `.kick` and `.rumble` to `StreamPlatform` and handle normalization/URL auto-detection in `WatchedChannel` (canonical IDs `kick:<slug>`, `rumble:c/<name>`, `rumble:user/<name>`).
  - Registered Kick and Rumble in `StreamProviderRegistry.default` and added `StreamProviderRegistry.makeDefault(kickCredentialsProvider:)`.
- **Tests & Documentation:**
  - Added `KickStreamProviderTests`, `RumbleStreamProviderTests`, and updated `PlatformAndChannelTests`, `StreamProviderRegistryTests`, `docs/PROVIDERS.md`, and `README.md` (87 passing tests on Windows Swift 6.0.3).

### Changed
- **Lowered macOS Deployment Floor to 10.15+:** Updated `Package.swift` from `.macOS(.v12)` to `.macOS(.v10_15)` and unified `StreamMonitorEngine.defaultFetcher` on continuation-based `URLSession.dataTask(with:)`.

### Fixed
- **Windows/Linux Test Compilation:** Added missing `#if canImport(FoundationNetworking)` guard in `StreamMonitorEngineTests.swift`.

## [1.0.0] - 2026-11-13

### Added
- **Standalone Cross-Platform Swift Package (`VRemindCore`):** Extracted from VRemind 1.3 ("Better Together") into an independent pure-`Foundation` (+ `FoundationNetworking`) library with zero Apple UI/runtime framework dependencies.
- **Multi-Platform Stream Models:** Added `StreamPlatform` (`.youtube`, `.twitch`), `WatchedChannel` (canonical `(platform, handle)` identifiers, input normalization, URL auto-detection, and automatic migration from legacy v1.2 YouTube-only records), `StreamStatus`, `ChannelFetchResult`, `AppSettings`, `ElapsedTime`, and `GitHubRelease`.
- **Zero-API-Key Providers & Parsers:**
  - `StreamProvider` protocol and `StreamProviderRegistry`.
  - `YouTubeStreamProvider` & `LivePageParser` (`@handle/live` HTML + string-aware `ytInitialPlayerResponse` JSON extraction).
  - `TwitchStreamProvider` & `TwitchResponseParser` (key-free public web GraphQL client query).
- **Bounded-Concurrency Monitoring Engine (`StreamMonitorEngine`):** Ephemeral cache-free `URLSession`, 3-channel batch concurrency via `withTaskGroup`, event-driven `MonitorEvent` notifications with deduplication checks, and section sorting (`splitSections`).
- **Celebration Detection (`CelebrationDetector`):** Multilingual EN / ID / JA milestone keyword scanning for birthdays, debuts, and anniversaries, plus Dec 31 developer birthday support.
- **Portable File Persistence (`StorageProtocols`):** `ChannelStorage` and `SettingsStorage` protocols with pure-`Foundation` atomic JSON file backends (`JSONFileChannelStorage`, `JSONFileSettingsStorage`).
- **Utilities & Portability Guardrails:** `SemanticVersion`, `SecretCheck`, and automated forbidden-import verification in `VRemindCoreTests`.
