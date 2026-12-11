---
layout: post
title: How Discord Detects Games on Linux
subtitle: Discord (linux) shows what you're playing, but how does it know? I built my own game detector and used a copy of sleep as a fake game to explore it.
tags: [linux, software]
author: ernugraha
cover-img: /assets/img/os/dc.png
---
{: .box-warning}
**Caution:** This may violate Discord ToS, so do it at your own risk.

# How Dummy Processes Work for Game Detection

### Table of Content
- [How Dummy Processes Work for Game Detection](#how-dummy-processes-work-for-game-detection)
    - [Table of Content](#table-of-content)
  - [1. How the detector works](#1-how-the-detector-works)
  - [2. Why `exec -a` does not work](#2-why-exec--a-does-not-work)
  - [3. Why copying the binary works](#3-why-copying-the-binary-works)
  - [4. Why use `sleep`](#4-why-use-sleep)
  - [5. Finding the executable name](#5-finding-the-executable-name)
  - [6. Complete Workflow](#6-complete-workflow)
  - [7. Cleanup](#7-cleanup)
  - [8. Limitations](#8-limitations)

## 1. How the detector works

The detector periodically scans running processes and matches their executable names against a list of known games.

| Source | Content | How to modify it |
|---|---|---|
| `/proc/PID/exe` | Symlink to the binary file | Copy or rename the file |
| `/proc/PID/comm` | Process name (max 15 characters) | Follows the filename, but truncated |
| `/proc/PID/cmdline` | Arguments (`argv`) | `exec -a` |

> The official Discord client is closed-source, so this explanation is based on observation. Other detectors might read different sources, such as `cmdline`.

## 2. Why `exec -a` does not work

`exec -a "name"` only changes `argv[0]`. `/proc/PID/exe` still points to `/usr/bin/sleep`, so a detector that reads `exe` will not see the change.

## 3. Why copying the binary works

```bash
mkdir -p ~/fake-games
cp /usr/bin/sleep ~/fake-games/Endfield.exe
~/fake-games/Endfield.exe infinity &
```

`/proc/PID/exe` now points to `.../Endfield.exe`. The actual game is never executed; only its name is detected.

## 4. Why use `sleep`

`sleep` is extremely lightweight: it consumes negligible CPU and memory, opens no windows, and has a small file size. The `infinity` argument keeps it running until it is terminated.

## 5. Finding the executable name

Executable names can be found in Discord's list of detectable games:

```bash
curl -s https://discord.com/api/v9/applications/detectable \
  | python3 -c "
import sys, json
for app in json.load(sys.stdin):
    if 'endfield' in app['name'].lower():
        print(app['name'], app.get('executables'))
"
```

Replace `endfield` with the keyword for another game.

## 6. Complete Workflow

<pre class="mermaid">
flowchart TD
A[Copy 'sleep' binary] --> B[Rename to match game executable]
B --> C[Run in the background]
C --> D[Detector scans /proc]
D --> E[Name matches the game list]
E --> F[Display name and icon]
</pre>

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: false, theme: 'dark' });
  await mermaid.run({ querySelector: 'pre.mermaid' });
</script>

## 7. Cleanup

```bash
pkill -f fake-games     # stop all dummy processes
rm -rf ~/fake-games     # remove dummy files (optional)
```

## 8. Limitations

- Only games registered on Discord will be recognized.
- Detectors that check for other indicators (window titles, file hashes, or child processes) will not be fooled.
- This method is intended for testing custom-built detectors. Faking your playing status or completing Discord Quests violates the Terms of Service and puts your account at risk.