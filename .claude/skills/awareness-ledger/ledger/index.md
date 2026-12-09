# Awareness Ledger Index

*Auto-generated. Last updated: 2026-12-09*

## By Tag

### neovim.lua
- INC-2025-12-24-lazyvim-tab-bar — LazyVim tab bar transparency fix (resolved)
- INC-2026-09-01-seashells-nvim-palette-drift — kitty-themes.nvim dark SeaShells drifted from canonical reference.md (resolved)

### kitty-themes.nvim
- INC-2026-09-01-seashells-nvim-palette-drift — nvim colorscheme plugin was the stale side; fixed in embedded.lua + SeaShells.vim (resolved)

### kitty.conf
- INC-2025-11-08-kitty-tab-foreground — Kitty inactive tab unreadable (resolved)
- INC-2026-04-16-light-kitty-tab-placement — Off-palette tab/border values in seashells-light (resolved)
- PAT-2026-02-26-clarity-iteration — Light theme requires multiple clarity iterations (active)

### walker.css
- INC-2025-10-24-menu-transparency — Walker menu transparency fix (resolved)
- PAT-2026-02-26-clarity-iteration — Light theme requires multiple clarity iterations (active)

### setup
- DEC-2026-12-09-omarchy4-migration — OBSOLETE_FILES cleanup of dead Omarchy 3 files (accepted)
- INC-2025-10-24-duplicate-bg-downloads — Duplicate background downloads (resolved)
- INC-2025-12-24-light-mode-setup — light.mode downloaded for wrong theme (resolved)
- INC-2026-08-19-raw-cdn-stale-backgrounds — raw CDN served stale backgrounds; pin to commit SHA (resolved)

### cdn
- INC-2026-08-19-raw-cdn-stale-backgrounds — raw.githubusercontent `main` alias stale window (resolved)

### compatibility
- DEC-2025-10-25-standardized-settings — Minimal color-only overrides for Omarchy (accepted)
- DEC-2026-12-09-omarchy4-migration — Omarchy 4 colors.toml semantic palette; dead per-app files removed (accepted)

### colors.toml
- DEC-2026-12-09-omarchy4-migration — Omarchy 4 semantic keys in both variants (accepted)
- PAT-2026-02-26-shared-accent-color — cyan shared; light accent differs (active)

### color-palette
- PAT-2026-02-26-shared-accent-color — #50a3b5 shared as cyan/border; light accent #2d6870 since Omarchy 4 (active)
- INC-2026-09-01-seashells-nvim-palette-drift — dark color0/color4/selection_fg drift vs canonical (resolved)

### color-placement
- INC-2026-04-16-light-kitty-tab-placement — Off-palette tab/border values in seashells-light (resolved)

### seashells-light
- INC-2026-04-16-light-kitty-tab-placement — Off-palette tab/border values in seashells-light (resolved)
- PAT-2026-02-26-clarity-iteration — Light theme requires multiple clarity iterations (active)

### both-themes
- DEC-2026-12-09-omarchy4-migration — Omarchy 4 migration (accepted)
- INC-2025-10-24-menu-transparency — Walker menu transparency fix (resolved)
- DEC-2025-10-25-standardized-settings — Minimal color-only overrides for Omarchy (accepted)
- PAT-2026-02-26-shared-accent-color — #50a3b5 shared as cyan/border; light accent #2d6870 since Omarchy 4 (active)

## By Status

### Active
- PAT-2026-02-26-clarity-iteration — Light theme color clarity requires iteration [seashells-light, color-tuning]
- PAT-2026-02-26-shared-accent-color — Ocean cyan #50a3b5 shared between themes; light accent #2d6870 since Omarchy 4 [accent-color, both-themes]

### Accepted
- DEC-2026-12-09-omarchy4-migration — Migrate to Omarchy 4 semantic colors.toml; drop hyprland/hyprlock/icons/chromium files [compatibility, colors.toml, setup, both-themes]
- DEC-2025-10-25-standardized-settings — Minimal color-only overrides for Omarchy compatibility [compatibility, both-themes]

### Resolved
- INC-2026-09-01-seashells-nvim-palette-drift — kitty-themes.nvim dark SeaShells drifted from canonical reference.md (color0/color4/selection_fg); reference.md is source of truth [neovim.lua, kitty-themes.nvim, color-palette]
- INC-2026-04-16-light-kitty-tab-placement — Off-palette tab/border drift in seashells-light/kitty.conf [kitty.conf, seashells-light]
- INC-2025-12-24-lazyvim-tab-bar — LazyVim tab bar transparency fix [neovim.lua]
- INC-2025-11-08-kitty-tab-foreground — Kitty inactive tab foreground unreadable [kitty.conf]
- INC-2025-10-24-menu-transparency — Walker menu transparency fix [walker.css]
- INC-2025-10-24-duplicate-bg-downloads — Setup script duplicate downloads [setup]
- INC-2025-12-24-light-mode-setup — light.mode marker file downloaded for both themes [setup]
- INC-2026-08-19-raw-cdn-stale-backgrounds — raw.githubusercontent stale window served old backgrounds; installer now pins to commit SHA [setup, cdn]

## Relationship Map

- INC-2025-12-24-lazyvim-tab-bar -> related to PAT-2026-02-26-clarity-iteration
- INC-2026-08-19-raw-cdn-stale-backgrounds -> related to INC-2025-10-24-duplicate-bg-downloads
- INC-2025-11-08-kitty-tab-foreground -> related to PAT-2026-02-26-clarity-iteration
- INC-2026-04-16-light-kitty-tab-placement -> related to INC-2025-11-08-kitty-tab-foreground, PAT-2026-02-26-clarity-iteration
- INC-2025-10-24-menu-transparency -> related to DEC-2025-10-25-standardized-settings
- INC-2025-12-24-light-mode-setup -> related to DEC-2025-10-25-standardized-settings
- PAT-2026-02-26-shared-accent-color -> related to DEC-2025-10-25-standardized-settings
- INC-2026-09-01-seashells-nvim-palette-drift -> related to INC-2026-04-16-light-kitty-tab-placement, PAT-2026-02-26-shared-accent-color, DEC-2025-10-25-standardized-settings

- DEC-2026-12-09-omarchy4-migration -> related to DEC-2025-10-25-standardized-settings, PAT-2026-02-26-shared-accent-color, INC-2026-08-19-raw-cdn-stale-backgrounds

## Statistics

| Type | Total | Active | Resolved | Deprecated |
|------|-------|--------|----------|------------|
| Incidents | 7 | 0 | 7 | 0 |
| Decisions | 2 | 2 | 0 | 0 |
| Patterns | 2 | 2 | 0 | 0 |
| Flows | 0 | 0 | 0 | 0 |
