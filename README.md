# Schmits Android Audio File Player

**Version 0.13.10 · Android 13 or later**  
**Created by Timothy W Schmits with Codex**

Schmits Android Audio File Player, shown as **Schmits Audio** under the app icon, is a local music player inspired by classic Winamp. It is designed for listeners who organize music in folders, build playlists by hand, or browse a collection by artist and album. It includes gapless playback, direct Replay Gain controls, limited playlist repeats, and tools for saving long playlists in smaller groups.

The player supports **MP3, FLAC, WAV, M4A, AAC, Opus, OGG, OGA, and standard MIDI (.mid and .midi)**. Playback depends on the codec used in each file and the device’s decoding support. Add MIDI files with **+Files** or **+Folders** and play them alongside your other tracks.

## Screenshots

<img src="playlist-view.jpg" alt="Main playlist with Track Replay Gain selected" width="300">
<img src="cover-art-view.jpg" alt="Cover Art view during playback" width="300">

## Getting started

- **Grant access to Music.** When Android opens the folder picker, select the **Music** folder in internal storage and tap **Use this folder**. The app uses that folder and its subfolders to browse music and work with playlists.
- **Add music.** Tap **+Files** to add individual audio files, or tap **+Folders** to add the audio files in a folder and its subfolders.
- **Start playing.** Tap a track in the main playlist to start from that track. Use **Play** to start or resume playback and **Pause** to pause it.
- **Find your place.** The scrolling line below the title shows the current song, album, and artist. The seek bar lets you move within the track, and the time displays show elapsed time and track length.

## Playback controls

| Control | What it does |
| --- | --- |
| **Shuffle** | Starts with the track you select, then plays the other playlist entries in random order. Each additional repeat pass is shuffled separately. |
| **Previous Track** | While playing, a quick tap restarts the current track. While paused, a quick tap moves to the beginning of the previous track and stays paused. A long press starts the previous track playing from the beginning. At track 1, the control stays on track 1. |
| **Play / Pause** | Starts, resumes, or pauses playback. Long-press this button to stop playback. |
| **Next Track** | Advances to the next track in the playback queue. |
| **Repeat** | Enables additional passes through the playlist. Enter **00–99** in the **Repeats** box. For example, **02** allows two additional passes after the current one. The count decreases as each additional pass begins. |

With Shuffle off, playback follows the order shown in the main playlist. If you start partway down the list, the first pass begins with the selected track. Additional repeat passes cover the full playlist. When the app restores a saved playback position, it opens paused.

## Adding music by file, folder, artist, or album

Long-press the bottom-left button to cycle through **+Files → +Artist → +Album → +Files**. A quick tap opens the mode shown on the button.

- **+Files** opens the Music browser for selecting individual audio files.
- **+Folders** adds supported audio files from the selected folder and its subfolders. You can stop a long folder scan and keep the tracks already read.
- **+Artist** lists artists from file tags in alphabetical order. Select an artist to see their albums. Tracks with a recognized artist and a missing album or track number appear under **(unknown album)**.
- **+Album** lists entries as **Album - Artist**, for example **Thriller - Michael Jackson**. Albums with the same title can appear separately by artist. A compilation can also appear under multiple artists because the list uses the artist tags on individual tracks.

The first visit to **+Artist** or **+Album** scans the Music folder and its subfolders. Both views share the saved results, including after you close and reopen the app. Tap **Refresh** after adding, moving, retagging, or removing music. If you cancel a refresh, the previous saved list is kept.

After selecting an album in either view, choose **Add to end of playlist** to append its tracks or **Replace playlist with album** to make it the entire main playlist.

## Editing and sorting the main playlist

Each row shows its playlist position, song title, and duration. A marker identifies the current track.

- **Swipe right** on a track to remove it from the playlist. Tap **Undo** in the notice that appears to put it back.
- **Press and hold the track number, then drag** to reorder a track.
- **Press and hold a track** to open its menu. **Song information** shows its album, artist, duration, and file path. **Back** closes the menu.
- **Move up**, **Move down**, and **Move to position…** let you reorder a track from its menu.
- **Remove multiple tracks** accepts space-separated row numbers such as `03 09 11 13`. Choose whether to remove those rows or keep only those rows. Leading zeros are optional.
- **Remove all tracks above/below** removes the rows on the chosen side of an entered row number. The entered row is kept.
- **Remove all tracks** clears the main playlist after confirmation. These editing commands affect playlist entries. The audio files stay on your device.

Tap **Sort** to choose **AlphaSort1** (word-based library sorting), **AlphaSort2** (character-based sorting that sorts an apostrophe after a space and before the letter **a**), **Filename**, **Length**, **Reverse**, or **Randomize**. The alphabetic options account for leading articles such as **A**, **An**, and **The**. **Randomize** reorganizes the displayed playlist, while **Shuffle** controls the playback order.

## Loading, saving, and deleting playlist files

### Load and append

- Tap **Load** to open an `.m3u` or `.m3u8` playlist and replace the main playlist.
- Long-press **Load** to switch to **+Load**. Tap **+Load** to append the contents of a saved playlist. Long-press again to return to **Load**.
- Both modes start in the folder where you last successfully loaded a playlist. If that folder is unavailable, the browser tries its parent and then the Music folder. The app reports how many entries it skipped because the files were missing or outside the accessible folder.

### Save a full playlist or split it into smaller playlists

- **Full** saves the main playlist as one `.m3u8` file.
- **Splits** saves consecutive groups of whole tracks as numbered `.m3u8` files. Choose **30**, **45**, or **60** minutes, or enter a custom duration. Every track needs a known duration.
  - **Under** starts a new group before the next track would exceed the target. A track longer than the target gets its own playlist.
  - **Over** ends a group once it reaches or exceeds the target. The final group may be shorter.
- The folder picker starts in the folder you most recently added music from, when available. After you tap **Save here**, the app opens the filename or split-prefix field with the cursor at the end and requests the keyboard.
- Saved playlists use paths relative to the save folder. Split files use a numbered suffix, such as `Beatles-splits30m-01.m3u8` and `Beatles-splits30m-02.m3u8`.

### Delete playlist files from a folder

Long-press **Save** to switch to **Del**, then tap **Del** to choose a folder. The app shows the folder and the number of playlist files it found before asking you to confirm. Confirming permanently deletes the `.m3u` and `.m3u8` files found in that folder and its subfolders. Audio files stay on the device. Long-press **Del** to return to **Save**.

## Replay Gain, artwork, and tags

- **Replay Gain Off** plays audio without track or album loudness normalization.
- **Track** uses track-level gain metadata to reduce perceived loudness differences between individual songs.
- **Album** uses album-level gain metadata so the tracks within an album retain their relative loudness.
- Replay Gain applies during playback and leaves your audio files intact. The selected **Off**, **Track**, or **Album** button has a thick outline.
- **Cover Art** shows embedded images for the current track. When more than one image is available, swipe left or right to browse them.
- **Tags** shows the current track’s available metadata in a scrollable view. Tap the outlined **Cover Art** or **Tags** button again to return to the main playlist.

## Lyrics and karaoke-style playback

1. Press and hold **Tags** until the button changes to **Lyrics**.
2. Play a song, then tap **Lyrics** to show its lyrics in the playlist area. With timed lyrics, the app highlights the current line and scrolls in time with the song. If you seek to another point, the highlight follows the new playback position.
3. Tap **Lyrics** again to return to the playlist. Press and hold **Lyrics** to switch the button back to **Tags**.

- **Separate lyrics file.** Put the `.lrc` file in the same folder as the song and give both files the same base name. For example, `My Song.mp3` matches `My Song.lrc`.
- **Embedded lyrics.** The app can read supported lyric tags stored inside the audio file, including MP3 ID3 lyrics. Timed lyrics can follow playback karaoke-style. Plain lyrics appear as scrollable text.

Karaoke-style display follows the words while the original audio plays, including any vocals in the recording.

## Appearance and playlist scrolling

Open the **three-dot menu** in the upper-right corner for light and dark modes, **Text color…**, and **Random color**. When Random color is enabled, the app chooses a new readable text color when you press **Play** to start or resume playback, or when you tap a track to start playback while nothing is playing.

Under **Playlist scroll options**, choose how the main list follows playback.

- **Middle scroll** is the default. Tracks 1–3 play with track 1 at the top. As playback continues, the active track generally appears in the third visible row. The final rows stay in place through the end of the playlist.
- **Current track at top** moves the active track to the first visible row when there is enough room to scroll. Near the end, the last group stays visible.
- **Bottom to top** holds the group visible when you select a track. As playback moves beyond that group, the list advances to the next group of tracks.

**Restore Defaults** restores the default text color for the active theme, turns off Random color, Shuffle, and Repeat, and selects Middle scroll. It keeps the value in the Repeats box and returns the main screen to the playlist with the standard **+Files**, **+Folders**, **Sort**, **Load**, and **Save** buttons.

The same menu offers **Stop playback**, **Clear playlist**, and **About Schmits Audio**. About shows the full app name and version. **Exit** closes the menu and returns to the player.

## Installation and contact

- **Android requirement.** Android 13 or later.
- **Updating from 0.13.9.** Install the 0.13.10 APK over the existing installation.
- **Developer.** Timothy W Schmits
- **Contact.** `timothy.w.schmits@protonmail.com`

Schmits Android Audio File Player is free to use. Optional PayPal donations are accepted at the contact email address.
