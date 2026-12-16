# Juxtopposed VLC Rebuild

[Juxtopposed's open-source VLC redesign]

Video: https://www.youtube.com/watch?v=ERFeOgqk324

Design File: https://www.figma.com/design/5UEUReDQz2dQjwoQDHY5z9/VLC-Redesign--Community-

implemented in VLC 4's real Qt/QML interface, as patches on top of upstream VLC.

The redesign itself is QML (Qt Quick) with some C++, in VLC's Qt interface
(`modules/gui/qt`). It lives in `patches/`, which GitHub does not count as code,
so the language bar only shows the helper scripts.

## Layout

- `patches/` – the redesign, as `git format-patch` output against `VLC_BASE` (see `scripts/env.sh`)
- `scripts/setup.sh` – clone VLC into `vlc/` and apply the patches
- `scripts/build.sh` – build `dist/vlc/vlc.exe` in VideoLAN's Windows CI Docker image, using their prebuilt contribs
- `scripts/make-icons.sh` – rebuild VLC's icon font (`VLCIcons.ttf`) from the Figma icons (`scripts/icons/mapping.json`); the two-tone menu icons are separate SVGs in `vlc/modules/gui/qt/pixmaps/menu/juxt_*.svg`
- `scripts/run.ps1` – run the build in portable mode (never touches an installed VLC's settings) and screenshot it
- `scripts/capture-window.ps1` – screenshot the running VLC window (used by `run.ps1 -Shot`)
- `scripts/save.sh` – commit the work in `vlc/` and regenerate `patches/` from it
- `scripts/env.sh` – shared settings for the scripts, including `VLC_BASE` (the upstream VLC commit the patches apply to)
- `design/figma-assets/` – SVGs exported from the Figma file

## Workflow

```sh
scripts/setup.sh            # once
scripts/build.sh            # incremental after the first (~minutes) build; starts Docker Desktop if needed
powershell -File scripts/run.ps1 -Media dist/media/test-clip.mp4 -Shot shot.png
# extra VLC arguments: -Extra --no-audio,--start-time=30
```

Requires Docker (the build runs in VideoLAN's image) and Windows to run the
result. `vlc/` is a local clone of upstream VLC; the redesign is shared only
through `patches/`, so they must stay in sync with the commits in `vlc/`.
After editing files in `vlc/`:

```sh
scripts/save.sh "qt: describe the change"   # or --amend to fold into the last vlc/ commit
```

It commits in `vlc/` and regenerates every file in `patches/`; then commit this
repo as usual (the patches are left unstaged so everything goes into one
commit).

If you commit `vlc/` from VS Code instead, the order matters:

1. commit in `vlc/`
2. run `scripts/save.sh` with no arguments, which writes the new patch file into `patches/`
3. only then commit this repo, so the commit includes that patch

## Status

Done: dark theme tokens, Inter font, icon font, player title bar, single-row
control bar (pill play button, inline seek bar, gradient volume), rounded
video stage, library title bar, fullscreen
window button, audio tracks button, music player view (rounded cover,
"title - artist" caption, skip buttons in the control bar), floating mini
player card in the library (video or cover, seek line, folder and artist),
player side panel (icon rail and play queue on the left of the video),
tracks popup as a floating menu card, player icons (stop, skip forward,
repeat, shuffle, mute, record, snapshot, info, chevrons, bookmark), library
page headers (back/forward, breadcrumb, item count, sort, view, inline search),
grid cards (rounder covers, 16px titles; video cards with a dimmed title and an
orange progress line inside the thumbnail once started), library side bar as
an inset rounded card on a single dark background, settings window rebuilt in
QML (13 categories, plain-language rows over VLC's options, info icons, search,
advanced options per category, an accent color picker (the design's nine
colors) that recolors the interface at once, an Extensions page listing the installed extensions with
an Open button each; the classic dialog stays reachable),
in-player quick settings sidebar (Playback, Video, Audio and Subtitles tabs
with live speed, delay, track, zoom, crop and deinterlacing controls),
keyboard shortcuts dialog (grouped hotkeys and global hotkeys, search by
field, press-a-key editing that frees conflicting keys, Save/Cancel; opened
from Settings > Controls or Tools > Keyboard Shortcuts, applies after restart),
menu styling (main, player and library menus as a rounded dark card with 48px
rows, muted text, dim separators and chevrons), player right-click menu laid
out as in the design (playback entries with their current hotkeys, Hide UI,
Playback/Video/Audio/Subtitle, More Settings, Playlist, Open Media, Quit VLC)
with the two-tone orange menu icons, library item menu in the design's order
and wording with its icons (Play, Mark as Watched, Favorites, Stream, Convert,
Add to Queue, Add to Playlist, Show in File Explorer, Properties & Metadata),
library playlist menu (Play, Shuffle, Add to Queue) and orange icons on the
playlist item, Browse and play queue menus, equalizer card in the quick
settings Audio tab (on/off, presets, preamp and ten bands as dB fields over
sliders, applied live and saved), library browsing inside the player side
panel: Home (short sections), Video (folders, then their videos), Music (Songs,
Albums, Artists, Genres, then their tracks), Playlists and Browse (Add Network
Stream, folders, drives, devices and network shares), with back and forward
buttons, a button that opens the same list in the main window, a "..." menu
(Play, Shuffle or Add to Queue the whole list), breadcrumb, item count, sort menu (VLC's fields per list, an orange dot when not
A to Z), search and an Add row (add a folder to the library, or Create playlist);
picking a video or song plays it. First run onboarding in place of VLC's
wizard: welcome with a media folder for the library, theme and accent color,
and the basic keyboard shortcuts as keycaps (read from VLC's actual hotkeys).
Open Network Stream dialog in place of the Open Media network tab: several
links at once, played from the queue, and kept as a library playlist when
given a name. New Playlist dialog (name, files picked or dropped into the box),
opened by the side panel's Create playlist; the design's playlist thumbnail is
left out, as VLC's media library cannot set one. Add Subtitles dialog in place
of the plain file picker, from the computer: to this file (the subtitle files
of a folder, ticked and added to what is playing) or to this folder or the
play queue (each video paired with a subtitle by episode, changeable, and
remembered so it is added whenever that video plays); From OpenSubtitles
opens VLC's VLSub extension. Light theme from the design's light player:
the same palette with light grey surfaces, and the player follows the theme
even while a video plays. The native menus and their icons follow it too.

Fixes to VLC itself: choice lists (such as the audio stereo mode) keep their
labels when the audio output restarts, instead of showing raw values like "1";
creating an empty playlist no longer trips an assertion.

Not yet: the side panel's list/grid switch, VLC's plugins in the advanced
settings (they are still in the old add-ons dialog; an interface language
setting is not possible since VLC 4 always follows the Windows display
language),
subtitle presets and timeline, menu entries VLC has no action for
(Favorite and Export Playlist for playlists, Go to Source, Add/Edit Subtitle
and Audio Tracks, Resync), the OpenSubtitles search inside the Add Subtitles dialog
(it needs an API key and an account; VLSub does the search), library icons.
