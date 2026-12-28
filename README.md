<a href="https://github.com/ranaanas/GamerDeck/releases/latest"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/d85b8b940f28866fd529dee7c7a4e5c298863235/gamedeck-launch-wide.png" width="100%" alt="Download GameDeck for Windows and Android. Stay in the game and control PC audio from your phone."></a>

# GameDeck

**Listen on your Windows PC. Control playback from your Android phone.**

Queue a podcast before a game, pause a lecture from the lock screen, or pick up an audiobook where you left off. Your PC plays the audio through its speakers or headset. Your phone is the remote.

<p align="center">
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/windows-player.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/windows-player.png" width="71%" alt="GameDeck on Windows showing the current recording and queue"></a>
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-player.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-player.png" width="24.5%" alt="Paired Android remote with playback and volume controls"></a>
</p>

## Download v0.10.19

| App | Download | Requirements |
| --- | --- | --- |
| GameDeck Desktop | [Windows installer (.exe)](https://github.com/ranaanas/GamerDeck/releases/download/v0.10.19/GameDeck-0.10.19-x64-setup.exe) | Windows x64 with WebView2 |
| GameDeck Remote | [Android app (.apk)](https://github.com/ranaanas/GamerDeck/releases/download/v0.10.19/GameDeck-Remote-0.10.19.apk) | Android 8.0 or newer with a current System WebView |

Install the desktop app first. The Windows installer is unsigned. The Android package uses a local development signing key and installs outside Google Play. Updates are manual.

<details>
<summary>Verify your downloads with SHA-256</summary>

Open PowerShell in the folder containing the downloads and run the following command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\GameDeck-0.10.19-x64-setup.exe, .\GameDeck-Remote-0.10.19.apk
```

Compare the results with these values.

```text
e306f9b80f1f10c2eae9d8ffe704ce13f8b1906189d75039a9351f59c23e70c0  GameDeck-0.10.19-x64-setup.exe
d531875e0efd9b66fc5341089c30f6eb9cc9a3b2f93e9f38e380c1ef5f9ca2d8  GameDeck-Remote-0.10.19.apk
```

</details>

## Start listening over Wi-Fi

1. **On Windows**, select **Open PC player**. Open **Library**, choose the PC collection and add a folder of recordings. Select an episode to play.
2. **On the PC player**, select **Connect phone → Set up Android → Wi-Fi → Show code**. If prompted, choose the network your phone uses.
3. **On Android**, open GameDeck Remote, choose **Wi-Fi** and tap **Scan the code**. Point the camera at the code on your PC.
4. **On your phone**, use **Player** to pause, seek or adjust the volume. Tap **Up next** to change the order of upcoming episodes.

Keep your PC awake and GameDeck running. Local files work offline over a shared private network. To pair without a camera, choose **Connect without a camera**, compare the fingerprint on both screens and enter the PIN.

## What you can do

- **Organize a series.** Create playlists for lectures, interviews or audiobook chapters. Save favorites and revisit your listening history. Each PC profile keeps its own queue and playback position.
- **Find an episode.** Search recordings on your PC, files imported from Android and YouTube. Paste a video link, share it from Android or import a public YouTube playlist. Keep the video player visible during playback.
- **Send files to the PC.** Select **Allow uploads** for your phone on the PC. Choose files from the Android library and keep the app open until the transfer finishes. Each file can be up to 256 MiB, with 2 GiB of managed imports per profile.
- **Make speech clearer.** For local recordings, try the **Vocals** preset, adjust the five-band equalizer or enable volume normalization. Set the sleep timer to pause after a set time or at the end of the current recording.
- **Stay in the game.** Control playback from the Android notification, Windows tray, mini player or keyboard. Press **Ctrl+Alt+Space** to play or pause. Use **Ctrl+Alt+Left** or **Ctrl+Alt+Right** to skip.
- **Personalize each device.** Under **Settings → Appearance**, choose Simple or Advanced Mode and one of five themes. Both apps start in Simple Mode with Ember.

GameDeck plays recordings you add or select. It does not subscribe to podcast feeds or automatically screen the content. Please choose beneficial material you have permission to use.

## Screenshots

Select any image to see it at full size. These captures use a demo library on Windows and the Android emulator.

### Sound and appearance

<p align="center">
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/windows-audio.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/windows-audio.png" width="71%" alt="Windows sound presets, volume normalization and visualizer settings in Lagoon"></a>
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-appearance.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-appearance.png" width="23.75%" alt="Android appearance settings with five themes and two interface modes"></a>
</p>

### Advanced Mode on Android

<p align="center">
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-advanced.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-advanced.png" width="30%" alt="Advanced player with volume presets and playback controls"></a>
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-advanced-queue.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-advanced-queue.png" width="30%" alt="Queue controls for playing, moving and removing items"></a>
  <a href="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-audio.png"><img src="https://raw.githubusercontent.com/ranaanas/GamerDeck/53a0d0f8d27e807d1a42dfcfe773881fae2626cf/android-audio.png" width="30%" alt="Five-band equalizer and audio presets"></a>
</p>

## Connection and privacy

**Wi-Fi** connects directly to the PC. No cloud account is required for local listening. **Internet** works on a PC already configured for GameDeck Anywhere through Cloudflare. Choose Internet on both devices and scan a new invitation. To change connection modes, turn off phone access on the PC and pair again.

Keep pairing codes private. You can revoke a phone from the PC at any time. Uploads and access to the Windows volume mixer require separate permission. Online searches send your submitted query to the managed search service and are subject to quotas.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The phone cannot find the PC | Check that both devices are on the same private network, use the same connection mode and scan a fresh code. Guest networks may isolate devices. |
| You hear nothing on the phone | Check the selected audio output and volume on Windows. Playback stays on the PC. |
| A YouTube result will not play | Keep the desktop player visible. Some videos cannot play in an embedded player. |
| You need to quit Windows completely | Right-click the GameDeck tray icon and choose **Quit GameDeck**. Closing the window leaves the player in the tray. |

[View all releases](https://github.com/ranaanas/GamerDeck/releases)

---

Made with love by a gamer for gamers — [Rana Anas](https://www.linkedin.com/in/ranaanas)
