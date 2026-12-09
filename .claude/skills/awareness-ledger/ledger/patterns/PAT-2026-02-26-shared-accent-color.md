# PAT-2026-02-26-shared-accent-color

**Status:** active
**Tags:** accent-color, #50a3b5, #2d6870, both-themes, color-palette, colors.toml
**Related:** DEC-2025-10-25-standardized-settings, DEC-2026-12-09-omarchy4-migration

## Pattern

The ocean cyan accent color (#50a3b5) is deliberately shared between dark and light theme variants. This creates visual continuity when switching between themes and anchors the "SeaShells" identity.

## Revision 2026-12-09 (Omarchy 4)

`#50a3b5` is still shared as the **cyan identity color**: `cyan` in both `colors.toml`, the dark `accent`, and the first stop of `hyprland_active_border` in both variants. The **light `accent` is now `#2d6870`**, because `#50a3b5` is only 2.0:1 on the light sand background and Omarchy 4 uses `accent` for text and UI highlights. User decision; see DEC-2026-12-09-omarchy4-migration.

## Evidence

1. **CLAUDE.md explicitly documents shared accent** — "Accent: #50a3b5 (ocean cyan - shared with dark)"
2. **Both alacritty.toml files use identical bright cyan** — The bright color palette shares values across variants
3. **Hyprland border colors reference the same accent** — Used for active borders in both themes

## Counter-Evidence

1. **Some colors DO differ between themes** — Background, foreground, and cursor colors are theme-specific (this pattern only applies to accent/cyan)

## Applicability

- **When to use:** When updating accent colors or adding new accent-colored UI elements, ensure both themes use #50a3b5 for cyan and the border gradient. On light, anything used as text or a foreground highlight uses the `#2d6870` accent instead.
- **When NOT to use:** Background, foreground, cursor, and selection colors are expected to differ between themes.

## Confidence

HIGH — Explicitly documented design decision, consistently applied across all config files.
