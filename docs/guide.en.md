[← Product overview](../README.en.md)　 · 　[简体中文](guide.zh-CN.md)　 · 　[Changelog](../CHANGELOG.md)　 · 　[Feedback](https://github.com/dvviii857-pixel/retro-player-beta/issues/new?template=feedback.yml)

# Your first session with Retro Player

## 1　Extract the full archive

On Windows 10 or 11 x64, [download RetroPlayer-beta-20261231.1-x64.zip](https://github.com/dvviii857-pixel/retro-player-beta/releases/download/beta-20261231.1/RetroPlayer-beta-20261231.1-x64.zip), right-click it and choose **Extract All**. Open the `RetroPlayer-Beta` folder and run **RetroBeta.exe**. Keep the DLLs, configuration and `sound` folder together. The player requires .NET Framework 4.8 and a Direct3D 11 GPU.

On a release page, choose the asset ending in **x64.zip**. GitHub's **Source code** archives contain a snapshot of the repository. They do not include the player.

<details>
<summary>Optional · Verify the download in PowerShell</summary>

Open PowerShell in your downloads folder. Run the command below and compare the result with [SHA256.txt](https://github.com/dvviii857-pixel/retro-player-beta/releases/download/beta-20261231.1/SHA256.txt) from the same release. If they differ, download a fresh copy before running the app.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\RetroPlayer-beta-20261231.1-x64.zip'
```

</details>

## 2　Choose your music

Select **English** at the top of the first screen. Try the buttons before playing anything. Later, open **Music source** at the top of Home to switch languages, replay the tutorial or select **Try the controls**.

![Music source screen with shortcuts for music, lyrics, the controls demo, feedback and help](../assets/source-en.png)

| Source | First step | If something is missing |
| --- | --- | --- |
| Local Music | Open **Music folder**, add audio you have permission to play, then select **Local Music**. | Rescan after adding tracks. The library recognizes MP3, WAV, M4A, AAC, FLAC and WMA. Playback depends on encoding and system support. Encrypted app downloads may be unplayable. |
| NetEase Cloud Music | Sign in to the desktop app and press **Ctrl + B** to pick your liked songs or another playlist. | Recently played shows up to 300 tracks. Switch to your favorites to see saved songs. Open an incomplete playlist in NetEase and sync again. |
| QQ Music | Sign in to the desktop app and choose a playlist. | If synchronization is pending or the count looks low, sync all playlists. Syncing or selecting a track may bring QQ Music to the foreground. |
| Spotify | Open the desktop app and follow the prompts to authorize the same account. | Check the signed-in account, permissions and active playback device. Playlist access and direct playback can vary. |

Choosing an online source tries to open its desktop app. Sign in, play one track there and return to Retro Player. If only playback buttons work, try a local track to isolate the issue. The app version, media session and account permissions can affect seeking, artwork, playlists and direct playback.

## 3　Control the desktop player

Click the device before using keyboard shortcuts. Press **F1** for in-app help.

| Action | Control |
| --- | --- |
| Choose a device or companion | Press **Ctrl + E** for Home. Open **Device** or **Partner**. The monitor icon at the lower left takes you back to the desktop. |
| Find music | **Ctrl + B** opens the library or playlists. **Ctrl + F** searches tracks, albums and artists. **Esc** closes search. |
| Use the Walkman | **LIBRARY** opens the tape rack. **REW / FF** skip tracks. Use **PLAY / PAUSE** for playback. Close the rack and drag the side dial up or down for volume. |
| Use the iPod | Press **MENU** to browse. Click left or right on the wheel to skip tracks and the bottom to play or pause. In Now Playing, drag around the wheel for volume. |
| Jump to the chorus | Hover over the cassette window or iPod screen. When it enlarges, click or drag the progress bar. Seeking depends on the source. |
| Move or resize | Drag with the middle mouse button to move. Click the case to reveal the controls, then scroll nearby to zoom. When the controls fade, scrolling goes to the window underneath. |
| Show lyrics | Press **Y**. From the tray menu, choose synced lyrics and set the display position to float below the device. You can also display the title and artist. |
| Play with a companion | In the full view, drag the headphones onto a companion. Try tapping the cat's ears or belly. Preview its moves even when playback is paused. |

## 4　Give a song its own look

1. Start a song. Double-click the case and choose **Album cover** or pick a color by hand. Save the preset for this track.
2. Open **Appearance → Lighting**. Compare **Studio** and **Softbox** as you turn the device. Save the device and lighting to the track from this page.
3. Play something else, then switch back. The track preset takes priority over automatic colors. Try **Mood** for reactive effects. Transitions range from Minimal to Quick to a full animation.

## Troubleshooting and updates

**Where are the lighting options?** Choose Ultra detail, Classic mode, original colors and the default or metal finish. Mood and some materials use separate lighting.

**Dropped frames?** Turn on Adaptive rendering, switch quality to Balanced and reduce transition effects. Frame rate also depends on the GPU, display and window size.

**Missing artwork or synced lyrics?** Try a local MP3 with embedded artwork. Put a timed lyric file next to the song using matching names, such as `Song.mp3` and `Song.lrc`. SRT works too. Online artwork depends on what the desktop app provides.

**How do updates work?** Retro Player checks GitHub at startup and periodically while running. You can also check in Settings. The update check sends no songs, lyrics or settings. Close the old beta and extract the [new build](https://github.com/dvviii857-pixel/retro-player-beta/releases) into a fresh folder separate from your regular installation. Builds in the same round share settings, history and the music directory under `%LOCALAPPDATA%\RetroPlayerBeta\20261231\Data`. Back up your music before clearing this folder.

**When does testing end?** This round ends on **2027-01-31 18:55 (UTC+8)**. Reinstalling or updating within the round keeps that deadline. The app closes at expiry and leaves your local data in place.

## Send feedback

[Check existing reports](https://github.com/dvviii857-pixel/retro-player-beta/issues)　 · 　[Report a bug](https://github.com/dvviii857-pixel/retro-player-beta/issues/new?template=feedback.yml)　 · 　[Suggest a feature](https://github.com/dvviii857-pixel/retro-player-beta/issues/new?template=idea.yml)

Include the beta number, Windows version, device, music source, steps and actual result. For performance issues, add your GPU, quality setting and display refresh rate. Reports are public. Hide accounts, avatars, notifications and personal paths. Keep credentials, music, full logs and settings files private.
