# Changelog

All notable changes to Wallpaper Engine Tool are documented here.

---

## [2.0.0] - 2025-03-31

### Fixed
- **97% freeze bug** — downloads no longer appear frozen. The download now runs in a background thread and the UI polls for real progress, so the bar moves accurately and never gets stuck.
- **Progress bar showing fake percentage** — replaced the random fake increment timer (which capped at 97%) with real progress parsed from DepotDownloaderMod's stdout. You now see the actual download percentage when available, with animated dots ("Downloading...") as fallback.
- **Workshop ID search on Enter key** — the regex for detecting numeric Workshop IDs in the search box was broken (`\\d` matched a literal backslash), so typing an ID and pressing Enter would always run a keyword search. Now correctly routes to the item lookup.
- **Path traversal security** — `base_dir` is now properly resolved before comparing against the candidate path in both the delete and open-folder operations.
- **Double loadDownloads call** — removing a wallpaper from the Downloads tab triggered two separate list reloads. Now it reloads once.
- **loadById timing** — `loadWorkshop` now awaits `loadById` correctly so the loading state clears at the right time.
- **Float percentage in button label** — download buttons no longer display decimals like `45.23%`; values are floored to whole numbers.

### Changed
- **Download timeout raised from 5 min → 10 min** — prevents large wallpapers from getting killed mid-download.
- **Download runs non-blocking** — the Flask server is no longer held up by an active download, so the status polling endpoint stays responsive during downloads.
- **DepotDownloaderMod runs with merged stderr** — stdout and stderr are combined so all output is captured for progress parsing without risk of deadlock.
- **Flask server runs with `threaded=True`** — ensures concurrent requests (e.g., status polls while downloading) are handled properly.
- **`bundled_path` checks exe directory first** — when running as a packaged exe, DepotDownloaderMod is loaded from next to the exe rather than embedded, keeping the exe smaller and the tool folder transparent.

---

## [1.0.0] - Initial Release

- Browse Steam Workshop wallpapers (trending, popular, recent, most subscribed)
- Search by keyword or Workshop ID
- Time period filters
- One-click download via DepotDownloaderMod
- Auto-detects Wallpaper Engine install via Windows registry
- Manage downloaded wallpapers (open folder, remove)
- Star ratings display
- Pagination
- Dark-themed UI
