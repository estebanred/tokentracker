# TokenTracker Product Plan

## Goal

Build a macOS menu bar app with Tauri and React that tracks token usage across multiple AI platforms such as Codex and OpenAI, tracks reset times, and expands into the main app UI when clicked from the macOS menu bar.

## Product Direction

- The app should be a macOS-first menu bar utility.
- The primary interaction is through a tray/menu bar icon.
- Clicking the icon opens a compact app window near the menu bar.
- The app should focus on current usage, remaining quota, and next reset time for each platform.

## Core Architecture

### 1. Menu Bar App Shell

- Use a Tauri tray icon as the persistent menu bar presence.
- Hide the dock icon for normal usage.
- Open a small popover-style window when the tray icon is clicked.
- Support quick actions from the tray, such as refresh, open settings, and quit.

### 2. Platform Adapter Model

Build the app around platform adapters so each provider follows the same contract.

Each adapter should expose:

- `fetchUsage()`
- `fetchLimits()`
- `fetchResetTime()`
- `status()`

Initial targets:

- `openai`
- `codex`

Future targets:

- `anthropic`
- `cursor`
- other providers with accessible usage data

If a provider does not expose reliable usage or reset data, the app should support manual entry and manual reset rules.

### 3. Frontend and Backend Split

React should handle:

- app layout
- platform cards
- settings
- onboarding
- charts and summaries

Rust/Tauri should handle:

- tray behavior
- macOS window management
- secure storage access
- background refresh
- notifications
- native commands exposed to React

### 4. Persistence

Use a local-first model.

- Store platform configs, refresh history, limits, and reset rules locally.
- Store sensitive credentials in the macOS Keychain through a secure Tauri integration.
- Use SQLite for durable local data and historical reporting.

## MVP User Experience

The expanded window should show:

- a top summary for current tracked usage
- one card per platform/account
- used tokens
- token limit
- percentage used
- next reset time
- live countdown to reset

Footer actions:

- refresh now
- add platform
- open settings

Settings should support:

- API keys or account credentials
- plan limits
- reset schedule
- notification thresholds
- auto-refresh preferences

## Reset Tracking

Reset tracking should be a first-class feature.

Each platform/account stores a reset type:

- daily
- monthly
- billing-cycle
- manual

The app should:

- compute `nextResetAt`
- show a live countdown
- roll usage into history after reset
- begin a new tracking period automatically
- optionally notify the user before reset or near quota exhaustion

Example notifications:

- "OpenAI resets in 1 hour"
- "80% of monthly limit used"

## Suggested Project Structure

Frontend:

- `src/components/`
- `src/features/platforms/`
- `src/features/usage/`
- `src/lib/`

Tauri/Rust:

- `src-tauri/src/tray.rs`
- `src-tauri/src/window.rs`
- `src-tauri/src/storage.rs`
- `src-tauri/src/platforms/`

## Delivery Phases

### Phase 1

- tray app shell
- popover-style window
- local storage foundation
- settings UI

### Phase 2

- OpenAI adapter
- manual limits
- usage fetch where supported

### Phase 3

- Codex adapter or manual Codex tracking, depending on accessible usage data

### Phase 4

- history charts
- background refresh
- notifications

### Phase 5

- macOS polish
- onboarding
- packaging
- signed distribution build

## Early Risks

- Some platforms may not provide public APIs for token usage or reset time data.
- Codex may need a different integration path than standard OpenAI usage endpoints.
- Exact reset timestamps may not always be available and may need manual configuration.

## Recommended MVP Scope

Start with:

- menu bar shell
- OpenAI support
- manual Codex tracking
- local persistence
- reset countdowns
- notifications

This creates a usable product early, even before every provider has a direct integration.
