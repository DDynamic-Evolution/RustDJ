# Changelog

## 0.24.15

- Let the controller jogwheel and the on-screen platter fine-tune beat phase while keeping Sync active.

## 0.24.14

- Keep synchronized decks aligned with continuous beat-phase correction and show the lock state on the Sync button.

## 0.24.13

- Show total duration, remaining time, musical key and Camelot code on every deck.

## 0.24.12

- Added Talkover depth and a live attenuation meter to the live bar, with selectable mic-on and voice triggers.

## 0.24.11

- Added switchable Auto Gain with cached track loudness analysis, true-peak headroom, and independent manual trim.

## 0.24.10

- Reduced the central mixer height with compact channel headers and inline EQ and gain readouts.

## 0.24.9

- Removed the numeric master and headphone readouts from the mixer.
- Doubled the height of channel faders and meters and the diameter of EQ and gain knobs.

## 0.24.8

- Mark tracks played in the current session and filter the current folder with Unicode search.
- Add an independent microphone monitoring level for headphones.
- Confirm track drops onto playing decks before loading.
- Frame hotcue and loop banks and show rotating records on the decks.

## 0.24.7

- Added a Hercules DJControl Glow MIDI preset for two decks, including relative jog and tempo encoders, browser controls, loops and hotcues.

## 0.24.6

- Added a persistent live bar for stream state, reconnect countdown, recording time and microphone controls, including in Library view.
- Added a wider microphone meter and a clip indicator for input overload.
- Adopted Aurora's Inter typography and fixed-width readouts for live status and mixer values.

## 0.24.5

- Added a separate local speaker level that leaves streaming, recording and headphones unaffected.
- AutoDJ preloads the next track while the current one plays.
- The main window shows stream errors, reconnect timing and whether local recording continues.
- Applied Aurora Viewer styling to the header, mixer and library, and resized the embedded header logo to avoid startup failures on texture-limited renderers.

## 0.24.4

- AutoDJ loads and plays its queue on a selectable deck with the normal waveform, transport and mixer controls.

## 0.24.3

- Added Shift-click range selection and group drag-and-drop to the music browser, collection, regular playlist and AutoDJ playlist.

## 0.24.2

- AutoDJ opens the first entry on Start and advances through the list independently of the interface. Stop cancels the current track and any pending load.

## 0.24.1

- Added a saved AutoDJ playlist with automatic playback in order through the master mix, plus start, stop and skip controls.
- Added a confirmation dialog for clearing indexed tracks and cached analyses from the music collection while keeping music files and saved performance data.

## 0.24.0

- Added live collection search across known paths and embedded audio tags.
- Added a right-click command to add folders and scan tags, BPM and key recursively in the background.
- Existing analyses appear in the collection and receive missing tag data in the background.

## 0.23.9

- Moved the hotcue and beat-loop banks next to the filter and effects on each deck.
- Reduced mixer height to leave more room for the music browser in both deck layouts.

## 0.23.8

This entry covers the changes on `main` since the [0.23.1 tag](https://github.com/DDynamic-Evolution/RustDJ/releases/tag/v0.23.1).

### Platform and interface

- Added Linux support with X11 and Wayland, a desktop launcher and a Debian package build script. Linux stores preferences and library data under XDG directories and can reuse the earlier library location.
- Added saved two- and four-deck layouts. The waveform lanes, mixer channels and track-loading buttons follow the selected layout.
- Made the main console more compact and added a **Library** view that expands the track list during playback.

### Mixing and track preparation

- Added two configurable external audio inputs and a separate microphone channel. The mixer includes a mic toggle, level control and meter.
- Added **Talkover**, four file-backed **Jingles** pads with MIDI Learn, and a stereo master limiter with a −1 dBFS sample-peak ceiling and gain-reduction readout.
- Improved tempo and beat alignment with separate bass, midrange and treble analysis. Older analysis entries refresh when tracks are loaded or analyzed.
- Added a **Beatgrid editor** that saves the tempo and first beat per file. Users can restore the detected grid from the editor. Grids use a fixed tempo per track.
- Added persistent **Set history** with local-time display and CSV export.

### Streaming and recording

- Added direct start and stop controls for SHOUTcast and MP3 recording, with independent status and elapsed-time displays.
- Added named stream profiles and per-profile password storage through the Linux system keyring or Windows DPAPI. The previous stream configuration becomes the **Default** profile.
- Added optional reconnect for dropped live streams. The application reports retry status and keeps local recording independent.

## 0.23.1

- Smoothed jogwheel motion during playback and paused cueing.
- Improved scrolling waveform rendering and synchronization with playback.

## 0.23.0

- Added a native four-deck Pioneer DDJ-SX profile with mixer, transport, hotcue, loop and effects mappings.

## 0.22.0

- Added RustDJ branding, a window icon and embedded Windows executable resources.

## 0.21.0

- Added model-specific Pioneer, Roland and Numark MIDI controller profiles.

## 0.20.0

- Added certificate-verified TLS for SHOUTcast source connections and metadata updates. Legacy unencrypted transport requires explicit selection.

## 0.19.0

- Switched the interface and README to English.
