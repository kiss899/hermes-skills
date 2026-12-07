---
name: windows-disk-space-audit
description: "排查并回收 Windows 磁盘空间（C 盘满了时使用）。"
version: 1.0.0
author: Hermes Agent (电商宗师)
license: MIT
platforms: [windows]
metadata:
  hermes:
    tags: [windows, disk-space, cleanup, powershell, jianying, davinci-resolve, diagnosis]
---

# Windows 磁盘空间排查与清理

## 何时使用
- 用户说「C 盘满了 / 磁盘空间不足 / what's eating my disk」。
- 用户想把应用或数据迁到其他盘，需要先搞清楚空间实际占用在哪里。

## 血泪教训（先读这些——一定会踩坑）

1. **MSYS 的 `du` 在海量小文件目录上会卡死。** 对 `C:\Users\<user>` 或 `AppData` 跑 `du -sh` 会卡 10 分钟以上，因为 MSYS 要经 POSIX 层逐个 stat。**改用 PowerShell**（原生 NTFS，快得多）。

2. **PowerShell `.ps1` 文件必须是纯 ASCII。** `write_file` 写出的是无 BOM 的 UTF-8，但 PowerShell 5.1 会按 ANSI/GBK 读 `.ps1`——注释或字符串里一旦有中文就会乱码，触发 `ParserError: MissingEndParenthesisInExpression`。**你写的每个 `.ps1` 都必须 100% 英文。**（或者加 UTF-8 BOM。）

3. **Bash 会吞掉内联 `powershell -Command "..."` 里的 `$_`、`$sum`、`$_.Name`。** 双引号里的 `$vars` 会在传给 PowerShell 之前被 shell 展开。**永远先把脚本写到磁盘，再用 `-File script.ps1` 运行**，不要在带 `$_` 的情况下用内联 `-Command`。

## 诊断流程

优先扫描这些位置（按常见占用排序）：

| 位置 | 能抓到什么 |
|---|---|
| `C:\Users\<user>\AppData\Local` | 应用缓存——通常是头号杀手 |
| `C:\ProgramData` | 游戏/驱动缓存（NVIDIA shader、育碧等） |
| `C:\Program Files` / `(x86)` | 已安装的应用 |
| `C:\Users\<user>` 顶层 | 用户数据（视频、下载等） |

纯 ASCII 扫描脚本（每个位置一段），保存到 `C:\Users\<user>\scan.ps1`：

```powershell
$ErrorActionPreference = 'SilentlyContinue'
Get-ChildItem 'C:\Users\USER\AppData\Local' -Directory -Force | ForEach-Object {
    $sum = (Get-ChildItem $_.FullName -Recurse -Force | Measure-Object -Property Length -Sum).Sum
    '{0,8:N2} GB  {1}' -f ($sum/1GB), $_.Name
} | Sort-Object -Descending
```

后台运行（递归百万级小文件要几分钟）：

```bash
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\USER\scan.ps1" 2>&1
# always: background=true, notify_on_complete=true
```

## 已知空间杀手（Windows，国内用户常见）

| 元凶 | 位置 | 说明 |
|---|---|---|
| **剪映专业版 JianyingPro** | `AppData\Local\JianyingPro\Apps` | 自动更新会保留每一个旧版本目录（6.x→11.x），动辄 100+ GB。见下方清理步骤。 |
| NVIDIA shader 缓存 | `ProgramData\NVIDIA Corporation` + `...\NVIDIA` | 10–16 GB 编译后的 shader 缓存 |
| 游戏（育碧/Steam/Epic） | `ProgramData\<publisher>` | 数十 GB |
| 豆包 / 飞书 / 金山 | `AppData\Local\...` | 字节跳动/金山类缓存 |

## 剪映专业版版本目录清理（收益最大）

更新器会在 `Apps\` 下留下每个版本的完整副本；实际只用最新版。

1. **确认当前版本** — 读 `Apps\JianyingProPacket.xml`，找 `<full_appver value="X.Y.Z.NNNNN" />`。
2. **彻底退出剪映** — `tasklist | grep -i jianying`；同时结束 `JianyingPro.exe` 和 `JianyingProTray.exe`（主程序退出后托盘守护进程还会留着）。运行中切勿删除（10+ 进程 = 有活动项目 → 有丢失未保存工作的风险）。
3. **删除除当前版本外的所有版本目录** — 纯 ASCII 脚本：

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

4. **核对** — `Apps\` 里应只剩保留的版本 + 启动器文件（`JianyingPro.exe`、`uninst.exe`、`Configure.ini`、`*.lib`）。

## 验证
- 用 `df -h /c /d` 对比清理前后的可用空间——`df` 是瞬时的（不像 `du`），可以放心用。
- 再列一遍已清理目录，确认只剩预期文件夹。
- 完成后删掉自己写的临时 `.ps1` 扫描脚本。

## 备注：DaVinci Resolve（常见「迁到 D 盘」诉求）
- 程序往往已经装在 `D:\`；C 盘残留只是 `ProgramData\Blackmagic Design\Support`（LUT 1.3G + OFX 插件 623M——**是程序资源，不是缓存**），以及 `AppData\Roaming\Blackmagic Design\DaVinci Resolve` 配置（约 73M）。
- 真正的媒体缓存在 `DaVinci Resolve Media\` 和 `CacheClip\`——查这些，而不是安装目录。干净安装时它们可能是空的。
