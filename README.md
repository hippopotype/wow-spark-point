<p align="center">
  <img src="Textures/icon_framed.png" alt="SparkPoint" width="188" height="188" />
</p>

<h1 align="center">SparkPoint</h1>

<p align="center">
  Cast rings, cooldown arcs, class resources, and assisted-combat cues around your cursor.
</p>

<p align="center">
  <img alt="WoW Version" src="https://img.shields.io/badge/WoW-12.1.7%20%7C%20Forever-blue" />
  <img alt="Version" src="https://img.shields.io/badge/version-1.7.1-green" />
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-blue" />
  <a href="https://www.curseforge.com/wow/addons/sparkpoint">
    <img alt="CurseForge" src="https://img.shields.io/badge/CurseForge-SparkPoint-orange" />
  </a>
</p>

---

## Overview

**SparkPoint is a lightweight cursor HUD for World of Warcraft Retail and WoW Forever.** It wraps your cast bar around your mouse cursor as a ring, with latency, interrupt and empowered-cast feedback, and surrounds it with a GCD ring, a swing timer (main hand, off hand and ranged on WoW Forever), curved health, mana and class power bars, combo points, Holy Power, runes and other class resources, a spell icon with cooldown swipe, Blizzard's Assisted Highlight next spell, and your Cooldown Manager icons. Your eyes stay on the fight instead of your unit frames or action bars. No WeakAuras needed.

Works on: Retail 12.1.7 · WoW Forever 1.60

It currently includes:

- Cast ring with latency overlay, interrupt feedback, spell text, and click-feedback ring
- Up to 3 assignable ring slots
- Top and bottom bar slots with health, mana, and class power providers
- Class resource display with dedicated per-class systems
- Decorative rotating ring with an optional out-of-range tint
- Spell icon with cast swipe, instant-cast feedback, and cooldown-blocked feedback
- Assisted Highlight support for Blizzard's suggested-spell system
- Cooldown Manager groups placed around the cast ring
- Optional performance stats HUD
- Shared visibility rules, per-module overrides, and optional HUD transitions
- Cursor-attached mode, fixed anchor mode, minimap button, and profile support
- HUD Scale and Frame Theme (Silver / Copper) settings
- WoW: Forever support, including class resources and a swing timer in the ring slots

## New In v1.7.1

- Added compatibility for WoW 12.1.7

## Previously In v1.7.0

- **New:** Class resources on WoW Forever: your Energy, Rage or Mana bar, plus Rogue and Druid combo points
- **New:** Out of Range Tint for the Decorative Ring: the ring changes color when your target is out of range (Range Check tab)

## Previously In v1.6.1

- Fixed Cooldown Manager icons turning square after spec changes.
- Fixed Forever-only defaults and data loading on Retail.

## Previously In v1.6.0

- **New:** Early support for World of Warcraft: Forever (beta): one download now works on both Retail and Forever
- **New:** WoW Forever swing timer: the Outer Ring Slot shows Swing (Auto) by default on new installs, and Main Hand, Off Hand or Ranged Swing can be chosen as any Ring Slot's source; it turns gold while Heroic Strike, Cleave, Maul or Raptor Strike is queued and dims when your target is out of range
- **New:** Frame Theme setting (Automatic / Silver / Copper): SparkPoint's frames take WoW Forever's copper look automatically on Forever, or any theme on either game; slot and bar Frame Colors you've customised still win
- **New:** HUD Scale slider (50%–200%) that resizes the whole SparkPoint HUD at once
- Added compatibility for WoW 12.1.5
- On Forever, the cast ring, spell icon, GCD slot, health and mana bars, decorative ring, and settings work; Cooldown Manager support on Forever is still being tested
- Class resource pips and the class power bar are not available on Forever yet; they are coming in a later update
- Assisted Highlight is Retail-only, because Blizzard's assisted combat is not available on Forever
- Added `/sparkpoint status`, which shows your game version and which modules are active; please include it in bug reports
- Replaced outdated WoW API calls, so class resources no longer depend on Blizzard's deprecated-API fallback setting

## Previously In v1.5.0

- Added the Cooldown Manager module: Blizzard's Essential Cooldowns, Utility Cooldowns, and Tracked Buffs next to the cast ring
- Each group can be shown in SparkPoint style, Blizzard style, or hidden, and placed right, left, above, or below the ring
- SparkPoint style adds keybinds, a ready glow, and adjustable text size, colors, and count position
- Added an option to hide Blizzard's own Cooldown Manager bars
- Settings pages now show a notice when their module is turned off
- Internal cleanup and stability fixes

## Previously In v1.4.x

- Added compatibility for WoW 12.1.0
- Updated aura-driven class resources for secret `UNIT_AURA` payloads
- Hardened hover visibility checks for restricted UI objects
- Updated addon metadata for WoW 12.0.7
- Added empowered cast support
- Added a cast spell text anchor setting
- Added an optional performance stats HUD module
- Hid the bottom bar slot while empowered cast markers are visible to reduce overlap
- Hardened hover visibility frame inspection
- Defaulted class resources to the classic renderer mode

- Rebuilt class resources as a pluggable system with dedicated renderers for each class
- Added dedicated resource systems for Death Knight Runes, Evoker Essences, Rogue and Druid Combo Points, Paladin Holy Power, Monk Chi, Arcane Charges, Soul Shards, and Maelstrom Weapon
- Added native animation groups for spend, fill, recharge, and cooldown transitions in dedicated systems
- Added a Class Power bar provider with dynamic class power or mana source resolution in bar slots
- Added addon-wide resource color overrides for health, mana, class power, and class resource systems
- Added visual style and fill color source settings for class resources
- Added simple pip animation support for generic class resource pips
- Added a new bottom bar slot with dedicated fill texture and matching layout, text, and visibility controls
- Refactored ring slot settings around named outer, middle, and inner slots with per-slot enable, provider, appearance, and shared visibility controls
- Added a framed shell for the cast spell icon for cleaner HUD presentation
- Improved cooldown and charge handling APIs used by GCD tracking and readable cooldown-blocked feedback
- Added a `None` provider option for bar slots and updated defaults
- Added a new top bar slot module with dedicated health and mana providers
- Added full top bar slot styling controls for fill, background, frame, and provider-based coloring
- Added top bar slot text with configurable mode, number style, font, outline, opacity, and offsets
- Added slot-specific visibility settings and hide overrides for the top bar slot
- Added centralized HUD layer roots with live frame strata updates for cleaner layering across modules
- Added hide rules for pet battles and Blizzard special action bar contexts
- Improved top bar texture fidelity, baseline alignment, and fade behavior

## Previously In v1.3.x

- Added cast progress display modes for all casts, normal casts only, or channelled spells only
- Refactored cast fill color controls into explicit source modes, including single-color, split normal/channelled, and class-color behavior
- Added separate class-color toggles for cast spark and cast spell text
- Expanded visibility rules with hostile/unfriendly, neutral, and friendly target filters
- Added interrupt-flash feedback for interrupted channelled casts
- Added richer Spell Icon feedback for direct instant casts, triggered instant casts, failed casts, and readable cooldown-blocked presses
- Added a dedicated readable cooldown swipe color with optional class-color override
- Standardized slash commands to the `/sparkpoint` command family only
- Added HUD transition effects with configurable fade timing, easing, and show/hide hysteresis
- Added visibility control to hide SparkPoint while hovering clickable UI for cleaner world targeting
- Added customizable background tint colors for the cast ring and inner slot rings
- Added configurable class resource pip background color
- Added RGBA color control for the spell icon cast progress swipe
- Reorganized settings labels for clarity

## Features

### Cast Ring

The main cast ring renders around your cursor and supports:

- Cast progress with spark
- Empowered cast stages with breakpoint markers and rank-aware fill coloring
- Reverse fill for channeled spells
- Latency arc
- Interrupt/failure flash
- Optional spell name text with configurable font, size, outline, color, and offsets
- Configurable fill color modes, including class color and separate channelled-cast color
- Independent class-color toggles for spark and spell text
- Configurable bar, spark, glow, frame, and background tint/opacity
- Click-feedback ring for left and right mouse buttons

### Ring Slots

SparkPoint supports up to **3 concentric inner slots** inside the cast ring.

- Each slot can be assigned independently
- Providers: **GCD**; on WoW: Forever also **Swing (Auto)**, **Main Hand**, **Off Hand** and **Ranged Swing** timers
- Each slot has configurable bar color, background tint, opacity, and optional class-color override

### Bar Slots

SparkPoint supports dedicated **top and bottom bar slots** positioned above and below the main cast ring.

- Current providers: **Health**, **Mana**, and **Class Power**
- Configurable fill color source, background tint, frame tint, and independent opacity controls
- Optional text overlay with current, max, and percent display modes
- Configurable text font, outline, number style, opacity, and offsets
- Independent top/bottom layout controls plus slot-specific visibility overrides and hide rules

### Class Resource

Displays class-specific resources near your cursor with dedicated per-class rendering systems.

**Dedicated systems:** Death Knight Runes, Evoker Essences, Rogue Combo Points, Druid Combo Points, Paladin Holy Power, Monk Chi, Arcane Charges, Soul Shards, and Maelstrom Weapon

**Generic pips:** fallback for simple discrete resources

**WoW Forever:** Energy, Rage and Mana bars by class, Rogue and Druid (Cat Form) combo points read from your current target, and Druid resources that follow your form

Configurable options include:

- Scale and opacity
- Separate offsets for the resource display
- Visual style and fill color source settings
- Fill color, background tint, and class-color override
- Simple pip animation support
- Per-module visibility override

### Decorative Ring

A stylized ring rendered around the cursor with:

- Multiple texture variants
- Optional rotation
- Configurable size and color
- Optional class-color tint with opacity control
- Optional out-of-range tint when your target is beyond the range of a chosen spell (Automatic per class, or a spell you pick), with an optional friendly-target check, set on the Range Check tab
- Per-module visibility override

### Spell Icon

Displays the icon of the currently cast spell below the ring.

- Optional cast-progress swipe
- Configurable swipe RGBA color
- Optional instant-cast icon display for direct casts
- Optional triggered instant-cast icon display for procs and follow-up effects
- Configurable failed-cast response
- Optional readable cooldown-blocked feedback with remaining-cooldown swipe
- Separate readable cooldown swipe color with optional class-color override
- Configurable size and offsets

### Assisted Highlight

Displays Blizzard Assisted Highlight's suggested spell near the SparkPoint HUD.

- Independent from the spell icon
- Icon opacity, glow, glow color, and positioning controls
- Optional breathing glow transition with speed and strength controls
- Optional keybind text with compact/full format, font, outline, size, opacity, color, and offsets
- Hidden automatically if Blizzard Assisted Highlight is disabled
- Per-module visibility override

### Cooldown Manager

Places Blizzard's Cooldown Manager groups around the cast ring. Turn it on in the Modules list; it requires Blizzard's Cooldown Manager to be enabled (Options > Gameplay > Combat).

- Essential Cooldowns, Utility Cooldowns, and Tracked Buffs configured independently
- Each group shown in SparkPoint style, Blizzard style, or hidden
- Right, left, above, or below placement with fine-tune nudges; groups on the same side stack outward
- SparkPoint style: keybinds, ready glow with color, text size, and timer, charge, stack, and keybind colors
- Optional hiding of Blizzard's own Cooldown Manager bars
- Spells, icon size, spacing, and rows stay managed in Blizzard's Cooldown Manager and Edit Mode
- Per-module visibility override

### Performance Stats

Optional performance readout for local development and lightweight HUD diagnostics.

### Visibility And Transitions

SparkPoint supports both addon-wide visibility rules and per-module overrides.

Available rules include:

- Always
- In Combat
- Out of Combat
- Has Target
- Has Alive Target
- Has Dead Target
- Has Hostile / Unfriendly Target
- Has Neutral Target
- Has Friendly Target
- While Casting
- After Instant Cast
- After Triggered Instant Cast
- In Party
- In Raid
- In Instanced Content

Additional behavior:

- Optional hide while hovering clickable UI
- Optional hide in pet battles
- Optional hide in Blizzard vehicle / override / possess / special action bar contexts
- Optional transition system with fade in/out durations, easing, and hysteresis

### Quality Of Life

- Attach to cursor or use a fixed anchor
- Minimap button with optional fade behavior
- Global or class-specific profiles
- HUD Scale (50%–200%) and Frame Theme (Automatic / Silver / Copper)
- Standardized `/sparkpoint` slash commands for settings and anchor control

## Installation

### Addon Manager

Install from CurseForge:

https://www.curseforge.com/wow/addons/sparkpoint

### Manual

1. Download the latest `.zip` from [GitHub Releases](../../releases).
2. Extract it to `World of Warcraft/_retail_/Interface/AddOns/`.
3. Confirm the final path is `Interface/AddOns/SparkPoint/SparkPoint.toc`.
4. Launch WoW and enable `SparkPoint` at character select.

## Configuration

### Slash Commands

| Command | Action |
| ------- | ------ |
| `/sparkpoint` | Open settings |
| `/sparkpoint unlock` | Unlock the anchor for manual drag placement |
| `/sparkpoint lock` | Lock the anchor |
| `/sparkpoint reset` | Reset to default cursor-attached positioning |
| `/sparkpoint status` | Show game version, capabilities, and module status (for bug reports) |

You can also open settings from the minimap button.

### Settings Layout

Open the Blizzard Settings panel via `/sparkpoint`. SparkPoint provides sections for:

- General
- Visibility
- Transition
- Modules
- Cast Ring
- Ring Slots
- Bar Slots
- Class Resource
- Decorative Ring
- Spell Icon
- Assisted Highlight
- Cooldown Manager
- Profiles

## Compatibility

- Supported interface versions: `12.0.x`, `12.1.0`, `12.1.5` and `12.1.7` (Retail), `1.60.x` (World of Warcraft: Forever, beta)
- No external libraries required

## License

[GPL-3.0](LICENSE)
