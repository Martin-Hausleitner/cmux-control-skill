---
name: cmux-control
description: Use when an agent must inspect or control Martin's local CMUX app: workspaces, panes, surfaces, Markdown/file viewers, browser panes, right sidebar, status pills, progress bars, logs, screenshots/read-screen, or VCVM-to-CMUX display requests for Anti-Gravity/AGY sessions.
---

# CMUX Control

Use this skill for deterministic CMUX layout/control from the Mac-local control plane.
Official docs checked: https://cmux.com/docs/skills, https://cmux.com/docs/api, https://cmux.com/docs/configuration.

## Usage Doku: "Wie nutze ich cmux am besten" (Manager-Live-Layout)

Das Manager-Live-Layout zielt darauf ab, den Überblick über parallele Agenten und Tasks zu behalten, ohne den Fokus für die aktive Eingabe zu stehlen.
- **Links (Hauptbereich):** Der Haupt-Terminal, in dem der Manager/Agent aktiv arbeitet (`--focus true`).
- **Rechts (Splits):** Read-Only oder Log-Panes, die Live-Updates von Subagenten oder Heartbeats anzeigen (`--focus false`).
- **Sidebar:** Anzeige von offenen Dateien, Sessions oder Feeds.
- **Status/Progress:** Nutze Status-Pills und Progress-Bars, um den Manager auf dem Laufenden zu halten, anstatt den Haupt-Terminal mit Logs zu überfluten.
- **Regel:** Nutze für alle neuen Anzeigepanels `--focus false`, damit der Cursor im Arbeits-Pane bleibt. Öffne Markdown-Dateien gerendert und strukturiert für schnelles Lesen.

## Boundary

- `cmux` is Mac-local. VCVM AGY sessions must not pretend they can run it directly.
- VCVM AGY sessions write CMUX requests under `/home/coder/agent-mon/cmux-requests/`; the Mac-local manager executes them with `/Users/mh/.local/bin/cmux`.
- Prefer additive, reversible UI changes: open/read/focus/status/log. Do not close workspaces, panes, or surfaces unless the user explicitly asks.
- Use `--focus false` / `--no-focus` for helper viewers so live agent terminals keep input focus.
- Never send secrets through `cmux send` or visible panes.

## Discover

```bash
cmux identify --json
cmux capabilities
cmux list-workspaces
cmux tree --all
cmux list-panes --workspace workspace:20
cmux list-pane-surfaces --workspace workspace:20 --pane pane:97
cmux read-screen --workspace workspace:20 --surface surface:101 --lines 80
cmux sidebar-state --workspace workspace:20
```

## Show Files And Plans

```bash
cmux open /absolute/path/to/file.md --workspace workspace:20 --pane pane:104 --focus false
cmux markdown open /absolute/path/to/plan.md --focus false
cmux open /absolute/path/to/image.png --workspace workspace:20 --focus false
cmux diff --source unstaged --cwd /absolute/project --workspace workspace:20 --focus false
```

## Pane Management & Splits

```bash
# Split current pane vertically or horizontally
cmux split-pane --direction vertical --focus false
cmux split-pane --direction horizontal --percentage 30 --focus false

# Create a new pane specifically for a heartbeat or live monitor
cmux new-pane --workspace workspace:20 --direction right --type terminal --name "Heartbeat" --focus false
cmux send-keys --workspace workspace:20 --pane Heartbeat "tail -f /var/log/agent-heartbeat.log" Enter

# List existing panes
cmux list-panes --workspace workspace:20
```

## Control Surfaces & Send Keys

```bash
cmux send --workspace workspace:20 --surface surface:101 "status prompt"
cmux send-key --workspace workspace:20 --surface surface:101 Enter
cmux send-keys --workspace workspace:20 --pane pane:97 "npm run dev" Enter
cmux trigger-flash --workspace workspace:20 --surface surface:101
cmux focus-pane --workspace workspace:20 --pane pane:97
```

## Workspace Management

```bash
# Rename the current workspace
cmux rename-workspace --workspace workspace:20 "AGY · openaudio · VCVM"

# Create a new workspace
cmux new-workspace --name "Agent Monitoring"

# Switch to a different workspace
cmux switch-workspace --workspace workspace:20
```

## Right Sidebar

```bash
cmux right-sidebar show --workspace workspace:20 --no-focus
cmux right-sidebar files --workspace workspace:20 --no-focus
cmux right-sidebar find --workspace workspace:20 --no-focus
cmux right-sidebar sessions --workspace workspace:20 --no-focus
cmux right-sidebar feed --workspace workspace:20 --no-focus
cmux right-sidebar dock --workspace workspace:20 --no-focus
```

## Status, Logs, Progress

```bash
cmux set-status agy "AGY live" --workspace workspace:20 --icon sparkles --color "#30d158" --priority 90
cmux set-progress 0.6 --label "Context loaded" --workspace workspace:20
cmux log --level progress --source agy --workspace workspace:20 "OpenSpec handoff loaded"
cmux clear-progress --workspace workspace:20
cmux list-log --workspace workspace:20 --limit 10
```

## Browser Panes

```bash
cmux new-pane --workspace workspace:20 --direction right --type browser --url http://127.0.0.1:3000 --focus false
cmux browser snapshot --surface surface:123 --interactive
cmux browser screenshot --surface surface:123 --out /tmp/cmux-browser-proof.png
```

## VCVM Request Protocol

When running inside VCVM, write a request like:

```markdown
# CMUX Request

requested_by: agy-openaudio
host_boundary: VCVM cannot run cmux; Mac-local manager must execute.
action: open_markdown_right_pane
workspace_hint: AGY · openaudio · VCVM
file_path: /Users/mh/session-manager-work/agent-mon-openspec/cmux-plan-previews/agy-openaudio-plan-summary-current.md
suggested_command: cmux open /Users/mh/session-manager-work/agent-mon-openspec/cmux-plan-previews/agy-openaudio-plan-summary-current.md --workspace workspace:20 --focus false
safety: additive only, no close/delete, no secrets
proof_expected: cmux tree/read-screen after execution
```

Place it in `/home/coder/agent-mon/cmux-requests/` and mention the path in the lane proof.

## Validate

After each UI action, verify with at least one of:

```bash
cmux tree --workspace workspace:20
cmux read-screen --workspace workspace:20 --lines 40
cmux list-pane-surfaces --workspace workspace:20 --pane pane:104
cmux sidebar-state --workspace workspace:20
```
