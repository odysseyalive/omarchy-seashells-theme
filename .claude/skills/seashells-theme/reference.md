# SeaShells Theme Reference
<!-- Enforcement: HIGH — canonical color values for all theme files -->

## Dark Theme (seashells) — Canonical Palette

### Primary
| Role | Hex | Description |
|------|-----|-------------|
| Background | `#08131a` | Deep ocean |
| Foreground | `#deb88d` | Warm sandy text |
| Selection BG | `#1e4862` | Deep blue selection |

### Normal Colors
| Name | Hex |
|------|-----|
| Black | `#0f2838` |
| Red | `#d05023` |
| Green | `#027b9b` |
| Yellow | `#fba02f` |
| Blue | `#2d6870` |
| Magenta | `#68d3f0` |
| Cyan | `#50a3b5` |
| White | `#deb88d` |

### Bright Colors
| Name | Hex |
|------|-----|
| Black | `#424b52` |
| Red | `#d38677` |
| Green | `#618c98` |
| Yellow | `#fdd29e` |
| Blue | `#1abcdd` |
| Magenta | `#bbe3ee` |
| Cyan | `#86abb3` |
| White | `#fee3cd` |

### UI Elements
| Role | Hex | Used In |
|------|-----|---------|
| Cursor | `#fba02f` | kitty, ghostty |
| Active tab BG | `#2d6870` | kitty |
| Active tab FG | `#deb88d` | kitty |
| Inactive tab BG | `#0f2838` | kitty |
| Inactive tab FG | `#deb88d` | kitty |
| Active border | `#50a3b5` | kitty, hyprland |

---

## Light Theme (seashells-light) — Canonical Palette

### Primary
| Role | Hex | Description |
|------|-----|-------------|
| Background | `#e0d6c8` | Warm sand |
| Foreground | `#0f2838` | Deep navy text |
| Selection BG | `#c8dde8` | Light blue selection |

### Normal Colors
| Name | Hex |
|------|-----|
| Black | `#b8a796` |
| Red | `#d05023` |
| Green | `#027b9b` |
| Yellow | `#d88821` |
| Blue | `#2d6870` |
| Magenta | `#0f7b8a` |
| Cyan | `#50a3b5` |
| White | `#0f2838` |

### Bright Colors
| Name | Hex |
|------|-----|
| Black | `#4a5a65` |
| Red | `#d38677` |
| Green | `#618c98` |
| Yellow | `#c57a1a` |
| Blue | `#0e8fb5` |
| Magenta | `#2d6870` |
| Cyan | `#3a6a75` |
| White | `#08131a` |

**Light-theme palette note:** Colors are synced with the `SeaShells_Light.vim` nvim colorscheme for visual consistency across terminal and editor.

---

## Shared Colors (same in both themes)

| Role | Hex | Significance |
|------|-----|-------------|
| Cyan + border gradient head | `#50a3b5` | SeaShells identity color — DO NOT diverge. (Dark `accent` too; light `accent` is `#2d6870` for contrast, decided 2026-12-08) |
| Green | `#027b9b` | Success/info — same in both |
| Blue | `#2d6870` | Active elements — same in both |

**Light-specific colors:** Light theme uses the same warm coral/amber tones as dark (`#d05023`, `#d88821`) for visual consistency with the nvim colorscheme.

---

## Omarchy 4.x Semantic Keys (colors.toml)

Omarchy 4 (Quattro; 4.6.0 verified 2026-12-08) generates every app from named keys.
`color0`–`color15` are still shipped, but only as a fallback for 3.x; the
template engine reads the semantic keys first.

| Key | Dark | Light | Note |
|-----|------|-------|------|
| `mode` | `dark` | `light` | Replaces `light.mode` (kept as legacy marker) |
| `accent` | `#50a3b5` | `#2d6870` | Light uses SeaShells blue: `#50a3b5` is 2.0:1 on sand (user decision 2026-12-08) |
| `cursor` | `#fba02f` | `#d05023` | |
| `selection` | `#1e4862` | `#c8dde8` | = selection_background |
| `muted` | `#424b52` | `#4a5a65` | = color8 |
| `background` | `#08131a` | `#e0d6c8` | |
| `dark_background` | `#050d12` | `#d4c8b7` | derived |
| `darker_background` | `#03080b` | `#c8bba8` | derived |
| `lighter_background` | `#0f2838` | `#ebe3d8` | dark = color0 navy |
| `foreground` | `#deb88d` | `#0f2838` | |
| `dark_foreground` | `#86abb3` | `#4a5a65` | |
| `light_foreground` | `#fdd29e` | `#2d4a5c` | |
| `bright_foreground` | `#fee3cd` | `#08131a` | = color15 |
| `red` / `bright_red` | `#d05023` / `#d38677` | `#d05023` / `#d38677` | |
| `yellow` / `bright_yellow` | `#fba02f` / `#fdd29e` | `#a8650f` / `#c57a1a` | light `yellow` darkened from `#d88821` for 3:1; color3 keeps `#d88821` |
| `orange` | `#e5782a` | `#c0561c` | new in 4.x |
| `green` / `bright_green` | `#027b9b` / `#618c98` | `#027b9b` / `#618c98` | |
| `cyan` / `bright_cyan` | `#50a3b5` / `#86abb3` | `#50a3b5` / `#3a6a75` | |
| `blue` / `bright_blue` | `#306f78` / `#1abcdd` | `#2d6870` / `#0e8fb5` | dark `blue` nudged from `#2d6870` (2.97:1) for 3:1; color4 keeps `#2d6870` |
| `magenta` / `bright_magenta` | `#68d3f0` / `#bbe3ee` | `#0f7b8a` / `#2d6870` | |
| `brown` | `#a57c52` | `#7a5230` | new in 4.x |
| `hyprland_active_border` | `rgba(50a3b5ee) rgba(1abcddee) 45deg` | `rgba(50a3b5ee) rgba(0e8fb5ee) 45deg` | Replaces hyprland.conf; also drives shell lock/popup/notification borders |
| `hyprland_inactive_border` | `rgba(0f2838aa)` | `rgba(b8a796aa)` | |

Gate: `omarchy agent look theme <dir>` must print `problems: none` for both variants.

---

## Theme Files

Both `omarchy/themes/seashells/` and `omarchy/themes/seashells-light/` contain:

| File | Format | Scope | Type |
|------|--------|-------|------|
| `btop.theme` | INI | System monitor colors | Override |
| `colors.toml` | TOML | Semantic palette for the template system | Template source |
| `kitty.conf` | Conf | Terminal colors + tabs | Override |
| `neovim.lua` | Lua | Editor colorscheme | Override (names kitty-themes.nvim) |
| `preview.png` | PNG | Theme preview image | Image |
| `vscode.json` | JSON | Names the VS Code extension | Non-templatable |
| `backgrounds/` | JPG | 3 wallpapers, `N-slug.jpg` | Images |

Light theme additionally has: `light.mode` (legacy marker; `mode = "light"` in colors.toml is what 4.x reads first)

Removed 2026-12-08 (Omarchy 4 no longer reads them; `setup` deletes them from installs via `OBSOLETE_FILES`):
`hyprland.conf` (→ `hyprland_active_border` key), `hyprlock.conf` (hyprlock removed; shell `[lock]` follows the border gradient),
`icons.theme` (icon sets chosen with `omarchy icons set`), `chromium.theme` (identical to generated), plus stale
`alacritty.toml`, `ghostty.conf`, `mako.ini`, `swayosd.css`, `walker.css`, `waybar.css` from older installs.

### Auto-generated from `colors.toml` templates (not shipped in repo)

`alacritty.toml`, `chromium.theme`, `claude.json`, `fcitx5-theme.conf`, `foot.ini`, `ghostty.conf`, `gum_env.lua`,
`helix.toml`, `herdr-app.json`, `hermes.yaml`, `hyprland-preview-share-picker.css`, `hyprland.lua`, `keyboard.rgb`,
`obsidian.css`, `pi.json`, `qtengine.colors`, `shell.toml` (bar, launcher, menus, notifications, lock, polkit, OSD),
`t3code.css`, `t3code.json`, `vscode-theme.json`.

Optional partial overrides: a theme may ship `shell.<section>.toml` (e.g. `shell.lock.toml`) to replace one
section of the generated `shell.toml`. SeaShells ships none (DEC-2025-10-25: minimal overrides).

**Git-installed caveat:** `omarchy theme install <repo>` strips `*.lua`, `kitty.conf`, terminal configs and
`vscode.json` from cloned themes. SeaShells installs through `setup` (no `.git`), so its overrides are kept.

---

## Omarchy Template System

- **Template location:** `/usr/share/omarchy/default/themed/*.tpl` (`~/.local/share/omarchy` on 3.x)
- **Renderer:** `/usr/bin/omarchy-theme-set-templates`; key fallbacks in `/usr/bin/omarchy-theme-color`
- **Placeholders:** `{{ key }}`, `{{ key_strip }}`, `{{ key_rgb }}`, `{{ mix a b N% }}`, `{{ hypr_gradient key fallback }}`, `{{ shell_gradient key fallback }}`

A file shipped in the theme replaces the generated one entirely, so an override must track its template
(e.g. kitty.conf needs `dynamic_background_opacity yes` for Glassy windows).

---

## Override Rationale

| File | Why override is needed |
|------|----------------------|
| `kitty.conf` | Template lacks `url_color`, tab foregrounds, `inactive_border_color`; uses accent for active tab BG and `bright_foreground` cursor. |
| `btop.theme` | Hand-tuned values: custom `selected_bg`/`selected_fg`, uniform box outlines, simplified gradients. |
| `neovim.lua` | Template uses aether.nvim; SeaShells uses `odysseyalive/kitty-themes.nvim`. |

---

## Non-templatable Files

| File | Why non-templatable |
|------|-------------------|
| `vscode.json` | Names the SeaShells VS Code extension |
| `preview.png` | Binary screenshot image; not a config file |
| `light.mode` | Legacy marker (seashells-light only) |

---
*Canonical palette source for SeaShells theme. All color values in config files should match these tables.*
