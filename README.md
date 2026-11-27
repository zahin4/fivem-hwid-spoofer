<div align="center">

# Fivem Hwid Spoofer — Windows 10/11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://zahin4.github.io/fivem-hwid-spoofer/)

[![status](https://img.shields.io/badge/STATUS-RELEASED-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-205-84cc16?style=for-the-badge&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.8%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-INSTALLER-a3e635?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>TRON</strong>:&nbsp;<code>TT1DKKcjNRji1peReQyG2AARQwDfHDosry</code> | <strong>ETH</strong>:&nbsp;<code>0x8D1b3a1192B6093b3492527f534Ee1260D55f265</code> | <strong>BTC</strong>:&nbsp;<code>146Tpwu1EBKRx5dqtfDZiHzqsRrC6z8cKP</code></p>
</div>

</div>

---

Fivem Hwid Spoofer delivers straightforward hardware ID spoofing for FiveM so you can get back into the game without hardware bans getting in the way. It handles the spoofing layer cleanly, letting you focus on playing instead of fighting client-side restrictions. Everything runs locally and stays out of your way, with no unnecessary changes to the game itself.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **HWID spoofing for FiveM** — swaps the hardware identifiers FiveM reads so a flagged machine presents as a clean one, letting you get back into servers after a hardware ban.
- **Persistent or per-session modes** — lock a spoofed identity in place across reboots, or roll a fresh set each launch for one-off sessions.
- **Profile management** — save, name, and switch between spoof profiles so you can keep different identities separate.
- **One-click apply and restore** — apply a spoof or revert to your original hardware IDs in a single action, with the original values backed up automatically.
- **Status readout** — shows the current identifiers in use versus your real ones so you always know which profile is live.
- **Lightweight and self-contained** — runs as a standalone tool with no bulky dependencies, and stays out of the way of the game client itself.
- **Config-driven** — tune behavior through a simple config file: choose persistence mode, default profile, and restore-on-exit.

## How it works

It runs as a lightweight layer between your FiveM client and the identifiers it exposes to servers. On launch it generates a fresh, isolated hardware fingerprint and swaps it in before the game hands anything to a connecting server, so each session presents clean, consistent values instead of your machine's originals.

The overlay stays out of your way: a compact HUD shows current spoof state and connection readiness, with hotkeys to toggle or regenerate on the fly. Everything is scoped to the identifiers the client reports — no gameplay logic, no server-side patches, no engine overhauls.

Under the hood it hooks the relevant query paths at runtime, patches the returned values in memory, and restores originals on exit. Fingerprints are validated against format and checksum rules the client expects, so servers see plausible hardware rather than garbage. State is held in memory only and cleared on shutdown.

## Modules and Settings

### Hardware Profile Review
This module provides a review stage before any spoofed profile is applied, so the user can see exactly what the FiveM client is about to expose. It works together with the preset system by pulling the values from the currently selected profile.

- Profile summary view shows the identifier set that the spoofing layer will present, grouped by category.
- Side-by-side comparison lets the user check intended replacements against the values currently in use.
- Confirmation step requires the user to acknowledge the reviewed profile before it takes effect.
- Status line indicates whether the reviewed profile is ready to apply or still lacks required categories.

### Identifier Category Selection
This module controls the scope of the spoof by letting the user enable or disable groups of hardware identifiers rather than changing everything at once.

- Category toggles for drive serials, motherboard details, and related system identifiers, each switchable independently.
- Coverage indicator shows which categories the active profile will modify and which will remain untouched.
- Dependency notice highlights categories that are linked, so disabling one clearly shows any related entries that also change.
- Selection state is carried into review and application, so the configuration shown matches what is applied.

### Profile Presets and Management
This module stores reusable configurations so different spoofing setups can be kept and switched without rebuilding them each time.

- Profile list displays all saved presets with the active one clearly marked.
- Create, rename, and delete actions keep presets organized for different purposes or servers.
- Launch profile setting determines which preset is applied when the user prepares a FiveM session.
- Duplicate option allows an existing preset to be copied as a starting point for a new configuration.

### Per-Value Overrides
This module allows manual adjustment of individual identifiers when a generated value is not suitable, while keeping the rest of the profile intact.

- Manual entry for a single identifier, tied to its category so the change stays in the correct group.
- Override markers show which values come from manual input versus the active preset.
- Clear override action returns a value to the preset's generated entry.
- Override summary lists all manual changes so the user can review them alongside preset values.

### Apply and Restore Workflow
This module handles the transition between spoofed and original hardware identifiers and makes the current state visible.

- Apply action activates the selected profile, with the category selection and overrides included.
- Restore action returns the system to the captured original identifiers without rebuilding a profile.
- State indicator distinguishes between original values and spoofed values currently in effect.
- Pre-session check reports whether the chosen profile is fully configured before the user connects to FiveM.

### Change Log and Backup
These two related modules record spoofing activity and preserve original values, so changes remain traceable and reversible.

- Session log entries record each applied or restored action, its scope, and the profile used.
- Log filtering by profile or action type helps locate a specific change in longer sessions.
- Backup capture stores current identifier values with a timestamp before spoofing begins.
- Backup list allows selection of a restore point, with the chosen backup feeding the restore action.

### Additional Settings
These optional controls refine how the modules above behave during everyday use.

- Session log retention controls how much history is kept before older entries are trimmed.
- Override retention decides whether manual overrides stay attached to a profile or clear when it is switched.
- Review reminder prompt asks for confirmation each time a profile is applied rather than only on first use.
- Backup naming lets the user label backups by purpose so restore points are easier to identify.
- Restore-on-exit option returns identifiers to original values when the tool is closed, keeping the spoofed state limited to a session.

## Usage Scenarios

### Switching to a Prepared Profile for a Different Server
**Goal:** A player who connects to several FiveM servers wants each one to see a different hardware fingerprint without rebuilding settings every time.

**Steps:**
1. In Profile Presets and Management, create and rename a separate preset for the target server, then mark it as the launch profile.
2. Open Identifier Category Selection and disable motherboard details while keeping drive serials and related system identifiers enabled, checking the coverage indicator.
3. Use Hardware Profile Review to compare the intended replacements side by side with current values and confirm the profile.
4. Enable the review reminder prompt and the restore-on-exit option in Additional Settings.
5. Apply the profile and proceed to launch FiveM.

**Expected result:** The state indicator shows spoofed values in effect, the review screen lists the covered categories with motherboard details untouched, and closing the tool returns identifiers to their original values.

### Adjusting a Single Identifier Without Touching the Rest
**Goal:** A user needs one specific drive serial value for a session but wants every other identifier to come from the existing preset.

**Steps:**
1. Select the active preset from the profile list.
2. In Per-Value Overrides, enter a manual value for the single drive serial, tied to its category.
3. Confirm that the override marker distinguishes the manual entry from the preset's generated values and review the override summary.
4. Run the pre-session check to verify the profile is fully configured.
5. Apply the profile before connecting.

**Expected result:** The profile summary shows one value flagged as overridden while the remaining identifiers match the preset, and the override summary lists the single manual change for review.

### Reverting After an Experiment Using Backups and Logs
**Goal:** After testing a spoofed configuration, a user wants to confirm what changed and return cleanly to the original hardware identifiers.

**Steps:**
1. Before applying anything, capture the current values as a named backup in the Backup module with a timestamp.
2. Apply a profile, then inspect the session log to see the action, its scope, and the profile used.
3. Filter the log by the applied profile to locate the change.
4. Choose the earlier backup from the backup list and run the restore action.
5. Check that the state indicator now shows original values in effect.

**Expected result:** The log lists the applied and restored actions with their scope, the backup list shows the labeled restore point, and the state indicator confirms the system is back on original identifiers.

## Configuration

Tune it to your setup—every option is here to keep you in control and keep your session clean.

- **Config file** — point the tool at its config file and it reads your settings on launch. Keep one profile per server or per machine and swap between them freely.
- **Identifier groups** — enable or disable individual hardware identifier categories. Toggle only what you need; leave the rest untouched.
- **Rotate vs. pin** — choose whether identifiers rotate on every launch or stay pinned across sessions. Pin for consistency, rotate for a fresh footprint.
- **Per-game profiles** — save separate configurations for different servers or accounts so one setup never bleeds into another.
- **Overlay options** — control which information overlays display in-game: status indicators, active profile, and identifier state. Position and opacity are configurable.
- **Logging** — set log verbosity and where logs are written. Verbose mode is there when you need to trace a change; quiet mode keeps the noise out.
- **Safe mode** — a conservative preset that applies the minimal set of changes. Use it first, then layer in more once you've confirmed behavior.
- **Validation** — enable pre-launch checks that flag missing or conflicting settings before the game starts, so you're not debugging mid-session.
- **Hot reload** — reload the config without restarting so you can adjust overlays and profiles on the fly.

Defaults are sensible. Change one thing at a time and you'll always know what did what.

## FAQ

**Is this detectable?**  
It’s built to minimize exposure by changing the identifiers FiveM and its anti-gameplay utility layer typically read. No spoofer is future-proof forever—updates happen on both sides. This tool is maintained to stay current, but you should always assume some level of risk and use it responsibly.

**What exactly gets spoofed?**  
Hardware identifiers used by FiveM’s client checks: disk serials, volume IDs, MAC addresses, SMBIOS strings, and related machine fingerprints. The goal is to present a clean, consistent hardware profile each session without touching game files or server-side data.

**Will this affect my actual hardware or Windows install?**  
No. Changes are applied at the software layer and are reversible. Your physical components and OS remain untouched. A restore option reverts everything to stock values.

**Do I need to reinstall FiveM or the game?**  
Not required. The spoofer operates independently of the game client. Restart FiveM after applying changes so it picks up the new identifiers.

**Does it work with any server or framework?**  
It targets client-side HWID collection, so it applies across servers using standard FiveM detection. Server-specific scripts that collect additional data may behave differently—test on your target environment.

**Why do I still get flagged on some servers?**  
HWID is one signal among many. Server-side behavioral checks, account history, IP reputation, and manual review can all trigger flags independently. This tool addresses hardware fingerprinting only—not bans tied to accounts or network identity.

**How do I configure it?**  
Settings live in the config file: toggle which identifiers to spoof, set randomization vs. fixed values, and choose restore-on-exit. Defaults are sane for most users; tweak only what you understand.

**Is there a performance impact?**  
Negligible. Operations run at startup and exit—no background hooks or continuous overhead during gameplay.

**What if something breaks?**  
Run the restore function to return to original values, then reboot. If issues persist, check the config for conflicting options and ensure you’re on the latest build.

## Disclaimer

This project is provided strictly as-is, with no guarantees of any kind. It is intended for legitimate gameplay assistance and information overlay purposes only. You are solely responsible for how you use it and for complying with the terms of service of any game or platform you interact with. The authors and contributors accept no liability for account actions, bans, data loss, or any other consequences arising from use or misuse. Nothing here is designed to alter, overhaul, or interfere with game files, anti-gameplay utility systems, or other players' experiences. If you are unsure whether your intended use is permitted, don't use it.