<h1 align="center">O And O Defrag Pro 28 - Disk Defragmentation Suite on Windows 10/11</h1>

<p align="center"><i>O And O Defrag Pro 28 is a disk defragmentation and optimisation suite for Windows workstations. It is built for home users and office administrators who want to keep mechanical drives tidy and solid-state drives running efficiently without babysitting the process.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="O And O Defrag Pro 28 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://karimwojcik.github.io/o-and-o-defrag-pro-28/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About O And O Defrag Pro 28

O And O Defrag Pro 28 is a defragmentation and disk optimisation program from O&O Software, a German developer that has been making storage utilities for Windows for decades. What separates it from the defragmenter that ships with Windows is its zone-based approach, which groups files by how often they are modified and places them accordingly, and its support for boot-time defragmentation of files that are locked while Windows is running. It is a commercial product with a free trial, aimed at people who want more control than the built-in tool offers.

The program was built for the everyday maintenance of Windows 10 and 11 machines, whether a single home desktop, a laptop with a hard disk, or a fleet of office workstations. It handles the usual storage chores: consolidating fragmented files, optimising the layout of system and program files, trimming solid-state drives, and defragmenting large files that cannot be moved during a normal session. It sits alongside backup and cleanup tools rather than replacing them, and it can run on a schedule in the background so routine maintenance happens without manual intervention.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (version 1809 or later) | Windows 11 (latest release) |
| CPU | 1 GHz dual-core processor | 2 GHz quad-core processor |
| RAM | 2 GB | 4 GB or more |
| GPU or network | DirectX 9 compatible display, internet for activation | DirectX 11 compatible display, broadband connection |
| Storage | 250 MB free for installation | 500 MB free on the system drive |
| Product-specific | Administrator rights for boot-time defrag | SSD with TRIM support for SSD optimisation |

## What It Does

* Rearranges fragmented files on hard disks so that related data sits in contiguous blocks, reducing head movement during reads.
* Groups files into zones by update frequency and places rarely changed data at the slower outer tracks and frequently changed data near the centre.
* Defragments locked system files such as the page file and registry hives before Windows starts, during a scheduled boot-time pass.
* Optimises solid-state drives by running TRIM and consolidating free space rather than performing traditional defragmentation.
* Schedules defragmentation jobs to run in the background at set times, with options to pause when the machine is busy.
* Analyses a drive and reports fragmentation levels, file distribution, and the estimated time needed for each job.
* Defragments individual files or folders on demand without processing the whole volume.

## Why It's Useful

A hard disk that has been in use for a year or two collects fragmented files the way a desk collects papers. Windows can still open them, but the drive spends more time seeking and less time reading, and the whole machine feels sluggish during large file copies or program launches. Running a defragmentation pass with O And O Defrag Pro 28 reclaims that lost responsiveness, and the zone-based layout keeps it from coming back as quickly.

Some files simply cannot be touched while Windows is running, and the page file and hibernation file are the usual culprits. A boot-time defrag handles those before the operating system takes over, which is the only reliable way to defragment them. Without it, a large page file can stay fragmented indefinitely and slow down memory paging under load.

Solid-state drives need a different kind of care. Traditional defragmentation wears them out and gains nothing, so O And O Defrag Pro 28 detects SSDs and switches to TRIM and free-space consolidation instead. That means one tool covers both drive types in a mixed machine, and the user does not have to remember which drive needs which treatment.

## Getting Started

1. Download the installer from the O&O Software website and run it, accepting the licence terms and choosing an installation folder.
2. Launch O And O Defrag Pro 28 from the Start menu; the main window lists every connected drive with its type and current fragmentation level.
3. Open Settings > Scheduling and enable automatic defragmentation, choosing a time outside working hours such as 2:00 AM.
4. Select your system drive in the drive list and click Analyse to see how fragmented it is before committing to a full pass.
5. Click Defragment Now on the same drive and let the job finish; the progress bar and log confirm when the volume is complete.
6. If the report lists locked system files, open Settings > Boot-Time Defrag, enable it for the next restart, and reboot to let it run.

## Common Tasks

**Defragment the system drive overnight.** Select the C: drive in the main window, click Defragment Now, and leave the machine running. The job writes a log entry when it finishes, and the fragmentation graph refreshes automatically.

**Set up a weekly schedule.** Open Settings > Scheduling, tick Enable scheduled defragmentation, choose Weekly and a day and time, then pick which drives to include. The job runs in the background and pauses if the machine is under heavy load.

**Optimise an SSD.** Select the solid-state drive from the list and click Optimise; the program detects the drive type and runs TRIM plus free-space consolidation instead of a traditional defrag. The report shows how much space was consolidated.

**Defragment a single large file.** Open the drive in the file browser, right-click the file, and choose Defragment from the context menu. This is useful for video projects or virtual machine images that are fragmented but too large to move during a full pass.

## FAQ

### Can O And O Defrag Pro 28 defragment a drive that is currently in use?

Yes, for most files. Files locked by the operating system, such as the page file and registry hives, are handled by the boot-time defrag option, which runs before Windows loads. Enable it in Settings > Boot-Time Defrag and restart the machine.

### Does the program work on external USB drives?

It can analyse and defragment external drives that appear as fixed disks in Windows, including USB hard drives. Some USB enclosures report themselves as removable, and those may be read-only for defragmentation purposes.

### How does the zone-based method differ from a standard defrag?

A standard defrag simply packs files together to remove gaps. The zone method also considers how often each file changes, placing frequently modified files where they can be rewritten quickly and rarely touched files at the slower parts of the platter, which reduces re-fragmentation over time.

### Can I run a defrag while other programs are open?

Yes. Background jobs are designed to yield to active applications, and you can set a performance threshold in Settings > General so the job pauses when CPU or disk usage rises. A full defrag of a large drive will still take longer if the machine is busy.

## Notes

O&O Defrag is a trademark of O&O Software GmbH. Windows is a trademark of Microsoft Corporation. This page describes O And O Defrag Pro 28 as published by its vendor; features and system requirements may change between releases.