<div align="center">

<img src="docs/icon.png" width="72" alt="">

# Deck

**A control panel for your Windows gaming PC.**

Switch settings when a game starts, track frame drops and control your PC from your phone.

[**Download for Windows**](https://github.com/MohammadFakih02/deck-releases/releases/latest) · [**Get the Android app**](https://github.com/MohammadFakih02/deck-releases/releases/latest/download/Deck.apk) · [What's new](CHANGELOG.md)

<img src="docs/screenshots/home.png" width="980" alt="Deck Home with a running game, PC temperatures, music, app volumes and quick actions on one screen">

<sub>Deck 6.0 · Screenshots use sample data.</sub>

</div>

## Get started

1. **Install Deck on Windows 10 or 11 (64-bit).** Open the [latest release](https://github.com/MohammadFakih02/deck-releases/releases/latest), download the file ending in `_x64-setup.exe` and run it. Setup needs administrator access.
2. **Open Deck from the system tray.** Look next to the clock, under the hidden icons arrow if needed. Pick what you want to use, or choose **Skip setup** to keep the default layout.
3. **Make Home yours.** Choose **Edit Home → Add tile** to preview a widget. Drag tiles to move them, or focus one and use the arrow keys. Hold **Shift** with an arrow key to resize it. For a dashboard that fits in one window, turn on **More → Fit to screen**.

You can change your choices later in **Settings → Features**. Hiding a page leaves its background tasks running.

Looking for a setting? Press **Ctrl+K** and type a few words, like `fan curve` or `microphone`. Clear the search to return to your previous page.

[Game profiles](#set-up-a-game) · [Stutters](#why-did-my-game-stutter) · [Media](#record-replay-and-edit) · [Audio](#set-up-sound-and-voice-chat) · [Phone](#use-your-phone-as-a-remote) · [More tools](#explore-deck) · [Troubleshooting](#compatibility-and-troubleshooting)

## Set up a game

Open **Gaming → Game profiles → Switch game**. Choose a game and set its frame rate limit, CPU profile or GPU profile. Settings you leave at **Default** follow your default game profile.

For example, you can cap a single-player game at 60 FPS and keep your competitive games uncapped. While you play, **Session changes** shows what Deck changed. When the game closes, check **Activity** if something didn't switch back.

[![Game profiles showing the selected game, recent performance and per-game settings](docs/screenshots/boost.png)](docs/screenshots/boost.png)

### Why did my game stutter?

Start with **Gaming → Session reports**. Pick the session by date and time, then choose **See readings** to inspect the biggest recorded drop. Pin a session to compare the same game before and after a change.

| What you noticed | Where to look |
| --- | --- |
| The picture hitched even though average FPS was high | Check frame times and the 1% low. A few slow frames can disappear in the average. |
| Players jumped around while the picture stayed smooth | Open **Connections → Network → Record lag**. Enable **Data per app** to compare ping spikes with downloads and uploads. The test measures the selected network path, which may differ from the game's server. |
| Performance got worse as you played | Open **Hardware → Sensors** and compare temperature, load and clock speed over the same period. |
| The report says **No FPS** or **No verdict** | Deck didn't collect enough data to assess part or all of the session. A missing reading doesn't mean the game ran smoothly. |

Deck can use its own frame readings when RivaTuner has none. If a background task coincides with a hitch, try another run with that task paused before blaming it for the slowdown.

## Record, replay and edit

The **Media** workspace is available in Deck 6.2 and later.

### Record a display

1. Open **Media → Capture settings**. Choose one display and a sound source. Anything visible on that display can appear in the video, including notifications and other apps when you switch windows.
2. In **Capture**, check the display and devices, then choose **Record screen** or **Record screen with mic**. **Alt+F9** starts and stops a recording. The shortcut uses the display you're working on.
3. Choose **Stop recording** to finish the MP4. In **Latest recordings**, use **Play** to open your usual player or the folder button to find the file.

Deck starts in `Videos\Deck`. A recording goes in the folder for the game visible when you start. A replay uses the game visible when you save. If Deck can't identify a game on that screen, look in **Desktop**. Changing the recording folder leaves existing files in place.

| What you want to hear | Choose under Sound |
| --- | --- |
| Apps playing through one output | **PC**. Check that your game uses that output. |
| Game and voice together in a player | **PC + mic → Mix together**. Deck balances your voice against PC sound. |
| Independent controls for editing | **PC + mic → Separate**. Most players play one track at a time. Select **Microphone** in the player to hear the second track. |
| Only your voice or no sound | **Mic only** or **Silent** |

The microphone starts off. **Alt+M** toggles the recording microphone when available. You can change the shortcuts in **Capture settings**. If a device disconnects, check the input levels when it returns. Missing sound during the gap cannot be recovered.

### Keep the last few minutes

In **Capture**, choose **Keep the last** (5 seconds to 5 minutes) and **Start replay**. Deck estimates the memory needed. Let the buffer fill, then choose **Save replay**. Set **Save shortcut** and **Instant replay on or off** in **Capture settings** if you want keyboard controls. Both start unassigned.

**Start replay with Deck** begins buffering now and on future Deck launches. Starting a recording clears the unsaved buffer, so save anything you want first. When you stop, Deck starts a fresh buffer if replay was running and can safely resume. If it stays off, check the reason shown in Capture. You can still change icons and banners during capture.

### Pick a video format

Start with **60 fps** and **H.264** for compatibility. A 120 or 240 fps file can contain repeated pictures when the game runs slower. Check the actual output dimensions beside the bitrate.

Under **Capture settings → Advanced**, **Encoder** chooses the hardware or CPU. **Video format** chooses the codec. Encoder **Auto** tries hardware first. Format **Auto** compares GPU samples for your settings. **H.265** and **AV1** also require a successful GPU check. CPU recording uses H.264. Check the active format before relying on a particular codec.

### Make a clip

1. Open **Media → Editing**. Choose a recording, open **Saved drafts**, or select **Import videos**. You can drop local videos onto the page. Use compatible SDR MP4, M4V or MOV files with H.264 or supported HEVC video and up to two AAC tracks. Windows must be able to decode them. For a video you plan to edit in Deck, H.264 is the safest recording choice.
2. Use **Add** for the main sequence (V1) or **V2** for a video over it. Drag a clip edge to trim. Move the playhead and choose **Split**, or use **Mark section** to keep or remove a range. Right-click a clip for more actions.
3. Select a clip. Use **Picture → Crop in preview** and drag the handles. Under **Sound**, adjust the linked audio tracks and use **Preview mix**. A voice already mixed into a single track cannot be separated again.
4. Choose **Export clip**. Start with **Share** for an MP4 up to 1080p60, **Fit file size** for a limit or **Custom** for a bitrate target. Choose **One mixed track** to hear both sources in a player. Use **Show in folder** after the export finishes.

Scroll the timeline with the mouse wheel or select **Fit** to see the whole project. For Deck recordings, choose **Fast export** to copy the original video without re-encoding. Each segment must start on a keyframe with matching video settings and no visual changes. If a cut needs rendering, choose **Original size** to keep its exact timing. The summary shows whether audio can be copied or needs mixing.

MP4 export works without an extra download. H.264 supports CPU encoding. Compatible NVIDIA systems can also offer HEVC and AV1. MKV and WebM require a separate verified pack. Edits leave the original videos untouched. Keep the source files available when you reopen a draft.

## Set up sound and voice chat

In **Audio → Mixer**, choose your headphones or speakers and adjust each app separately. Open **Devices** to send a game and a voice call to different outputs.

[![Mixer with a headphone volume slider, per-app levels and output equalizer](docs/screenshots/audio.png)](docs/screenshots/audio.png)

**Mic presets in 6.1** · Open **Audio → Mic → Filters** and choose **Natural**, **Quiet room**, **Fan noise** or **Gaming**. Use **Fine-tune filters** for individual controls. Presets leave EQ, volume, effects and the listening device alone. Use **Undo** immediately or **Restore custom filters** before closing Deck.

**Mixer in 6.1** Mixer → **Rules & profiles** holds saved outputs and automatic switching. Devices keeps microphones beside app routes.

**Setting up output EQ?** With Equalizer APO installed on your output, turn on **Output equalizer**, choose a preset and select **Connect Equalizer APO**. Deck backs up `config.txt` beside the original before adding a link. **Undo connection** removes Deck’s link. Manual setup remains available if the file needs attention. Available in 6.1.

**Want to hear your microphone?** Open **Audio → Mic**, select the mic you speak into, choose your headphones under **Listen on**, then turn on **Hear myself**. The five-second test checks your level without playing it back.

**Want friends to hear your soundboard?** Add sounds in **Audio → Soundboard**. For voice chat, set up [VB-CABLE](https://vb-audio.com/Cable/) and choose **CABLE Output** as the microphone in your chat app. Keep your physical mic selected in Deck.

| Symptom | What to check |
| --- | --- |
| Nothing, but the sound's progress bar moves | **Listen on** is shared by Mic and Soundboard. Pick a connected output and check **You hear**. |
| Soundboard works, voice is silent | Check both **Mute in Deck** and the Windows mute button. Watch the input meter while speaking. |
| Echo when you speak | Switch off **Hear myself** and check whether your headset or chat app also plays your mic back. |

## Use your phone as a remote

The [Android companion](https://github.com/MohammadFakih02/deck-releases/releases/latest/download/Deck.apk) is optional. You can also use a phone browser.

1. Connect your phone and PC to the same home network.
2. On your PC, open **Connections → Phone → At home → Show pairing code**.
3. Scan the code with your phone. Without camera access, choose **Copy link** on the PC and **Enter the link by hand** in the Android app.

Keep the link private. To revoke access for all paired phones, generate a new code and pair only the devices you want to keep.

To update from Android 1.0, download **Deck.apk** and install it over the current app. From 1.1, open **PC → Settings → Phone app → Check for updates**. This contacts GitHub and may download the APK. Deck checks its checksum, package, signing certificate and Android build number. Tap **Install update** and confirm in Android. If Android asks you to allow installs from Deck, return to Deck and tap **Install update** again. Keep the existing app installed to preserve pairing.

**Turn your phone into a soundboard.** Open **Sound → Soundboard** in the Android app. Turn on Voice if prompted, filter by favorites and choose a pad size. The screen stays awake while you're connected with Voice on. Tap a pad to play it on your PC or **Stop all** to cut playback.

You can also open the pads from **PC → Soundboard → Open pads**. Other remote controls let you change app volumes, send files, view the PC screen and use your phone as a controller. For access away from home, choose **Away from home** and follow the [Tailscale](https://tailscale.com) setup in Deck.

## Explore Deck

Select a profile in **Hardware → CPU** or **Hardware → GPU** to switch immediately. To compare it with current readings first, choose **More → Compare with current**. The checkmark stays on the selected profile during comparison.

In **Desktop tools → Display**, set **Digital vibrance** to 50% for neutral colors. Supported NVIDIA displays can go down to 0% for less color or up to 100% for more.

| Open | What you can do |
| --- | --- |
| **Gaming** | Customize the performance overlay, count deaths by boss and put session controls on the Deck bar. |
| **Devices & lights** | Check battery levels, preview lighting and set up the controller overlay. |
| **Hardware** | Graph sensor readings, set alerts, edit fan curves and investigate crashes. |
| **Storage** | Find large folders, check drive health and verify a copy on another drive. |
| **Apps** | Review startup delays, inspect running processes and manage installed apps. |
| **Power & time** | Keep the PC awake during a download or schedule a shutdown. |
| **Windows** | Preview a tweak, apply it and undo it later. |
| **Desktop tools** | Arrange windows, manage displays and find something you copied earlier. |
| **Connections** | Investigate network lag, transfer files between PCs and pair a phone. |

[![Sensors with a CPU temperature graph and readings from other devices](docs/screenshots/sensors.png)](docs/screenshots/sensors.png)

### Windows presets and Activity in 6.1

Open **Windows → Windows tweaks → Presets**. Choose a goal on the left to see what would change. Uncheck anything you want to keep, then choose **Apply**. Deck checks the current values again. Some changes need a restore point, a separate warning or a restart.

Select the pulse icon to open **Activity**. **Current** shows what you can stop or undo. **History** has a **Failures only** filter and a separate log for changes made from the tray or phone.

### Taskbar setup in 6.1

Install Windhawk 2 with its command-line tool in the default Program Files folder. Open **Taskbar** in Deck. Use **Install** beside the Clock Contrast painter, Taskbar Clock Customization or Windows 11 Taskbar Styler. Each mod is optional. Existing installations keep their settings. You can turn mods off here or remove them in Windhawk.

On older Windhawk versions, use the manual steps in **Clock Contrast** or update Windhawk. If Windows Explorer hasn't loaded the painter, the clock color won't change yet.

## Compatibility and troubleshooting

<details>
<summary><strong>Which hardware can I control?</strong></summary>

You can use the dashboard without changing any hardware settings. Available controls depend on the hardware and drivers Deck detects.

| Component | Support |
| --- | --- |
| CPU | Windows power plans. Supported Intel CPUs also offer power limits and clock controls. Turbo overclocking is off until its driver module allows it. |
| GPU | NVIDIA tuning on supported cards. AMD and Intel graphics offer sensor readings where available. |
| Fans | Supported Nuvoton NCT668x, NCT679x and ITE controllers, plus select HP laptops. Unverified chips are monitor-only. |

Start with stock settings. Changing voltage, clocks or fan speeds can cause freezes or overheating. If Deck pauses a profile after an unexpected restart, review it before reapplying it. A paused profile alone doesn't identify the cause of a crash.

</details>

<details>
<summary><strong>Why is the overlay missing in a game?</strong></summary>

Open **Gaming → Performance overlay → Behavior** and check the renderer. In 6.1, use **Can’t see the overlay?** to try Deck's own window. Confirm a RivaTuner correction only if you actually see the overlay.

From 6.2, **Deck** is the default renderer. It uses Windows frame events for FPS and the frame-time graph. Check the game's exclusions and try borderless mode if exclusive fullscreen hides the window. **RivaTuner** is an optional renderer for people who use [RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/).

Deck doesn't inject code into games. It pauses PawnIO access for FACEIT and hands fan control back to the BIOS. Check the game's own policy before using third-party overlays.

</details>

<details>
<summary><strong>How do I check an installer or update Deck?</strong></summary>

The Windows setup doesn't have an Authenticode signature, so SmartScreen may show a warning. Download from the [official releases](https://github.com/MohammadFakih02/deck-releases/releases). To check a download, run this in PowerShell from the folder containing the installer, substituting the filename you downloaded.

```powershell
Get-FileHash .\Deck_6.2.1_x64-setup.exe -Algorithm SHA256
```

Compare the hash with the matching `.sha256` file on the release page. If they differ, don't run the installer.

For updates, open **Settings → Updates → Check for updates**. In 6.1 and earlier, look under **Settings → About**. Deck verifies its own update signature. See [Security](SECURITY.md) for how Deck handles elevated access and how to report a vulnerability.

</details>

<details>
<summary><strong>Where are my settings and backups?</strong></summary>

Deck stores settings in `%APPDATA%\Deck`. Uninstalling keeps roaming settings, profiles and backups by default. Some local records, including death counts, are removed. Export anything you want to keep before uninstalling.

</details>

## Credits

Deck uses [Tauri](https://tauri.app), [PawnIO](https://github.com/namazso/PawnIO), [PawnIO.Modules](https://github.com/namazso/PawnIO.Modules) and [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons). Windows tweaks draw on [Win11Debloat](https://github.com/Raphire/Win11Debloat) and [WinUtil](https://github.com/ChrisTitusTech/winutil).

Optional integrations include [RustDesk](https://rustdesk.com), [Tailscale](https://tailscale.com), [RivaTuner](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) and [VB-CABLE](https://vb-audio.com/Cable/).

See [third-party notices](THIRD_PARTY_NOTICES.md) for licenses and acknowledgments. Deck is independent of the hardware and software vendors mentioned here.

## License

[MIT](LICENSE) © 2026 Mohammad Fakih
