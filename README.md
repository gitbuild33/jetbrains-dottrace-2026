<h1 align="center">Jetbrains Dottrace 2026 - .NET Performance Profiling Suite on Windows 10/11</h1>

<p align="center"><i>Jetbrains Dottrace 2026 is a performance profiling suite for .NET developers who need to understand why their applications are slow. It captures timeline traces, memory allocations, and SQL queries from running .NET software so you can find bottlenecks on your own machine instead of guessing.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2563eb?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Jetbrains Dottrace 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://gitbuild33.github.io/jetbrains-dottrace-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Jetbrains Dottrace 2026

Jetbrains Dottrace 2026 is a .NET performance profiling suite from JetBrains, built to attach to running .NET applications and record what they actually do with CPU time, memory, and database calls. Unlike a plain debugger, which stops execution and shows you state one breakpoint at a time, Dottrace records a continuous timeline of a live process and lets you move backward and forward through it afterward. Unlike logging you wrote yourself, it captures every method call and allocation without any code changes.

It was built for the everyday work of .NET developers on Windows: profiling a local ASP.NET Core service, a WPF desktop app, or a unit test run, then comparing two snapshots to see whether a change actually helped. It sits alongside Visual Studio and Rider as a companion tool rather than a replacement, and it can attach to processes already running on the machine, including ones started outside the IDE.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1909 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core x64 processor | Quad-core x64 or better |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable | DirectX 12 capable |
| Storage | 2 GB free for installation and profile data | SSD with 20 GB free for large snapshots |
| Runtime | .NET Framework 4.8 or .NET 6 runtime installed | Matching runtime for every profiled app plus .NET 8 |

## What It Does

* Attaches to a running .NET process and records a timeline of every method call with CPU time attributed to each frame.
* Samples memory allocations over time and shows which types and call paths are responsible for the most garbage.
* Captures SQL queries issued through ADO.NET and common ORMs, with timing and the code location that issued them.
* Saves profiling sessions as snapshots you can reopen later and compare side by side against a baseline.
* Filters traces down to a single thread, a time range, or a call subtree so you can ignore noise from unrelated work.
* Profiles unit tests and command-line tools by launching them under the profiler from the start.
* Flags methods that block threads or spend time waiting rather than executing, separate from pure CPU time.

## Why It's Useful

A user reports that a page in your web app takes four seconds to load, and nothing in the logs tells you where the time goes. Dottrace records the request, and the timeline shows that one LINQ query in a loop is issuing two hundred separate database calls. You would never have spotted that by reading the code, because each call looks fine in isolation.

Memory problems are worse, because they show up hours after the fact. A service slowly grows until it crashes, and the allocation view in a snapshot shows you exactly which type keeps accumulating and which code path allocates it. Finding that by adding counters and redeploying would take days of waiting for the leak to reproduce.

The comparison feature matters more than it sounds. After you fix something, you profile again and diff the two snapshots. If the method you changed still shows up at the top, the fix did not work, and you know that in minutes rather than after a release.

## Getting Started

1. Run the installer, accept the default install location, and let it finish; no reboot is needed on a standard Windows 10 or 11 machine.
2. Launch Dottrace and choose the profiling type from the start screen: Timeline for CPU and thread behavior, or Memory Allocation for garbage and leaks.
3. Click Attach to Process, pick your running .NET application from the list, and press the record button.
4. Reproduce the slow action in your app, let it finish, then press stop to capture the snapshot.
5. Open the Call Tree or Events view and expand the hottest path to see which methods consume the most time.
6. Save the snapshot with File > Save Snapshot so you can reopen or compare it later.

## Common Tasks

**Profile a slow ASP.NET Core request.** Attach to the running web app, start a Timeline recording, and hit the endpoint from a browser. Stop the recording once the response returns, then filter the timeline to that time range and expand the call tree from the request entry point.

**Find a memory leak in a service.** Choose Memory Allocation mode and attach to the long-running process, then let it run under its normal load for a few minutes. The allocation view groups objects by type, and the growing type at the top is your leak.

**Compare before and after a fix.** Save the baseline snapshot before changing code, then profile the same scenario again after rebuilding. Open both snapshots and use Compare Snapshots to see which methods got faster or slower.

**Inspect database calls from an ORM.** Start a Timeline recording with SQL collection enabled, then exercise the feature that talks to the database. The Events view lists each query with its duration and the application method that issued it.

## FAQ

### Can Dottrace profile a .NET app that is already running?

Yes. Attach to Process lists every .NET process on the machine, including ones started outside an IDE, and begins recording without restarting them.

### Does profiling change how fast my application runs?

Recording adds overhead, so the app will run slower while attached. The relative timings between methods stay meaningful, and you can detach as soon as the scenario you care about finishes.

### Can I profile applications built with older .NET Framework versions?

Dottrace 2026 supports .NET Framework 4.6.2 and later alongside modern .NET releases. Very old Framework versions may need a separate runtime installed on the machine first.

### What happens to the snapshot files after a session ends?

Snapshots are stored as files on disk until you delete them, and you can reopen them in Dottrace at any time. Large traces can reach several gigabytes, so keep them on a drive with room to spare.

## Notes

JetBrains, Dottrace, and Rider are trademarks of JetBrains s.r.o. This page describes the 2026 release of the commercial profiling suite for .NET developers; feature availability may differ between editions and licensing tiers.