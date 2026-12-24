# TrayTrigger Wiki

An open-source game launcher for Windows. Launch from the tray, and let Windows adapt to the game. Steam, Epic, GOG, EA, Ubisoft, Xbox, Battle.net and more in one tray menu; each game starts with its own HDR, CPU cores, power plan, DLSS and scripts, and those settings are put back when you quit.

**[Download the latest release](https://github.com/stephenh678/TrayTrigger/releases/latest)** | [README](https://github.com/stephenh678/TrayTrigger#readme) | [FAQ](https://github.com/stephenh678/TrayTrigger#faq) | [Changelog](https://github.com/stephenh678/TrayTrigger/blob/main/CHANGELOG.md) | [Discussions](https://github.com/stephenh678/TrayTrigger/discussions) | [Report a bug](https://github.com/stephenh678/TrayTrigger/issues/new/choose)

This wiki is the reference for every setting, tweak and profile option in the app. Each page is the same text the app shows when you click **Learn more**, so what you read here is exactly what the app does.

## Start here

Follow one launch from start to finish:

- **Launch:** [How a game is launched](How-a-game-is-launched), [How the tray menu works](How-the-tray-menu-works), [How the Game Scanner works](How-the-Game-Scanner-works)
- **Set up:** [How Performance Profiles work](How-Performance-Profiles-work), [CPU Cores](CPU-Cores), [Enable HDR (profile)](Enable-HDR-(profile)), [NVIDIA DLSS Override](NVIDIA-DLSS-Override), [Pre-Launch and Post-Exit Scripts](Pre-Launch-and-Post-Exit-Scripts), [How Tools work](How-Tools-work)
- **Play:** [Suspend and resume a game](Suspend-and-resume-a-game), [The window, the tray icon and hotkeys](The-window,-the-tray-icon-and-hotkeys)
- **Put back:** [Activity & History](Activity-&-History), [Back up and restore TrayTrigger](Back-up-and-restore-TrayTrigger)
- **Something wrong?** [Stutter Check](Stutter-Check), [Reading the log and reporting a problem](Reading-the-log-and-reporting-a-problem)

**Want something TrayTrigger doesn't do before or after a game?** A pre-launch or post-exit script can: see [Writing your own script](Writing-your-own-script) and the ready-made ones in the [TrayTrigger-Scripts catalogue](https://github.com/stephenh678/TrayTrigger-Scripts).

**New in 2.3:** [Smart Search](Smart-Search) answers questions and changes settings in your own words, each game has [notes](Notes-on-a-game) and [a journal](A-game's-journal), [Gaming Check](Gaming-Check) looks at whether your PC is set up right for games, and [Copy Settings From](Copying-settings-from-another-game) sets a game up like another one. Everything new is in the [changelog](https://github.com/stephenh678/TrayTrigger/blob/main/CHANGELOG.md).

## Performance Tweaks

- [How Performance Tweaks work](How-Performance-Tweaks-work)
- [AMD V-Cache optimizer](AMD-V-Cache-optimizer)
- [Auto HDR](Auto-HDR)
- [Browser and chat apps holding video memory](Browser-and-chat-apps-holding-video-memory)
- [Core Isolation / Memory Integrity (HVCI)](Core-Isolation-Memory-Integrity-(HVCI))
- [Disable Delivery Optimization](Disable-Delivery-Optimization)
- [Disable Diagnostic Telemetry Sweeps](Disable-Diagnostic-Telemetry-Sweeps)
- [Disable Fullscreen Optimization Compatibility Shims](Disable-Fullscreen-Optimization-Compatibility-Shims)
- [Disable Game Bar Captures and Background Recording](Disable-Game-Bar-Captures-and-Background-Recording)
- [Disable MMCSS Network Throttling](Disable-MMCSS-Network-Throttling)
- [Disable Mouse Acceleration (Enhanced Pointer Precision)](Disable-Mouse-Acceleration-(Enhanced-Pointer-Precision))
- [Disable Multiplane Overlay (MPO)](Disable-Multiplane-Overlay-(MPO))
- [Disable Nagle's Algorithm (TCP Send Delay)](Disable-Nagle's-Algorithm-(TCP-Send-Delay))
- [Disable Sticky, Filter, and Toggle Keys Shortcuts](Disable-Sticky,-Filter,-and-Toggle-Keys-Shortcuts)
- [Disable Xbox Game Bar Overlay](Disable-Xbox-Game-Bar-Overlay)
- [Exclude Drivers from Windows Update](Exclude-Drivers-from-Windows-Update)
- [Foreground Priority Boost](Foreground-Priority-Boost)
- [Gaming Check](Gaming-Check)
- [Hardware-Accelerated GPU Scheduling (HAGS)](Hardware-Accelerated-GPU-Scheduling-(HAGS))
- [Intel Application Optimization (APO)](Intel-Application-Optimization-(APO))
- [Keep the DirectX Shader Cache](Keep-the-DirectX-Shader-Cache)
- [Memory channels: one stick or two](Memory-channels-one-stick-or-two)
- [Memory speed: XMP and EXPO](Memory-speed-XMP-and-EXPO)
- [NVIDIA Shader Cache: Unlimited](NVIDIA-Shader-Cache-Unlimited)
- [Optimizations for Windowed Games (DirectFlip Model)](Optimizations-for-Windowed-Games-(DirectFlip-Model))
- [Overlays: keep one](Overlays-keep-one)
- [Stutter Check](Stutter-Check)
- [System Restore points](System-Restore-points)
- [System Timer Resolution](System-Timer-Resolution)
- ["Ultimate Plan - TrayTrigger" Power Plan (always on)](Ultimate-Plan-TrayTrigger-Power-Plan-(always-on))
- [Variable Refresh Rate for Windowed Games](Variable-Refresh-Rate-for-Windowed-Games)
- [Windows Game Mode](Windows-Game-Mode)
- [Windows Search is indexing](Windows-Search-is-indexing)
- [Windows Visual Effects (Performance Mode)](Windows-Visual-Effects-(Performance-Mode))

## Performance Profiles

- [How Performance Profiles work](How-Performance-Profiles-work)
- [0.5 ms Timer Resolution Request](0.5-ms-Timer-Resolution-Request)
- [Above Normal Process Priority (profile)](Above-Normal-Process-Priority-(profile))
- [CPU Cores](CPU-Cores)
- [Display and sound (per game)](Display-and-sound-(per-game))
- [Do Not Disturb While Playing](Do-Not-Disturb-While-Playing)
- [Enable Auto HDR (profile)](Enable-Auto-HDR-(profile))
- [Enable HDR (profile)](Enable-HDR-(profile))
- [Exempt the Game From Power Throttling (profile)](Exempt-the-Game-From-Power-Throttling-(profile))
- [Frame Cap Just Under Your Refresh Rate (profile)](Frame-Cap-Just-Under-Your-Refresh-Rate-(profile))
- [MMCSS "Games" Task Priority (profile)](MMCSS-Games-Task-Priority-(profile))
- [NVIDIA: Prefer Maximum Performance (profile)](NVIDIA-Prefer-Maximum-Performance-(profile))
- [Resizable BAR for Games NVIDIA Hasn't Decided On (profile)](Resizable-BAR-for-Games-NVIDIA-Hasn't-Decided-On-(profile))
- [System Responsiveness (profile)](System-Responsiveness-(profile))
- ["Ultimate Plan - TrayTrigger" Power Plan (profile)](Ultimate-Plan-TrayTrigger-Power-Plan-(profile))
- [Unmute Speakers While Playing](Unmute-Speakers-While-Playing)
- [Windows Defender Exclusion for Game Files (profile)](Windows-Defender-Exclusion-for-Game-Files-(profile))
- [Windows High-Performance GPU Preference (profile)](Windows-High-Performance-GPU-Preference-(profile))

## NVIDIA DLSS

- [NVIDIA DLSS Overlays](NVIDIA-DLSS-Overlays)
- [NVIDIA DLSS Override](NVIDIA-DLSS-Override)

## Game Scanner

- [How the Game Scanner works](How-the-Game-Scanner-works)

## Tray Menu

- [How the tray menu works](How-the-tray-menu-works)

## Tools

- [How Tools work](How-Tools-work)
- [Filtering tools](Filtering-tools)
- [Starting and closing tools with your games](Starting-and-closing-tools-with-your-games)

## Game Scripts

- [Pre-Launch and Post-Exit Scripts](Pre-Launch-and-Post-Exit-Scripts)
- [Script: Close Background Apps](Script-Close-Background-Apps)
- [Script: Start Companion Apps](Script-Start-Companion-Apps)
- [Writing your own script](Writing-your-own-script)

## Library

- [A game's journal](A-game's-journal)
- [Adding games](Adding-games)
- [Collections](Collections)
- [Copying settings from another game](Copying-settings-from-another-game)
- [Filtering the library](Filtering-the-library)
- [How a game is launched](How-a-game-is-launched)
- [How artwork is found](How-artwork-is-found)
- [How titles are detected](How-titles-are-detected)
- [Notes on a game](Notes-on-a-game)
- [Selecting several games at once](Selecting-several-games-at-once)
- [SteamGridDB and RAWG keys](SteamGridDB-and-RAWG-keys)
- [Suspend and resume a game](Suspend-and-resume-a-game)
- [The game right-click menu](The-game-right-click-menu)
- [Where game info comes from](Where-game-info-comes-from)

## General

- [The window, the tray icon and hotkeys](The-window,-the-tray-icon-and-hotkeys)
- [Activity & History](Activity-&-History)
- [Glossary](Glossary)
- [Play Stats](Play-Stats)
- [Smart Search](Smart-Search)
- [Themes](Themes)

## Updates

- [Updates and the beta channel](Updates-and-the-beta-channel)

## Troubleshooting

- [A tool fails with "untrusted mount point" (error 448)](A-tool-fails-with-untrusted-mount-point-(error-448))
- [Back up and restore TrayTrigger](Back-up-and-restore-TrayTrigger)
- [Reading the log and reporting a problem](Reading-the-log-and-reporting-a-problem)

---
_Generated from the [`Help/`](https://github.com/stephenh678/TrayTrigger/tree/main/Help) folder by [`tools/Export-Wiki.ps1`](https://github.com/stephenh678/TrayTrigger/blob/main/tools/Export-Wiki.ps1). Edit the source files, not the wiki._
