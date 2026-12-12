# Active Development Plan — Quiet Player

A small Windows desktop video player for local files whose control bar stays
out of the way: it never covers the video, hides instantly, and only comes back
when explicitly asked to.

## Completed Tasks

**Round 1 — first working player (2026-10-27).** All eight items done in
`quiet_player.py`. Verified on the owner's PC with real OS-level mouse/keyboard
input (SendInput), 43/43 checks passing on 3 consecutive runs: H.264 MP4,
HEVC MKV (d3d11va hardware decode), MOV. Results per item:

1. Done — PySide6 + python-mpv, libmpv embedded via `wid`; osc/osd/input all off.
2. Done — drag-and-drop, `Ctrl+O`, command-line path. Note: the drop test fed
   the window's drop handler directly; a real Explorer drag was not automated
   (worth one manual try).
3. Done — 40px strip below the video in a layout; video resizes, incl. fullscreen.
4. Done — Tab and left-click on video hide instantly (`setVisible(False)`).
5. Done — show only via Tab / middle-click; side buttons ignored. Tested
   against mouse move, hover, pause, file open, EOF, fullscreen in/out.
6. Done — app-level event filter; all bar widgets are `NoFocus`.
7. Done — `SHOW_INDICATOR` at top of file; text drawn by mpv's OSD renderer via
   `show-text ... level 0` (mpv's own OSD stays off with `osd-level=0`).
8. Done — see above. Embedding risk did NOT materialise: with
   `input-cursor=no`, left/middle/double-clicks on the video reach Qt without
   any overlay or workaround.

Launch behaviour: the bar starts visible on app launch (only), so a fresh
window isn't a blank black box. After that, only the user changes it.

**Round 2 — resume, folder navigation, subtitles/audio (2026-10-27).** All
five items done in `quiet_player.py`. Verified on the owner's PC with real
OS-level keyboard input (SendInput) and real process restarts, using
synthetic test media made with ffmpeg (no real multi-track MKV was used):

1. Done — `PositionStore` writes `%APPDATA%\QuietPlayer\positions.json`
   (normcased full path keys, 500 most recent, atomic write). Saves on close,
   on opening another file, and every 10 s. Under 30 s / last 5% / last 60 s
   clears the entry. Resume uses mpv's per-file `start=` option; indicator
   "Resumed 12:34". `Home` → start, indicator "Start". Tested: resume after a
   full restart, after a simulated crash (lost ≤10 s), under-30s rule (Home
   then switch), last-60s rule (180 s file), 95% rule (25 min file, 70 s from
   the end), close-time save, 500 cap.
2. Done — `N`/`P`, extensions from `VIDEO_EXTS` (now shared with the `Ctrl+O`
   filter, case-insensitive), natural sort, no wrap ("Last file" /
   "First file"). `AUTO_NEXT = False` constant; tested both values. Tested
   through 12 numbered episodes + `Extra.MKV`, with `.srt`/`.txt` files
   ignored, and resume through N/P.
3. Done — `S` cycles subs including "off"; `A` cycles audio. **Decision:**
   audio does not cycle through "off" (muting is what volume is for). Labels:
   track title, else language name via QLocale ("jpn" → "Japanese"), else
   "Track N". External `movie.srt` / `movie.en.srt` load via `sub-auto=exact`;
   mpv auto-selects an external sub when present. Subtitles render with
   `osd-level=0` (confirmed in mpv's own window screenshot).
4. Done — `indicate(text, always=False, ms=...)`; `always=True` for resume,
   Start, file name, First/Last file, sub/audio. File name on N/P shows 1.5 s
   (`FILE_INDICATOR_MS`), with "Resumed …" as a second line when it resumes.
   Volume indicator still suppressed while the bar is visible.
5. Done — 46 checks, all passing in their final runs (resume 20, N/P 14,
   tracks 11, Explorer drag 1). The resume and N/P runs came before the
   external-sub label fix, which only touches track labels. The bar never appeared from any Round 2 action
   (polled every 20 ms). A real Explorer → player drag (actual mouse,
   UI Automation to find the item) opened the file.

**Round 3 — open files from the app, "make Quiet Player my default", one
window (2026-10-27).** Code for items 1–4 was written by the planning session
without Windows; the coding agent verified it on the owner's PC (item 5) with
real OS input (SendInput) and synthetic ffmpeg media, `APPDATA` pointed at a
scratch folder. 66 checks, all passing in their final runs. Two bugs fixed,
one Windows limitation found:

1. Done — 📂 leftmost, ⋯ rightmost. Empty-state hint renders on screen (screen
   grab); after load mpv's child window covers the whole video area. Clicking
   the empty area opens the native Open dialog; with a file open, left-click
   hides the bar instead. Dialog starts in the current file's folder (Ctrl+O,
   📂), else `last_dir` from `settings.json`. Remembered across two restarts
   (checked in the dialog's own address bar, not just the argument).
2. Done — menu sits exactly above ⋯, right edges aligned (measured 0–1 px).
   Space, ←, →, Shift+→, ↑, ↓ in the open menu don't touch pause, position or
   volume (the menu takes them; ↑/↓ move its highlight). Esc closes it, bar
   stays; Space works again afterwards. "Remove…" shows only while registered.
3. Fixed — registration writes everything listed (all 14 extensions), shell
   reports the friendly name "Quiet Player" (`AssocQueryString`), Default
   apps lists Quiet Player, launch is `pythonw.exe` with no console.
   **Settings ignores `registeredAppUser`** on Windows 11 25H2 (build 26200),
   with `%20`, a raw space, or a no-space name: it opens the Default apps
   list. Fix: the message now says to search "Quiet Player" under "Set
   defaults for applications". Also fixed: `is_registered()` compared the
   command with the current Python path, so "Remove" would vanish (leaving a
   stale registration) if Python moved; it now checks the keys exist.
   Remove → keys gone, Quiet Player gone from Default apps, and a full
   before/after diff of HKCU for all 14 extensions (Classes, FileExts incl.
   UserChoice, RegisteredApplications) is empty, so VLC / Media Player are
   unchanged.
   **Not done (deliberately):** clicking "Set default" in Settings and then a
   real Explorer double-click on .mp4/.mkv. That would replace the owner's
   real defaults (currently the Media Player app), which "Remove" cannot
   restore. Instead a throwaway `.qptest` type was pointed at
   `QuietPlayer.Video` and opened with the shell's default verb (what a
   double-click does), and real .mp4/.mkv were opened through the
   `QuietPlayer.Video` verb; both ran the registered command correctly. The
   "Open with" dialog itself was not screenshotted.
4. Fixed — file handoff worked, but the running window did **not** come to
   the front (Windows foreground lock; only the taskbar button would flash).
   Fix: the second launch calls `AllowSetForegroundWindow(ASFW_ANY)` before
   handing over. Verified from a foreground stand-in for Explorer: same
   window, new file, one window, player in front, bar state unchanged with
   the bar both hidden and shown. No-file launch focuses the existing window.
5. Done — this report. The bar never appeared from any Round 3 action (polled
   every 20 ms through Ctrl+O, the dialog, file loads and handoffs).

Testing notes from Round 3: test input is now guarded — before every click
or key the harness checks that the window under the cursor / in focus
belongs to the test, and aborts otherwise (one early run clicked into the
owner's browser before this guard existed). A background process cannot
raise another app's window, so Explorer was not driven directly. Test
harnesses that run without Qt must call `SetProcessDpiAwarenessContext(-4)`
or their coordinates won't match UI Automation at 150%+ scaling.

**Round 4 — a real installed app: .exe, icon, Start menu. COMPLETE
(2026-10-27).** The coding agent built and tested items 1–3 and 5–7; item 4
was blocked by registry virtualization (below). The owner then ran
`install.bat` from Explorer himself, and confirmed double-clicking a video
opens the installed .exe with the new icon. The per-item notes below are
the agent's report from before that final step.

**Critical (unchanged):** the owner's defaults are stored against the ProgID
`QuietPlayer.Video` (in `UserChoiceLatest\ProgId` on this build; the older
`UserChoice` key still names the Media Player app and is NOT what Windows
uses). Keep that ProgID. Never call `unregister()` / "Remove", and never
remove-and-re-add. Re-registering in place (`register()` overwriting the
command) is safe.

**Blocker found: registry writes from a Claude Code session are virtualized.**
The session runs under the Claude desktop app's package, and its HKCU
registry writes land in a private copy. The session's own processes then
read back its writes, but Explorer and every other app see the real,
unchanged registry. File writes are real (the installed exe and the Start
menu shortcut exist for Explorer). How this showed up: after
`QuietPlayer.exe --register`, `AssocQueryString`, `reg query` and PowerShell
(even unsandboxed) all showed the .exe command. But a real Explorer
double-click on .mp4/.mkv still started `pythonw.exe quiet_player.py`, even
from a fresh `explorer /separate` process, and a `.bat` started by Explorer
read the old command. To see the real registry from a session, have Explorer
launch a probe (`.bat` double-clicked in a test Explorer window) that runs
`reg query` into a file. Don't trust the session's own reads. The session's
private copy now holds the .exe registration. It's harmless, but it makes
in-session reads look "done". Don't try to delete it from the session:
deleting the ProgID is exactly what must never happen to the real one.

Per-item status (2026-10-27):

1. **Done, apart from the file-type icon.** `make_icon.py` (Pillow, 4x
   supersampled per size, vertical edge snapped to the pixel grid) writes
   `quiet_player.ico` at 16, 24, 32, 48, 64, 128 and 256 px; checked at 16 px
   on light and dark. Used for the window/taskbar (`app.setWindowIcon`), the
   .exe (`--icon`) and the Start menu shortcut, all checked by screenshot.
   `register()` now writes `DefaultIcon` = `"<exe>",0` when frozen (from
   source: the repo's .ico). Not in effect yet: the real `DefaultIcon` is
   still pythonw's, same blocker as item 4.
2. **Done.** PyInstaller 6.22.3, one-folder, windowed, built by `install.bat`.
   `--contents-directory .` puts libmpv-2.dll and the rest beside the exe;
   `quiet_player.py` uses the exe's folder when `sys.frozen`. PIL, numpy and
   tkinter are excluded (python-mpv only wants them for raw screenshots):
   279 MB down to 239 MB, of which 121 MB is libmpv. Output
   `dist\QuietPlayer\QuietPlayer.exe`; `build\`, `dist\` git-ignored (the
   spec file is generated into `build\`).
3. **Done.** Installed to `%LOCALAPPDATA%\Programs\QuietPlayer\` (robocopy
   /MIR). Shortcut `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Quiet
   Player.lnk` with the exe's icon. No desktop shortcut. Both confirmed
   visible to Explorer.
4. **Not done (blocked).** `--register` added: it calls `register()` and exits
   with no window and no Settings page (exit code 1 on failure). It ran, but
   its writes were virtualized (see blocker). Real state, read through
   Explorer: the command and `DefaultIcon` still point at
   `pythonw.exe` + `C:\Users\danmo\MyMediaPlayer\quiet_player.py`, so
   double-clicking still runs from source. All 14 extensions'
   `UserChoiceLatest` still say `QuietPlayer.Video`. Real Explorer
   double-clicks on .mp4 and .mkv were done: they open Quiet Player, but from
   source, not the exe.
5. **Done.** `install.bat`: finds Python, checks PySide6/python-mpv and
   libmpv-2.dll, installs PyInstaller if missing, builds, closes a running
   QuietPlayer.exe with a normal close (no /F, so it saves its position;
   waits up to ~10 s, else tells the owner to close it and stops), copies,
   runs `--register`, and rewrites the shortcut. Tested twice in a row, the
   first run with the exe playing: it closed the player (position saved) and
   both runs exited 0, about 65–90 s each. Two bugs found and fixed: plain
   `find` resolved to Git's GNU find, so a running player went undetected
   (Windows tools are now called by full System32 path); and robocopy's
   default retries (1,000,000 × 30 s) hung on the locked exe (now
   `/R:2 /W:1`). CRLF is enforced via `.gitattributes`.
6. **Done.** `Start Quiet Player.bat` deleted (nothing referenced it; the
   real registration calls pythonw directly). Running from source still
   works (4/4 launches in the timing test).
7. **Partly done.** On the owner's PC, against the installed exe, with
   `APPDATA` pointed at a scratch folder and guarded input. Passed:
   - Start menu shortcut opens the installed exe (launched the way the Start
     menu does, via ShellExecute of the .lnk; the Start menu UI itself was
     not clicked). New icon in the taskbar and title bar.
   - Startup to window with the file loading, warm, median of 3: source
     1.55 s, exe 1.50 s (no real difference). The first exe launch after an
     install was ~6.5 s (cold disk cache).
   - Resume from the stored position; the 30 s / last-60 s rules.
   - `settings.json`: Open dialog starts in `last_dir`, which is rewritten
     after choosing a file.
   - Tab, middle-click and left-click bar behaviour; mouse movement does not
     show the bar.
   - F / Esc fullscreen; Space pause; → seek; N next file (with resume).
   - Single-window hand-off between two exe launches: the second exits, the
     same window takes the file and stays in front.
   - `install.bat` run twice in a row works.
   - Defaults never changed (checked through Explorer).

   Not passed: a real Explorer double-click opening the *exe*, and Explorer
   showing the new file icon. Both are blocked on item 4.

#### To finish Round 4 (done by the owner, 2026-10-27)

1. Owner: double-click `install.bat` in the repo folder (in Explorer, not
   from a Claude session) and wait for "Quiet Player is installed". This
   rebuilds and runs the real `--register`.
2. Then verify through Explorer (not with in-session reads): the
   `QuietPlayer.Video` command and `DefaultIcon` point at the installed exe;
   all 14 `UserChoiceLatest\ProgId` still say `QuietPlayer.Video`; a real
   double-click on .mp4 and .mkv starts `QuietPlayer.exe` (parent explorer);
   video files show the new icon (`ie4uinit -show` if not).
3. If all pass, Round 4 is complete.

**Round 5 — speed, frame stepping, mute, remembered volume, recent files,
shortcuts dialog (2026-10-27). Built and tested; waiting on the owner's
`install.bat` run.** Everything is in `quiet_player.py`. Tested on the
owner's PC with real OS input (SendInput, guarded: before every key or click
the harness checks that the player owns the foreground window or the window
under the cursor, and aborts otherwise). `APPDATA` and `USERNAME` were pointed
at scratch values, so the owner's files and single-instance name were never
touched. Media was synthetic (ffmpeg: 10 fps test pattern plus a 440 Hz
tone, so one frame = 0.1 s and pitch is measurable). Final runs:
from source in-process 53/53; out-of-process against the built exe 32/32;
the same out-of-process suite against source 32/32.

1. Done — `]` / `[` step through `SPEEDS` (0.5 to 2) and stop at the
   ends; `Backspace` resets to 1×. Indicator "Speed 1.25×" is shown with
   the bar visible or hidden. Speed is session-only: it carries over to N/P
   and any other file opened in the same session, and is 1× after a
   restart. A file opening at a speed other than 1× gets "Speed 1.5×" in
   its open indicator (shown 1.5 s). `audio_pitch_correction="yes"` is
   set explicitly (it was already mpv's default). How it was checked:
   - Pitch: the app's own `PlayerWindow`, with mpv audio sent to a WAV,
     measures 440 Hz at 1×, 1.5× and 2×. The control run with correction
     forced off measures 660 Hz at 1.5×, so the test does catch a shift.
   - Actual rate: 1.50× measured live. On the exe, speed was checked from
     saved positions: 2× cap 7.8 s in 4 s, 0.5× cap 3.1 s in 6 s,
     Backspace 4.0 s in 4 s, carried to ep02 6.0 s in 4 s.
2. Done — `.` / `,` call mpv `frame-step` / `frame-back-step`; both pause
   if playing, and holding the key repeats. No indicator. Checked: exactly
   +1 / −1 frame while paused; pauses while playing in both directions;
   holding repeats both ways. On the exe: 40.0 → `,`×5 `.`×2 → 39.7.
3. Done — `M` toggles mpv `mute`; unmuting returns to the same level. The
   volume icon is now a NoFocus button: 🔇 while muted, and clicking it
   toggles mute. "Muted"/"Unmuted" is drawn only while the bar is hidden.
   ↑/↓ unmute. **Small extra:** dragging the volume slider also unmutes
   (otherwise moving it while muted does nothing audible).
4. Done — volume saved to `settings.json` 1 s after the last change
   (checked that it isn't written before then) and on close; the app
   starts at the saved level (70 on first run). Mute is never saved: the
   app always starts unmuted (checked after quitting while muted).
5. Done — ⋯ → Recent: 10 newest existing files, newest first, file name
   (`&` escaped) with the full path as tooltip, then a separator and
   "Clear list" ("(none)" and a disabled Clear list when empty). Up to 20
   are stored, so missing files don't shrink the menu. Every route goes
   through `open_file`, so all of them move the file to the top; tested
   for command line, second-launch hand-off, drag-drop, N, and Recent
   itself. The Open dialog uses the same `open_file` call but wasn't
   driven in the test. A recent file follows the resume rule ("Resumed
   00:40"). Missing file left out; Clear list empties it.
6. Done — ⋯ → "Keyboard shortcuts…" opens a modal dialog listing every
   shortcut (from the `SHORTCUTS` table). New tooltips: volume icon "Mute
   (M)", volume slider "Volume (↑/↓)", seek bar mentions arrows and
   `.`/`,`, ⋯ "More: recent files, keyboard shortcuts".
   **Bug found and fixed:** Space pressed the dialog's focused Close
   button, so the dialog closed and the keys that followed reached the
   player. The button is now NoFocus, so only Esc or a click closes it.
   Checked: Space, Enter, arrows, M, ], [, Backspace, `.`, `,`, N, Tab and
   Home with the dialog open change nothing (file, bar, time, volume,
   mute); Esc closes it; focus returns to the player; keys work again.
   While the dialog is up the bar is drawn in Qt's inactive-window style
   (cosmetic only).
7. Done, apart from the owner's install step. `install.bat` ran from the
   session (built and installed to `%LOCALAPPDATA%\Programs\QuietPlayer`;
   no player was running). Its `--register` landed only in the session's
   private registry copy, as expected. Tested from source and from the
   installed exe (lists above). The bar never changed on its own in any
   run: polled every 20 ms, through speed, frame, mute, volume, recent,
   dialog, restarts and hand-offs, and with the mouse moved over the video.
   Not done by the agent: listening by ear. Pitch was measured instead.
   During one exe run the foreground switched to another window (Unity)
   right after the dialog closed and the guard aborted the run; a rerun
   showed focus returns to the player, so it was likely outside activity.

#### To finish Round 5 (owner)

1. Double-click `install.bat` in Explorer and wait for "Quiet Player is
   installed".
2. Play something: try `]`, `Backspace`, `M`, ⋯ → Recent and ⋯ → Keyboard
   shortcuts. Then Round 5 is complete.

**Round 6 — public download that keeps itself up to date (2026-11-16).
Built, tested and published (1.0.0, then 1.0.1 = Latest).** Same release
setup as Dan's games (Chastain Rush etc.): a public
`danemoll-jpg/quiet-player-releases` repo, an RSA-signed
`update-catalog.json` at `releases/latest/download/`, a ZIP per version,
and a game-hub card. Decisions (owner, 2026-11-16): updates are silent and
install on close (no launcher, nothing pops up); publish once tested.

1. Done — `updater.py`: `APP_VERSION`, pinned public key (3072-bit RSA,
   PKCS#1 v1.5 SHA-256, verified in pure Python), at most one automatic
   check per 20 h (first one 20 s after start, then hourly re-test of
   "due"), download checked against size and SHA-256 from the signed
   catalog, unpacked to `<app>.update`. On close a hidden PowerShell step
   waits for the exit and renames `<app>` → `<app>.previous`,
   `<app>.update` → `<app>`; if the folder is in use nothing changes and
   the next close retries. The new version deletes `.previous` on start.
   Log: `%LOCALAPPDATA%\QuietPlayer\update.log`. Only the packaged exe
   updates itself (not `python quiet_player.py`).
2. Done — ⋯ menu: "Check for updates (now 1.0.1)", or "Downloading
   update X…" / "Update X installs when you close" (disabled). Results of a
   menu check go to the corner text; automatic checks show nothing. Version
   also shown at the bottom of the Keyboard shortcuts dialog.
3. Done — `QuietPlayer.exe --install` (run by `Install Quiet Player.bat` in
   the ZIP): copies to `%LOCALAPPDATA%\Programs\QuietPlayer`, removes the
   internet "Zone.Identifier" mark (otherwise Windows warns each time a
   video opens), Start menu shortcut, `--register`, then offers the
   make-default steps and starts the player.
4. Done — `release.py build` / `publish`, `licenses/` (GPL-3.0, LGPL-3.0,
   LGPL-2.1, Python, THIRD-PARTY-NOTICES) shipped in `QuietPlayer\LICENSES`.
   Private key `PublisherPrivate\quiet-player-signing.pem` (git-ignored).
5. Done — tests (scratch `APPDATA`/`LOCALAPPDATA`, `--no-register`, windows
   closed only with WM_CLOSE to the test's own processes): local server
   26/26 (tampered payload / key id / signature rejected, bad checksum
   never staged, install from ZIP incl. Zone.Identifier removal and
   shortcut, 1.0.0 stages 1.0.1 by itself, swap refused while a file in the
   folder is open then done on the next close, 1.0.1 cleans up and reports
   up to date); menu check text in-process ("Up to date (1.0.1)",
   "Couldn't check for updates", bar stays hidden). Real GitHub: published
   1.0.0 ZIP downloaded (hash matches), installed, saw itself latest; with
   1.0.1 published it updated via that release's catalog, and a fresh
   1.0.0 install updated via the real Latest URL with no override, then
   1.0.1 started, removed `.previous` and saw itself latest. Not tested:
   the real Explorer double-click on the .bat with SmartScreen, and
   clicking the ⋯ item with the mouse.
6. Done — game-hub card (`game-hub` commit "Add Quiet Player download card
   to the game library", links to `releases/latest`). Not pushed. The
   ShiftStorm card already sitting uncommitted there was left as is.

#### To finish Round 6 (owner)

1. Double-click `install.bat` in Explorer (this also finishes Round 5).
   Your installed copy becomes 1.0.1 with the updater; from then on it
   updates itself from GitHub like everyone else's.
2. Push game-hub when you're happy with the card.

## Current Objective (Focus Area)

None yet: waiting for the owner's `install.bat` run (Rounds 5 and 6) and
the next round's plan.

## Next Steps (Do Not Start Yet)

- **Configurable key bindings** — deferred; hard-coded defaults first.

## Technical Notes / Blockers

- **Project location:** `C:\Users\danmo\MyMediaPlayer` (repo root holds
  `TODO.md` and `CLAUDE.md`).
- **Owner's setup:** Windows 11 Pro, Dell XPS 8930, GTX 1660 Ti. Mouse side
  buttons are disabled — never bind anything to them.
- **libmpv dependency:** python-mpv needs `libmpv-2.dll` (from an mpv
  "dev" build for Windows) placed next to the script or on PATH. Installed
  from shinchiro/mpv-winbuild-cmake release 20261021
  (`mpv-dev-x86_64-20261021-git-e471496c56.7z`); git-ignored.
- **Python:** this PC runs Python 3.14 with PySide6 6.12.0, python-mpv 1.0.8.
- **Display:** 150%+ scaling, 1280x720 logical. The window sizes itself to
  80% of the available screen so the bar is never off-screen.
- **Embedding risk to check first:** when libmpv renders into a native child
  window (`wid`), Windows may deliver mouse clicks to that child window instead
  of the Qt widget, so click/middle-click/double-click on the video may never
  reach the app. `input-cursor=no` is intended to prevent mpv from handling
  them, but confirm early. If clicks still don't arrive, fall back to a
  transparent Qt overlay widget above the video that captures mouse input
  only (it must draw nothing visible).
  **Checked 2026-10-27: not needed.** Clicks reach the Qt widget as-is.
- **Design decision (RESOLVED):** the bar never overlays the video. In
  fullscreen this means the video shrinks slightly when the bar is shown.
  That trade-off was chosen deliberately.
- **mpv quirks found in Round 2:** external subtitle tracks get a fake
  `title` equal to the filename suffix (`de.srt`, `srt`), so `track_label`
  ignores titles on external tracks. mpv events arrive on its own thread;
  `MpvEvents` (Qt signals) hands them to the GUI thread.
- **Testing notes:** Qt `grabWindow` and plain screen grabs return black (or
  whatever window is in front) for the mpv surface; use mpv's
  `screenshot-to-file <path> window` to see what it actually draws. Keyboard
  tests use SendInput, so typing on the PC during a run causes false
  failures. The Round 2 test harness lived in a session scratch folder and is
  not in the repo.
- **Design decision (RESOLVED 2026-10-27):** the bar is visible when the app
  first opens. Owner confirmed this is what he wants. After launch, only the
  user changes its visibility.
- **2026-12-03:** the ⋯ menu now has a Speed submenu (0.5×–2×, current one
  ticked) and a Fullscreen / Exit fullscreen item. Released in 1.0.2.
- **2026-12-12:** "Go to time" added: `G`, ⋯ → "Go to time…", or a click on
  the time in the bar opens a small box (12:34, 1:23:45, 1h2m3s, or plain
  digits read from the right: 1234 = 12:34). Times past the end are refused.
  Tested from source (simulated Qt input) and in the packaged exe. Released
  in 1.0.3 (2026-12-12; downloaded ZIP matches the signed catalog).
- **2026-12-12:** "Check for updates" now reports in a message window (owner:
  nothing seemed to happen, then the menu said an update was waiting). Cause:
  corner text is invisible with no file open and brief otherwise. The window
  shows checking, the new version with download %, then "installed when you
  close, there the next time you open". Automatic checks stay silent. Tested
  from source with a fake updater, and as a packaged 1.0.2 test build that
  really downloaded 1.0.3 and swapped on close. Released in 1.0.4.
