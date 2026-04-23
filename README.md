# Anki Streak Widget (Windows)

Desktop widget that shows your Anki review streak with a modern premium UI:

- Minimal modern card design inspired by iOS/desktop widgets
- Live streak, today's reviews, and animated daily-goal ring
- Four views:
  - `mini`: streak card layout inspired by your reference image
  - `monthly`: fire and smoky day calendar
  - `weekly`: compact Mon-Sun fire/smoke strip
  - `summary`: smooth trend sparkline
- Mini mode supports animated GIF badges (`fireon.gif` / `fireoff.gif`)
- Mini mode can also show `caution.gif` after two missed days
- Mini mode can show `fireworks.gif` on Monday when the full previous week was completed
- Separate streak engines:
  - `Anki streak` from local Anki reviews
  - `DPP streak` from PW API (Edge cookie session)
  - `Main streak = Anki streak + DPP streak`
- Smooth UI animation timers tuned to ~60 FPS
- Runtime customization from right-click menu:
  - Anki profile switcher (detected local profiles)
  - AnkiWeb sync controls (AnkiConnect): auto-sync, interval (`Never` included), all-profiles/current-profile, minimize/hide sync window, close after sync
  - mini icon size (GIF/PNG scale)
  - refresh delay
  - theme (`glass`, `neon`, `sunburst`) with vibrant colors
  - opacity (transparent glass style support)
  - view mode
  - streak rule (minimum reviews/day to count as streak)
  - lock position and size
  - pin to desktop (bottom layer) / always-on-top
  - start with Windows
- System tray support: show/hide, refresh, quit
- Left-click tray icon opens live API/runtime log window
- Reads directly from your local Anki collection (`collection.anki2`)
- Optional background sync via AnkiConnect before refresh

## Quick Start

1. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

2. Optional: copy the config template:

```powershell
Copy-Item widget_config.example.json widget_config.json
```

3. Run:

```powershell
python anki_streak_widget.py
```

## Common Run Options

```powershell
python anki_streak_widget.py --profile "User 1" --goal 150 --refresh 60
python anki_streak_widget.py --collection "C:/Users/<you>/AppData/Roaming/Anki2/User 1/collection.anki2"
python anki_streak_widget.py --theme glass --view monthly --opacity 0.75 --min-reviews 20
python anki_streak_widget.py --view weekly --pin-desktop
python anki_streak_widget.py --view mini --fire-on-gif fireon.gif --fire-off-gif fireoff.gif
python anki_streak_widget.py --view mini --caution-icon caution.gif --mini-gif-scale 1.4
python anki_streak_widget.py --view mini --fireworks-icon fireworks.gif
python anki_streak_widget.py --auto-sync --sync-all-profiles --sync-interval-min 3
python anki_streak_widget.py --auto-sync --sync-interval-min 0
python anki_streak_widget.py --auto-sync --anki-exe "C:/Program Files/Anki/anki.exe"
python anki_streak_widget.py --auto-sync --no-minimize-anki-window --show-anki-window
python anki_streak_widget.py --auto-sync --show-anki-window --keep-anki-running
python anki_streak_widget.py --lock-position
python anki_streak_widget.py --pw-batch-id "<PW_BATCH_ID>" --dpp-threshold 80 --dpp-streak-file streak.json
python anki_streak_widget.py --pw-batch-id "<PW_BATCH_ID>" --pw-token "<BEARER_TOKEN>"
python anki_streak_widget.py --pw-batch-id "<PW_BATCH_ID>" --pw-token-context-file ".\\pw_token_context.json"
python anki_streak_widget.py --pw-token-bridge --pw-token-bridge-port 57931
python anki_streak_widget.py --config widget_profile_1.json --log-stdout --log-level DEBUG
python watch_widget_logs.py
```

## Live Debug Console

Run one command to launch profile widgets and tail logs in a single CLI monitor:

```powershell
.\run_widget_debug.ps1
```

Useful variants:

```powershell
.\run_widget_debug.ps1 -NoLaunch
.\run_widget_debug.ps1 -Config widget_profile_1.json -LogLevel INFO
.\run_widget_debug.ps1 -FromStart
```

## Run Tests

```powershell
python -m unittest discover -s tests -v
```

## PW DPP CLI Tester

Use this before widget integration to validate PW auth + DPP streak logic end-to-end:

```powershell
python pw_dpp_cli.py --batch-id "676e4dee1ec923bc192f38c9" --threshold 80 --inspect-only
```

If Edge cookie decryption fails, pass token directly:

```powershell
python pw_dpp_cli.py --batch-id "676e4dee1ec923bc192f38c9" --token "<JWT_TOKEN>" --inspect-only
```

Write/update streak state once/day:

```powershell
python pw_dpp_cli.py --batch-id "676e4dee1ec923bc192f38c9" --token "<JWT_TOKEN>" --state-file dpp_streak_profile_1.json
```

Force-write today's computed result (testing only):

```powershell
python pw_dpp_cli.py --batch-id "676e4dee1ec923bc192f38c9" --token "<JWT_TOKEN>" --state-file dpp_streak_profile_1.json --force-write-today
```

## Export TOKEN_CONTEXT (Edge -> File)

```powershell
python export_pw_token_context.py --out .\pw_token_context.json
```

Then set in widget config:

```json
"pw_token_context_file": "pw_token_context.json"
```

## Tampermonkey Auto Token Sync (Recommended)

Use `tampermonkey_pw_token_bridge.user.js` for automatic TOKEN_CONTEXT sync:

1. Install Tampermonkey in Edge.
2. Import `tampermonkey_pw_token_bridge.user.js`.
3. Keep widget bridge enabled in config:

```json
"pw_token_bridge_enabled": true,
"pw_token_bridge_host": "127.0.0.1",
"pw_token_bridge_port": 57931,
"pw_token_context_file": "pw_token_context.json"
```

4. Open `https://www.pw.live` while logged in.

The script pushes TOKEN_CONTEXT to:

`http://127.0.0.1:57931/update-token-context`

Notes:
- Script syncs when token changes or when 5 days have passed.
- If you set `pw_token_bridge_secret` in widget config, put the same value in `BRIDGE_SECRET` inside the userscript.
- Bridge health endpoint: `http://127.0.0.1:57931/health`

## Build EXE

```powershell
.\build_exe.ps1
```

If PowerShell blocks scripts, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_exe.ps1
```

Output:
- `dist\AnkiStreakWidget.exe`

## Two Widgets (Two Profiles)

Yes, you can run two widgets at the same time for two different Anki profiles.

Use separate config files so positions/settings do not overwrite each other:

```powershell
.\dist\AnkiStreakWidget.exe --config widget_profile_1.json --profile "User 1"
.\dist\AnkiStreakWidget.exe --config widget_profile_2.json --profile "User 2" --view mini
```

Tip:
- Launch both once, move each to different desktop positions, then close. Each config file will remember its own position and settings.
- To auto-start both at boot, enable `Start with Windows` inside each widget instance. Startup entries are now config-specific.

## Widget Controls

- Drag with left mouse to move it
- Drag bottom-right corner to resize
- Right click for full settings menu (`Refresh`, `Theme`, `Opacity`, `View`, `Streak Rule`, sync/tray/desktop/startup options)
- `Fresh Start (Reset Main + DPP Streak)` is available from tray/context menu
- Close action hides to system tray; use tray menu to quit fully.
- Press `Esc` to quit

## Data Source

The widget reads review history from `revlog` in your Anki SQLite database and computes:

- Active streak (consecutive qualified review days with grace logic)
- Streak-at-risk suggestion if today has no reviews
- Longest streak
- Weekly and monthly totals

Optional sync behavior:
- If enabled, the widget asks AnkiConnect to sync before reading local DB.
- `Sync all profiles` will sequentially load and sync each local profile, then restore the active one.
- If Anki is not running, widget auto-starts Anki in background for sync.
- `Sync interval = Never` disables timed sync but keeps manual `Sync now` available.
- By default, widget minimizes + hides Anki window during sync and closes Anki after sync.
- Sync is serialized with a lock so multiple widget instances do not race each other.
- If AnkiConnect is unavailable, widget falls back to local data and shows sync warning in meta/status.

Grace behavior:
- 0-1 missed day: streak count remains visible
- 2 missed days: top-right mini icon switches to caution
- 3+ missed days: streak resets to `0`

## Notes

- If Anki data cannot be found, the widget shows an error message.
- Default Anki base directory: `%APPDATA%/Anki2`.
- You can override paths in `widget_config.json` or by CLI arguments.
- For background sync, install AnkiConnect add-on in Anki desktop (required).
- Widget can auto-launch Anki when sync is due, so you do not need to open Anki manually.
- Mini icon assets can be customized with `fire_on_gif`, `fire_off_gif`, `caution_icon`, and `fireworks_icon`.
- Mini icon size can be changed with `mini_gif_scale` (or right-click menu `Mini Icon Size`).
- If `fireon.gif` / `fireoff.gif` are later replaced with PNG/WebP/JPG of same base names, the widget auto-falls back to those files.
- Font preference order uses Apple/SF families if installed; otherwise it falls back to Segoe UI Emoji / Segoe UI.
- PW DPP streak requires `browser_cookie3` and `requests` plus active PW login in Microsoft Edge.
- Set `pw_batch_id` in config (or `--pw-batch-id`) to enable DPP streak.
- Optional env overrides: `PW_BATCH_ID`, `PW_DPP_THRESHOLD`, `PW_STREAK_FILE`, `PW_BEARER_TOKEN`.
- Additional env overrides:
  - `PW_TOKEN_CONTEXT_FILE`
  - `PW_TOKEN_BRIDGE_ENABLED`
  - `PW_TOKEN_BRIDGE_HOST`
  - `PW_TOKEN_BRIDGE_PORT`
  - `PW_TOKEN_BRIDGE_SECRET`
- If Edge cookie decryption fails (`Unable to get key for cookie decryption`), set `PW_BEARER_TOKEN` (or `pw_bearer_token` in config) as fallback.
- You can also set `PW_TOKEN_CONTEXT_FILE` (or `pw_token_context_file` in config) to read TOKEN_CONTEXT JSON from a local file.
- DPP auth now retries automatically:
  - tries TOKEN_CONTEXT file (if configured)
  - tries configured bearer token
  - if token is expired/unauthorized, retries with Edge cookie session

