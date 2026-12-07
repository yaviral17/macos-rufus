<h1 align="center">🖥️ macos-rufus — Rufus for Mac</h1>

<!-- <p align="center">
  <a href="#-quick-start"><img src="assets/rufus-for-mac-bootable-usb-creator.jpg" width="820" alt="macos-rufus, the Rufus for Mac: create bootable Windows 11, Windows 10 and Linux USB drives on macOS"></a>
</p> -->

<p align="center">
  <strong>The free, open-source Rufus alternative for macOS.</strong><br>
  Create bootable <strong>Windows 7 / 8.1 / 10 / 11</strong> and <strong>Linux</strong> (Ubuntu, Arch, Kali, Pop!_OS, Omarchy) USB drives directly from your Mac.<br>
  No VMs, no Boot Camp, no Windows PC needed. Terminal app <em>and</em> point-and-click GUI.
</p>

<p align="center">
  <a href="https://github.com/yaviral17/macos-rufus/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/yaviral17/macos-rufus?style=flat-square&logo=github&label=Stars&color=yellow"></a>
  <a href="https://github.com/yaviral17/macos-rufus/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/yaviral17/macos-rufus?style=flat-square&label=Release"></a>
  <a href="#-quick-start"><img alt="Install with Homebrew" src="https://img.shields.io/badge/Homebrew-brew%20install-FBB040?style=flat-square&logo=homebrew&logoColor=white"></a>
  <a href="https://github.com/sponsors/yaviral17"><img alt="Sponsor on GitHub" src="https://img.shields.io/github/sponsors/yaviral17?style=flat-square&logo=githubsponsors&logoColor=white&label=Sponsor&color=EA4AAA"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green?style=flat-square"></a>
</p>

<p align="center">
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-000000?style=flat-square&logo=apple&logoColor=white">
  <img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Windows 7 to 11" src="https://img.shields.io/badge/Windows-7%20%7C%208.1%20%7C%2010%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white">
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white">
  <img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white">
  <img alt="Kali Linux" src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white">
  <img alt="Pop!_OS" src="https://img.shields.io/badge/Pop!__OS-48B9C7?style=flat-square&logo=popos&logoColor=white">
</p>

<p align="center">
  <a href="#-quick-start">Install</a> ·
  <a href="#-features">Features</a> ·
  <a href="#%EF%B8%8F-gui-app">GUI app</a> ·
  <a href="#-step-by-step-usage-cli">Usage</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="#-troubleshooting">Troubleshooting</a> ·
  <a href="#-support-the-project">Sponsor</a>
</p>

<p align="center">
  <a href="https://star-history.com/#yaviral17/macos-rufus&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=yaviral17/macos-rufus&type=Date&theme=dark">
      <img width="600" alt="macos-rufus GitHub star history chart" src="https://api.star-history.com/svg?repos=yaviral17/macos-rufus&type=Date">
    </picture>
  </a>
</p>

> [!TIP]
> ⭐ **If macos-rufus saved you a trip to a Windows PC, please [star the repo](https://github.com/yaviral17/macos-rufus/stargazers).** It's free, takes one click, and is the main way other Mac users find this tool.

---

## 📌 What Is This?

**macos-rufus** is an open-source tool for macOS that turns a Windows ISO, a Linux ISO, or a raw `.img` disk image into a bootable USB drive. It's what [Rufus](https://rufus.ie) does on Windows, rebuilt for the Mac: it can **download the ISO for you**, handle the parts that make Windows USBs fail on macOS (the 4 GB `install.wim` limit and the legacy BIOS boot sector), and write Linux live USBs that boot on both UEFI and BIOS PCs.

<p align="center">
  <img src="assets/how-to-create-bootable-windows-linux-usb-on-mac.jpg" width="820" alt="How to create a bootable USB on Mac with macos-rufus: 1. pick or download a Windows or Linux ISO, 2. flash your USB, 3. boot any PC">
</p>

If you've ever searched for:

- *"Rufus for Mac"* / *"Rufus alternative macOS"* / *"Rufus Mac download"*
- *"How to create a bootable Windows USB on macOS"*
- *"Make a Windows 11 bootable USB from a Mac"*
- *"Create a Windows 10 / Windows 7 bootable USB on Mac"*
- *"Windows 11 install.wim too large for FAT32 Mac"*
- *"dd command Windows ISO Mac"* (hint: `dd` doesn't work for Windows ISOs)
- *"balenaEtcher Windows ISO not booting"*
- *"Make an Ubuntu / Kali / Arch Linux bootable USB on Mac"*
- *"How to install Windows from a Mac without Boot Camp"*

…you found the right tool.

---

## ✨ Features

### Windows bootable USB

| Feature | Details |
|---|---|
| **Windows 7, 8, 8.1, 10, 11 support** | UEFI and legacy BIOS boot from one USB |
| **Built-in Windows ISO downloader** | Windows 10/11: pick an edition and language and it fetches the real Microsoft ISO link, no Media Creation Tool needed. Windows 8.1 (x64/x86) and Windows 7 Professional also download from one menu |
| **Handles install.wim > 4 GB** | Splits oversized WIMs into `.swm` chunks, the #1 reason other tools fail with Windows 11 |
| **Windows 11 24H2+ solid WIM support** | Re-exports solid (LZMS) WIMs to a splittable format automatically, and checks for free space *before* the USB is erased |
| **Writes the Windows VBR boot sector** | Patches `boot/bootsect.dat` from the ISO onto the USB, which Windows 7 needs to boot on legacy BIOS |
| **Sets the MBR active partition flag** | Pure Python, with no `ms-sys` or other external tool. Force-unmounts the disk first so macOS can't block the write |
| **ISO auto-detection** | Detects UEFI vs legacy-only ISOs and warns when the target PC needs CSM enabled |
| **Parallel file copy** | 4-thread concurrent copy with 1 MB buffers to keep USB write bandwidth busy |

### Linux bootable USB & raw disk images

| Feature | Details |
|---|---|
| **One-click Linux ISO downloads** | Ubuntu 24.04 LTS, Arch Linux, Kali Linux, Pop!_OS 24.04 / 22.04 (Intel/AMD or NVIDIA), and Omarchy, all from official sources |
| **Live USB (DD) mode** | Hybrid ISOs are written byte-for-byte, so the USB boots on **both UEFI and legacy BIOS** and works for live sessions and installers |
| **Optional write verification** | Reads the drive back after writing to catch faulty USB sticks |
| **FAT32 file-copy mode** | For non-hybrid ISOs: UEFI-bootable FAT32 with your choice of **MBR or GPT** and a custom volume label |
| **Raw `.img` support** | Flash disk images such as the Tails USB image straight to the drive, with the partition table checked before anything is written |
| **Hybrid ISO mount fallback** | Ubuntu-style hybrid ISOs that macOS calls "no mountable file systems" are attached raw and mounted as ISO 9660 automatically |
| **Any Linux ISO** | Choose *"I already have an ISO file"* to flash other distros; macos-rufus detects Windows vs Linux on its own |

### Convenience & safety

| Feature | Details |
|---|---|
| **Native macOS GUI** | A PySide6 wizard (pick OS → download → pick USB → flash), buildable into a double-clickable `macos-rufus.app` |
| **Resumable downloads** | Quit mid-download and the next run offers to resume, even regenerating an expired Microsoft link automatically |
| **Managed download folder** | ISOs are saved to `~/Downloads/macos-rufus/isos` and reused on later runs instead of downloaded again |
| **Auto-updates** | Checks GitHub for a newer release (at most once a day) and updates itself via `brew upgrade` or `git pull`, whichever way you installed it |
| **Auto self-elevation** | Asks for your password itself, so you don't need to prefix `sudo` |
| **Auto-installs dependencies** | Missing `wimlib`? It offers to install it through Homebrew |
| **Drag-and-drop image path** | Drop your `.iso` or `.img` into the terminal or paste the path. Escaped spaces, quotes, `file://` links and bracketed-paste junk are cleaned up for you |
| **Safe by design** | Lists external drives only, shows an explicit warning, and needs your confirmation before any write |
| **Run logs** | Every run writes a timestamped log to `logs/`, which helps when filing bug reports |
| **Beautiful terminal UI** | Powered by `rich`: colour, tables, progress bars with speed and ETA |

---

## 🚀 Quick Start

### Option 1: Homebrew (recommended)

```bash
brew install yaviral17/macos-rufus/macos-rufus
```

Then run from anywhere:

```bash
macos-rufus
```

> `wimlib` is installed automatically as a dependency.

---

### Option 2: Run from source

**1. Prerequisites**

Install [Homebrew](https://brew.sh) if you haven't already. The script handles the rest.

> **Optional pre-install** (the script offers this automatically if it's missing):
> ```bash
> brew install wimlib   # needed for Windows 11 ISOs where install.wim > 4 GB
> ```

**2. Clone the repo**

```bash
git clone https://github.com/yaviral17/macos-rufus.git
cd macos-rufus
```

**3. Set up the Python virtual environment**

```bash
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

> The first time you use the automatic Windows 10/11 ISO downloader, the
> script offers to run `playwright install chromium` for you (one-time,
> ~150–300 MB). It's needed to get past Microsoft's download-page bot detection.

**4. Run it**

```bash
venv/bin/python3 rufus.py
```

> No `sudo` needed. The script detects that it needs root access and prompts for your password automatically.

---

## 🖱️ GUI App

Prefer a point-and-click app over the terminal? `gui.py` is a PySide6
(Qt) wizard built on the exact same `rufus.py` logic. OS selection,
resumable downloads, Linux live/file-copy modes, disk formatting and
boot-sector writing all behave the same; this just adds a windowed front-end.

**Run it from source:**

```bash
pip install -r requirements.txt   # includes PySide6
python3 gui.py
```

**Build it into a real double-clickable `macos-rufus.app`:**

```bash
pip install py2app
python3 setup.py py2app
open dist/macos-rufus.app
```

**How privileges work in the GUI:** unlike the CLI (which re-execs itself as
root immediately), the GUI app itself never runs as root. Only the final
"Flash Drive" step launches `rufus_worker.py`, a small script that does the
actual mounting/formatting/writing, as root via macOS's native
administrator-password dialog (the same one any signed installer uses). The
GUI window stays a normal, unprivileged process the whole time and just
watches that worker's progress.

The wizard flow: pick an OS → download or browse for an ISO/IMG (pause/resume
supported, same as the CLI) → pick a USB drive → choose Linux settings if
needed (live vs file-copy, verify, MBR/GPT, label) → confirm → watch it flash →
done. An incomplete download from a previous session is detected on launch
and offered for resume automatically.

---

## 📖 Step-by-Step Usage (CLI)

```
╭──────────────────────────────────────────────────────────────────────────────────────────╮
│ macos-rufus  —  Windows & Linux bootable USB creator                                     │
╰──── macOS · UEFI + Legacy BIOS · Win7/8/8.1/10/11 · Ubuntu/Arch/Kali/Pop!_OS/Omarchy ────╯
```

**Step 1: Pick an OS (or bring your own image)**

```
             Select Operating System
┏━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━┓
┃ #   ┃ OS                         ┃ Auto-download        ┃
┡━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━┩
│ 1   │ Windows 11                 │ Yes                  │
│ 2   │ Windows 10                 │ Yes                  │
│ 3   │ Windows 8.1                │ Yes                  │
│ 4   │ Windows 7                  │ Yes                  │
│ 5   │ Ubuntu                     │ Yes                  │
│ 6   │ Arch Linux                 │ Yes                  │
│ 7   │ Kali Linux                 │ Yes                  │
│ 8   │ Pop!_OS                    │ Yes                  │
│ 9   │ Omarchy                    │ Yes                  │
│ 10  │ I already have an ISO file │ No — manual ISO only │
└─────┴────────────────────────────┴──────────────────────┘
Select an OS: 1
```

- **Windows 10 / 11**: pick an edition and language, and the script fetches
  a real, direct ISO link from Microsoft (the same one behind the "no Media
  Creation Tool" trick) and downloads it into `~/Downloads/macos-rufus/isos`.
  - Getting the link means briefly driving a real (headless) Chromium
    browser, because Microsoft's link-generation API blocks plain HTTP
    requests with bot detection. The first time, you'll be asked to let
    Playwright download Chromium (one-time, ~150–300 MB).
- **Windows 8.1 / 7**: Microsoft no longer serves these, so they're
  downloaded from archived copies. Windows 7 still needs your own product key.
- **Ubuntu, Arch, Kali, Pop!_OS, Omarchy**: downloaded from each project's
  official mirror or release API, so you always get the current build.
- For every download: if a matching ISO was downloaded before, you're offered
  it first; if a download was interrupted, the next run offers to resume it.
- **"I already have an ISO file"**: point it at any Windows or Linux `.iso`,
  or a raw `.img` disk image:

```
Path to ISO or IMG file: /Users/you/Downloads/Win11_24H2_English_x64.iso
```

Drag and drop the `.iso` or `.img` file from Finder into the terminal, or paste its path. Escaped spaces (`My\ ISOs`), quoted paths and `file://` links are handled automatically, and arrow keys work for fixing typos. Raw `.img` files (such as the Tails USB image) are written byte-for-byte in DD mode; they are not mounted or copied as files. Verify the image's checksum with its distributor before flashing.

**Step 2: Pick your USB drive**

```
┌───────────────────────────────────────────────────────────┐
│                    Detected USB Drives                    │
├───┬──────────────┬────────────────────┬────────┬─────────┤
│ # │ Device       │ Name               │   Size │ Bus     │
├───┼──────────────┼────────────────────┼────────┼─────────┤
│ 1 │ /dev/disk4   │ SanDisk Ultra USB  │ 32.0 GB│ USB     │
│ 2 │ /dev/disk5   │ Kingston DataTrav… │ 64.0 GB│ USB     │
└───┴──────────────┴────────────────────┴────────┴─────────┘

Select USB drive number: 1
```

**Step 3: Image detection**

macos-rufus works out whether the image is Windows or Linux on its own.

- **Linux ISO / IMG**: you'll see the volume label, size, whether it's
  raw-writable (hybrid) and whether it has UEFI boot files. Hybrid images
  default to **live USB (DD) mode** (boots on UEFI + BIOS), with an optional
  read-back verification. Non-hybrid ISOs use **FAT32 file-copy mode**
  (UEFI only), where you can pick MBR or GPT and the volume label.
- **Windows ISO**: goes through the Windows pipeline below.

**Step 4: Confirm**

```
WARNING: /dev/disk4 (SanDisk Ultra USB, 32.0 GB) will be completely erased.
Proceed? [y/N]:
```

**Step 5: Sit back**

For a Windows ISO, the tool will:

1. Mount the ISO read-only via `hdiutil` and detect UEFI / legacy boot support
2. Pre-flight check: make sure a solid WIM can be re-exported *before* erasing anything
3. Erase and format the USB as FAT32 + MBR
4. Set the MBR active partition flag (legacy BIOS boot requirement)
5. Write the Windows FAT32 VBR from `boot/bootsect.dat` in the ISO (Win7 support)
6. Copy all boot files in parallel (4 threads, 1 MB buffers) with a live progress bar
7. Copy `install.wim` in 4 MB chunks with speed + ETA, or split it automatically if > 4 GiB
8. Flush writes, unmount cleanly, and print a summary with the time taken and log path

```
  Property                              Value
  UEFI boot (efi/boot/bootx64.efi)     Yes
  Legacy BIOS boot (bootmgr)           Yes
  VBR source (boot/bootsect.dat)       Yes
  Detected type                        Windows 8.1 / 10 / 11
```

For Windows 7 ISOs, you'll see a warning to enable CSM/Legacy Boot on the target PC.

---

## 🆚 macos-rufus vs Other Tools on Mac

| | **macos-rufus** | Rufus | balenaEtcher | Boot Camp Assistant | Ventoy |
|---|---|---|---|---|---|
| Runs on macOS | ✅ | ❌ Windows only | ✅ | ✅ Intel Macs only | ❌ Windows/Linux only |
| Bootable **Windows 10/11** USB from a Mac | ✅ | — | ❌ raw-writes the ISO, so it won't boot | ⚠️ limited, depends on macOS version | — |
| Splits `install.wim` > 4 GB for FAT32 | ✅ | ✅ | ❌ | ⚠️ | — |
| Windows 7 legacy BIOS boot sector | ✅ | ✅ | ❌ | ❌ | — |
| Linux live USB | ✅ | ✅ | ✅ | ❌ | ✅ |
| Downloads the ISO for you | ✅ Windows + Linux | ✅ Windows | ❌ | ❌ | ❌ |
| Free & open source | ✅ MIT | ✅ GPL | ✅ Apache | ❌ | ✅ GPL |

---

## ⚙️ How It Works (Technical)

### Why not just use `dd` or balenaEtcher?

Linux ISOs are usually *hybrid* images, which `dd` (and Etcher) write byte-for-byte and which boot fine. macos-rufus does the same for them in live USB mode. **Windows ISOs are not hybrid**, so writing one with `dd` or Etcher produces a USB that won't boot. You need to:

1. Format the USB with a real partition table (MBR) and filesystem (FAT32)
2. Copy the ISO *contents*, not the ISO image itself
3. Write the correct boot sector code so BIOS knows how to start Windows

### The 4 GiB problem

FAT32 has a hard per-file limit of 4,294,967,295 bytes (~4 GiB). Windows 11's `install.wim` often exceeds this. Most tools fail silently here.

**macos-rufus** detects this automatically and uses `wimlib-imagex split` to break the WIM into 3,800 MB chunks (`install.swm`, `install2.swm`, …). The Windows installer reassembles split WIM files natively, so there are no extra steps on the target machine.

Newer Windows 11 ISOs (24H2+) store `install.wim` as a *solid* WIM, which wimlib can't split directly. In that case macos-rufus first re-exports it to a regular (LZX) WIM in a temporary folder, then splits it. This takes a few extra minutes and needs free space on your Mac roughly equal to the size of `install.wim`, which is checked before the USB is erased.

### Windows 7 legacy BIOS boot: the VBR problem

This is what breaks every other "copy files to USB" approach for Windows 7:

1. **MBR active partition flag**: the MBR partition table entry must have byte 0 set to `0x80` (bootable). The script force-unmounts the disk and writes this directly into the raw MBR using Python's `struct`, with no external tool. It's only set when the ISO ships `boot/bootsect.dat`, since that's the only case where legacy BIOS boot via the VBR applies.

2. **Windows FAT32 VBR**: `diskutil` formats the partition with a generic FAT32 Volume Boot Record. Legacy BIOS reads the VBR to find `bootmgr`, but the generic VBR doesn't know about Windows. Every Windows ISO ships `boot/bootsect.dat`, the exact VBR code Windows needs. The script reads it, merges it with the existing FAT32 BPB (bytes 3–89, which hold filesystem metadata and must be preserved), and writes the merged sector back to the raw partition device.

   ```
   FAT32 boot sector layout (512 bytes):
     [0-2]    jump instruction     ← from bootsect.dat
     [3-89]   FAT32 BPB            ← preserved from diskutil format
     [90-511] Windows boot code    ← from bootsect.dat
   ```

This needs no `ms-sys`, no Wine and no Windows machine, just the ISO itself.

### Linux: live (DD) mode vs file-copy mode

- **Live / DD mode**: for hybrid ISOs and raw `.img` files. The image is written to `/dev/rdiskN` in 4 MB chunks, exactly like `dd bs=4m`, then optionally read back and compared byte-for-byte. The result boots on UEFI and legacy BIOS.
- **File-copy mode**: for non-hybrid ISOs that ship UEFI boot files. The USB is formatted as FAT32 (MBR or GPT) with the ISO's volume label, because distros like Arch find their files by label, and the contents are copied over. UEFI boot only.

### Partition scheme: MBR vs GPT (Windows)

MBR + FAT32 is chosen deliberately:

- **UEFI systems** boot via `efi/boot/bootx64.efi` (all modern Windows ISOs), which works on FAT32 + MBR
- **Legacy BIOS systems** boot via MBR → VBR → `bootmgr`, which requires the MBR scheme
- GPT + FAT32 works on pure UEFI but breaks on BIOS, so MBR is the universally safe default

### Supported operating systems

| OS | UEFI boot | Legacy BIOS boot | Notes |
|---|---|---|---|
| Windows 7 | ❌ most ISOs | ✅ via VBR write | Enable CSM on modern PCs |
| Windows 8 / 8.1 | ✅ | ✅ | Full support |
| Windows 10 | ✅ | ✅ | Full support |
| Windows 11 | ✅ | ✅ | `install.wim` auto-split if > 4 GiB, solid WIMs handled |
| Ubuntu, Kali, Pop!_OS, Arch, Omarchy | ✅ | ✅ | Live USB (DD) mode |
| Other hybrid Linux ISOs / `.img` | ✅ | ✅ | Live USB (DD) mode |
| Non-hybrid Linux ISOs | ✅ | ❌ | FAT32 file-copy mode |

### Tools used under the hood

| Tool | Source | Purpose |
|---|---|---|
| `hdiutil` | macOS built-in | Mount ISO as a read-only volume |
| `diskutil` | macOS built-in | List disks, erase, format, mount/unmount |
| `wimlib-imagex` | Homebrew (`wimlib`) | Split / re-export `install.wim` > 4 GiB |
| `rich` | pip | Terminal UI: progress bars, tables, colour |
| `PySide6` | pip | Native GUI app |
| `playwright` | pip | Headless Chromium to get Microsoft's Windows 10/11 ISO links |
| Python `readinto` | stdlib | Chunked WIM copy into a reused buffer, with no per-chunk allocation |
| Python `ThreadPoolExecutor` | stdlib | Parallel boot file copy across 4 threads |
| Python `struct` | stdlib | Write MBR active flag + merge VBR sectors |

---

## 🔧 Requirements

| Requirement | Version |
|---|---|
| macOS | 12 Monterey or later (tested on Ventura, Sonoma, Sequoia) |
| Python | 3.11+ (only for source installs; Homebrew handles it for you) |
| Homebrew | Any recent version (for wimlib auto-install) |
| USB drive | 8 GB minimum for Windows 7/8/10 and most Linux distros, 16 GB for Windows 11 |

---

## 📥 Getting the ISO

The easiest way is to let macos-rufus download it for you (Step 1 above). If
you'd rather download manually, use the official pages:

- **Windows 11**: [microsoft.com/software-download/windows11](https://www.microsoft.com/software-download/windows11)
- **Windows 10**: [microsoft.com/software-download/windows10ISO](https://www.microsoft.com/software-download/windows10ISO)
- **Ubuntu**: [ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)
- **Arch Linux**: [archlinux.org/download](https://archlinux.org/download/)
- **Kali Linux**: [kali.org/get-kali](https://www.kali.org/get-kali/)
- **Pop!_OS**: [system76.com/pop](https://system76.com/pop/)

> **Tip for macOS users:** Microsoft's download page sometimes redirects to the Media Creation Tool (a Windows-only exe). In Safari, go to **Develop → User Agent → change to any non-Windows browser** and the direct ISO download link appears.

---

## 🔄 Updating

macos-rufus checks GitHub for a newer release on startup (cached for 24h, so
it won't slow down every run) and offers to update itself in place: via
`brew upgrade` if you installed it with Homebrew, or `git pull` if you're
running from a cloned checkout. In the GUI, the same check runs quietly on
launch and shows a dismissible banner when an update is available, plus a
**Help → Check for Updates...** menu item to check on demand.

```
python3 rufus.py --check-update   # just check, don't apply
python3 rufus.py --update         # check and update if available
python3 rufus.py --version        # print the installed version
```

If the script can't tell how it was installed, or the install directory has
local changes, it won't touch anything. It just prints the update URL so
you can grab it manually.

See the [releases page](https://github.com/yaviral17/macos-rufus/releases) for the changelog.

---

## ❓ FAQ

### Is there a Rufus for Mac?

Rufus itself only runs on Windows. **macos-rufus** is the closest Mac equivalent: a free, open-source tool that creates bootable Windows and Linux USB drives on macOS, including the Windows-specific fixes (WIM splitting, boot sector writing) that Rufus does.

### How do I create a bootable Windows 11 USB on a Mac?

Install with `brew install yaviral17/macos-rufus/macos-rufus`, run `macos-rufus`, pick **Windows 11**, choose your USB drive and confirm. It downloads the official ISO, splits the oversized `install.wim`, and writes a USB that boots on UEFI and legacy BIOS PCs.

### Why doesn't my Windows USB made with balenaEtcher or `dd` boot?

Windows ISOs aren't hybrid images, so writing them byte-for-byte doesn't produce a bootable drive. The USB has to be formatted as FAT32, the files copied over, and the Windows boot sector written. macos-rufus does all three. See [How It Works](#%EF%B8%8F-how-it-works-technical).

### Can I make a Linux live USB (Ubuntu, Kali, Arch) on my Mac?

Yes. Pick the distro from the menu to download it, or choose *"I already have an ISO file"* for any other distro. Hybrid ISOs are written in live USB mode and boot on both UEFI and BIOS machines.

### Do I need Boot Camp, a VM or a Windows PC?

No. Everything runs natively on macOS using built-in tools (`diskutil`, `hdiutil`) plus `wimlib`.

### Does it work on Apple Silicon (M1/M2/M3/M4) Macs?

macos-rufus is plain Python plus built-in macOS tools, with no Intel-only components. Keep in mind the USB it creates is for installing Windows or Linux on a **PC**; Apple Silicon Macs themselves can't boot Windows from a USB drive.

### Will it erase my Mac's internal drive?

No. Only external drives are listed as targets, and nothing is written until you confirm the exact drive by name and size. The selected USB drive **is** completely erased, so back it up first.

### Is macos-rufus free?

Yes, it's MIT-licensed and free forever. If it helped you, [starring the repo](https://github.com/yaviral17/macos-rufus) or [sponsoring the developer](https://github.com/sponsors/yaviral17) keeps it maintained.

---

## 🩺 Troubleshooting

### "No external USB drives detected"

- Confirm the drive appears in Finder or Disk Utility
- Try a different USB port or cable
- Run `diskutil list` to verify macOS sees it

### "install.wim splitting fails"

- Run `brew install wimlib` manually and retry
- Check free disk space: the split writes chunks to the USB as it goes, and solid WIMs (Win 11 24H2+) need temporary space on your Mac too
- Garbled box-drawing characters (`â macos-rufus â`) mean your terminal isn't using UTF-8; run `export LANG=en_US.UTF-8` first

### "USB not booting on target machine"

1. Enter the BIOS/UEFI boot menu (`F12`, `F2`, `Esc`, or `Del` on boot)
2. For Windows 8.1/10/11 and Linux, select the USB under **UEFI** boot entries
3. Disable **Secure Boot** if Windows Setup or the Linux installer won't launch (re-enable it after install)
4. For Windows 7 or older PCs, enable **CSM / Legacy Boot** in BIOS
5. For Linux in file-copy mode, only UEFI boot is supported. Use a hybrid ISO for live (DD) mode if you need legacy BIOS

### "Verification failed near byte …"

The data read back from the USB didn't match the image. That usually means a
faulty or counterfeit USB stick. Try a different drive.

### "Automatic download failed" / "Sentinel marked this request as rejected"

Microsoft's link-generation API is protected by bot detection that blocks
plain HTTP requests. The script works around this by driving a real
headless Chromium browser through the actual download page instead. If you
still see this error:

- Make sure Playwright's Chromium is installed: `python3 -m playwright install chromium`
- Check that your internet connection can reach `microsoft.com` normally
- As a last resort, download the ISO manually (see [Getting the ISO](#-getting-the-iso)) and provide the path when prompted

### Pasted text shows `^[[200~` or `00~`, or a dropped path is "Not found"

These come from your terminal's *bracketed paste* mode, which wraps pasted
text in hidden markers. macos-rufus turns the mode off while it's asking a
question and strips any markers that still get through. If you still see
them, update to the latest version. If a path is still reported as not found,
the error message shows it in quotes exactly as it was received, so any stray
characters are visible. Please include that line in a bug report.

### "hdiutil: attach failed" / "no mountable file systems"

- Hybrid Linux ISOs (Ubuntu etc.) that macOS reports as "no mountable file
  systems" are handled automatically: macos-rufus retries by attaching the image
  without mounting and mounting the raw device as ISO 9660
- Verify the ISO isn't corrupted: check its SHA256 against the published hash
- Check the ISO isn't already mounted (look in the Finder sidebar or `diskutil list`)

### Password prompt doesn't appear

Run it directly, without `sudo`:
```bash
# Homebrew install
macos-rufus

# Source install
venv/bin/python3 rufus.py
```
The script calls `sudo` internally via `os.execvp` and will prompt for your password.

### Still stuck?

Open an [issue](https://github.com/yaviral17/macos-rufus/issues/new/choose) and attach the log file from the `logs/` folder (its path is printed at the end of every run).

---

## 🛠️ Project Structure

```
macos-rufus/
├── rufus.py            # CLI tool + all shared logic (OS catalog, downloads, Windows/Linux disk ops)
├── rufus_worker.py     # Privileged flash worker used by the GUI (runs as root)
├── gui.py              # PySide6 GUI wizard, built on top of rufus.py
├── setup.py            # py2app config to build macos-rufus.app
├── requirements.txt    # Python dependencies
├── tests/              # pytest suite (WIM copy/split, MBR flag, IMG images, ISO mount fallback, terminal input)
├── logs/               # Per-run logs (created at runtime, not committed)
├── CONTRIBUTING.md     # How to set up, test and send a PR
├── SECURITY.md         # How to report vulnerabilities privately
└── README.md           # This file
```

---

## 🔒 Security & Safety

- **External-only disk listing**: internal drives are never shown as targets
- **Explicit confirmation** before any destructive operation
- **Read-only ISO mount**: the source ISO is never modified
- **Pre-flight checks**: image size vs drive size, and free space for solid-WIM re-export, are checked *before* the USB is erased
- **Self-elevation only when needed**: the CLI requests root via `sudo` transparently; there's no silent privilege escalation
- **GUI never runs as root**: only the disk-writing worker it launches does, via macOS's native administrator-password dialog, for just the flash step

Found a vulnerability? Please report it privately. See [SECURITY.md](SECURITY.md).

---

## 🤝 Contributing

Pull requests are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) first; tests run with `python -m pytest tests/` and must never touch real disks.

Good places to help:

- [ ] GPT + ExFAT/NTFS support for pure-UEFI Windows installs (removes the 4 GiB limit entirely)
- [ ] Progress bar for the WIM split operation (`wimlib-imagex split`)
- [ ] ISO SHA256 verification against published checksums
- [ ] Windows Server ISO support
- [ ] More Linux distros in the download menu (Fedora, Linux Mint, Debian…)

---

## 💖 Support the Project

macos-rufus is built and maintained by one developer in their free time, and it's free for everyone. If it saved you an afternoon (or a trip to borrow a Windows PC), here's how you can help:

- ⭐ **[Star the repo](https://github.com/yaviral17/macos-rufus/stargazers)**: it costs nothing and helps other Mac users find it
- 💖 **[Sponsor on GitHub](https://github.com/sponsors/yaviral17)**: even $1/month pays for test USB drives, Windows/Linux test hardware, and time to fix bugs fast
- 🐛 **[Report a bug or request a feature](https://github.com/yaviral17/macos-rufus/issues/new/choose)**
- 📣 **Share it** with anyone who's ever asked *"is there a Rufus for Mac?"*

<p align="center">
  <a href="https://github.com/sponsors/yaviral17"><img alt="Sponsor yaviral17 on GitHub" src="https://img.shields.io/badge/Sponsor%20on%20GitHub-%E2%9D%A4-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

---

## 👋 Connect with the Author

Built by **Aviral Yadav** ([@yaviral17](https://github.com/yaviral17)).

<p>
  <a href="https://aviral.lol"><img alt="Website" src="https://img.shields.io/badge/Website-aviral.lol-111111?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://x.com/Sudo_yavi"><img alt="Follow on X" src="https://img.shields.io/badge/X-@Sudo__yavi-000000?style=flat-square&logo=x&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/yaviral17"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-yaviral17-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/yaviral17"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-yaviral17-181717?style=flat-square&logo=github&logoColor=white"></a>
</p>

---

## 📄 License

MIT. See [LICENSE](LICENSE).

---

## 🙏 Acknowledgements

- [Rufus](https://rufus.ie): the original Windows tool this is inspired by
- [wimlib](https://wimlib.net): the open-source WIM library that makes Windows 11 USB creation possible on non-Windows systems
- [rich](https://github.com/Textualize/rich): beautiful terminal output for Python
- Everyone who has [contributed](https://github.com/yaviral17/macos-rufus/graphs/contributors) fixes, tests and features

---

<p align="center">
  Made for every Mac user who just wants to install Windows or Linux without hunting down a Windows machine first.<br>
  <strong>If it worked for you, <a href="https://github.com/yaviral17/macos-rufus">give it a ⭐</a>!</strong>
</p>

<p align="center">
  <sub><strong>macos-rufus</strong> · Rufus for Mac · Rufus alternative for macOS · Bootable Windows 11 USB on Mac · Windows 10 USB from macOS · Windows 7 USB Mac · Ubuntu bootable USB Mac · Kali Linux USB on macOS · Linux live USB Mac · balenaEtcher alternative for Windows ISOs · Create Windows USB without Boot Camp</sub>
</p>
