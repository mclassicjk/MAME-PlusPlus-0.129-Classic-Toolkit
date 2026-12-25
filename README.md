# MAME++ 0.129 Classic Toolkit

## About This Toolkit

This collection of lightweight, zero-dependency utilities was created specifically for **MAME++ 0.129**, widely regarded by arcade and fighting game purists as the ultimate build for running classic **Mortal Kombat** titles, revisions, and ROM hacks with maximum accuracy and responsiveness.

### Why These Tools Exist

Many users assume **MAME++ 0.129** is broken when features like `.inp` replay recording freeze mid-game or the in-game **Palette Setting** menu crashes the emulator. In reality, **the core emulation engine is 100% healthy and all of these features work properly under the hood**. The actual culprit is the graphical user interface (GUI) layered on top of the core, which introduces conflicts, crashes, and input/recording bugs when triggering these functions from the menus.

Furthermore, while external screen recorders like OBS capture compressed desktop frames with potential frame drops, **MAME's native recording engine captures true frame-accurate `.inp` inputs and raw pixel-perfect video directly from the emulation core** (essential for combo videos, speedruns, and authentic archival).

To bypass these GUI conflicts without bloating the emulator or sacrificing compatibility with classic hardware, I built this native console toolkit from the ground up for **MAME++ 0.129** and fellow **Mortal Kombat / classic arcade** enthusiasts. Every tool communicates directly with the healthy core engine and runs fast across **Windows XP through Windows 11**, even on legacy mechanical hard drives (HDDs).

## Included Utilities

* **Arcade Replay Manager (`1.0` & `1.1` / `v1` Lite & `v2` Standalone):** Bypasses GUI `.inp` recording freezes and playback quirks with direct core launching, binary header detection, live Disk Guard, automatic `2x` Nearest-Neighbor raw AVI alignment, completion alerts, and built-in MP4/MP3/FLAC media conversion.
* **ROM Manager:** Resolves GUI ROM-list detection issues by scanning, organizing, verifying, and cleanly separating available vs. unavailable arcade ROM sets directly.
* **Kaillera Server Manager:** Bypasses bugs and connection hassles in the graphical Kaillera window with a fast, reliable launcher and configuration manager for online netplay.
* **Palette Setting:** Prevents emulator crashes caused by the buggy GUI palette menu by providing direct, safe access to authentic arcade color palette adjustments across Windows XP through Windows 11.

## Screenshots

### Arcade Replay Manager (`1.0` & `1.1`)
![Arcade Replay Manager 1.0](Arkade_Replay_Manager_1.0.jpg)
![Arcade Replay Manager 1.1](Arkade_Replay_Manager_1.1.jpg)

### ROM Manager
![ROM Manager](ROM_Manager.jpg)

### Kaillera Server Manager
![Kaillera Server Manager](Kaillera_Server_Manager.jpg)

### Palette Setting
![Palette Setting](Palette_Studio.jpg)

## Two Ways to Get Started

* **1. Standalone Toolkit (Utilities Only):**
  Download the zero-dependency tools archive directly from the
       **[Releases Page](../../releases)** and drop your preferred builds (`V1 Compact` or `V2 Instant-Start` for `Windows XP–11` or `Windows 7–11`) straight into your existing **MAME++ 0.129** directory.

* **2. Complete Pre-Configured ARKADE KOMBAT KOMPLETE Package (2.4 GB):**
  Download the full pre-configured **MAME++ 0.129** collection—personally tuned and bundled with all four utilities, Kaillera netplay tools, and an extensive categorized Mortal Kombat arcade ROM archive ready to play out of the box:
  
  **[Download Complete MAME++ 0.129 Mortal Kombat Arcade Package (`ARKADE KOMBAT KOMPLETE.7z`)](https://archive.org/download/mame-0.129-classic-toolkit/ARKADE%20KOMBAT%20KOMPLETE.7z)**<br>

   *(or view the **[Internet Archive Project Page](https://archive.org/details/mame-0.129-classic-toolkit)**)*


