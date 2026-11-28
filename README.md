# Media Browser for LUNA

Find a sound, hear it against your session, and drag it into the arrangement. Media Browser puts your own folders of loops, one-shots and MIDI clips beside the LUNA timeline or mixer.

## Install

1. Open **Releases** on this repository and download the `.lunaaddon` file under **Assets**.
2. Double-click the file to install it. In LUNA, open **Add Ons → Browsers → MEDIA BROWSER**.
3. Choose **ADD FOLDER**, select a sample folder and grant LUNA read access. Select a file to audition it while the rest of the folder is indexed.

## Browse and audition

- **Find sounds across folders.** Select a folder to include its subfolders. Combine the Loops, One-shots and MIDI filters, star files or folders, and show filtered file counts in the tree. If a search comes up empty, **Search entire library** carries the same query and filters across all saved folders.
- **Audition audio in time.** Turn on **Auto** to audition as you browse. **Sync** follows session tempo while preserving pitch. Inspect the bar grid, adjust source BPM, zoom with the mouse wheel, or snap a selection to the grid. One-shots start with looping off. Enable **Loop** to repeat a hit or a selected range.
- **Hear MIDI through your instrument.** Select an instrument track in LUNA to audition through its plug-in. A local audition tone is available when no instrument is selected. The note display shows pitch and timing. The −12, 0 and +12 buttons change the preview octave. Clips enter the arrangement at their original pitch.
- **Place a whole file or just a phrase.** Drag a file to the timeline, or press Enter to insert at the playhead. LUNA uses a compatible selected track or creates one. For an excerpt, select a range in the preview, press its drag handle and drag when the arrow turns amber. Click the waveform to clear the selection. Multiple audio files can be imported end-to-end or on separate tracks.

## Screenshots

The release panel is shown in macOS WebKit with a demonstration library.

![An audio loop with a bar grid, a selected waveform range and its drag handle](screenshots/audio-selection.png)

![MIDI audition with pitched notes and the three preview octave controls](screenshots/midi-preview.png)

## Keyboard controls

| In the file list | Action |
| --- | --- |
| ↑ / ↓ | Select the previous or next file. With Auto on, audition the selection. |
| → | Play or retrigger the selected file. |
| ← | Stop the preview. When stopped, return focus to the browsing folder. |
| Enter | Place the selected file at the project playhead. |
| Space | Control the project transport. In the search field, type a space. |

## Keep a library up to date

A quick rescan runs when the panel opens or a LUNA session opens with it. It picks up additions, removals and renames, and reuses analysis for unchanged files. Scans run while you browse and can be cancelled and resumed. Scan errors remain available from **RESCAN** after the notice closes.

Media Browser uses filenames, tempo patterns among neighboring files and audio analysis to distinguish loops from one-shots. To correct a result, select one or more audio files, right-click, and choose **Set as loop** or **Set as one-shot**. The change applies immediately. Quick rescan preserves it. **Full rescan** restores automatic types for successfully checked files in its scope.

Disconnected folders stay visible as **(not found)**. Use **Locate** to reconnect a moved library. Media Browser verifies the saved relative file paths before accepting the new location. **Remove folder** forgets a library and reclaims its cache space. Your source files stay on disk, and analysis shared with another saved folder remains available.

## Technical specifications

| | Version 1.0.0 |
| --- | --- |
| Host | Universal Audio LUNA 3.1.2 or later. Tested on macOS with LUNA 3.1.2 build 4699. |
| Integration | LUNA Builder SDK 3.1.2, Workflow category, docked browser panel |
| Indexed formats | WAV, AIFF, AIFC and Standard MIDI Files (.mid and .midi) |
| Library storage | Saved folder records in LUNA preferences, with a local per-folder IndexedDB cache for catalog and analysis |
| Result pages | Up to 1,000 files per page. Filters cover the full result set. |
| Local audition level | Mute through +6 dB. Option-click the slider to return to 0 dB. Instrument-track MIDI audition uses the track level. |
| Range export | Audio selections become 24-bit WAV files at the decoded sample rate. MIDI selections retain note pitches, channels and tempo events. Prepared ranges create media in the session package. |

In a warm-cache benchmark of 97,773 media files on an SSD, startup through completion of a quick rescan took a median of 3.45 seconds across three runs of version 1.0.0. The benchmark used saved analysis and live LUNA directory listings. A first scan also needs to analyze new material.
