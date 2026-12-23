# CrynaGuard AntiCheat

A lightweight, premium-quality Minecraft AntiCheat plugin for **Paper / Purpur (1.21.5 – 26.4)** built with **Java 25**, **Maven**, **Adventure MiniMessage**, and **SQLite**.

## Features

- **20 Real Detection Modules** (no stub checks):
  - **Movement**: Speed Hack, Fly Hack, NoFall, Jesus Hack, Spider Hack, Invalid Movement (VClip/HClip/Step/Phase/NaN), Timer Hack
  - **Combat**: KillAura (FOV/Multi-Target/Snap/Wall-Hit), AutoClicker (CPS + Statistical Variance), Reach Hack (3D BoundingBox + `ENTITY_INTERACTION_RANGE`), Velocity Hack, AntiKnockback, Criticals
  - **World**: FastBreak (`BLOCK_BREAK_SPEED` + Efficiency + Haste), FastPlace, Scaffold
  - **Exploits**: Inventory Hack (InvMove/ChestStealer/CombatOverlap), BadPackets, Duplication Exploits (Book NBT bombs, illegal stacks, nested Shulkers, mount-container race dupes, drop-swap spam), Suspicious Exploits (Illegal Glide, BoatFly/Speed, Nuker, FastBow, FastConsume, Sign overflow)
- **Warn-First, Fast 3-Day Auto-Ban Flow**:
  - First confirmed violation sends a clear **warning** (chat message + screen Title/Subtitle + ActionBar + sound + staff alert).
  - Continued cheating triggers an **automatic 3-day ban** (default `3d`, configurable globally or per check).
  - Cross-check escalation catches cheaters switching hacks quickly.
  - Lag protection via TPS & ping compensation prevents false bans during spikes.
  - Permanent SQLite ban history with **automatic expiry cleanup** and instant admin **unban** (`/cryguard unban <player>`).
- **MiniMessage, RGB & Gradient Support**: Fully customizable `messages.yml`.
- **Integrations**: Optional soft-depends for **LuckPerms**, **PlaceholderAPI** (`%crynaguard_*%`), and **Vault**.

## Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/cryguard` | — | Show help menu (aliases: `/cg`, `/crynaguard`, `/anticheat`) |
| `/cryguard reload` | `crynaguard.command.reload` | Reload `config.yml`, `messages.yml`, and tasks |
| `/cryguard alerts` | `crynaguard.alerts` | Toggle real-time staff alerts |
| `/cryguard info <player>` | `crynaguard.command.info` | View live player detection telemetry & VL |
| `/cryguard history <player>` | `crynaguard.command.history` | View permanent ban & violation history |
| `/cryguard ban <player> [duration] [reason]` | `crynaguard.command.ban` | Manual ban (e.g. `3d`, `12h`, `perm`) |
| `/cryguard unban <player>` | `crynaguard.command.unban` | Unban a player (online or offline; history preserved) |
| `/cryguard checks` | `crynaguard.command.checks` | List all checks, status, thresholds & durations |
| `/cryguard debug [player]` | `crynaguard.command.debug` | Toggle live check debug diagnostics |

## Permissions

- `crynaguard.*` — All CrynaGuard permissions (default: `op`)
- `crynaguard.admin` — Full admin access
- `crynaguard.alerts` — Receive staff alerts, warnings, and ban titles
- `crynaguard.bypass` — Bypass all checks (default: `false`)
- Extra exempt permissions can be configured in `config.yml` under `permissions.exempt-permissions`.

## PlaceholderAPI Placeholders

- `%crynaguard_tps%`
- `%crynaguard_checks_enabled%`
- `%crynaguard_checks_total%`
- `%crynaguard_active_bans%`
- `%crynaguard_total_bans%`
- `%crynaguard_total_violations%`
- `%crynaguard_vl%`
- `%crynaguard_warnings%`
- `%crynaguard_ping%`
- `%crynaguard_alerts%`

## Installation

1. Ensure your Paper or Purpur server (1.21.5 – 26.4) is running on **Java 25**.
   *(Paper 26.x requires Java 25 natively. If running Paper 1.21.5 on Java 21, change `<maven.compiler.release>` in `pom.xml` to `21` and rebuild.)*
2. Place `CrynaGuard-1.0.0.jar` into your server's `plugins/` folder.
3. Start or restart the server. CrynaGuard generates:
   - `plugins/CrynaGuard/config.yml`
   - `plugins/CrynaGuard/messages.yml`
   - `plugins/CrynaGuard/crynaguard.db`
4. Optional: install **LuckPerms**, **PlaceholderAPI**, and/or **Vault** — CrynaGuard hooks into them automatically.
5. Customize `config.yml` and `messages.yml`, then run `/cryguard reload`.

## Building from Source

```bash
mvn clean package
```

Output JAR: `target/CrynaGuard-1.0.0.jar` (includes bundled SQLite JDBC driver).

A GitHub Actions workflow is included at `.github/workflows/build.yml` to build and upload the JAR automatically on push, pull request, or release tag (`v*`).
