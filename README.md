Game Audio Tools
A suite of lightweight, standalone browser tools for game audio professionals — sound designers, audio leads, and QA engineers.
No installation. No backend. No dependencies. Each tool is a single .html file that runs entirely in the browser.

Tools:


🟡 SFX Renamer
Naming Convention Tool
Define a custom naming convention, load a batch of audio files, fill in the label fields, and apply the rename — directly on disk or as a ZIP archive. Designed for sound designers working under a lead-defined naming structure across different projects.


🟢 Wwise Session Analysis Tool
Profiler Performance & Loudness Analysis
Load a .txt export from the Audiokinetic Wwise Profiler and see the whole session on one screen: CPU, voices, memory, streaming and level over time, each value checked against your own limits, with the exact moment where a limit is exceeded. Add a .bnk to check the media budget, compare two sessions before and after a change, and read an estimate of the integrated loudness (ITU-R BS.1770 gating).

🟣 ASWG-R001 Loudness Compliance Tool
PlayStation Studios ASWG-R001 Compliance Checker
Verify average loudness compliance against the ASWG-R001 v1.2 recommendation across multiple gameplay sessions. Supports three input modes: Wwise Profiler .txt exports, Youlean Loudness Meter .csv exports, and manual entry. Produces a binary compliance verdict with full session statistics.

Usage
Each tool is self-contained. Download the .html file for the tool you need and open it in your browser.
Browser compatibility
All tools run in any modern browser. The SFX Renamer uses the File System Access API for direct file writing — supported on Chrome, Edge, Opera GX, Brave, and Arc. Firefox falls back to ZIP download.

Tech stack

Vanilla HTML + CSS + JavaScript
JetBrains Mono (Google Fonts — SFX Renamer and ASWG tools)
Barlow (embedded — Wwise tool)
Tabler Icons (ASWG tool)
JSZip (SFX Renamer — Firefox fallback only)


License
MIT — free to use, modify, and distribute.
