# Chordsmith releases

Installers for **Chordsmith**, a music workbench for musicians and music leaders: open a Score,
a PDF or a Recording, see its chords, Tonic sol-fa and staff notation, transpose it and practise
with it.

This repository holds only the installers and the update information that installed copies of
Chordsmith check. There is no source code here. Download from
[**Releases**](https://github.com/BoatengPeter/chordsmith-releases/releases).

## Checking a download is genuine

Every release has an `update.json` signed with Chordsmith's update key
(`update.json.minisig`). Installed copies check the signature before offering an update. To
check it yourself with [minisign](https://jedisct1.github.io/minisign/):

```
minisign -Vm update.json -P RWS2lxoE64zI1HiyBC7bmQMNg5qD39Jvdnr9sKjEKhm0tZi9oT+9MYCa
```

# Installing Chordsmith

Chordsmith runs on Windows, macOS and Linux. This page takes you through it step by step:
which file to download, what to click, the warnings you'll see and how to get past them, and
what to do if something goes wrong.

Everything Chordsmith needs comes in the one download (its **Core pack**): the parts that read
Scores and PDFs, draw staff notation, find chords and play the music. You don't install
Python, Java or anything else first, and after installing you can open a MusicXML Score, a PDF
or a Song and play it straight away, with no internet. The one exception is MuseScore files
(`.mscz`, `.mscx`): Chordsmith opens them through your own copy of
[MuseScore](https://musescore.org) (see Opening a Score).

## Find the right file for your computer

| Your computer | The file to download | How to tell |
| --- | --- | --- |
| Windows 10 or 11 | `chordsmith_<version>_x64-setup.exe` | Almost every Windows PC |
| Mac with Apple silicon (M1, M2, M3, M4) | `Chordsmith_<version>_aarch64.dmg` | **Apple menu → About This Mac** says "Chip: Apple M…" |
| Mac with an Intel processor | none yet | "About This Mac" says "Processor: … Intel": see [Intel Macs](#intel-macs) |
| Linux: Ubuntu, Debian, Linux Mint, Pop!_OS | `chordsmith_<version>_amd64.deb` | Your system installs `.deb` files |
| Linux: any other | `chordsmith_<version>_x86_64.AppImage` | Runs on almost any Linux, nothing installed |

**Where to download:** open the Chordsmith release page you were given (a page on GitHub with
the version's name). Scroll down to **Assets** and click the file for your computer; your
browser saves it in your **Downloads** folder. Only install a file from Chordsmith's own
release page.

### How much space it needs

| | Download | On your disk after installing |
| --- | --- | --- |
| Windows | 181 MB | 570 MB |
| Mac | 293 MB | 544 MB |
| Linux (.deb) | 329 MB | 839 MB |
| Linux (AppImage) | 316 MB | the file itself (it runs from it) |
| Optional extras (**Packs**), each downloaded only when you first use its feature, after asking | up to about 400 MB in all | the same |

The Packs are the **beat finder** (83 MB, for finding the beats of a recording), the
**Singers** that sing a voice in Tonic sol-fa (262 MB) and the **Stem separator** (55 MB, for
splitting a recording into voices and instruments). See [First start](#first-start).

### Why your computer warns you

Chordsmith's installers aren't signed by a publisher yet (that is a paid certificate), so
Windows and macOS warn you the first time, as they do for any program they don't know. **This
is expected.** The steps below say exactly what to click. Nothing about your music or you is
sent anywhere.

## Install it

### Windows

1. **Download** `chordsmith_<version>_x64-setup.exe`. If your browser warns that the file
   "isn't commonly downloaded", keep it: in **Edge**, click **…** beside the download, then
   **Keep**, then **Show more**, then **Keep anyway**; in **Chrome**, click **Keep**.
2. **Open** the file (in your browser's downloads, or double-click it in the **Downloads**
   folder).
3. Windows shows a blue box: **"Windows protected your PC"**. Click **More info** (the small
   words under the message), then the **Run anyway** button that appears.
4. The installer opens. Follow it (it asks only where to install; the suggested place is
   right) and click **Install**, then **Finish**. It installs for you alone, in your own user
   folder, so it doesn't ask for an administrator password.
5. Open **Chordsmith** from the **Start** menu (type "Chordsmith").

Double-clicking a `.chordsmith` Song or a MusicXML Score now opens it in Chordsmith (a
MuseScore file too, when MuseScore is installed). If Windows asks which app to use, choose
Chordsmith.

### Mac (Apple silicon)

Needs macOS 11 (Big Sur) or later.

1. **Download** `Chordsmith_<version>_aarch64.dmg` and double-click it in **Downloads**. A
   window opens showing **Chordsmith** and an **Applications** folder.
2. **Drag Chordsmith onto Applications.** Wait for the copying to finish, then close the window
   and eject the "Chordsmith" disk in the Finder sidebar.
3. Open **Applications** and double-click **Chordsmith**. macOS says it **"can't check
   Chordsmith for malicious software"** (or "Apple could not verify Chordsmith…"). Click
   **Done** (not **Move to Bin**).
4. Open **System Settings** (Apple menu) → **Privacy & Security**. Scroll down to the
   **Security** part: it says "Chordsmith was blocked…". Click **Open Anyway**, then
   **Open Anyway** again and type your Mac's password.
5. Chordsmith opens. From now on it opens normally, with no warning.

On **macOS 14 (Sonoma) or earlier** there's a shortcut instead of steps 3 and 4: in
Applications, **right-click** (or Control-click) **Chordsmith**, choose **Open**, then click
**Open** in the box that appears.

On a Mac, double-clicking a Song or Score in Finder starts Chordsmith but doesn't open the file
yet. Use **Open a Score…** or drop the file on Chordsmith's window.

#### Intel Macs

There's no build for Intel Macs yet. If yours is one ("About This Mac" says "Processor …
Intel"), ask for an Intel build: it is one setting away and can be made on request.

### Linux (.deb)

For Ubuntu, Debian, Linux Mint, Pop!_OS and others.

1. **Before you install**, add the video players Chordsmith's Video tile uses (they are your
   system's own; skip this if you won't play videos in Chordsmith). Open **Terminal** and run:

   ```sh
   sudo apt update
   sudo apt install libwebkit2gtk-4.1-0 gstreamer1.0-plugins-good gstreamer1.0-libav
   ```

   The first plays YouTube links, the second `.webm` videos, the third `.mp4` and `.mov` files.
2. **Download** `chordsmith_<version>_amd64.deb`.
3. **Install it:** double-click it in **Downloads** to open your software installer and click
   **Install** (it asks for your password), or in Terminal, in your Downloads folder, run
   `sudo apt install ./chordsmith_<version>_amd64.deb`. Either way, anything else it needs
   is installed with it.
4. Open **Chordsmith** from your applications menu.

Double-clicking a `.chordsmith` Song or a MusicXML Score opens it in Chordsmith, or right-click
it and choose **Open With → Chordsmith**.

### Linux (AppImage)

For any Linux. Nothing is installed: Chordsmith runs from the one file.

1. **Download** `chordsmith_<version>_x86_64.AppImage`. Move it somewhere you'll keep it, such
   as an `Applications` folder in your home folder.
2. **Make it runnable:** right-click it, choose **Properties → Permissions**, and tick **Allow
   executing file as program** (the words differ a little between desktops). Or, in Terminal,
   in its folder: `chmod +x chordsmith_<version>_x86_64.AppImage`.
3. **Double-click** it to start Chordsmith.

An AppImage doesn't put itself in your applications menu. A tool such as **AppImageLauncher**
or **Gear Lever** does that, and then double-clicking a Song or Score opens it in Chordsmith
too; without one, use **Open a Score…** or drop files on the window. For videos, install the
video players from step 1 of the .deb (on Fedora:
`sudo dnf install webkit2gtk4.1 gstreamer1-plugins-good gstreamer1-plugin-libav`; on Arch:
`sudo pacman -S webkit2gtk-4.1 gst-plugins-good gst-libav`).

The Video tile sits inside Chordsmith's window on nearly every desktop. On a Wayland desktop
without XWayland (or with **Settings → Layout → Native Wayland window** on) the video plays in
a window of its own (see Playing a Song's video).

## Only one Chordsmith at a time

Opening Chordsmith again while it is open brings its window to the front rather than starting
a second copy.

## First start

Chordsmith opens on its **Start** page. **Open a Score…** opens a MusicXML file, a MuseScore
file, a PDF or a photo of a Score; **Open a Recording…** opens an audio or video file. Your
Songs are saved as `.chordsmith` files in your **Songs folder** (`Documents/Chordsmith` unless
you choose another in **Settings → Files**).

Some features need a **Pack** the first time you use them: finding a recording's beats, hearing
a voice sung in Tonic sol-fa, and making stems. Chordsmith **asks first**, showing the size,
roughly how long it takes and the free space; **Download** fetches it (you can cancel it in the
Jobs tab), **Not now** leaves it. Nothing is downloaded without asking, and everything else
works offline. **Settings → Models** lists the Packs, with **Remove** to free the space.

## Updating

Chordsmith can tell you when a newer version is out, and **never downloads one without
asking**:

- When your computer is online, Chordsmith looks for a newer version once when it starts. If
  there is one, a message in the bottom right says so, with its download size: **Download**
  or **Later**. Later puts it away until the next start.
- **Download** shows its progress in the Jobs tab, where you can cancel it. When it's done:
  - on **Windows** and with the **AppImage**, press **Restart to update**: Chordsmith closes,
    the new version installs itself and opens;
  - with the **.deb**, press **Install update…**: your software installer opens it and asks
    for your password;
  - on a **Mac**, press **Install update…**: the new DMG opens; drag Chordsmith onto
    Applications and choose **Replace**.
- The first time the new version opens, it says "Updated to Chordsmith …" with **View release
  notes**.
- **Help → Check for updates** looks straight away and tells you what it found.
- To stop the check at start, turn off **Settings → Help & privacy → Check for updates**.

Updating never touches your Songs or settings. Each update is checked before it's installed:
the list of versions is signed by Chordsmith's key and each download by its checksum, so a
changed file is refused.

## Uninstalling

Uninstalling removes the program and its Core pack. **Your Songs are never removed**: they are
files in your Songs folder (`Documents/Chordsmith` unless you chose another in Settings), and
they stay where they are.

- **Windows:** **Settings → Apps → Installed apps** → **Chordsmith** → **…** → **Uninstall**
  (on Windows 10: **Settings → Apps → Chordsmith → Uninstall**). The uninstaller offers
  **Delete the application data**: ticked, it also removes Chordsmith's settings, downloaded
  Packs and cache (the `BoatengPeter\Chordsmith` folders below). It never touches your Songs.
- **Mac:** quit Chordsmith and drag it from **Applications** to the **Bin**.
- **Linux (.deb):** in Terminal, `sudo apt remove chordsmith` (or remove it in your software
  centre).
- **Linux (AppImage):** delete the AppImage file (if AppImageLauncher or Gear Lever added it,
  remove it there first).

Chordsmith also keeps its own files outside the program: its **settings**, its **data** (the
downloaded **Packs**, in `models/`, and the work files of reading PDFs) and its **cache** (logs,
Sung sol-fa and Stems, which it can always make again). Uninstalling leaves them (except the
Windows box above), so a reinstall picks up where you left off. Delete these folders too if you
want them gone (first check your Songs folder isn't inside one of them: on a computer without
a Documents folder, Chordsmith keeps Songs in its data folder):

| | Settings | Data and Packs | Cache and logs |
| --- | --- | --- | --- |
| Windows | `%APPDATA%\BoatengPeter\Chordsmith\config` | `%APPDATA%\BoatengPeter\Chordsmith\data` | `%LOCALAPPDATA%\BoatengPeter\Chordsmith\cache` |
| Mac | `~/Library/Application Support/com.BoatengPeter.Chordsmith` (both) | | `~/Library/Caches/com.BoatengPeter.Chordsmith` |
| Linux | `~/.config/chordsmith` | `~/.local/share/chordsmith` | `~/.cache/chordsmith` |

To open one: on Windows, paste the path into the File Explorer address bar; on a Mac, in
Finder choose **Go → Go to Folder…** and paste it; on Linux, paste it into your file manager's
location bar (Ctrl+L).

## If it won't start

**First, the log.** Chordsmith writes what happened to its log, in the "Cache and logs" folder
above (`chordsmith.log.<date>`). If Chordsmith opens but something fails, **Help → Copy
diagnostics** copies a summary (no Songs, no file names) to paste into a message. If it shows a
"Chordsmith couldn't start" page, that page says why and has a button to open the logs folder.

**Windows**

- **Nothing happens, or "Windows protected your PC" with no Run anyway:** click **More info**
  first; Run anyway appears under it. If your organisation's PC blocks unknown programs
  entirely, it needs an administrator.
- **Your antivirus removed or blocked it:** restore it from the antivirus's quarantine and
  allow it (it is flagged only because it isn't signed), then install again.
- **"…dll was not found" or it closes at once:** uninstall and install again. If it still
  happens, install Microsoft's **Visual C++ Redistributable (x64)** from Microsoft's site.

**Mac**

- **"Chordsmith is damaged and can't be opened. You should move it to the Bin":** macOS is
  holding the download's quarantine on it. Open **Terminal** (Applications → Utilities) and
  paste this line, then press Return and open Chordsmith again:

  ```sh
  xattr -dr com.apple.quarantine /Applications/Chordsmith.app
  ```

- **No "Open Anyway" in Privacy & Security:** try to open Chordsmith once first (step 3 of
  the Mac steps); the button appears for about an hour after that.
- **Chordsmith opens, but reading a Score or a PDF fails:** run the Terminal line above too;
  the parts inside Chordsmith that read Scores are blocked the same way.
- **"You can't open the application “Chordsmith” because this application is not supported
  on this Mac":** it is an Intel Mac (see [Intel Macs](#intel-macs)).

**Linux**

- **The AppImage does nothing when double-clicked:** make it runnable (step 2 of the AppImage
  steps). If it still doesn't start, run it from Terminal to see why; "FUSE" in the message
  means installing `libfuse2` (`libfuse2t64` on Ubuntu 24.04 and later), or run it with
  `--appimage-extract-and-run`.
- **The .deb won't install ("dependency problems"):** install it with
  `sudo apt install ./chordsmith_<version>_amd64.deb`, which fetches what it needs, rather
  than `dpkg -i`.
- **The Video tile says a package is missing:** install the video players (step 1 of the .deb
  steps); everything else works without them.

**Everywhere**

- **It opens, then MP3 export is greyed out:** on Linux install `libmp3lame0`; on Windows and
  Mac reinstall Chordsmith (the MP3 encoder comes with it).
- **A Pack's download fails:** check your internet connection and press **Try again** in the
  Jobs tab; it carries on where it stopped.
