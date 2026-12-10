# Changelog

## Unreleased

## Etch 1.0.7 — 10-Dec-2026
- Fixed a crash on the picture type drop-down in Manage Covers: a system pop-up menu inside the Mac web view crashed AppKit. Every drop-down in Etch is now drawn by Etch itself.
- Fixed a crash saving a large cover (about 4 MB) to many files: the save now goes to the engine six files at a time, with only the pictures each batch needs, and old covers kept for Undo stay within 48 MB.
- Saving shows progress: a bar with files done, the total and the percentage while a long save runs.
- Fixed Manage Covers on the Mac: the whole picture card was draggable, so WebKit started a drag from the picture type menu and the description box — they didn't work, and changing a cover to Back Cover could crash Etch. Only the picture is the drag handle now.
- Drags inside Etch (reordering covers, a cover onto a row) always stay with the page; only drags from Finder are taken as files to open.

## Etch 1.0.5 — 10-Dec-2026
- Fixed a crash when changing a cover (for example to Back Cover): a cover being read for a thumbnail could race the save rewriting the same file. Reads and saves of tags no longer overlap, and a picture with a missing type or description no longer crashes.
- Crash notes now carry the stack of the thread that died, so a silent abort says where it came from.

## Etch 1.0.4 — 10-Dec-2026
- Fixed saving: ⌘S (and every menu command) on the Mac never reached a cell being edited in the list, so Save said "Nothing to save". Open edits in the list and in the tag panel are now taken before any menu command runs.
- Fixed updating from Etch 1.0.1 and 1.0.2: they only accept their own signing identity, so every release now also carries a copy signed with it; they install that and move on to the Developer ID build on their next check.
- Files and folders dropped on the window open in Etch: Finder drops are now taken by the window itself, not left to the web view.
- Updates are stored in Drime (Updates/etch/) instead of R2, and served at ipconfig.co.network/updates/etch.

## Etch 1.0.3 — 10-Dec-2026
- Etch moves to your Developer ID (signed and notarised by Apple): update.sh accepts this one planned change of identity by itself and pins the new one, and a self-signed Etch can update itself to it. Users are asked for permissions one last time.
- Tests on the owner's Mac now also check the free and developer plans.
- Fixed "Out of memory" with big libraries: list thumbnails are now made two at a time (newest rows first, rows that scrolled away are skipped), at most three covers are read at once, and every decoded picture is released right after use.
- Fixed windows with a long body (About → Recommended apps) being placed below the bottom of the screen; the fit test now checks that every window sits on the screen.
- Drag and drop: pictures dropped on a row, the cover box or Manage Covers become covers; the target lights up and says what will happen while dragging; drag the panel cover onto rows to copy it; drag pictures in Manage Covers to reorder them.
- Accounts API: password sign-in and free sign-up (used when emailed codes are paused), API error messages shown as sent, codes checked while typed, the shop link from the dashboard, the Macs list shown when a plan is full, "Deactivate this Mac", the daily notice from the creator, and the owner's Mac reports to the owner dashboard ("Connected · synced N min ago").
- The light icon is now the app icon in Finder and the Dock.
- 3 new sounds, each with its own drawing.
- Permissions stay granted across updates: the signing requirement is pinned in the repo and checked on every build (also on a fresh clone or a new Mac), and the signing keys come from the dashboard vault, so a build can no longer be signed by a new identity by accident.
- Quick edits: Copy tags / Paste tags, Title/Sentence/UPPER/lower case, Swap artist and title, move "feat." to the artist, Tidy spaces — in a new Quick Edit menu, the right-click menu and the palette.
- Logs: a strip with the share of each kind and the last 80 lines as coloured ticks, a self-drawing picture on each new line, a sweep of colour, and a different sound for saves, loads, undo and errors.
- Small windows: every window and every tab is checked down to 320×260; short windows scroll as one, grids fall to one column, nothing overlaps.
- Colour: brackets (by depth) and numbers inside list text.
- 9 new sounds, each with its own drawing.
- FEATURES.md: every feature by plan (Free, Free with a daily allowance, Pro), ready for the website; a test keeps its numbers equal to what the app enforces.
- Free plan limits: 15 tag source lookups, 5 exports, 3 Check-up fixes, 3 select-all duplicates, 3 statistics copies and 3 Compare copy-alls a day, and up to 8 action groups. Counted by the engine (a reload can't reset them), back to full at local midnight; a warning when one is left, then Etch Pro opens on that feature with today's allowance as coloured meters. Pro, owner and developer Macs have no limits. Editing, saving, renaming, covers, actions, converters, filters and playlists stay unlimited for everyone.
- Check for updates: reads the feed (ipconfig.co.network, then GitHub), shows coloured release notes, downloads with a progress bar and a step-by-step log, checks the SHA-256, the signature and that the new Etch is signed by the same identity, then swaps itself and reopens. A quiet daily check can be turned off; any version can be skipped.
- Etch Pro: plans from the dashboard, sign-in by emailed code, redeem codes, subscriptions (cancel at period end) and Macs on the plan. Licences are Ed25519-signed, bound to this Mac and work offline until they expire. The owner's Mac is Pro by itself. Everything Mp3tag-class stays free; Pro adds the batch tools.
- About Etch now has tabs: Etch, The creator (photo, experience, education, skills, NewsCraft World Report), Recommended apps (live from the dashboard, each with its Pour command) and Licences.
- A Pro chip on the toolbar; Etch Pro, About the Creator and Recommended Apps in the menus; 19 new sounds, each with its own drawing; 15 new drawn icons.

- First release of Etch, a small, fast audio tag editor for Macs with Apple silicon.
- Reads and writes tags in MP3, AAC/M4A/MP4, FLAC, Ogg Vorbis, Opus, Speex, WMA, Monkey’s Audio, Musepack, WavPack, True Audio, WAV, AIFF, DSF, DSDIFF and Matroska/WebM — ID3v1, ID3v2.3/2.4, APEv2, Vorbis comments, MP4, ASF, RIFF INFO; custom fields and multiple values kept.
- Batch editing in the tag panel with “< keep >” for mixed values; editing right in the list; Extended Tags for every field.
- Converters: Tag → Filename (with folders), Filename → Tag, Filename → Filename, Text file → Tag, Tag → Tag, and Auto-numbering — each with a live preview.
- Format strings with %fields%, file information, 67 $functions, [optional parts] and 'literal text'.
- Action groups with 19 action types (format, replace, regular expressions, case, guess values, split, merge, remove fields, import text, covers in and out, adjust covers, fix text encoding, playlists, export), quick actions and previews.
- Tag sources: MusicBrainz, Discogs and Apple Music, with track pairing and cover download.
- Covers: view, add, replace, reorder, resize, square, crop, convert, export, copy; thumbnails in the list.
- Filter with HAS, IS, MATCHES, GREATER, LESS, EQUAL, MISSING, PRESENT, AND, OR, NOT.
- Exports with templates ($loop, one file per album or folder), playlists (.m3u8, generator, automatic), copy as text.
- Undo for saves and renames, remove tags by type, ID3v2.3/2.4 and ID3v1 choices, keeps file dates if asked.
- Drop folders on the window or the Dock icon, “Open With” from Finder, Mp3tag-style /fp: /fn: /add start-up arguments.
- Every action has its own sound and self-drawing picture; light and dark themes; start-up animation.
