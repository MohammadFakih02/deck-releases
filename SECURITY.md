# Security

## Supported versions

Only the latest release gets fixes. Update from the [Releases](https://github.com/MohammadFakih02/deck-releases/releases) page. Each setup has a SHA-256 checksum next to it. Deck can update itself from these releases (Settings → About, on by default): it only takes a newer plain `X.Y.Z` release of this repository, checks the download against the release's `.sha256` and runs it silently only when Deck already has admin rights and sits in a folder only admins can change. Otherwise it asks once (UAC) and a Deck with admin rights copies the setup into that admin-only folder and checks it again before it runs; a setup is never run with admin rights from a folder the user can change. The checksum comes from the same release as the setup, so it catches a damaged download, not a hijacked release. That is what the **Deck signature** is for: from the first release that pins an update key (`src-tauri/update-keys.txt`), every setup must come with a `.sig` file, an Ed25519 signature over the setup's SHA-256 and its version made with a private key that is kept off the repo and off GitHub, and Deck refuses any setup whose signature is missing, wrong or by a key it doesn't know (`update_sig.rs`, checked before the checksum and again in the elevated helper; how releases are signed and what happens to older installs: [docs/release-signing.md](docs/release-signing.md)). Earlier versions (4.6.0 and before) check only the checksum, so the first signed release still installs over them. The setup itself is not code-signed (Authenticode) yet, so SmartScreen may warn.

## Reporting a problem

Please don't open a public issue for a security problem. Use GitHub's private reporting instead: the **Security** tab of this repository → **Report a vulnerability**. If that isn't available to you, open an issue that only asks for a private contact, with no details.

Helpful to include:
- the Deck version;
- whether Deck was running as admin (after **Set up**) or not;
- the steps to reproduce;
- what an attacker would need first: a program running as the signed-in user, a device on the same network, the phone key, the pairing code, or something else.

Fixes are listed under **Security** in [`CHANGELOG.md`](CHANGELOG.md).

## What counts

Deck runs with administrator rights, listens on the home network, and controls hardware. These are in scope:

- **Admin rights from a normal account.** Any way for a program running as the signed-in user, with no admin rights, to make Deck do something only an administrator could do.
- **Reaching Deck over the network without the right secret.** Any way for a device on the network to use the phone remote (including its screen view, speaker and mic), PC to PC, Claude Code sync or a share link without that secret, or to do more than that caller is allowed to.
- **Windows changes Deck didn't mean.** Any way to make a tweak, its undo or a Store install change something other than what the tweak or app says (for example through Deck's undo journal or a downloaded package).
- **Escaping the folders Deck may use.** Any way to make Deck read, write or delete files outside the folders a feature is meant to use.
- **Hardware left unsafe.** Any way to leave the hardware in an unsafe state that Deck's guards don't catch.

[Trust boundaries](#trust-boundaries) below describes each boundary, where it is enforced, and the risks that are known and accepted (for example, phone screen control can reach admin windows). Those accepted risks aren't new findings, but ideas for reducing them are welcome.

Out of scope:
- **Physical access**, or anything that already requires admin rights.
- **Overclocking settings the user chose.** Deck's guards limit them, but can't make every setting safe.
- **Third-party tools Deck installs or drives** (RivaTuner, RustDesk, Tailscale, winget, VB-CABLE, FluxDM) and **Microsoft's Store and update servers**. Report those to their makers.

## Trust boundaries

What Deck trusts, what it doesn't, and where each check lives. Read this before changing anything that
runs elevated, listens on the network, or acts on a file in the user's folders.

### Why this matters

Deck normally runs **as administrator** (the `\Deck\Deck` and `\Deck\Open` scheduled tasks start it
with the highest privileges, with no UAC prompt) so it can drive fans, power limits and the GPU. Many
of its inputs, though, come from places the ordinary signed-in account controls: files under
`%APPDATA%`, environment variables, the user's folders, and other devices on the home network.

The rule behind every check below:

> **The elevated Deck never does what the signed-in user couldn't do themselves**, and nothing that
> reaches it over the network gets more than the person at the PC gave that caller.

### Processes

| Process | Runs as | Started by | Purpose |
|---|---|---|---|
| `Deck.exe` (main) | Administrator (via the tasks), or the user before **Set up** | logon task, Start menu (`\Deck\Open`), the user | UI, every feature, hardware engines |
| `Deck.exe --watchdog <pid>` | same as the main process | the main process when hardware control starts | gives fans back to the BIOS and the GPU fan back to the driver if the main process is ended from outside |
| `Deck.exe --run-installer <job>` | **the signed-in user** (started through Explorer) | the main process, for an installer received from another PC | so Windows shows its own UAC prompt with the publisher; the installer never inherits Deck's admin token |
| `claude-sync-hook.exe` | the user (run by Claude Code) | Claude Code hooks | a copy of `Deck.exe` in `%LOCALAPPDATA%\Deck`, so updates aren't blocked |
| Programs Deck launches (apps, games, files) | **the signed-in user** | `util::launch_as_user` (Explorer automation) | never elevated; if Explorer can't take the launch within about 3 s, Deck shows an error instead of starting it as admin |

### The install location

- **Setup:** the release setup installs **per machine** to `C:\Program Files\Deck`, a folder only
  administrators can change. It asks for admin (UAC) once, and removes an older per-user copy from
  `%LOCALAPPDATA%\Deck` (settings are kept).
- **Set up** (`elevation::setup`) refuses to create admin tasks for a `Deck.exe` the signed-in user
  could change (`fsguard::user_could_change`). It checks the exe and every folder above it for write,
  delete and permission rights.
- **At every admin start**, `elevation::ensure_quit_task` checks the same thing and removes Deck's
  tasks if they point at a user-changeable copy. The notice "Deck's admin start was turned off" asks
  the user to run Set up again from the installed copy.
- The scheduled-task XML is written to a random file in `C:\Windows\Temp` and held open read-only
  while `schtasks` reads it, so it can't be swapped in between (`elevation::task_file`).

### Inputs the elevated process must not trust

| Input | Risk | What Deck does | Where |
|---|---|---|---|
| Files and folders in user-writable places (phone uploads, the PC to PC inbox, Claude Sync writes, share zips, Clean up, Recycle, settings saves) | a folder swapped for a junction or link between the check and the use makes the admin process write or delete inside Windows | Every action is checked against the user's **limited token** (`AccessCheck` on the linked token of the elevated session). Work is done relative to an open folder handle (`NtCreateFile` with a root directory, `FILE_OPEN_REPARSE_POINT`, folders held without `FILE_SHARE_DELETE`). Renames go by handle. Links out of the intended root are refused. Network paths (`\\server\…`) are exempt from the token check, since the server enforces its own rights. | `fsguard.rs`, used by `util::write_atomic`, `remote.rs`, `beam/net.rs`, `ccsync/engine.rs`, `share.rs`, `cleanup.rs`, `disk.rs` |
| Sharing, sending or serving a file | the admin process could hand out a file the user can't read | refused unless the signed-in user could open it (`open_read_for_user`, `user_may_read_tree`); a folder containing links isn't zipped | `share.rs`, `remote.rs`, `beam/net.rs` |
| Hardware settings (`settings.json`'s CPU/GPU profiles, startup profile and boost choices, `hardware\settings.ini`, `hardware\curves.ini`) | any program of the user's could edit fan curves or an overclock that the admin process then applies | Each time Deck saves them it records a SHA-256 fingerprint under `HKLM\SOFTWARE\Deck\Seals`, where only administrators can write. At an admin start, a file whose fingerprint doesn't match waits: fans stay on the BIOS and no overclock is applied until the user clicks **Apply them** on the "Hardware settings were changed outside Deck" notice (PC only, never the phone). | `seal.rs`, `app.rs` (`HW_HELD`) |
| The Tweaks undo journal (`%APPDATA%\Deck\tweaks.json`) | Undo writes its before-values back **with admin rights** (HKLM values, whole keys such as a protocol's `shell\open\command`, service start types): an edited journal would make the admin process write what another program chose | Each save records the journal's SHA-256 under `HKLM\SOFTWARE\Deck\Seals` (`tweaks-journal`); a journal whose fingerprint doesn't match is set aside (`tweaks.changed-outside.json`), never acted on, and the Tweaks page says so. Undo also refuses any before-value that names something the tweak's own recipe doesn't touch, and an entry for a tweak this Deck doesn't know. "Unpin everything from Start" keeps its backup at a fixed path (never one from the journal) and reads your Start layout with your rights. | `tweaks/mod.rs` (`load_journal`, `before_allowed`, `actions`), `seal.rs` |
| Environment variables | `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` could open a DevTools port into the admin page; `%ProgramFiles%` and similar could point Deck's own folders elsewhere | An elevated Deck removes every `WEBVIEW2_*` variable at the top of `main()`; the debug port comes only from `--cdp-port` on Deck's command line. System folders come from Windows (known-folder APIs), not the environment. | `webview_guard.rs`, `util.rs` |
| DLL search order | a vendor library found in a user-writable folder would load into the admin process | `SetDllDirectoryW("")` removes the current folder from the search. Vendor libraries (`nvml.dll`, `nvapi64.dll`, `atiadlxx.dll`, `powrprof.dll`) load only from System32, or NVIDIA's NVSMI folder for `nvml.dll`, by full path. | `main.rs`, `util::trusted_dll_paths`, `util::load_trusted_dll` |
| The OCR pack (`onnxruntime.dll`, two models; optional) | a DLL in a user-writable folder would load into the admin process, and a file swapped after its check would too | An elevated Deck keeps it next to `Deck.exe` in Program Files, refuses it if `fsguard::user_could_change` says the signed-in user could change it, and checks each file against a SHA-256 pinned in the build every time it loads. It loads by full path; any other copy on the PC is never looked for or used. It's downloaded only after the user turns it on, and sends nothing but the request. ONNX Runtime's telemetry is off. | `deaths/screen/pack.rs`, `deaths/screen/tiny.rs` |
| High quality noise suppression (`libdpdfnet.dll`, the DPDFNet model 2 weights; optional) | a downloaded, unsigned DLL loads into the voice's audio thread, possibly in the admin process; a native fault there ends Deck | Downloaded only when the user clicks **Download** (never by a restored setting), each file checked against a size and SHA-256 pinned in the build. An elevated Deck keeps the files only in `noise-pack` next to `Deck.exe` (never the user folder) and refuses them if `fsguard::user_could_change` says the user could change the DLL. At load the DLL is opened without write or delete sharing, read and hashed through that handle, and loaded by full path (`LoadLibraryExW`, its own folder and System32 only) while the handle is held; the weights are hashed in memory and those same bytes are handed to the library. Before the library is loaded an `armed` mark is written beside the files; it is cleared when the model is freed and on a clean quit or Windows sign-out (after every hardware hand-back, waiting up to 1 s for the audio thread to free it); quit and the crash filter clear only a mark this session wrote. Removal from the user's folder, the folder itself included, goes through `fsguard`. A start that finds it keeps High quality off ("Deck ended unexpectedly while High quality was on") until the user turns it on again, unless the crash filter saw a fault outside the library on a thread that wasn't inside it (heap damage always keeps it). | `voice/hq.rs`, `voice/hqpack.rs`, `dlpack.rs` |
| Sound files added to the voice soundboard (any format a user drops in) | decoding a hostile or huge media file happens inside the admin process | Files open only through `fsguard::open_read_for_user`, so a file the signed-in user could not read is refused, and a file over 200 MB is refused before decoding. The decoder (Symphonia, pure Rust) runs on its own analysis thread and a bad file only marks that sound as broken. The phone mic's samples are cleaned (no NaN or infinity, full scale at most) before they join the mix. | `voice/clips.rs` (`FileDecoder::open`, `MAX_CLIP_BYTES`), `voice/engine.rs` (`finite_sample`) |
| Pictures the death counter keeps | a game's frames could show private things | Frames stay in memory while it watches and are never sent anywhere. On disk: the small reference pictures of death and victory screens you teach, and, only with "Keep small pictures for testing" on, grey crops of the middle of the frame and of boss names, deleted after 7 days, 200 MB at most. Each can be deleted from the page. | `deaths/screen/crops.rs`, `deaths/store.rs` |
| Programs the admin process starts | a program found through `PATH`, or written to a user folder and started from there, runs with admin rights after the user's programs swap it | Programs start by full path from System32, the Windows folder or Program Files, never by bare name through `PATH`. `winget.exe` comes from App Installer's package folder (`C:\Program Files\WindowsApps`), not the user-writable alias in `%LOCALAPPDATA%\Microsoft\WindowsApps`, and only if `fsguard::user_could_change` says the user can't change it. The 32-bit RivaTuner helper is started only from Deck's own folder when elevated. The RustDesk installer is copied into a new folder under `Windows\Temp`, held read-only, checked (GitHub's SHA-256, required, and RustDesk's own publisher `O=PURSLANE`, not just any valid signature) and installed from there. VB-CABLE's package is downloaded into a new folder of its own and its setup is opened only when Windows says it is validly signed by VB-Audio's author (`CN=BUREL VINCENT`); the setup asks for admin itself. Store packages come from Microsoft's CDN over plain http, so each file must match the SHA-256 that Microsoft's update service listed (asked over TLS, trusting Microsoft's own two roots, embedded); they are written through `fsguard::Dir` in a folder of the user's and installed with `Add-AppxPackage`, which checks the package signature and installs for the user only. Every program Deck runs has a time limit (`util::run_for`). | `beam/apps.rs` (`winget_exe`), `rtss.rs` (`helper_dirs`), `rdesk.rs` (`install_script`), `phonemic.rs` (`get_cable`), `tweaks/storedl.rs` |
| PowerShell's module path | PowerShell loads commands from the user's `Documents\WindowsPowerShell\Modules` (and any `PSModulePath` the user sets) before Windows' own, so a planted `Start-Process` would run with admin rights | Elevated scripts start `powershell.exe` by its System32 path with `PSModulePath` set to System32's module folder, and the script sets it again on its first line (a UAC-started copy gets a fresh environment). Folders come from Rust, never `$env:`. | `rdesk.rs` (`ps_home`, `ps_modules`, `ps_args`) |
| `DECK_PROFILE` | the test-profile switch moves the settings folder and the hardware seal's registry key; set by the user's programs, a fresh profile would count as a first start and be trusted | An elevated release build ignores it (`settings::profile`); every reader goes through that one function. | `settings.rs`, `seal.rs`, `log.rs`, `remote.rs`, `share.rs` |
| `DECK_LOG=debug`, `%LOCALAPPDATA%\Deck\logs\debug` | turn on detail (`debug`) lines in Deck's log; both can be set by the user's programs | Detail only adds lines, written through the same masking as every line (secrets, the user's name, the PC's name); nothing in them is private content (no clipboard, screen, file contents, tokens or device ids by rule, see Logging in `.claude/rules/backend.md`). The log stays 2 MB × 5. | `log.rs` |
| Secrets on disk (this PC's PC to PC key, the pairing code, the phone key, the sync key, the VirusTotal key) | a copy of the profile (backup, roaming or synced AppData, a disk read elsewhere) would carry them | Sealed with DPAPI for the signed-in user; plain values from older versions are read once and sealed. A value this account can't open (a copied profile) is replaced, so that PC pairs again. Programs running as the same user can still read them, as with any app. | `secret.rs`, `beam/device.rs`, `settings.rs`, `beam/config.rs`, `ccsync/config.rs`, `filecheck.rs` |
| Secrets on command lines | other processes and audit logs can read command lines | The RustDesk password reaches PowerShell through the environment or a short-lived file, never PowerShell's command line. RustDesk itself only accepts it as an argument, so it is briefly visible on RustDesk's own command line. PowerShell strings escape every kind of single quote, including typographic ones. | `rdesk.rs` |

### Network callers

Each caller gets its own fixed allow-list. Nothing a network caller sends is treated as a path, a
command or a program to run.

| Caller | Port(s) | Authentication | What it may do | Where |
|---|---|---|---|---|
| **Phone remote** | TCP 47830 (LAN, Tailscale), HTTP and HTTPS on the same port | The phone key never travels. The page opens a session, then signs each request with HMAC-SHA256(key, session \| counter \| path). Each counter works once, so a recorded request can't be replayed. A request must name this PC (Host check). The page carries a strict CSP that allows only its own hashed scripts. | the explicit list in `remote::handle`: media, volume, profiles, timers, power plans, shared files, its own notifications. It may not accept transfers, apply a held overclock, open files on the PC, or answer the hardware-changed notice (`app::toast_allowed`, `Caller::Phone`). | `remote.rs`, `phoneauth.rs`, `app.rs` |
| **Phone screen view / control / keyboard** | same | same | Screen view is off by default (`remote_screen`). In `control` mode, taps and typing are sent with `SendInput`; the controller page's keyboard sends its keys the same way, and keys it holds are let go when the phone goes quiet for 2.5 s, and at once when a game comes to the front (a macro that is playing stops too). Both pause while a game is in front unless the phone's own switch ("Control in games" / "Allow keys in games", off by default) is on. Keyboard layouts the phone uploads are checked for shape and size and written whole (`phonekeys.rs`). **See S13 below.** | `screencast.rs`, `remote.rs`, `phonekeys.rs` |
| **Phone speaker / mic** | same (`/audio?spk=1`, `/mic`) | same | Each is off by default (`remote_speaker`, `remote_mic`). The speaker gets the PC's sound and may ask for the PC's own output to be muted while it plays. The mic's samples are only played into VB-CABLE's "CABLE Input", never another device; with `remote_mic_default` its "CABLE Output" is the default mic while the phone talks. What Deck muted or switched is written down first and put back at the next start after a crash. | `remote.rs`, `phonemic.rs` |
| **PC to PC** (Deck's AppBeam engine) | UDP 47833 (beacon), TCP 47834 | The pairing code is stretched with a slow, memory-hard derivation (`kdf.rs`, about 0.25 s, 32 MiB). Each PC also has its own Ed25519 key; its id is derived from that key and every connection is signed with it. "Trusted" and "always allow" name a key-derived id, so another device that knows the pairing code can't take it over. | Offers wait for Accept unless the sender is trusted. **Installers always wait for a click on this PC** and start as the signed-in user. Requests are served only from folders the user shared, and only files the user could read. Names from the other PC are cleaned (`..`, drive letters, alternate data streams, reserved names). Frames over the size cap are refused before they are read. | `beam/net.rs`, `beam/device.rs`, `beam/setup.rs`, `kdf.rs` |
| **Claude Code sync** | UDP 47835, TCP 47836, plus an optional cloud folder | sync key, stretched with the same `kdf.rs` | Syncs sessions, memory and Claude Code settings. **A change that could make Claude Code run something or do more without asking** (hooks, plugins, status line, helper commands, permissions, environment) is held until the user clicks Apply or "Keep this PC's" on this PC. Files are written with the user's rights only. | `ccsync/`, `ccsync/guard.rs` |
| **Share links** | TCP 47837; over the internet only through Tailscale Funnel | a random link token | Home links are never served to Funnel requests. Funnel publishes only `/deck-share/` and only while an internet link is open; Deck turns it off at start when none is. A one-time link reserves its download when the download starts, so two downloads can't both use it. | `share.rs` |
| **LocalSend receiving** | TCP 53317 (plain HTTP, LocalSend's "encryption off" mode) and UDP multicast 224.0.0.167:53317; only while "Work with LocalSend" is on (`localsend_on`, off by default) | none: the protocol has no pairing, so the page says "Not encrypted: home only" | `/info`, `/register`, `/prepare-upload`, `/upload`, `/cancel` only. Every offer waits for Accept on this PC (no answer in a minute is no); files land only in the phone inbox, names are cleaned (`..`, drive letters, reserved names, depth cap); only another device's v2 announcement is answered. Tests: `localsend::tests::localsend_checks`, `declined_busy_bad_and_too_big_offers`, `a_file_and_a_folder_arrive_and_declined_offers_write_nothing`. | `localsend.rs` |
| **Devices on this network** (Connections) | outgoing only: DNS-SD queries for seven fixed service types, Windows' existing ARP cache | none (nothing is served) | Runs only while the page is open and visible, pauses while a game is in front; no port or address scanning, no names or addresses saved or logged; a device is paired only from a current Deck row with a live peer. Tests: `landisc::tests::public_unknown_game_hidden_and_expired_page_never_allow_browsing`, `pair_requires_a_current_deck_row_and_live_peer`, `seven_types_are_serial_then_ptr_only_answers_resolve_once_with_a_cap`. | `landisc/` |
| **`deck.exe --do <id>` and `deck://do/<id>` links** | none (local programs and the browser) | none: anything on this PC may start them | One id from the fixed list in `deckact::parse` (open a page, a profile, mic, keep awake, lock/sleep); anything else is refused. Links are off by default (`deck_links`) and may not lock or sleep the PC; heavy actions wait while a game is in front. Test: `deckact::tests::deckact_checks`. | `deckact.rs` |
| **Phone "Run on PC"** (`run` action) | same as the phone remote | same as the phone remote | The same fixed id list (`deckact::parse`); a phone may not open pages, and lock, sleep and screen off go through the phone's power setting. Test: `deckact::tests::deckact_checks` (`gate` for `Source::Phone`). | `remote.rs` (`"run"`), `deckact.rs` |
| **Phone app protocol** | same as the phone remote | same | An app that announces a protocol below `MIN_CLIENT` gets 426 with plain words and no session; an app that announces none is served. Tests: `phoneproto::tests::only_an_announced_old_protocol_is_refused`, `remote::conn_tests::an_app_below_min_client_is_told_to_update_and_gets_no_session`. | `phoneproto.rs`, `remote.rs` |
| **Local UI** | none (embedded pages, `icon://`) | the WebView loads only Deck's own embedded assets (`script-src 'self'`); every window refuses to navigate anywhere but Deck's pages (`http://tauri.localhost`, `deck_navigation_allowed`) and refuses new windows; outside links open in the browser through `open_url` | the commands its window's allow-list names. A path from the page is a full `C:\…` or `\\server\…` path without `..`, `\\?\`, `\\.\` or a stream name, and never this PC's own or an admin (`…$`) share, since network paths skip the limited-token check (`fsguard::outside_path`, once per command; a share reached through one of this PC's own IP addresses is not caught); received-file actions name an item on the list; startup switches stay under the entry's own key (`startup::task_key`) | `main.rs`, `*cmd.rs`, `fsguard.rs` |

Servers in the `test` profile (`DECK_PROFILE=test`) bind to 127.0.0.1 only.

### Hardware safety

These are not security boundaries, but they protect the PC when something goes wrong.

- **Fans go back to the BIOS**, and the GPU fan back to the driver:
  - when Deck quits, panics or hits a native exception, and at log-off;
  - with `--release-fans` and in the uninstaller;
  - through the **watchdog** process when Deck is ended from outside (Task Manager, `taskkill /f`).
  The watchdog waits on Deck's process and on a named event (`Local\Deck-watchdog-<pid>`) that Deck sets
  when it exits cleanly.
- **Crash guard** (`gpu/guard.rs`): after an unexpected restart with an overclock on, the next boot
  starts at stock and asks. A damaged guard file holds the overclock too.
- **Changed outside Deck** (`seal.rs`): see the table above.

### Known residual risks (accepted, documented)

- **S13: phone screen control and the phone keyboard reach admin windows.** Deck is elevated, so input it sends with
  `SendInput` isn't limited by UIPI: a phone in Control mode can click and type into admin windows,
  including UAC-elevated apps on the same desktop. Mitigations:
  - Screen view is off by default, and control is a separate switch.
  - The phone needs the phone key, and every request is signed.
  - Control pauses while a game is in front, unless the phone's own "Control in games" switch is on (off by default).

  Treat the phone key as an admin credential while Control is on.
- **The phone link is encrypted, with a certificate Deck makes itself.** The phone port answers
  only TLS; anything else gets a fixed page that moves the browser to https. The key itself is never
  sent, and requests (method, path and query) are signed and can't be replayed. The certificate is
  self-signed for this PC (key sealed with DPAPI, `phonetls.rs`). The pairing link and QR carry its
  fingerprint and the Android app only talks to a certificate that matches, but a browser can't check
  it: it warns once, and on that first visit can't tell a stranger's certificate apart.
- **Tweaks change Windows with admin rights.** They are fixed recipes from `tweaks.json`, never
  scripts from the internet, and each change keeps its exact before-value; the journal is sealed (see
  above). An undo list written by a Deck without admin rights isn't sealed, so the next admin start
  sets it aside rather than trust it.
- **Custom pairing codes and sync keys** are only as strong as what the user types: the beacons
  carry a fingerprint of the code, so guesses can be tried offline. The slow derivation makes each
  guess expensive, and typed codes made of repeats, runs (1234, ABCD) or few different characters
  are turned down (`kdf::too_easy`). Codes saved before that check keep working. Use the generated codes.
- **Connections from the network** are capped at 64 per listener (PC to PC, Claude Sync), and a
  stranger has 10 seconds to prove the code.
- **Network paths** (`\\server\share`) are exempt from the limited-token check: the file server
  enforces its own permissions.
- **RustDesk's password** is briefly visible on RustDesk's own command line, since it takes no
  other way in.

### What Deck exposes (live check)

The command `exposes_report` (`src-tauri/src/exposes.rs`) lists, read only:
- **Listening ports of Deck's own process** (TCP and UDP, from Windows' connection tables), each marked Ok when Deck planned it (phone remote while it is on, share links while one is open, PC-to-PC transfer and Claude Code sync ports, their discovery UDP ports) and "Look at this" when not.
- **Firewall rules** that allow Deck's program in (read from the firewall policy in the registry). Deck's own two rules are Ok; any other rule for Deck's program is Look.
- **Scheduled tasks** in the `\Deck\` task folder. If Windows will not let Deck read that folder (needs administrator) the row says Unknown instead of guessing.
- **Services** whose program sits in Deck's folder. Deck installs none, so any is Look.

It writes nothing and starts no program (a test fails if the file gains a write or a launch call). The tests run on made-up tables: remote off shows no phone listener, a share link adds and removes its row, an unexpected socket is Look, an unreadable task folder is Unknown.

Settings > About shows it. Not done: PawnIO/seal/secrets rows, paired-device ages (X-07), and the "What Deck contacts" outbound list. Live run on a real PC is Gated.

### Changing something here

- **A new network-reachable action** goes into the caller's allow-list (`remote::handle`, the beam
  request handlers) with a test that a forbidden caller is refused.
- **A new file operation in a user-writable folder from the elevated process** goes through
  `fsguard` (`open_for_user`, `write_for_user`, `move_for_user`, `Dir`), never `std::fs` by path.
- **A new setting that changes hardware behaviour** goes into `seal::hardware_part` (or `seal::parts`).
- **A new vendor DLL** is loaded with `util::load_trusted_dll`.
