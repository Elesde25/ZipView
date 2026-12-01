# Changelog

## 1.3.2 — interface refinements and the new icon

### Changed
- **One start/stop control.** *Prepare & start* becomes *Stop* while a preview is starting or running (and *Stopping…* while it shuts down).
  The separate yellow Stop buttons are gone. The bottom row now has Import and Start/Stop only.
- **The square pink button was "Show in Files", not Stop.** Its ▣ icon looked like a stop symbol, so pressing it appeared to open the file manager
  after a stop. It is removed from the bottom row; *Show in Files* remains in the sidebar. Stopping never touches the Files app (tested).
- **Website root dropdown.** It is now a real dropdown (the native popup is unreliable inside WebKitGTK). With one website it says
  *Only website found* instead of looking like a broken control; with several it lists them, remembers the choice, and is locked while that
  project is running ("Stop to change"). Keyboard: arrows, Home/End, Enter, Escape.
- **Toggles instead of checkboxes**, in the Untitled UI proportions: 44×24 pill, 20 px white knob, brand purple when on, focus ring, keyboard and label clicks.
- **Every button glows purple** (the cyan, pink and amber glows are gone). The active project card uses the same glow.
- The idle status reads **Ready** (was "Ready when you are").
- **New application icon** (box with zipper, browser card with globe, orbit sweep) in every hicolor size plus SVG. The window now announces the
  application id `zipview`, so GNOME/Wayland can match it to `zipview.desktop` and show the icon in the dock and Alt-Tab.

### Fixed
- **Terminal showed "Running" after a preview stopped.** A stopped session now ends with a visible `── Stopped ──` line (also written to
  `preview.log`), and the terminal header shows a *Running / Stopped* state pill. A session restored from disk after the app was closed is marked
  stopped too (previews never outlive the app). On a failed start the error is shown first, then `── Stopped ──`.
- **Phase lines were rendered 226 px tall and centred**, pushing real output out of view. The log line class `stage` collided with the page's own
  `.stage` layout class (present since 1.3.1). Renamed; a regression test renders every kind of line and asserts it is one line tall.
- *Remove* and the website root are unavailable for the project whose preview is running, instead of failing after the click.

## 1.3.1 — bug-fix and stability release

A maintenance release. The visual design, animations, project library and features of 1.3.0 are unchanged.
Upgrading from 1.3.0 keeps your imported projects and library (see *Upgrading*).

### Fixed

**Startup failed on systems that have GTK 4 installed next to GTK 3** (confirmed on Ubuntu 26.10 with WebKitGTK 4.1)
- Cause: `zipview_glass.py` pinned `Gtk` to 3.0 but never pinned `Gdk`. `from gi.repository import Gdk, …` therefore
  loaded the newest Gdk (4.0), and GTK 3 then failed with
  `Requiring namespace 'Gdk' version '3.0', but '4.0' is already loaded`.
- Fix: `Gtk 3.0` and `Gdk 3.0` are both required before any `gi.repository` import. WebKitGTK 4.1 is preferred, 4.0 is the fallback.
- The old code wrapped the *import itself* in `except (ValueError, ImportError)` and reported every failure as
  "WebKitGTK is not installed". Only the version requirements are checked now; any other failure is shown as itself,
  with its exception type, message and traceback.
- The startup error dialog blocked forever when nobody dismissed it, which looked like a freeze. Errors are also printed to
  stderr and saved to `~/.local/share/zipview/startup-error.log`; the dialog uses plain text (`zenity --no-markup`) so
  messages containing `<` or `&` display correctly.
- The launcher still uses `/usr/bin/python3` and now also clears `PYTHONHOME`, `PYTHONPATH` and `VIRTUAL_ENV`, so Homebrew
  and virtualenv interpreters (which have no system PyGObject) cannot interfere.
- Package dependencies: removed unused `python3-cairo`; kept `python3-gi`, `gir1.2-gtk-3.0`,
  `gir1.2-webkit2-4.1 | gir1.2-webkit2-4.0`, `zenity`, `xdg-utils`, `postgresql`.

**Terminal panel**
- Removed the "Zipview 1.3 — glass window…" banner and the startup instructions. The terminal is empty until a preview produces output.
- Output is now kept per project. Selecting a project shows that project's own output; starting a preview clears the terminal.
  The previous session's output is restored from disk for projects that haven't run yet in this launch.
- Events carry a preview-session identity. A late or duplicate event from an earlier preview process (for example the second
  `stopped` event that used to arrive after a restart) can no longer end the new session or write into its terminal.
- The page receives only the new lines (not the whole log on every update), with a bounded history of 5,000 lines.
  Output streams as it is produced; stdout and stderr share one pipe so their order is preserved.
  Child processes run unbuffered and without colour codes; stray ANSI sequences and `\r` progress redraws are cleaned.
- Auto-scroll follows the newest line. Scrolling up pauses it (a "Jump to latest" button appears in the terminal header);
  returning to the bottom resumes it. Mouse wheel, trackpad, scrollbar and keyboard (PageUp/Down, Home/End, arrows) all work.
- The terminal is a fixed-size flex child that scrolls internally, so output can no longer grow the window.
  Messages ("Confirm trust…", "Imported…") are shown as toasts, never over the terminal.
- Exit codes are logged (`[zipview] npm exited with code 1`), and failures show the real build output followed by the error.
- Project names and process output are rendered with `textContent`. In 1.3.0 project names were inserted with `innerHTML`,
  so a ZIP named like `<img onerror=…>.zip` could run script in the interface. A Content-Security-Policy was added as well.

**Drag and drop**
- Drag ZIP archives from Files (or any file manager) onto the window. Several archives at once are supported.
- Visible feedback while dragging: "Drop to import N ZIP archives" or "Only .zip archives can be imported".
- Dropped files take the same validated pipeline as the file chooser: path/size/ratio checks, safe extraction, one archive at a time.
- `file://` URIs are decoded correctly (spaces, Unicode, percent-encoding, `file://localhost/`, byte-exact Latin-1 names).
  Folders, non-ZIP files, missing files and remote URLs are refused with a reason.
- WebKit is prevented from navigating to the dropped file (native GTK drag destination plus DOM handlers plus a navigation policy).
- Imported projects are **never started automatically**; the trust box must be ticked for each project.
- Related: the file chooser no longer blocks the interface while it is open, and "Open With" accepts several ZIP files (`%F`).

### Also changed
- Closing the window hides it immediately and stops the preview in the background (it used to freeze while shutting down).
- Ctrl+C / SIGTERM from a terminal stop previews cleanly. A crashed web view is reloaded instead of leaving a blank window.
- The starfield animation is capped at 20 fps and paused when the window is hidden or reduced motion is requested.
- The website-source ZIP no longer embeds the installers (it was growing past Zipview's own 100 MB import limit).

### Upgrading
`apt install ./zipview_1.3.1_amd64.deb` upgrades 1.3.0 in place. The package installs only under `/opt/zipview` and
`/usr`. Your library lives in `~/.local/share/zipview` (`library.sqlite3` and `projects/`), which the package never touches,
and the library format is unchanged. Zipview has no separate settings file. Close any running Zipview window before upgrading.

### Known limitations
- Drag-and-drop was verified over X11 (XDND) under Xvfb. It has not been exercised on a real Wayland session or with
  Nautilus/Dolphin as the drag source; those use the same `text/uri-list` mechanism.
- If the window renders blank on your GPU/driver, try `WEBKIT_DISABLE_DMABUF_RENDERER=1 zipview` (a WebKitGTK workaround, not enabled by default).

## 1.3.0
Opaque GTK window with a WebKitGTK glass interface; fixed the transparent-window freeze of 1.2.0.
