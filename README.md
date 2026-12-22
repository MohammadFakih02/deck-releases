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

[Game profiles](#set-up-a-game) · [Stutters](#why-did-my-game-stutter) · [Audio](#set-up-sound-and-voice-chat) · [Phone](#use-your-phone-as-a-remote) · [More tools](#explore-deck) · [Troubleshooting](#compatibility-and-troubleshooting)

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
| CPU | Windows power plans. Supported Intel CPUs also offer power limits and clock controls. Turbo ratio adjustments require an unlocked model. |
| GPU | NVIDIA tuning on supported cards. AMD and Intel graphics offer sensor readings where available. |
| Fans | Supported Nuvoton NCT668x, NCT679x and ITE controllers, plus select HP laptops. Unverified chips are monitor-only. |

Start with stock settings. Changing voltage, clocks or fan speeds can cause freezes or overheating. If Deck pauses a profile after an unexpected restart, review it before reapplying it. A paused profile alone doesn't identify the cause of a crash.

</details>

<details>
<summary><strong>Why is the overlay missing in a game?</strong></summary>

Open **Gaming → Performance overlay → Behavior** and choose **Auto**. It uses [RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) when available. If Deck detects a DirectX mismatch, it tests a fix for that game. Confirm only if you can see the overlay. Deck restores the original profile when you close the game.

Still seeing FPS in Deck but nothing in the game? Use **Can’t see the overlay?** to let Deck draw a separate window for that game. The RivaTuner graph and limiter are unavailable in that mode. Some exclusive fullscreen games hide separate windows.

Deck doesn't inject code into games. It pauses PawnIO access for FACEIT and hands fan control back to the BIOS. Check the game's own policy before using third-party overlays.

</details>

<details>
<summary><strong>How do I check an installer or update Deck?</strong></summary>

The Windows setup doesn't have an Authenticode signature, so SmartScreen may show a warning. Download from the [official releases](https://github.com/MohammadFakih02/deck-releases/releases). To check a download, run this in PowerShell from the folder containing the installer, substituting the filename you downloaded.

```powershell
Get-FileHash .\Deck_6.0.0_x64-setup.exe -Algorithm SHA256
```

Compare the hash with the matching `.sha256` file on the release page. If they differ, don't run the installer.

For updates, open **Settings → About → Check for updates**. Deck verifies its own update signature. See [Security](SECURITY.md) for how Deck handles elevated access and how to report a vulnerability.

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
