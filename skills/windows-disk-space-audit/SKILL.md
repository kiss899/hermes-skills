---
name: windows-disk-space-audit
description: "Audit & reclaim Windows disk space when C drive is full."
version: 1.0.0
author: Hermes Agent (电商宗师)
license: MIT
platforms: [windows]
metadata:
  hermes:
    tags: [windows, disk-space, cleanup, powershell, jianying, davinci-resolve, diagnosis]
---

# Windows Disk Space Audit & Cleanup

## When to Use
- User says "C 盘满了 / 磁盘空间不足 / what's eating my disk".
- User wants to migrate an app or data to another drive and you must first locate where space is actually used.

## Hard-Won Pitfalls (read these first — they will bite you)

1. **MSYS `du` hangs on huge small-file trees.** `du -sh` over `C:\Users\<user>` or `AppData` stalls 10+ minutes because MSYS stats every file through the POSIX layer. **Use PowerShell instead** (native NTFS, far faster).

2. **PowerShell `.ps1` files MUST be ASCII-only.** `write_file` emits UTF-8 *without* BOM, but PowerShell 5.1 reads `.ps1` as ANSI/GBK — any Chinese chars in comments/strings get mangled and cause `ParserError: MissingEndParenthesisInExpression`. **Keep every `.ps1` you write 100% English.** (Or add a UTF-8 BOM.)

3. **Bash eats `$_`, `$sum`, `$_.Name` in inline `powershell -Command "..."`.** Double-quoted `$vars` are shell-expanded before PowerShell sees them. **Always write the script to disk and run with `-File script.ps1`**, never inline `-Command` with `$_`.

## Diagnosis Workflow

Scan these locations (ranked by offender frequency):

| Location | What it catches |
|---|---|
| `C:\Users\<user>\AppData\Local` | app caches — usually the #1 killer |
| `C:\ProgramData` | game/driver caches (NVIDIA shader, Ubisoft, etc.) |
| `C:\Program Files` / `(x86)` | installed apps |
| `C:\Users\<user>` top-level | user data (Videos, Downloads, etc.) |

ASCII-only scan script (one block per location), saved to `C:\Users\<user>\scan.ps1`:

```powershell
$ErrorActionPreference = 'SilentlyContinue'
Get-ChildItem 'C:\Users\USER\AppData\Local' -Directory -Force | ForEach-Object {
    $sum = (Get-ChildItem $_.FullName -Recurse -Force | Measure-Object -Property Length -Sum).Sum
    '{0,8:N2} GB  {1}' -f ($sum/1GB), $_.Name
} | Sort-Object -Descending
```

Run it backgrounded (recursing millions of small files takes minutes):

```bash
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\USER\scan.ps1" 2>&1
# always: background=true, notify_on_complete=true
```

## Known Space Killers (Windows, CN users)

| Culprit | Location | Notes |
|---|---|---|
| **剪映专业版 JianyingPro** | `AppData\Local\JianyingPro\Apps` | Auto-updater keeps EVERY old version dir (6.x→11.x), can be 100+ GB. See cleanup below. |
| NVIDIA shader cache | `ProgramData\NVIDIA Corporation` + `...\NVIDIA` | 10–16 GB compiled-shader cache |
| Games (Ubisoft/Steam/Epic) | `ProgramData\<publisher>` | 10s of GB |
| Doubao / Feishu / Kingsoft | `AppData\Local\...` | ByteDance/Kingsoft caches |

## JianyingPro Version-Dir Cleanup (the big win)

The updater leaves a full copy of every version under `Apps\`; only the newest is used.

1. **Find current version** — read `Apps\JianyingProPacket.xml`, look for `<full_appver value="X.Y.Z.NNNNN" />`.
2. **Quit Jianying fully** — `tasklist | grep -i jianying`; kill BOTH `JianyingPro.exe` and `JianyingProTray.exe` (the tray daemon lingers after the main app). Never delete while running (10+ processes = active project → unsaved-work risk).
3. **Delete every version dir except current** — ASCII-only script:

```powershell
$ErrorActionPreference = 'SilentlyContinue'
$apps = 'C:\Users\USER\AppData\Local\JianyingPro\Apps'
$keep = '11.6.0.14532'            # from full_appver
$before = (Get-PSDrive C).Free
$dirs = Get-ChildItem $apps -Directory | Where-Object { $_.Name -match '^\d' -and $_.Name -ne $keep }
foreach ($d in $dirs) { Remove-Item $d.FullName -Recurse -Force -ErrorAction SilentlyContinue }
$after = (Get-PSDrive C).Free
Write-Output ("Freed: {0:N2} GB" -f (($after-$before)/1GB))
```

4. **Verify** — `Apps\` should hold only the kept version + launcher files (`JianyingPro.exe`, `uninst.exe`, `Configure.ini`, `*.lib`).

## Verification
- `df -h /c /d` for before/after free space — `df` is instant (unlike `du`), safe to use.
- Re-list the cleaned directory to confirm only the intended folder remains.
- Clean up your own temp `.ps1` scan scripts when done.

## Notes: DaVinci Resolve (common "migrate to D drive" request)
- The app often already installs to `D:\`; C-drive leftovers are just `ProgramData\Blackmagic Design\Support` (LUT 1.3G + OFX plugins 623M — **program resources, not caches**) plus `AppData\Roaming\Blackmagic Design\DaVinci Resolve` config (~73M).
- Actual media cache lives in `DaVinci Resolve Media\` and `CacheClip\` — check those, not the install dir. In a clean install they may be empty.
