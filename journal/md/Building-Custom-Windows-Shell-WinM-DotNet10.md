# Building @WinM: Custom Windows 11 Taskbar, Explorer & Task Manager Without Windhawk or DLL Injection

> **Project Scope & Current Status:**  
> - **Subject:** Out-of-process Windows 11 Shell Suite (Taskbar, File Explorer, Start Menu, Task Manager)  
> - **Companion Project:** [Spet@term (C++20 Terminal & Micro-IDE)](https://github.com/Spet001/Spet-Term)  
> - **Stack:** C# / `.NET 10` (`net10.0-windows10.0.22621.0`), WPF, Direct P/Invoke (`user32`, `ntdll`, `kernel32`, `dwmapi`, `iphlpapi`, `advapi32`, `rstrtmgr`)  
> - **Runtime Status:** Taskbar & File Explorer 100% functional; Task Manager currently WIP  
> - **Source Code:** GitHub release planned once Task Manager and remaining bugs wrap up  
> - **Author:** Eduardo Gelain (SpetDev) · Dec 16, 2026

---

<div style="margin: 2rem 0; padding: 1.5rem; background: rgba(15, 23, 42, 0.78); border: 1px solid rgba(82, 180, 250, 0.3); border-left: 4px solid #52B4FA; border-radius: 0.75rem;">
    <div style="font-family: monospace; font-size: 0.75rem; font-weight: 700; color: #60CDFF; margin-bottom: 0.5rem;">
        @WINM // OUT-OF-PROCESS WINDOWS 11 SHELL REPLACEMENT
    </div>
    <p style="color: #cbd5e1; font-size: 0.95rem; line-height: 1.6; margin: 0;">
        Customizing the Windows 11 shell usually forces a bad choice: install heavy Windhawk C++ mods injected straight into <code>explorer.exe</code>, or accept locked-down defaults and telemetry bloat. <strong>@WinM</strong> takes the out-of-process route. Built in C# and .NET 10 (ReadyToRun + TieredPGO) as a companion to <strong>@Term</strong>, it replaces the taskbar with customizable split floating islands, runs a pitch-black multi-tab file explorer with static and animated wallpapers, and packs a zero-WMI Task Manager (currently WIP before public GitHub release).
    </p>
</div>

---

## 1. Why Out-of-Process Instead of Windhawk?

Injecting mods directly inside `explorer.exe` works until Microsoft ships a cumulative update that shifts internal XAML offsets or undocumented COM vtables. One unhandled exception in an injected DLL takes down the desktop, the file dialogs, and the tray at once.

Running **@WinM** out-of-process trades direct XAML tree surgery for explicit Win32 orchestration. Nothing injects into `explorer.exe`, nothing hooks system binaries in memory, and restoring stock Windows takes one hotkey (`Ctrl + Alt + Shift + Backspace`) or `--restore`.

Keeping native taskbar state safe matters if the main UI ever crashes. That job belongs to `WinM.Watchdog`, a standalone pure-Win32 console binary compiled with `UseWPF=false`:

```csharp
// src/WinM.Watchdog/Program.cs
IntPtr hProc = OpenProcess(SYNCHRONIZE, false, parentPid);
if (hProc == IntPtr.Zero)
{
    if (string.IsNullOrEmpty(sentinelPath) || !File.Exists(sentinelPath))
        RestoreNativeTaskbars();
    return 0;
}

try
{
    _ = WaitForSingleObject(hProc, INFINITE);
}
finally
{
    CloseHandle(hProc);
}
```

When `WinM.App` shuts down cleanly, it drops a sentinel file before exiting. If the parent process crashes or dies from Task Manager, `WaitForSingleObject` unblocks, sees the missing sentinel, calls `FindWindowW("Shell_TrayWnd", null)` plus `FindWindowExW(..., "Shell_SecondaryTrayWnd", null)`, restores visibility with `ShowWindow(SW_SHOW)` / `SetWindowPos`, and broadcasts `WM_SETTINGCHANGE`. Your native taskbar comes back within 150ms.

---

## 2. Custom Taskbar Islands & Static/Animated Wallpapers

The default Windows 11 taskbar has grown sluggish and rigid. `WinM.Shell` and `WinM.Taskbar` hide the stock bars via `NativeTaskbarController`, reserve real per-monitor work areas via `SystemParametersInfoW(SPI_SETWORKAREA)`, and handle `RegisterWindowMessageW("TaskbarCreated")` if Explorer ever restarts underneath.

In place of a single slab, @WinM renders three pitch-black floating islands (`AppDockIslandWindow`, `TrayIslandWindow`, and `TelemetryIslandWindow`) backed by out-of-process Windows plumbing:

* **165Hz Dock Physics (`DockAnimationController`):** Smooth cosine icon magnification that automatically detaches `CompositionTarget.Rendering` the moment motion settles, keeping idle frame draw at 0%.
* **OLED / IPS Anti-Ghosting (`AntiGhostingEngine`):** Deterministic 16-point orbital pixel shift, idle dim with instant hover snap-back, Intellihide with a 4px bottom-edge reveal trigger, AFK auto-hide, and periodic pixel refresh sweeps.
* **Hardware-Aware Fullscreen Gate (`FullscreenMonitorService`):** Combines `SHQueryUserNotificationState` with foreground monitor bounds checks so borderless and exclusive fullscreen games never trigger accidental taskbar reveals.
* **Native Tray & Audio (`NativeTrayHost`, `CoreAudioService`):** A dedicated STA message pump catches third-party `WM_COPYDATA` tray packets alongside CoreAudio master/per-app mixer sliders and `IPolicyConfig` output switching.

### Cropping Custom Media Directly onto the Taskbar

`SurfaceMediaBackgroundLayer` paints static images (`.png`, `.jpg`, `.webp`, `.bmp`, `.tiff`), animated GIFs (capped at `MaxGifFrames = 120`), and live videos (`.mp4`, `.mov`, `.webm`, `.mkv`, `.wmv`, `.avi`, `.m4v`) via `MediaPlayer` + `VideoDrawing` onto any @WinM surface. A configurable `_dimVeil` preserves icon and text contrast over bright frames, while `EvaluatePauseState` freezes video and GIF decoders whenever the bar is hidden, a fullscreen game is active, or the laptop switches to battery.

`TaskbarMediaCropDialog` gives you a live 1:1 40px island preview with manual zoom, H/V alignment, width/height crop percentages, and an option to span one continuous slice across the screen or fit each island cleanly on its own.

![@WinM Taskbar Media Theme Crop Dialog](/assets/winm_taskbar_crop.jpg)

---

## 3. Pitch-Black Multi-Tab File Explorer & `@Term` Companion Bridge

File Explorer on Windows 11 carries years of legacy stalls and context-menu bloat. Launching `WinM.App.exe --explorer` starts a standalone multi-tab browser (`WinMExplorerWindow` and `ExplorerTabViewModel`) built on the same `#000000` / `#0B0B0F` surfaces as `@Term`, sharing `SurfaceMediaBackgroundLayer` so custom static or video backgrounds work inside file views too.

![@WinM File Explorer with Custom Background](/assets/winm_explorer.jpg)

Key pieces running inside `WinM.Explorer`:

* **Classic Controls & Views:** Multi-tab navigation, `Home` and `This PC` drive bars, editable breadcrumbs, `Details` / `Icons` / `Compact` layouts, quick toggles for `Hidden` files and `Extensions`, and native classic right-click menus via `ShellContextMenuHost` (`IContextMenu`).
* **`@Term` Integration (`TermIntegrationService`):** Clicking `> Terminal` checks the user registry for `SpetGames.SpetTerm_` MSIX installs, reads the app AUMID from `AppxManifest.xml`, and launches `@Term` right inside your active directory via COM `IApplicationActivationManager` (`2E941141-7F97-4756-BA1D-9DECDE894A3D`). If `@Term` isn't installed, it routes straight to Microsoft Store product `9P4DZWVXRXQW`.
* **Everything IPC Search (`EverythingClient`):** Connects over `WM_COPYDATA` (`EverythingIpcCopyDataQuery2W = 18`) to `EVERYTHING_TASKBAR_NOTIFICATION` for instant system-wide search when Voidtools Everything is running, falling back cleanly to local enumeration when it isn't.
* **Inspector, Restart Manager & Ported Archive VFS (`FileInspectorService`, `VirtualArchiveEngine`):** On-demand single-pass `SHA-256`, `MD5`, and `CRC32` hashing, PE/DLL header inspection, hex dumps, and file-lock owner detection via `rstrtmgr.dll` (`RmStartSession` / `RmGetList`). It also carries over the game archive parsers built for `@Term` (`TermPortedArchiveParsers` + LRU-6 `VirtualArchiveEngine`), browsing `.zip`, `.rar`, `.iso`, `.tar`, `.wad`, `.pak`, `.bsa`, `.ba2`, `.rpf`, `.ff`, `.forge`, `.bnd`, `.dcx`, `.god`, `.xex`, and `.uasset` inline without third-party extraction tools.

---

## 4. Work In Progress: Zero-WMI Task Manager (`WinM.TaskManager`)

The Taskbar and Explorer modules are done and stable for daily use. The Task Manager is still **WIP**: core telemetry works, though layout tweaks and bugfixes remain before the codebase goes public on GitHub.

Instead of pulling process tables from slow WMI queries, `ProcessMonitorEngine` calls native Win32 and NTDLL APIs directly, reusing a pre-allocated unmanaged buffer:

```csharp
// src/WinM.TaskManager/Services/ProcessMonitorEngine.cs
uint retLen = 0;
while (true)
{
    uint status = NtQuerySystemInformation(
        SystemProcessInformationClass, // class 5
        _queryBuffer,
        (uint)_queryBufferSize,
        out retLen);

    if (status == StatusSuccess)
        break;

    if (status == StatusInfoLengthMismatch)
    {
        int nextSize = Math.Max(_queryBufferSize * 2, (int)retLen + 65536);
        Marshal.FreeHGlobal(_queryBuffer);
        _queryBuffer = Marshal.AllocHGlobal(nextSize);
        _queryBufferSize = nextSize;
        continue;
    }

    WinMLogger.Warn($"NtQuerySystemInformation failed: 0x{status:X8}");
    return _lastSnapshot ?? EmptySnapshot();
}
```

Backed by `Stopwatch.GetTimestamp()` deltas and P/Invoke calls across `ntdll.dll` (`NtSuspendProcess`, `NtResumeProcess`), `kernel32.dll` (`SetProcessInformation` with `ProcessPowerThrottlingInfoClass = 4` for Efficiency Mode, `CreateToolhelp32Snapshot`, `GlobalMemoryStatusEx`), `iphlpapi.dll` (`GetExtendedTcpTable`, `GetExtendedUdpTable`), and `advapi32.dll` (`EnumServicesStatusExW`, `StartServiceW`, `ControlService`), `WinMTaskManagerWindow` already exposes grouped/flat process trees, 60-sample performance graphs, loaded modules, network sockets, services, and startup entries.

---

## 5. Solution Map

```text
WinM.sln (net10.0-windows10.0.22621.0 · PublishReadyToRun + TieredPGO)
├── src/
│   ├── WinM.Core/         # Win32/DWM P/Invoke, SurfaceMediaBackgroundLayer, EverythingClient, TermIntegrationService
│   ├── WinM.Shell/        # NativeTaskbarController, CoreAudioService, NativeTrayHost, WindowTrackerService, NVML GPU
│   ├── WinM.Taskbar/      # Split islands (AppDock/Tray/Telemetry), 165Hz DockAnimationController, AntiGhostingEngine
│   ├── WinM.StartMenu/    # 2-column classic Start Menu, QuickEval, instant search, Deepin-Blue icon nav
│   ├── WinM.Explorer/     # Multi-tab pitch-black Explorer, FileInspectorService, Restart Manager, VirtualArchiveEngine
│   ├── WinM.TaskManager/  # WIP native NTDLL/IPHLPAPI/SCM ProcessMonitorEngine & WinMTaskManagerWindow
│   ├── WinM.Icons/        # Managed BlueFolderIconGenerator, MunIconPatcher, PeResourcePatcher with SHA-256 rollback
│   ├── WinM.Tweaks/       # JSON-backed RegistryBackupStore tweaks & DwmWindowDecoratorService
│   ├── WinM.Watchdog/     # Pure Win32 supervisor (UseWPF=false) restoring Shell_TrayWnd on unexpected exit
│   └── WinM.App/          # Orchestrator, CLI verbs (--safe-mode/--restore/--explorer), 9-tab Settings & Crop Dialog
└── tests/WinM.Tests/      # 17 automated unit & safety test suites
```

Once the remaining Task Manager bugs and polish items are resolved, the full `@WinM` repository will be published open-source on GitHub alongside `@Term`.
