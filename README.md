<div align="center">

# Valorant Hwid Spoofer — Windows 10/11 Build


[![status](https://img.shields.io/badge/STATUS-RELEASED-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-205-84cc16?style=for-the-badge&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.8%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Valorant HWID Spoofer is a local utility that masks the hardware identifiers FiveM collects, helping players return to servers after hardware bans. It runs entirely on your machine, leaves game files and server logic alone, and keeps a safe copy of your original values so nothing is permanent.

## ✅ Requirements Checklist

| Item | Notes |
|---|---|
| PowerShell | 5.1+ (ships with Windows 10/11) |
| Operating System | Windows 10 or 11, 64-bit |
| Network Access | Needed once to pull the script |
| Administrator Rights | Not necessary |

## Feature Overview

- Valorant masking — replaces the hardware identifiers the client reports, so a previously flagged rig appears as a fresh, clean machine.
- Session-based or persistent modes — lock a chosen identity across reboots, or roll a new set on every launch for one-off sessions.
- Profile system — create, label, and switch between spoof profiles to keep identities separated by server or purpose.
- Single-action apply & revert — activate a spoof or roll back to stock values instantly, with originals backed up automatically.
- Live status display — see which identifiers are currently active versus your real ones at any time.
- Lean and dependency-free — a standalone tool that never interferes with the game client.
- Config-driven behavior — control persistence mode, default profile, and restore-on-exit through a simple config file.

## How It Works

The tool sits between your Valorant client and the identifiers it exposes to servers. At startup, it generates a fresh, isolated hardware fingerprint and swaps it in before the client hands anything to a connecting server — so every session presents clean, consistent values instead of your machine's originals.

The interface stays minimal: a compact HUD shows the current spoof state and connection readiness, with hotkeys to toggle or regenerate on the fly. Everything is limited to the identifiers the client reports — no gameplay logic, no server-side patches, no engine changes.

Under the hood, it intercepts the relevant query paths at runtime, patches returned values in memory, and restores originals on exit. Fingerprints are validated against the format and checksum rules the client expects, so servers see plausible hardware rather than random noise. State lives only in memory and is cleared on shutdown.

## Modules & Settings

### Hardware Profile Review
A preview stage before any spoof is applied, letting you see exactly what the FiveM client is about to expose. It pulls values from the currently selected profile via the preset system.

- Profile summary groups the identifier set the spoofing layer will present by category.
- Side-by-side comparison checks intended replacements against values currently in use.
- Confirmation step requires explicit acknowledgement before a profile takes effect.
- Status line reports whether the reviewed profile is ready to apply or still missing required categories.

### Identifier Category Selection
Controls the scope of a spoof by letting you enable or disable groups of hardware identifiers instead of changing everything at once.
- Independent toggles for drive serials, motherboard details, and related system identifiers.
- Coverage indicator shows which categories the active profile will modify and which stay untouched.
- Dependency notice highlights linked categories, so disabling one reveals related entries that also change.
- Selection state carries into review and application, so what you configure is what gets applied.

### Profile Presets & Management
Stores reusable configurations so different spoofing setups can be kept and swapped without rebuilding them each time.

- Profile list displays all saved presets with the active one clearly marked.
- Create, rename, and delete actions keep presets organized by purpose or server.
- Launch profile setting determines which preset is applied when preparing a Valorant session.
- Duplicate option copies an existing preset as a starting point for a new configuration.

### Per-Value Overrides
Allows manual adjustment of individual identifiers when a generated value isn't suitable, while the rest of the profile stays intact.

- Manual entry for a single identifier, tied to its category so the change stays in the correct group.
- Override markers distinguish manual input from preset-generated values.
- Clear override action returns a value to the preset's generated entry.
- Override summary lists all manual changes for review alongside preset values.

### Apply & Restore Workflow
Handles the transition between spoofed and original hardware identifiers and makes the current state visible.

- Apply action activates the selected profile, including category selection and overrides.
- Restore action returns the system to captured originals without rebuilding a profile.
- State indicator distinguishes original values from spoofed values currently in effect.
- Pre-session check reports whether the chosen profile is fully configured before connecting to Valorant.

### Change Log & Backup
Two related modules that record spoofing activity and preserve original values, keeping changes traceable and reversible.

- Session log entries record each applied or restored action, its scope, and the profile used.
- Log filtering by profile or action type helps locate a specific change in longer sessions.
- Backup capture stores current identifier values with a timestamp before spoofing begins.
- Backup list allows selection of a restore point, with the chosen backup feeding the restore action.

### Additional Settings
Optional controls that refine how the modules above behave during everyday use.

- Session log retention controls how much history is kept before older entries are trimmed.
- Override retention decides whether manual overrides stay attached to a profile or clear when it's switched.
- Review reminder prompt asks for confirmation each time a profile is applied, not only on first use.
- Backup naming lets you label backups by purpose so restore points are easier to identify.
- Restore-on-exit returns identifiers to original values when the tool closes, limiting the spoofed state to a single session.

## Usage Scenarios

### Switching to a Prepared Profile for a Different Server
Goal: A player who connects to several Valorant servers wants each one to see a different hardware fingerprint without rebuilding settings every time.

Steps:
1. In Profile Presets & Management, create and rename a separate preset for the target server, then mark it as the launch profile.
2. Open Identifier Category Selection and disable motherboard details while keeping drive serials and related system identifiers enabled; check the coverage indicator.
3. Use Hardware Profile Review to compare intended replacements side by side with current values and confirm the profile.
4. Enable the review reminder prompt and restore-on-exit option in Additional Settings.
5. Apply the profile and launch Valorant.

Expected result: The state indicator shows spoofed values in effect, the review screen lists covered categories with motherboard details untouched, and closing the tool returns identifiers to their original values.
### Adjusting a Single Identifier Without Touching the Rest
Goal: A user needs one specific drive serial value for a session but wants every other identifier to come from the existing preset.

Steps:
1. Select the active preset from the profile list.
2. In Per-Value Overrides, enter a manual value for the single drive serial, tied to its category.
3. Confirm the override marker distinguishes the manual entry from preset-generated values, and review the override summary.
4. Run the pre-session check to verify the profile is fully configured.
5. Apply the profile before connecting.

Expected result: The profile summary shows one value flagged as overridden while the remaining identifiers match the preset, and the override summary lists the single manual change for review.

### Reverting After an Experiment Using Backups and Logs
Goal: After testing a spoofed configuration, a user wants to confirm what changed and return cleanly to original hardware identifiers.

Steps:
1. Before applying anything, capture current values as a named backup in the Backup module with a timestamp.
2. Apply a profile, then inspect the session log to see the action, its scope, and the profile used.
3. Filter the log by the applied profile to locate the change.
4. Choose the earlier backup from the backup list and run the restore action.
5. Check that the state indicator now shows original values in effect.

Expected result: The log lists the applied and restored actions with their scope, the backup list shows the labeled restore point, and the state indicator confirms the system is back on original identifiers.

## Configuration

Tune it to your setup — every option is here to keep you in control and keep your session clean.

- Config file — point the tool at its config file and it reads your settings on launch. Keep one profile per server or per machine and swap between them freely.
- Identifier groups — enable or disable individual hardware identifier categories. Toggle only what you need; leave the rest untouched.
- Rotate vs. pin — choose whether identifiers rotate on every launch or stay pinned across sessions. Pin for consistency, rotate for a fresh footprint.
- Per-game profiles — save separate configurations for different servers or accounts so one setup never bleeds into another.
- Overlay options — control which information overlays display in-game: status indicators, active profile, and identifier state. Position and opacity are configurable.
- Logging — set log verbosity and where logs are written. Verbose mode helps trace a change; quiet mode keeps the noise out.
- Safe mode — a conservative preset that applies the minimal set of changes. Use it first, then layer in more once you've confirmed behavior.
- Validation — enable pre-launch checks that flag missing or conflicting settings before the game starts.
- Hot reload — reload the config without restarting so you can adjust overlays and profiles on the fly.

Defaults are sensible. Change one thing at a time and you'll always know what did what.

## FAQ

Is this detectable?
It's built to minimize exposure by changing the identifiers Valorant and its anti-gameplay utility layer typically read. No spoofer is future-proof forever — updates happen on both sides. This tool is maintained to stay current, but you should always assume some level of risk and use it responsibly.

What exactly gets spoofed?
Hardware identifiers used by Valorant client checks: disk serials, volume IDs, MAC addresses, SMBIOS strings, and related machine fingerprints. The goal is to present a clean, consistent hardware profile each session without touching game files or server-side data.

Will this affect my actual hardware or Windows install?
No. Changes are applied at the software layer and are reversible. Your physical components and OS remain untouched. A restore option reverts everything to stock values.

Do I need to reinstall Valorant or the game?
Not required. The spoofer operates independently of the game client. Restart Valorant after applying changes so it picks up the new identifiers.
Does it work with any server or framework?
It targets client-side HWID collection, so it applies across servers using standard Valorant detection. Server-specific scripts that collect additional data may behave differently — test on your target environment.

Why do I still get flagged on some servers?
HWID is one signal among many. Server-side behavioral checks, account history, IP reputation, and manual review can all trigger flags independently. This tool addresses hardware fingerprinting only — not bans tied to accounts or network identity.

How do I configure it?
Settings live in the config file: toggle which identifiers to spoof, set randomization vs. fixed values, and choose restore-on-exit. Defaults are sane for most users; tweak only what you understand.

Is there a performance impact?
Negligible. Operations run at startup and exit — no background hooks or continuous overhead during gameplay.

What if something breaks?
Run the restore function to return to original values, then reboot. If issues persist, check the config for conflicting options and ensure you're on the latest build.

## Disclaimer

This project is provided strictly as-is, with no guarantees of any kind. It is intended for legitimate gameplay assistance and information overlay purposes only. You are solely responsible for how you use it and for complying with the terms of service of any game or platform you interact with. The authors and contributors accept no liability for account actions, bans, data loss, or any other consequences arising from use or misuse. Nothing here is designed to alter, overhaul, or interfere with game files, anti-gameplay utility systems, or other players' experiences. If you are unsure whether your intended use is permitted, don't use it.
