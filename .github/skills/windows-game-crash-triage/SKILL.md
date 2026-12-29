---
name: windows-game-crash-triage
description: Diagnose and safely fix Windows PC game crashes, hangs, profile failures, UI freezes, and possible file corruption within ten conversation exchanges.
---

# Windows PC Game Crash and Profile Triage

Use this skill when a PC game closes, freezes, hangs, stops at sign-in, stops while loading, shows a transparent/frozen UI layer, or creates crash reports.

The goal is to find the likely cause and the best next action with the smallest number of tests. The normal limit is 10 conversation exchanges. Do not turn troubleshooting into random driver, cache, or reinstall activity.

## 1. Start with a short problem statement

Ask for only these details first:

1. Exact game name and launcher: Steam, Ubisoft Connect, EA app, Epic Games, or other.
2. How it fails:
   - closes to desktop
   - freezes and says "Not responding"
   - returns to launcher
   - stops after sign-in
   - stops after loading a profile or world
   - restarts Windows or shows a blue/black screen
   - shows an error message
3. Exact moment: launch, sign-in, loading, in game, or during online matchmaking.
4. Whether a transparent layer, mouse freeze, audio loop, cursor problem, or reduced performance appeared.
5. When the problem began and what changed shortly before it:
   - Windows or game update
   - driver update
   - new app or browser extension
   - VPN or DNS filter
   - antivirus or firewall change
   - Windows reinstall or `Windows.old` cleanup
   - disk cleanup or cache deletion

Do not ask for one detail at a time if the user can provide a short combined answer.

## 2. Protect the system first

Before changing files or settings:

- Make sure important user data is backed up.
- Do not delete DLL files from `C:\Windows` or download them from unofficial websites.
- Do not manually delete `C:\Windows`, `C:\Windows.old`, `C:\Program Files`, or game folders.
- Do not run "fix DLL", registry, activation, or paid driver tools.
- Prefer Windows Settings, manufacturer support software, official launcher repair tools, and approved vendor driver pages.
- Do not change BIOS, memory overclock, GPU overclock, or power limits before software causes are tested.
- Do not remove all cache or account data as a first step.
- Do not make a clean boot permanent. Restore normal startup if the test does not help.

## 3. Use a 10-exchange decision process

Treat each exchange as one round of information or testing.

| Exchanges | Goal |
|---|---|
| 1 | Collect the one-line problem statement and timing |
| 2 | Identify the most likely fault area |
| 3 | Run the smallest safe test |
| 4 | Read the exact evidence |
| 5 | Stop or narrow high-priority possibilities |
| 6 | Test network or account behavior if relevant |
| 7 | Test clean startup/background apps |
| 8 | Test GPU/rendering or reinstall only if needed |
| 9 | Confirm the fix and prevent recurrence |
| 10 | Escalate with a focused report or end with a clear unresolved cause |

Do not reach 10 by repeating the same test. If a test has produced no useful result, change the test.

## 4. Build a fault matrix

Before acting, score the main causes.

| Evidence | Likely area |
|---|---|
| Transparent UI, frozen mouse, audio loop, cursor overlaid by app UI | Accessibility app, overlay, screen capture app, GPU app, injected UI hook |
| Crash only after sign-in or profile loading | Account, ownership, DNS, launcher cache, VPN, firewall |
| DNS timeout or connection refused | Network, DNS, VPN, router, proxy, firewall |
| App stops as soon as DirectX or Vulkan starts | GPU, graphics driver, monitor/profile, renderer setting |
| Missing DLL or file-name error | Install corruption or wrong/deleted runtime |
| Steam verification finds missing or changed files | Game install corruption |
| WHEA PCIe/NVIDIA warning | Possible GPU, PCIe, laptop power, or hardware fault |
| `nvlddmkm.sys`, display reset, or NVIDIA driver crash | NVIDIA driver/GPU/display issue |
| `d3d11.dll`, `dxgi.dll`, or DirectX crash | DirectX 11, graphics driver, or GPU/device state |
| `vulkan-1.dll` or Vulkan device failure | Vulkan loader, GPU driver, or renderer compatibility |
| Low disk space plus cache/update failure | Disk pressure |
| Crash after a Windows update | Update compatibility or changed graphics components |
| Crash after a new app installed | App overlay, hook, antivirus, VPN, DNS filter, or accessibility extension |
| Crash report exists but no module name | Repeat test and collect Event Viewer/WER details |

Do not declare a GPU, Windows, or server outage from one event. Look for correlation and a working isolation test.
Start with a clean, generic Windows view. Do not copy device names, account IDs, IP addresses, email addresses, personal folder names, or private log text into a public report.

## 5. First-pass evidence collection

Collect safe, local evidence before making changes.

Use Event Viewer:

1. Open **Event Viewer**.
2. Open **Windows Logs > Application**.
3. Look at the exact crash time.
4. Record:
   - application name
   - faulting module
   - exception code
   - process ID
   - event ID
5. Open **Windows Logs > System**.
6. Look for `WHEA`, `Display`, `nvlddmkm`, `DxgKrnl`, `Kernel-Power`, DNS, or network warnings near the same time.

Useful Windows reports:

- `C:\ProgramData\Microsoft\Windows\WER\ReportArchive`
- `C:\ProgramData\Microsoft\Windows\WER\ReportQueue`
- The game's own `logs` folder
- Ubisoft, EA, or other launcher `logs` folders

Do not upload `.dmp`, `.breport`, or crash reports publicly. They can contain filenames, account identifiers, device details, or system paths. Share them only through the official support system or with consent.

## 6. Background app isolation

UI freezes and transparent layers are strong signs of a background UI app. Check these first:

- accessibility or "vision assist" apps
- screen recording apps
- color filters or screen magnifiers
- GPU overlays
- Steam overlay
- Ubisoft overlay
- Discord overlay
- NVIDIA or AMD overlays
- anti-cheat overlays
- VPN and DNS-filter apps
- antivirus "gaming" or "safe web" features
- browser or video extension hooks

Best safe test:

1. Exit all nonessential apps.
2. Exit launcher overlays.
3. Restart the game.
4. If it works, enable one app or service at a time.
5. Stop after the bad app is identified.

For a stronger test, use Windows Clean Boot as Microsoft documents it:

- use **msconfig**
- hide Microsoft services
- disable non-Microsoft services
- open Task Manager and disable startup apps
- restart
- test the game
- restore the normal startup settings after the test

This changes startup only. It does not permanently remove apps or files.

Do not disable antivirus or firewall protection at this stage unless temporarily and only under the user's explicit control.

## 7. Disk and file integrity

Check free space before deleting anything.

Recommended minimums:

- Windows drive: keep at least 15–20 GB free during cleanup/testing
- Game drive: retain more than the game/system requirement plus 10 GB
- Page file: let Windows manage it unless expert diagnosis proves otherwise

Safest cleanup order:

1. Windows Settings > System > Storage > Temporary files
2. Recycle Bin
3. Downloads only after the user approves named files
4. Official app cache cleanup
5. NVIDIA/AMD shader caches
6. Windows update cleanup using built-in cleanup tools
7. `Windows.old` only through Windows Storage or Disk Cleanup

Do not manually remove:

- `pagefile.sys`
- `swapfile.sys`
- `hiberfil.sys`
- `WinSxS`
- `System32`
- `Windows\Installer`
- launcher account or ownership folders unless the official repair process requires a cache reset

For a Steam game:

1. Right-click the game.
2. Open Properties.
3. Open Installed Files.
4. Select Verify integrity of game files.
5. Start the game again before reinstalling.

Steam verification can replace missing game files but does not prove every third-party app or Windows dependency is healthy.

## 8. Account, ownership, profile, and online checks

Rebuild confidence in this order:

1. Confirm the account is signed in to the launcher.
2. Confirm game ownership/license is visible.
3. Confirm the official launcher status page and user-report source.
4. Test another online launcher/game if available.
5. DNS resolve the official service endpoint.
6. Test a phone hotspot.
7. Test without VPN/DNS filter/ad blocker.
8. Only then delete ownership/configuration cache.

If a hotspot works while home network fails:

- check router DNS
- temporarily try a reputable public DNS resolver
- remove VPN/DNS filtering
- check firewall and ad-blocking DNS rules
- restart the router once

If another network and another account test fail, then login DNS/network is less likely.

If launcher cache is suspect:

1. Fully exit the launcher and game.
2. Rename or move only the reported cache folder as a backup.
3. Start the launcher.
4. Sign in again.
5. Test.
6. Delete the backup only after the game works.

Never delete active account credentials or identity folders unless the official launcher asks for it.

## 9. Rendering and graphics tests

Test one renderer at a time.

1. DirectX 11, if the game provides it
2. DirectX 12, if available
3. Vulkan, if available

Use the official launcher setting or launch argument; do not launch random executables unless the exact game folder is known.

If one renderer works:

- stop the broken renderer
- remove its shader cache through the game/vendor official method
- update only the relevant GPU driver
- retest

If both renderers fail:

- disable overlays
- disable screen filters
- set the game to the high-performance GPU
- use vendor Control Panel settings
- retest after a normal restart

Do not update every laptop component at once. Update graphics first for a graphics symptom, and test before chipset/BIOS updates.

For NVIDIA or AMD:

- use Dell/Lenovo/HP or the laptop manufacturer's graphics package first
- if the vendor package is old or unavailable, use the official NVIDIA/AMD package
- reject beta or unknown third-party driver packages
- select a standard clean install only if the vendor repair process recommends it

## 10. Memory, thermal, power, and hardware tests

Escalate only after software isolation:

- run a brief Windows Memory Diagnostic
- check Device Manager for hardware warning icons
- check temperatures and fan behavior
- connect the laptop charger
- test a 10–15 minute workload
- watch for blue/black screens, driver resets, or sudden shutdown

Hard evidence for hardware escalation:

- Windows BugCheck/Kernel-Power
- repeated display reset or GPU driver timeout
- repeated uncorrected WHEA PCIe/NVIDIA errors
- memory diagnostic failure
- 3D or system crash without game involvement
- sudden shutdown or thermal limit warnings

Corrected WHEA PCIe warnings are not proof of GPU failure. Repeated uncorrected warnings plus real system instability are more important.

Do not replace RAM or GPU by guessing. Use warranty/Dell hardware diagnostics if possible.

## 11. Reinstall strategy

Reinstall in this order:

1. Repair the launcher
2. Verify game files
3. Repair Microsoft Visual C++ Redistributable if missing
4. Repair DirectX runtime only through official Microsoft or game installer tools
5. Reinstall the game
6. Reinstall Windows only as a last resort

Visual C++ and DirectX are often already bundled or present. Only report them missing if Event Viewer or official game files prove that:

- a required DLL is absent
- a redistributable registry entry is absent
- official game support says it is required

Do not copy random DLL files into system folders.

## 12. User-app and extension list

Keep a short list of recent changes. This is often faster than logs:

- app installed or updated
- browser extension installed
- Windows update
- graphics update
- antivirus/VPN update
- DNS or privacy app changed
- accessibility app changed
- monitor or display mode changed
- game launcher updated

Disable or remove only the newest unknown app first. Reintroduce it only after the game is stable.

## 13. 10-exchange stop rule

Within 10 exchanges, deliver one of these results:

- cause found and fix confirmed
- likely cause with one remaining isolation test
- unresolved but clearly narrowed to software, network, launcher, or hardware
- professional repair/vendor escalation required

Do not continue random cleanup after 10 exchanges. Instead:

- summarize the evidence
- list what was ruled out
- list the one or two highest-priority tests left
- ask for the next exact observed result

## 14. Final report format

End with a plain-language report:

1. **What happened**
2. **What was changed**
3. **What was ruled out**
4. **Most likely cause**
5. **Highest-priority remaining test**
6. **Safe fix already completed**
7. **When to stop and get professional help**

Example:

> The game closes after sign-in. Steam verification passed, C: has enough free space, and DirectX 11 is not crashing in Windows logs. The most likely cause is a background UI app. The next test is to disable Vision-style/accessibility overlays and launch once more.

## 15. Research sources

Use official sources before community claims:

- Microsoft Clean Boot: https://support.microsoft.com/windows/how-to-perform-a-clean-boot-in-windows-da2f9573-6eec-00ad-2f8a-a97a1807f3dd
- Microsoft WER and Reliability Monitor documentation: https://learn.microsoft.com/windows/win32/wer/windows-error-reporting
- Steam support: https://help.steampowered.com/
- Steam verify game files: https://help.steampowered.com/en/faqs/view/0C48-FCBD-DA71-93EB
- Ubisoft support: https://www.ubisoft.com/help
- NVIDIA support: https://www.nvidia.com/support/
- AMD support: https://www.amd.com/support
- Intel support: https://www.intel.com/support
- Dell support: https://www.dell.com/support

Use community discussions only to form a test hypothesis. A forum post is not proof. Require a local matching result, official documentation, or repeatable isolation test.
