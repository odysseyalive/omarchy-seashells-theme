# DEC-2026-12-09-omarchy4-migration

**Status:** accepted
**Tags:** colors.toml, btop.theme, kitty.conf, setup, compatibility, both-themes, omarchy-4
**Related:** DEC-2025-10-25-standardized-settings, PAT-2026-02-26-shared-accent-color, INC-2026-08-19-raw-cdn-stale-backgrounds

## Context

Omarchy 4.x generates every app's colors from `colors.toml` semantic keys. The per-app files SeaShells shipped for Hyprland, hyprlock, icons and Chromium are no longer read, and the old 16-color-only `colors.toml` left the new semantic slots on defaults.

## Decision Drivers

- Omarchy 4 is the target; dead files mislead maintainers and users
- Keep DEC-2025-10-25: color-only overrides, no full app configs
- Existing installs must not keep stale files after re-running `setup`

## Options Considered

### Option A: Full migration to Omarchy 4 semantic palette

- Good, because every app follows the theme from one file
- Bad, because Omarchy 3 users lose the per-app files

### Option B: Ship both old and new files

- Good, because both Omarchy versions work
- Bad, because double the surface to keep in sync, and the old files are dead weight on 4.x

## Decision

Chosen option: **Option A**.

- `colors.toml` in both variants gains `mode`, accent/cursor/selection/muted, background and foreground tiers, `hyprland_active_border` / `hyprland_inactive_border`, and named colors. `color0`–`color15` are unchanged.
- Light `accent` is `#2d6870` (`#50a3b5` is 2.0:1 on sand); light `yellow` is `#a8650f`; dark `blue` is `#306f78`. See PAT-2026-02-26-shared-accent-color.
- `hyprland.conf`, `hyprlock.conf`, `icons.theme`, `chromium.theme` deleted from both variants.
- `btop.theme` gains `graph_text`, `meter_bg`, `process_start/mid/end`; `kitty.conf` gains `dynamic_background_opacity yes`.
- `setup`: `THEME_FILES` trimmed and an `OBSOLETE_FILES` cleanup removes the dead files from existing installs.
- Verify with `omarchy agent look theme omarchy/themes/<variant>`; `preview.png` regenerated from it.

*— Captured 2026-12-09, source: handoff-20261209-003616 (session 7c87e09f) and the working tree; light accent value was the user's decision*

## Consequences

- One source of truth per variant for all app colors
- Omarchy 3.x no longer supported by this repo
- Light theme now has two cyans in play: `#2d6870` (accent) and `#50a3b5` (cyan / border)

## Confirmation Criteria

`omarchy agent look theme` passes for both variants and a fresh `setup` install leaves none of the four deleted files behind. Reconsider if Omarchy renames or adds semantic keys.
