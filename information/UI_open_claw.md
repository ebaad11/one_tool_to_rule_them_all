# OpenClaw UI Components

## Primary Interface: Messaging Apps
The main way users interact is through **existing messaging apps** — WhatsApp, Telegram, Discord, Slack, Signal, iMessage, etc. You just message your agent like texting a friend. No custom chat app needed. Commands like `/status`, `/new`, `/think`, `/stop` work in any channel.

## Web Dashboard (Admin Panel)
Served locally at `http://localhost:18789/`, it has these panels:

- **WebChat** — built-in chat with streaming responses, tool output cards, stop button
- **Channel Management** — status of connected channels (WhatsApp/Telegram/Discord), QR login
- **Sessions Dashboard** — active sessions with thinking/verbose toggles
- **Cron Jobs** — schedule tasks, view run history, toggle announcements
- **Skills** — enable/disable, install skills, manage API keys
- **Config Editor** — schema-driven form + raw JSON editor
- **Logs Viewer** — live log tailing with filtering

## macOS Menu Bar App
- **Animated lobster icon** in the menu bar (animates when working)
- **Voice wake** — say "Hey Molty" for push-to-talk (runs locally, no cloud)
- **Canvas panel** — a borderless, resizable panel near the cursor that renders dynamic HTML/CSS/JS content using the A2UI protocol (Agent-to-UI)
- Native macOS notifications

## Windows System Tray (by Scott Hanselman)
- **Pixel-art lobster** with color-coded status indicators
- Flyout menu with sections: Status, Sessions, Channels, Actions, Settings
- **Quick Send** hotkey (`Ctrl+Alt+Shift+C`) to message without opening full UI
- Toast notifications, dark/light mode

## Terminal UI (TUI)
- Launched via `openclaw tui` — styled terminal prompts with colors
- Used for the **onboarding wizard**: security acknowledgment, model/API key setup, channel config, workspace setup, and personality "hatching"

## Personality Files (Workspace)
Not UI per se, but core to the experience:
- **SOUL.md** — behavioral philosophy, tone, boundaries ("You're not a chatbot. You're becoming someone.")
- **IDENTITY.md** — name, emoji, creature type, vibe
- **AGENTS.md** — operating instructions loaded every session
- **USER.md** — who the user is
- **SHIELD.md** — optional security policy

## Design Language
- **Lobster/crab mascot** throughout
- Dark theme with coral and cyan accents
- Tagline: "The lobster way"
- Philosophy: CLI-first, no MCP — the agent discovers and chains CLI tools on its own

## Key Takeaway
There is no single "app" UI. OpenClaw meets you where you already are (WhatsApp, terminal, menu bar) with a web dashboard for admin control. That's the core design philosophy.
