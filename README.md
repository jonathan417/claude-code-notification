# Setting Up Claude Code Notification Sounds (macOS)

Claude Code often pauses mid-task to ask for permission or finishes silently — so you sit there waiting, not knowing it needs you. This tutorial sets up a sound + banner alert whenever that happens, using `terminal-notifier` + hooks in `~/.claude/settings.json`.

Simple notification with sound:

<img width="370" height="80" alt="image" src="https://github.com/user-attachments/assets/168dca17-06a5-403f-ba74-705f0a2fa18b" />

## 1. Install `terminal-notifier`

```bash
brew install terminal-notifier
```

Why: macOS heavily restricts `osascript display notification` — it often exits 0 but shows nothing. `terminal-notifier` has its own bundle ID and registers cleanly with Notification Center.

## 2. Test + Grant Permission

```bash
# Trigger the first-time auth popup → click Allow
/opt/homebrew/bin/terminal-notifier -title "Setup" -message "Enable me!"

# Open System Settings → Notifications directly
open "x-apple.systempreferences:com.apple.Notifications-Settings.extension"
```

In the Settings page that opens, scroll down to find **terminal-notifier** and confirm:
- Allow Notifications: ON
- Play sound for notifications: ON
- Notification style: Banners or Alerts

## 3. Add Hooks to `~/.claude/settings.json`

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/opt/homebrew/bin/terminal-notifier -title \"Claude Code\" -message \"Task complete\" -sound Funk >/dev/null 2>&1 || true"
          }
        ]
      }
    ],
    "PermissionRequest": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "/opt/homebrew/bin/terminal-notifier -title \"Claude Code\" -message \"Permission needed\" -sound Funk >/dev/null 2>&1 || true"
          }
        ]
      }
    ]
  }
}
```

### When each hook fires

| Hook | Triggers when |
|---|---|
| `Stop` | A task completes (Claude finishes a turn) |
| `PermissionRequest` | Claude needs your approval (file write, command execution) |

## 4. Change the Sound

Available macOS system sounds:
`Basso` `Blow` `Bottle` `Frog` `Funk` `Glass` `Hero` `Morse` `Ping` `Pop` `Purr` `Sosumi` `Submarine` `Tink`

Replace `-sound Funk` with any of the above. Preview a sound:

```bash
afplay /System/Library/Sounds/Funk.aiff
```

## 5. Apply

Hooks load when a new conversation starts — **open a new Claude Code session** for the changes to take effect.

---

## One-Click Setup Script (for new users)

```bash
#!/bin/bash
set -e

command -v brew >/dev/null || { echo "Install Homebrew first: https://brew.sh"; exit 1; }
command -v terminal-notifier >/dev/null || brew install terminal-notifier

NOTIFIER=$(command -v terminal-notifier)
SOUND="${SOUND:-Funk}"
SETTINGS=~/.claude/settings.json

"$NOTIFIER" -title "Claude Code Setup" -message "Click Allow to enable notifications"
open "x-apple.systempreferences:com.apple.Notifications-Settings.extension"

mkdir -p ~/.claude
[ -f "$SETTINGS" ] || echo '{}' > "$SETTINGS"

jq --arg n "$NOTIFIER" --arg s "$SOUND" '
  .hooks.Stop = [{
    hooks: [{
      type: "command",
      command: ($n + " -title \"Claude Code\" -message \"Task complete\" -sound " + $s + " >/dev/null 2>&1 || true")
    }]
  }] |
  .hooks.PermissionRequest = [{
    matcher: ".*",
    hooks: [{
      type: "command",
      command: ($n + " -title \"Claude Code\" -message \"Permission needed\" -sound " + $s + " >/dev/null 2>&1 || true")
    }]
  }]
' "$SETTINGS" > "$SETTINGS.tmp" && mv "$SETTINGS.tmp" "$SETTINGS"

echo "Done! Restart Claude Code to apply."
echo "To change sound: SOUND=Submarine ./setup-cc-noti.sh"
```

Usage:

```bash
chmod +x setup-cc-noti.sh
./setup-cc-noti.sh
```

To use a different sound:

```bash
SOUND=Submarine ./setup-cc-noti.sh
```

**Note:** This script overwrites the `Stop` and `PermissionRequest` hook arrays. If you have other hooks for these events (e.g., from VSCode extensions like `mayerwin.ai-agent-sound-notification`), back up first:

```bash
cp ~/.claude/settings.json ~/.claude/settings.json.bak
```

## Troubleshooting

**Notification doesn't appear, but command exits 0**
- macOS blocked it silently. Open `System Settings → Notifications` and find `terminal-notifier`. Make sure "Allow Notifications" is on.
- Check Focus Mode (Control Center, top-right) — it silently suppresses notifications.

**`terminal-notifier` not in the Notifications list**
- It only appears after the first time it tries to send a notification. Run the test command in Step 2 again.

**Sound plays but no banner**
- Notification style is set to "None" — change to "Banners" or "Alerts" in System Settings → Notifications → terminal-notifier.

**Banner shows but no sound**
- "Play sound for notifications" toggle is off in System Settings → Notifications → terminal-notifier.
- System volume is 0, muted, or output is routed to a disconnected device (check Control Center → Sound).
