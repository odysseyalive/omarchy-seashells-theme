# INC-2026-08-19-raw-cdn-stale-backgrounds

**Status:** resolved
**Tags:** setup, background-images, cdn, raw.githubusercontent
**Related:** INC-2025-10-24-duplicate-bg-downloads

## What Happened

After the backgrounds were regenerated and pushed (88ffbad), running the
installer left the on-screen wallpaper unchanged. The commit was correct and
pushed — GitHub's API confirmed `main` was at 88ffbad — yet the installed
image bytes matched the *previous* version, not the new one.

## Timeline

| Time/Commit | Event |
|-------------|-------|
| 88ffbad | Regenerated all six backgrounds; committed and pushed to `main` |
| (install) | User ran `setup`; wallpaper did not change |
| (diagnosis) | `raw.../main/...1-sea-dragon.jpg` returned old md5 `e7d28ad…` while the committed/working-tree blob was `12961768…`; the SHA-pinned raw URL `raw.../88ffbad/...` returned the correct `12961768…` the whole time. Minutes later the `main` alias refreshed to `12961768…` on its own — confirming a transient CDN stale window, not a bad push. |
| b199272 | Fixed: pin all downloads to the resolved commit SHA; drop `?cache_bust` |

## Root Cause

`setup` downloaded from the `main` branch alias on
`raw.githubusercontent.com`. Raw serves the `main` alias from a Fastly CDN
edge that can return **stale bytes for a window after each push**. Installing
inside that window fetched the previous version of a file. Because filenames
are stable (`1-sea-dragon.jpg`), the config updated but the background did not
visibly change.

The `?cache_bust=$(date +%s)` query the script appended did nothing:
`raw.githubusercontent.com` ignores the query string when computing its cache
key, so it never busted anything.

A second, independent layer: even once correct bytes install, `setup` only
writes to `~/.config/omarchy/themes/` and never re-copies into Omarchy's live
`~/.local/state/omarchy/current/theme/` or redraws the wallpaper. A user
already on the active theme won't see the new image until the theme is
re-selected or `omarchy-theme-bg-set` is run. (Not fixed here — noted for
follow-up.)

## Resolution

`setup` now resolves `main` to its immutable commit SHA once via the GitHub
API and pins every file and background download to that SHA (`raw.../<sha>/`),
plus the backgrounds `contents` listing via `?ref=<sha>`. A commit SHA is
immutable, so SHA-pinned URLs have no stale window. Falls back to `main` if the
API is unreachable. The ineffective `?cache_bust` query was removed.

## Lessons Learned

> **"Never install from the `main` alias on raw.githubusercontent.com — its
> CDN edge serves stale bytes for a window after each push. Resolve the commit
> SHA and pin downloads to it. A `?cache_bust=` query does not help; raw
> ignores the query string in its cache key."**

*— Captured 2026-08-19, source: live diagnosis + fix (b199272)*

## Prevention

- Keep installer downloads pinned to an immutable commit SHA, not a branch
  alias, whenever fetching from `raw.githubusercontent.com`.
- Distrust query-string cache-busting against raw; verify a "fix" actually
  changes what's served (compare md5 of the fetched bytes) before trusting it.
- When "an update didn't take", compare three hashes — committed blob,
  what the CDN serves, and what's installed — to separate a bad push from CDN
  staleness from a stale local install.
