---
title: "Multi-Monitor Wallpapers on Windows"
description: "A PowerShell script that puts a different wallpaper on each monitor, finds the laptop screen by itself, and re-applies the wallpapers when I close the lid."
date: "Nov 30 2026"
repoURL: "https://github.com/packetsnifferpro/multi-monitor-wallpapers"
---

## Overview

I work with my laptop and two monitors, and one day it made me think: why don't I have three separate wallpapers, one on each screen? So I started building this.

What I ended up with is a PowerShell script that sets a different wallpaper on each screen through the built-in Windows `IDesktopWallpaper` COM interface. It needs no installs and no admin rights, and it keeps the right image on the right screen even when I close the laptop lid or plug a monitor back in.

The code is public on GitHub: [github.com/packetsnifferpro/multi-monitor-wallpapers](https://github.com/packetsnifferpro/multi-monitor-wallpapers)

<a href="https://github.com/packetsnifferpro/multi-monitor-wallpapers/archive/refs/heads/main.zip" class="not-prose inline-flex items-center gap-2 rounded-md border border-black/15 dark:border-white/20 px-4 py-2 font-sans text-sm font-semibold text-black dark:text-white no-underline hover:bg-black/5 dark:hover:bg-white/10">
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
Download all as ZIP
</a>

## How it picks images

- **3 screens:** `monitor1.jpg` goes on the built-in laptop screen, and `monitor2.jpg` and `monitor3.jpg` go on the external screens.
- **2 screens (lid closed):** `monitor2.jpg` and `monitor3.jpg`, so the external screens keep the same images.
- **1 screen:** `monitor1.jpg`.

Missing images are skipped. The script only changes the wallpaper image and leaves fit, background colour, slideshow and every other setting alone.

## What's in the repo

![The multi-monitor-wallpapers repository on GitHub, showing its files](/projects/multi-monitor-wallpapers/repo-files.webp)

- `set-wallpapers.ps1`: the script
- `Set Wallpapers.bat`: a double-click launcher
- `register-task.ps1`: optional setup that makes it run automatically
- `monitor1.jpg`, `monitor2.jpg`, `monitor3.jpg`: the images, in the same folder as the script

### The script

The script declares the COM interface in C# with `Add-Type`, counts only the screens that are actually on, finds the built-in laptop screen, and then sets each image.

![set-wallpapers.ps1 on GitHub](/projects/multi-monitor-wallpapers/set-wallpapers-ps1.webp)

### The launcher

The launcher runs the script from its own folder and bypasses the execution policy for that one run only, so no system setting changes.

![Set Wallpapers.bat on GitHub](/projects/multi-monitor-wallpapers/set-wallpapers-bat.webp)

## How to use it

1. Download the repository from GitHub. If you downloaded a ZIP, extract it first, because the launcher can't find the script inside a ZIP.
2. Replace `monitor1.jpg`, `monitor2.jpg` and `monitor3.jpg` with your own pictures, keeping the same names.
3. Keep the folder in a permanent place, like `C:\Wallpapers`, and not in an online-only OneDrive folder.
4. Double-click `Set Wallpapers.bat`. It prints which image went on which screen and warns about any missing image.
5. If Windows shows "Windows protected your PC" the first time, click More info, then Run anyway.

There are no paths to edit. The script reads the images from its own folder, so the folder works from anywhere.

## Run it automatically

I wanted the wallpapers to re-apply at sign-in and every time I close the lid or plug in a monitor. `register-task.ps1` creates a scheduled task named Set Wallpapers that does this. Run it once from the folder:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\register-task.ps1
```

![register-task.ps1 on GitHub](/projects/multi-monitor-wallpapers/register-task-ps1.webp)

The task runs under my own account, only when I'm signed in, with normal privileges, and it's allowed to run on battery. It has two triggers:

- **At log on,** with a 10 second delay so the desktop is ready first.
- **On Kernel-PnP event 400,** with a 5 second delay so Windows finishes switching displays. Windows writes this event when a device is set up, like closing the lid or plugging in a monitor.

If I move the folder, I run `register-task.ps1` again. To remove the task:

```powershell
Unregister-ScheduledTask -TaskName 'Set Wallpapers' -Confirm:$false
```

### Setting up the task by hand

The same task can be built in Task Scheduler:

1. Open Task Scheduler and click Create Task (not Create Basic Task). Name it Set Wallpapers.
2. Choose Run only when user is logged on, and leave Run with highest privileges unticked. Wallpapers can only be changed in your own session.
3. Add a trigger At log on for your own account, delayed 10 seconds.
4. Add a second trigger On an event, choose Custom, and on the XML tab paste this query, delayed 5 seconds:

```xml
<QueryList><Query Id="0" Path="Microsoft-Windows-Kernel-PnP/Configuration"><Select Path="Microsoft-Windows-Kernel-PnP/Configuration">*[System[Provider[@Name='Microsoft-Windows-Kernel-PnP'] and EventID=400]]</Select></Query></QueryList>
```

5. Add the action Start a program: `powershell.exe` with the arguments `-ExecutionPolicy Bypass -WindowStyle Hidden -File "C:\Wallpapers\set-wallpapers.ps1"` (using your own folder path).
6. On the Conditions tab, untick Start the task only if the computer is on AC power. On the Settings tab, tick Allow task to be run on demand.
7. Right-click the task and choose Run. Last Run Result should show "The operation completed successfully. (0x0)".

To keep the external monitors on with the lid closed, set Settings, System, Power, Lid, power and sleep, When I close the lid to Do nothing (at least when plugged in).

## What broke and how I fixed it

1. **The script couldn't call the COM interface.** PowerShell failed with "does not contain a method named GetMonitorDevicePathCount" when it called the interface directly. I fixed it by routing every call through small C# wrapper methods.
2. **The laptop screen got the wrong image.** Windows often lists the laptop screen last, so it picked up an external screen's image. Now the script finds the built-in screen through WMI and always puts it first.
3. **A closed lid still counted as a screen.** Windows remembers screens that are off, so the count was wrong with the lid closed. Now the script only counts screens that report a real size.
4. **The event trigger never fired.** I first pointed the trigger at the System log, but Kernel-PnP event 400 is written to the Kernel-PnP/Configuration log. Pointing it at the right log fixed it.
5. **Hard-coded paths.** The first version read images from fixed `C:\Wallpapers` paths. Now it reads them from its own folder, so the folder can be moved or shared without edits.

## Troubleshooting

- **External screens swapped:** the laptop screen is detected automatically, but the two external screens follow Windows' order. Swap `monitor2.jpg` and `monitor3.jpg`.
- **No output from the task:** the task's window is hidden. Run `Set Wallpapers.bat` by hand to see which image went where.
- **Re-applies at odd times:** event 400 fires whenever any device is set up, so plugging in a USB stick also re-applies the wallpapers. That's harmless.
