---
title: "Multi-Monitor Wallpapers on Windows"
description: "A PowerShell script that puts a different wallpaper on each screen, works with any number of monitors and with USB docks, and re-applies the wallpapers when I plug a monitor in."
date: "Nov 30 2026"
repoURL: "https://github.com/packetsnifferpro/multi-monitor-wallpapers"
---

## Overview

I work with my laptop and two monitors, and one day it made me think: why don't I have three separate wallpapers, one on each screen? So I started building this.

What I ended up with is a PowerShell script that gives each screen its own wallpaper. It needs no installs and no admin rights, it works with any number of screens, and it works with my monitors on a USB-C DisplayLink dock. Getting there took several rounds of testing on my work laptop, and I've written up everything that went wrong further down.

The code is public on GitHub: [github.com/packetsnifferpro/multi-monitor-wallpapers](https://github.com/packetsnifferpro/multi-monitor-wallpapers)

<a href="https://github.com/packetsnifferpro/multi-monitor-wallpapers/archive/refs/heads/main.zip" class="not-prose inline-flex items-center gap-2 rounded-md border border-black/15 dark:border-white/20 px-4 py-2 font-sans text-sm font-semibold text-black dark:text-white no-underline hover:bg-black/5 dark:hover:bg-white/10">
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
Download all as ZIP
</a>

## How it picks images

The script asks Windows which screens are switched on right now and numbers them 1, 2, 3 and so on, in Windows' display order. Screen 1 gets `monitor1.jpg`, screen 2 gets `monitor2.jpg`, and so on. It works with any number of screens, not just my three.

- Old connections Windows remembers, like a monitor or dock that isn't plugged in anymore, are ignored.
- It reads each screen's true size, even when the screens use different scaling, like my laptop at 150% and my monitors at 100%.
- It builds one picture the shape of my whole desktop, with each picture cropped to fill its own screen, and sets it with the fit Span. That's what makes it work on DisplayLink docks.
- The window tells me how many screens I have and which picture went on each one. If a screen has no picture, it names the file to add, like `monitor4.jpg`.
- `.jpg`, `.jpeg`, `.png` and `.bmp` all work, so `monitor2.png` is fine too.
- My own pictures aren't changed. The combined picture is saved separately in `%LOCALAPPDATA%\MultiMonitorWallpapers`.

## What's in the repo

![The multi-monitor-wallpapers repository on GitHub, showing its files](/projects/multi-monitor-wallpapers/repo-files.webp)

- `set-wallpapers.ps1`: the script
- `Set Wallpapers.bat`: a double-click launcher
- `register-task.ps1`: optional setup that makes it run automatically
- `monitor1.jpg`, `monitor2.jpg`, `monitor3.jpg`: sample pictures for three screens, in the same folder as the script

### The script

The script uses a little C# through `Add-Type` to ask Windows for the screens that are on and their true sizes. It then draws each picture into its screen's spot on one big image and hands that to Windows' `IDesktopWallpaper` COM interface with the fit set to Span.

![set-wallpapers.ps1 on GitHub](/projects/multi-monitor-wallpapers/set-wallpapers-ps1.webp)

### The launcher

The launcher runs the script from its own folder and bypasses the execution policy for that one run only, so no system setting changes.

![Set Wallpapers.bat on GitHub](/projects/multi-monitor-wallpapers/set-wallpapers-bat.webp)

## How to use it

1. Download the repository from GitHub. If you downloaded a ZIP, extract it first, because the launcher can't find the script inside a ZIP.
2. Put one picture per screen in the folder, named `monitor1.jpg`, `monitor2.jpg`, `monitor3.jpg` and so on. The sample pictures are there to replace.
3. Keep the folder in a permanent place, like `C:\Wallpapers`, and not in an online-only OneDrive folder.
4. Double-click `Set Wallpapers.bat`. It says how many screens it found, which picture went on each one, and which picture is missing, if any.
5. If Windows shows "Windows protected your PC" the first time, click More info, then Run anyway. If the window asks "The publisher could not be verified. Are you sure you want to run this software?", type R to run it.
6. If the screens don't change right away, sign out of Windows and sign back in.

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

### Building it

1. **The script couldn't call the COM interface.** PowerShell failed with "does not contain a method named GetMonitorDevicePathCount" when it called the interface directly. I fixed it by routing every call through small C# wrapper methods.
2. **The event trigger never fired.** I first pointed the trigger at the System log, but Kernel-PnP event 400 is written to the Kernel-PnP/Configuration log. Pointing it at the right log fixed it.
3. **Hard-coded paths.** The first version read images from fixed `C:\Wallpapers` paths. Now it reads them from its own folder, so the folder can be moved or shared without edits.

### Testing it on my work laptop

My work setup is a laptop plus two Acer monitors on a Lenovo USB-C DisplayLink dock. The first version didn't survive it, and it took several rounds to fix.

1. **Screens that were on showed as "not active".** The script expected a fixed set of monitors, and Windows also remembers old display connections. It mixed those leftovers up with my real screens. **Fix:** detect only the screens that are on right now and ignore the leftovers.
2. **The same picture showed on every screen.** Setting the screens one after another made each picture overwrite the last one, and with the fit on Span Windows stretched one picture across everything. **First fix:** set each screen in turn and check it kept its picture. That wasn't enough for the dock.
3. **Only 2 of my 3 screens were found.** On the DisplayLink dock, one Acer was treated as a leftover connection. **Fix:** take the list of screens from Windows itself, the same list Display settings shows.
4. **Wrong sizes, and per-screen pictures didn't stick on the dock.** My laptop runs at 150% scaling, so my 1920x1080 monitors were reported as 2880x1620. Windows also ignored per-screen pictures on the DisplayLink screens. **Fix:** read each screen's true size, build one picture covering the whole desktop with each picture in its own spot, and set it with Span. This is how the script works now.
5. **The old version kept running.** After I downloaded a new version, the old copy was still the one running. The folder also wouldn't delete while the script's window or a File Explorer window had it open. **Fix:** close those windows, delete the old folder, then download the ZIP fresh and extract it.
6. **The screens didn't update straight away.** **Fix:** sign out and back in. After that all three pictures showed separately, and they stayed when I unplugged the dock and plugged it back in.

## Troubleshooting

- **Two screens swapped:** the screens follow Windows' display order. Swap the two file names.
- **Screens don't change:** sign out of Windows and sign back in.
- **Still seeing the old behaviour:** close the script's window and any File Explorer window on the folder, delete the folder, and download the ZIP again.
- **"The publisher could not be verified" every time:** unblock the files once by running `Get-ChildItem | Unblock-File` in PowerShell from the folder.
- **No output from the task:** the task's window is hidden. Run `Set Wallpapers.bat` by hand to see which picture went where.
- **Re-applies at odd times:** event 400 fires whenever any device is set up, so plugging in a USB stick also re-applies the wallpapers. That's harmless.
