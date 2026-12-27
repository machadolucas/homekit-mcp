# homekit-mcp (fork)

A Mac Catalyst app that serves a small **MCP server over the Apple HomeKit framework**, so AI
agents on the same Mac can read and fix how a Home is *organised* in the Apple Home app: rooms,
room assignments and names. Forked from
[TimCinel/homekit-mcp](https://github.com/TimCinel/homekit-mcp) (MIT); see
[docs/fork-changes.md](docs/fork-changes.md) for what differs and why.

> **This repository is public.** Never commit secrets, Apple IDs, developer team IDs,
> provisioning profiles, household or room names, IP addresses, accessory inventories, logs, or
> `artifacts/` output. The signing team ID lives in a host-local env file (see
> [docs/operations.md](docs/operations.md)). Host-specific operating notes belong in the host's
> private documentation, not here.

## Start here

Use this file as the shared project guide. See [the fork changes](docs/fork-changes.md)
before porting an upstream change. The runtime server is `HomeKitSync/HTTPMCPServer.swift`.
The Swift package in `Sources/` exercises shared models and helpers in isolation.
A green package test does not prove that the signed app can access Apple Home.

The optional `.agents/skills` link points at `.claude/skills`. Keep agent
configuration free of credentials. Claude tool permissions apply only to Claude.

## Scope rules

- **Organisation only.** Tools may list homes/rooms/accessories and change rooms, room
  assignments and names. Do **not** add tools that read or write accessory characteristics
  (power, brightness, locks, garage doors, thermostats, alarms, scenes, automations). Device
  control belongs to Home Assistant, which already bridges these accessories; duplicating it here
  would give agents an unaudited second path to locks and alarms.
- **No destructive tools** (removing rooms, accessories, homes, users) without an explicit design
  decision recorded in `docs/`.
- **Exact matching for writes.** Write tools resolve targets by UUID, serial number or exact
  (case-insensitive) name and refuse ambiguous matches. Never reintroduce substring matching for
  writes.
- **Loopback only.** The listener binds `127.0.0.1`; requests with an `Origin` header or a
  non-loopback `Host` are refused (browser CSRF / DNS-rebinding guard). Keep it that way.

## Repository layout

| Path | Purpose |
|---|---|
| `HomeKitSync/HTTPMCPServer.swift` | HTTP listener, MCP JSON-RPC (Streamable HTTP, JSON responses), tools, HomeKit calls |
| `HomeKitSync/MCPApp.swift` | SwiftUI shell: owns the server, loads the menu-bar plug-in, status window |
| `StatusBarPlugin/StatusBarController.swift` | AppKit plug-in (`Contents/PlugIns/StatusBarPlugin.bundle`): menu-bar item, hides the launch window, keeps the app alive with no windows |
| `Shared/StatusBarBridge.swift` | `@objc` protocols between the app and the plug-in, compiled into both targets |
| `HomeKitSync/MCPServer.swift`, `HomeKitManager.swift` | Upstream leftovers (shared models used by tests; unused stdio server) |
| `HomeKitSync/HomeKitSync.entitlements` | `com.apple.developer.homekit` |
| `Sources/`, `Tests/` | Upstream SwiftPM core + tests (`swift test`, no HomeKit needed) |
| `scripts/homekitctl.py` | Stdlib-only CLI over the HTTP endpoint |
| `scripts/manage_homekit_rooms.py` | Plan/apply Apple Home rooms from Home Assistant areas (needs `hass-cli`) |
| `deploy/install.sh` | Build, sign, install to `~/Applications`, (re)start the LaunchAgent |
| `deploy/com.local.homekit-mcp.plist.template` | LaunchAgent template (`@HOME@`, `@PORT@`) |
| `docs/` | Design and operations docs (index below) |

## Verify a change

1. Read [tool contracts](docs/tools.md). Keep stable identifiers, reject ambiguous
   writes and return `changed: false` on a repeated operation. Check failure
   paths with synthetic names and identifiers. Never use a real room change
   to test discovery.
2. Run `make lint` with SwiftLint installed. `make test-ci` runs `swift test`
   without HomeKit. `make test` targets Mac Catalyst through Xcode. Use the
   host resource guard for builds and full suites where required. For CLI-only
   edits, `python3 scripts/homekitctl.py --help` works without a running server.
3. For an unsigned compile on a Mac with full Xcode, use the following command.
   Apply the host guard where required. `make build` permits provisioning updates,
   so reserve it for a signing workflow.

```sh
xcodebuild -project HomeKitSync.xcodeproj -scheme HomeKitSync \
  -configuration Debug -destination 'platform=macOS,variant=Mac Catalyst' \
  CODE_SIGNING_ALLOWED=NO build
```

## Installation and live verification

`make install` calls `deploy/install.sh`. It replaces the running application.
Use it only for a requested deployment. Read [operations](docs/operations.md)
first. Treat logs, health responses and accessory listings as private.


- Requires full Xcode (not just Command Line Tools). Use `DEVELOPER_DIR` rather than
  `xcode-select` if the active developer dir is the CLT.
- The app must be **signed with a team that has the HomeKit capability**; unsigned builds compile
  but HomeKit returns no homes. The profile is created once in the Xcode GUI (Signing &
  Capabilities). Keep local `DEVELOPMENT_TEAM` changes out of `project.pbxproj` commits. Pass the team at build time. Details in [docs/operations.md](docs/operations.md).
- Never launch the built app by exec'ing `Contents/MacOS/HomeKitMCP` from launchd: Mac Catalyst
  apps must start through LaunchServices (`open`).
- Builds are heavy on the reference host: `deploy/install.sh` wraps `xcodebuild` in the host's
  `heavy-job.sh` guard when present. On exit 75, stop and report. Never nest or bypass the guard.
- After installing: `curl -fsS http://127.0.0.1:3040/health` and
  `python3 scripts/homekitctl.py tools`.

## Further reading

- [docs/fork-changes.md](docs/fork-changes.md) — differences from upstream and the reasons (security, scope, protocol).
- [docs/tools.md](docs/tools.md) — MCP tool reference, argument resolution rules, result shapes.
- [docs/operations.md](docs/operations.md) — signing, install, LaunchAgent, logs, re-signing, troubleshooting, registering with Claude Code and Codex.
