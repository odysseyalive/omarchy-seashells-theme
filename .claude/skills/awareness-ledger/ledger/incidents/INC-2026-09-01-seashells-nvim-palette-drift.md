# INC-2026-09-01-seashells-nvim-palette-drift

**Status:** resolved
**Tags:** neovim.lua, kitty-themes.nvim, embedded.lua, color-palette, color-placement, seashells, both-themes
**Related:** [INC-2026-04-16-light-kitty-tab-placement](INC-2026-04-16-light-kitty-tab-placement.md), [PAT-2026-02-26-shared-accent-color](../patterns/PAT-2026-02-26-shared-accent-color.md), [DEC-2025-10-25-standardized-settings](../decisions/DEC-2025-10-25-standardized-settings.md)

## What Happened

While reconciling the YADRLite `dotfiles` nvim config, the SeaShells colorscheme
was found to disagree with this theme's canonical palette. The Neovim colorscheme
is supplied by the sibling plugin `odysseyalive/kitty-themes.nvim`, not by this
repo — this repo's `seashells/neovim.lua` just declares that plugin and sets
`colorscheme = "SeaShells"`. A full 18-key comparison of that plugin's dark
`SeaShells` against this repo's canonical `reference.md` / `colors.toml` showed
**3 drifted dark slots**; the light variant (`SeaShells_Light`) matched on all 18.

| Slot | kitty-themes.nvim (stale) | canonical reference.md |
|------|---------------------------|------------------------|
| `color0` | `#17384c` | `#0f2838` |
| `color4` | `#1d4850` | `#2d6870` |
| `selection_foreground` | `#08131a` | `#deb88d` |

The initial hypothesis was that *this repo* was missing components; the diagnosis
found the reverse — this repo was already canonical and the plugin was stale.

## Timeline

| Time/Commit | Event |
|-------------|-------|
| earlier | `kitty-themes.nvim/colors/SeaShells.vim` hand-patched to canonical `color0`/`color4` |
| (missed) | `kitty-themes.nvim/lua/kitty-themes/embedded.lua` never updated to match |
| 2026-09-01 | 18-key audit found 3 dark drifts; light clean |
| kitty-themes.nvim 7dac529 | `embedded.lua` + one residual `SeaShells.vim` value aligned; 0 drift |

## Root Cause

`kitty-themes.nvim` stores the palette in two artifacts — `embedded.lua` (data
consumed by the Lua loader / `terminal_color_*`) and `colors/*.vim` (the standalone
colorscheme applied by `:colorscheme`). Only `colors/SeaShells.vim` had been
patched to the customized SeaShells values; `embedded.lua` still held the raw
upstream iTerm2 values (`#17384c` / `#1d4850`), and `SeaShells.vim` still had one
leftover — `DiagnosticUnderlineInfo` hardcoded to the old `color4` (`#1d4850`).

## Contributing Factors (Swiss Cheese Layers)

1. **Two-artifact palette** — `embedded.lua` and `colors/*.vim` are maintained
   separately; patching one and not the other leaves silent divergence.
2. **Upstream regeneration** — `kitty-themes.nvim/update_themes.sh` regenerates
   themes from `kovidgoyal/kitty-themes` (original iTerm2 SeaShells = `#17384c`),
   so re-running it is a re-drift vector for the customized SeaShells.
3. **Cross-repo canonical** — `reference.md` here is the source of truth, but the
   drift hook (`color-drift.sh`) only checks `omarchy/themes/*`, not the sibling
   nvim plugin, so plugin drift went unnoticed.
4. **Low visibility** — the `:colorscheme` path (`SeaShells.vim`) was already
   canonical for `color0`/`color4`, so the drift was near-invisible in daily use
   (only the Lua-loader path and `:terminal` colors were affected).

## Resolution

In `kitty-themes.nvim` (commit 7dac529, pushed to `main`): set `embedded.lua`
`SeaShells` `color0 → #0f2838`, `color4 → #2d6870`, `selection_foreground →
#deb88d`; set `SeaShells.vim` `DiagnosticUnderlineInfo` `sp → #2d6870`. Verified
**0 drift** across both dark and light vs this repo's `colors.toml`. No change was
needed in this repo — it was already canonical.

## Lessons Learned

> **"omarchy-seashells-theme is not missing components — it's the source of truth;
> the nvim plugin was the stale side. reference.md wins."**

*— Captured 2026-09-01, source: conversation + kitty-themes.nvim commit 7dac529*

## Prevention

Treat `reference.md` as the single canonical palette for SeaShells everywhere,
including `kitty-themes.nvim`. When touching SeaShells in the plugin, patch BOTH
`embedded.lua` and `colors/SeaShells.vim`, and re-run an 18-key diff vs this
repo's `colors.toml`. Consider extending `color-drift.sh` (or adding a check in
the plugin) to compare `kitty-themes.nvim`'s SeaShells against this canonical
palette, and re-verify after any `update_themes.sh` run.
