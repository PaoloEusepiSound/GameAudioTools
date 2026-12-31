# Wwise Session Analysis Tool

A standalone browser tool for game audio QA. Load the `.txt` file saved from the Audiokinetic Wwise Profiler and see whether a session stays within its budget and, when it does not, exactly where.

No installation. No server. One HTML file. It works offline, and your files never leave your computer.

![One session, with every value checked against its limit](screenshot_session.png)

---

## What it does

### Audit
On the left, each value against its limit, with a green, amber or red light:
- **CPU**: average and peak
- **Physical voices**
- **Media in memory** and **total Wwise RAM**
- **Output peak**
- **Integrated loudness** (estimate)

Click a value to jump to its worst moment and read why it is there.

### Session over time
In the middle, CPU, voices, memory, streaming and level on the same timeline. Red marks where a limit is exceeded. Move to read a moment, click to hold it, drag or scroll to zoom.

### Meters
On the right, the values at the moment you are reading.

### Compare
Press **Compare** and choose the earlier session, or drop two `.txt` files together: the older file becomes the earlier session. It is drawn in grey, and each value shows how much it changed.

![Two sessions compared, before and after a change](screenshot_compare.png)

The screenshots use demo data.

---

## How to export from Wwise Profiler

1. For loudness, open **Views > Loudness Meters > Loudness Meter Instance A** (B or C work too) and press **Measure**. Without this step the file contains no loudness data.
2. Open the Profiler layout and press **Start Capture**
3. Play the game, then stop the capture
4. Right-click the Performance Monitor graph and choose **Save Performance Counters**
5. Drop the `.txt` file on the tool

---

## Usage

Download `WwiseSessionAnalysisTool.html` and open it in your browser. That's it.

- **Limits**: set them once with the **Limits** button, and they stay saved in your browser. They start from generic values. Total RAM has no limit until you type one.
- **Media budget**: generate one SoundBank with all your Events, media included, and drop its `.bnk` file on the page too. If you drop more than one, the sizes are added up. In a comparison, each session can have its own `.bnk` files.

---

## How the numbers are made

- 1 MB is 1,048,576 bytes.
- A counter that is missing or empty is shown as not measured, never as zero.
- **CPU peak**: isolated frames over the limit, no more than 0.1% of the session (at least one), are marked as a spike to check, not as over the limit.
- **Media in memory** adds the media loaded by Wwise and by the game integration, frame by frame. SoundBanks are not added, because the media inside them could be counted twice.
- When the game plays through Wwise Authoring, sounds come from disk and nothing is loaded in memory. Media cannot be measured there: add the `.bnk` file, whose size is used instead.
- **Streaming**: "From disk" is the low-level bandwidth, "With cache" also includes data already in the cache.
- **Integrated loudness** is an estimate from the momentary values, with the ITU-R BS.1770 absolute and relative gates.
- **Output peak** is a sample peak, not an inter-sample True Peak.
- In a comparison, CPU peaks that are lone spikes and total RAM without a limit are never called better or worse.

---

## Tech stack

- Vanilla HTML + CSS + JavaScript
- [Barlow](https://github.com/jpt/barlow) and Barlow Condensed, embedded in the file (SIL Open Font License 1.1)

---

## License

MIT — free to use, modify, and distribute.
