# Win11下 Quartus 认不到 USB-Blaster（代码 52）解决方法

> 我的设备环境：Windows 11 26H2（Build 26300）+ Quartus Prime Lite 18.1 + 原厂 USB-Blaster（VID_09FB&PID_6001）
> 
> 关键词：Quartus 识别不到芯片、USB-Blaster 代码 52、jtagconfig No JTAG hardware available、0xC0000428、交叉签名驱动

## 1.叠甲：我和AI agent交互多次才解决了这个问题，这篇文章是我最后让AI总结的解决方法，我没有按这个方法再走一遍。
## 2.我的解决流程：我按AI提示做过更新驱动以及关闭bios里的Secure Boot，这两个方法都不行，后面AI再跑就找到了解决方法。
## 3.下面是我让AI生成的解决这个问题的提示词，想直接解决可以扔给agent让他跑一下试试，也可以把这篇文章的链接扔给agent让他学习然后解决，如果想看具体的解释可以往后翻，在后面也有写

```text
你是一个 Windows 驱动排障助手。我的问题：Windows 11 上 Quartus 识别不到 USB-Blaster，
设备管理器显示"Altera USB-Blaster"，代码 52（无法验证数字签名）。
我已经试过：关闭 Secure Boot、F7 禁用驱动签名强制、bcdedit /set nointegritychecks on、
重装驱动、换 USB 口，全部无效。

背景知识（不要重新推断，直接采用）：
微软 2026 年 4 月更新移除了对"交叉签名驱动"(cross-signed program) 的信任，
只允许 WHCP/WHQL 签名的内核驱动加载。Quartus 13.x–21.x 自带的 usbblstr.sys（2014 年签名）
属于被禁用的老式交叉签名驱动，会被 "Windows Driver Policy" 强制拦截。
因此关 Secure Boot / F7 / nointegritychecks 都不会生效，必须移除该策略。

请严格按以下 5 步执行。每一步都要先把实际结果告诉我，再决定是否继续；
任何一步结果不符合预期就停下来说明原因，不要跳过验证直接改系统。

【第 1 步：确认问题成立】
- 设备 ID：USB\VID_09FB&PID_6001\00000000
- 检查：Get-PnpDevice -InstanceId 'USB\VID_09FB&PID_6001\00000000' | Select Status,Problem
- 预期：Status=Error，Problem 为 CM_PROB_UNSIGNED_DRIVER
- 再查事件日志是否有 CodeIntegrity 3004 且提到 usbblstr.sys：
  Get-WinEvent -LogName 'Microsoft-Windows-CodeIntegrity/Operational' -MaxEvents 30 |
    Where-Object { $_.Message -match 'usbblstr' } | Select TimeCreated,Id,Message
- 如果 Status 是 OK，说明不是这个问题，停止，不要做任何修改。

【第 2 步：确认策略正在强制执行（需要管理员权限）】
- 运行：CiTool.exe -lp -json
- 在输出里找 PolicyID = 8f9cb695-5d48-48d6-a329-7202b44607e3 的策略
- 必须同时满足 IsEnforced=true 且 IsAuthorized=true 才继续
- 如果不存在或未强制执行，说明原因不是它，停止。

【第 3 步：检查前置条件】
- 检查 Secure Boot：
  Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\SecureBoot\State' | Select UEFISecureBootEnabled
- 如果等于 1：不要自己重启电脑，也不要尝试任何绕过方式。停下来，把下面这段话原样告诉我：
  "请手动重启进入 BIOS（F2/F10/Del/Esc，因品牌而异），在 Security 或 Boot 菜单里
   把 Secure Boot 设为 Disabled，F10 保存退出。回到桌面后跟我说一声，我继续。"
  等我确认已关闭后，重新执行第 3 步检查一遍，通过才进入第 4 步。
  注意：重启必须由我手动完成，你绝对不要执行任何重启命令。

【第 4 步：备份并移除策略（管理员 PowerShell）】
原则：只改名，不删除，保证可回滚。
- 找一个没被占用的盘符（下面用 S:，被占用就换 T: / U: / V:）
- mountvol S: /s
- 列出确认：Get-ChildItem "S:\EFI\Microsoft\Boot\CiPolicies\Active"
  （文件名以 { 开头，扩展名可能是大写 .CIP，按 GUID 忽略大小写匹配）
- 改名：
  Get-ChildItem "S:\EFI\Microsoft\Boot\CiPolicies\Active" |
    Where-Object { $_.Name.ToLower().Contains('8f9cb695') } |
    ForEach-Object { Rename-Item $_.FullName ($_.Name + '.bak') }
- 如果 Windows 目录下也有同名策略，一并处理：
  Get-ChildItem "$env:windir\System32\CodeIntegrity\CIPolicies\Active" |
    Where-Object { $_.Name.ToLower().Contains('8f9cb695') } |
    ForEach-Object { Rename-Item $_.FullName ($_.Name + '.bak') }
- mountvol S: /d
- 把每一步的实际输出贴给我确认。

【第 5 步：收尾，由用户手动重启】
- 第 4 步做完后，不要重启电脑，不要执行 Restart-Computer / shutdown /r / logoff
  或任何等价操作。重启会直接中断你我的会话，也会打断我手头没保存的工作。
- 把下面这段话原样告诉我：
  "策略已经改名完成，需要重启才生效。请先保存好手头的工作，然后自己手动重启电脑。
   重启回来后跟我说一声'好了'，我再跑验证。"
- 重启后的验证（等我回来后再执行，不要自己造重启条件）：
  Get-PnpDevice -InstanceId 'USB\VID_09FB&PID_6001\00000000' | Select Status,Problem
  预期：Status=OK
  再运行 Quartus 的 jtagconfig（路径示例：C:\intelFPGA_lite\18.1\quartus\bin64\jtagconfig.exe）
  预期输出类似：1) USB-Blaster [USB-0]  020F30DD  10CL025...
- 如果重启后仍然失败，让我把完整的错误信息和事件日志贴给你，不要重复尝试其他暴力手段。

【硬性约束】
- 绝不执行重启、关机、注销类命令（Restart-Computer / shutdown /r / logoff 等），
  重启一律由我手动完成，你只负责提醒我给命令
- 不要删除任何文件，只允许改名（加 .bak 后缀）
- 不要修改 Secure Boot 以外的任何启动配置（不要用 bcdedit、不要开测试模式）
- 每次修改系统前，先说明将要执行什么、影响是什么，并等我确认
- 不要建议"重装系统"或"重装 Quartus"，这个问题与它们无关
- 如果用户的 Windows 版本低于 24H2，或系统是 2026 年 4 月之前的版本，
  先说明本方案可能不适用，并解释为什么（老系统上真正的原因通常只是驱动签名强制）
```
## 恢复原状

把 `.CIP.bak` 改回 `.CIP`，重启即可让策略重新生效。

```powershell
# 管理员 PowerShell
mountvol S: /s
Get-ChildItem "S:\EFI\Microsoft\Boot\CiPolicies\Active" -Filter '*.bak' |
  ForEach-Object { Rename-Item $_.FullName ($_.FullName -replace '\.bak$','') }
mountvol S: /d
```
# 详细解释：
## 一、结论

**微软在 2026 年 4 月的 Windows 更新里，正式移除了对「交叉签名驱动」（cross-signed program）的信任**，只允许通过 WHCP/WHQL 认证的内核驱动加载。而 Quartus 13.x～21.x 里自带的 USB-Blaster 驱动（`usbblstr.sys` 2.12.0.0）是 2014 年的老式交叉签名驱动，直接被内核策略拦死。

所以你会看到：

- 设备管理器：`Altera USB-Blaster` 黄色感叹号，**代码 52**
- Quartus Programmer 的 Hardware Setup 里没有USB-Blaster
- `jtagconfig` 输出 `No JTAG hardware available`
![USB-Blaster黄色感叹号](https://i-blog.csdnimg.cn/direct/ccf04c0da9664c32b91d8110942e6336.png)
![Hardware Setup 里没有USB-Blaster](https://i-blog.csdnimg.cn/direct/ffc6a1264f624cc680487c8ca616032b.png)
## 二、解决方案

> 前提：以下操作都需要**管理员权限**。方案 B 还要求**先关闭 Secure Boot**。
> 风险提示：关闭该策略会降低系统安全性（允许更多老式驱动加载）。开发机可以接受，生产环境请自行权衡。

### 方案 A：用 CiTool 移除策略（需要 2026 年 7 月及以后的更新）

```
CiTool.exe --remove-policy "{8F9CB695-5D48-48D6-A329-7202B44607E3}"
```

然后重启。

##### <mark>实测：在 26H2（26300.9974）上这条命令会**卡住不动**，不报错也不返回。如果你也遇到，直接走方案 B。

### 方案 B：手动移除 EFI 分区上的策略文件（通用，实测有效）

Secure Boot 先关掉（BIOS （不同品牌进bios不一样，我的y9000p是开机的时候一直按着fn ，同时连点f2 ） → 找到Secure Boot或者中文安全启动 → Disabled或者中文关闭 → 保存），开机进系统后**以管理员身份**打开 PowerShell：

```powershell
# 1. 挂载 EFI 系统分区（S: 被占用就换 T:、U: 等）
mountvol S: /s

# 2. 看一下有些什么
dir "S:\EFI\Microsoft\Boot\CiPolicies\Active"

# 3. 把强制策略改名（注意文件名以 { 开头，扩展名可能是大写 .CIP）
Rename-Item "S:\EFI\Microsoft\Boot\CiPolicies\Active\{8f9cb695-5d48-48d6-a329-7202b44607e3}.CIP" `
            "{8f9cb695-5d48-48d6-a329-7202b44607e3}.CIP.bak"

# 4. 卸载
mountvol S: /d
```

然后重启。

**这里用的是改名而不是删除**，随时可以改回去恢复原状。

### 验证

重启后：
![设备管理器感叹号消失](https://i-blog.csdnimg.cn/direct/a3017555392a4af0934c305c9942bb8c.png)
![可以烧录](https://i-blog.csdnimg.cn/direct/769134eaf3c64b0e8e23dcfd75a8326d.png)

```
> jtagconfig

1) USB-Blaster [USB-0]
  020F30DD   10CL025(Y|Z)/EP3C25/EP4CE22
```

设备管理器感叹号消失，Quartus Programmer → Hardware Setup 里出现 `USB-Blaster [USB-0]`，Auto Detect 正常，可以烧录。

## 三、恢复与复发

**恢复原状**：把 `.CIP.bak` 改回 `.CIP`，重启。

**注意复发**：Windows 功能更新有可能重新下发这条策略。表现是下载器又消失、代码 52 又回来。重复方案 B 即可，文件名不变。

判断是否复发：

```powershell
Get-PnpDevice -InstanceId 'USB\VID_09FB&PID_6001\00000000' | Select-Object Status,Problem
```

`Status = Error` 就是又中招了。

## 四、现象与排查过程

### 1. 设备能枚举，但驱动起不来

```
设备: USB\VID_09FB&PID_6001\00000000
状态: Error
问题: CM_PROB_UNSIGNED_DRIVER (Code 52)
驱动: usbblstr.sys 2.12.0.0
签名: FTDI / VeriSign，2014 年签发，目录 usbblstr.cat 由 Altera 2015 年签发（SHA-1）
```

设备在，说明 USB 通信没问题；驱动加载失败，所以 Quartus 拿不到硬件。

### 2. 事件日志给出了关键线索

事件查看器 → 应用程序和服务日志 → Microsoft → Windows → **CodeIntegrity → Operational**：

```
事件 ID 3004：
Windows is unable to verify the image integrity of the file
\Device\HarddiskVolume3\Windows\System32\drivers\usbblstr.sys
because file hash could not be found on the system.

事件 ID 411（Kernel-PnP）：
Problem: 0x34
Problem Status: 0xC0000428   ← STATUS_INVALID_IMAGE_HASH
```

注意：**同一台机器上另一个老驱动 `XLGuard.sys`（迅雷的）也在同一时间被同样的 3004 拦掉**。两个互不相关的老驱动同时被拦，说明不是某个驱动的问题，而是系统级的驱动信任策略变了。

### 3. 为什么常规办法全部无效

| 尝试 | 结果 | 原因 |
|---|---|---|
| 关闭 Secure Boot | ❌ 仍然 52 | 这是内核信任策略，不是 Secure Boot 校验 |
| 重启按 F7「禁用驱动程序强制签名」 | ❌ 仍然 52 | F7 关的是 DSE，管不到 WDAC 策略 |
| `bcdedit /set nointegritychecks on` | ❌ 仍然 52 | 同上，只影响 DSE |
| 重装/更新驱动、换 USB 口 | ❌ 仍然 52 | 驱动文件本身没问题，是被策略拒绝加载 |
| 关内存完整性（HVCI） | ❌ 无效 | 本机 HVCI 本来就是关的 |

### 4. 真正的原因

微软官方博客（2026-03-26）：

> This new kernel trust policy applies to systems running Windows 11 24H2, Windows 11 25H2, Windows 11 26H1, and Windows Server 2025 **in the April 2026 Windows update**. All future versions of Windows 11 and Windows Server will enforce the new kernel trust policy.

翻译过来：从 2026 年 4 月更新开始，只信任 WHCP/WHQL 签名的驱动，另外维护一份「白名单」放行少数广泛使用的老驱动。你那颗 2014 年的 USB-Blaster 驱动不在白名单里。

用 `CiTool` 可以直接看到这条策略正在强制执行：

```
> CiTool.exe -lp -json

PolicyID   : 8f9cb695-5d48-48d6-a329-7202b44607e3
Name       : Microsoft Windows Cross Certificates for Code Integrity Exceptions Policy
IsEnforced : true
IsAuthorized: true
```



## 哪些老设备会受影响

不止 USB-Blaster。凡是 2021 年前签发、走交叉签名（VeriSign/Symantec + 微软交叉证书）的内核驱动，都可能中招，例如：

- Altera / Intel 老版 USB-Blaster、USB-Blaster II 驱动
- 各种老式编程器、仿真器（J-Link 老版本、老版 XDS100 等）
- 部分国产安全/加速软件的内核驱动

判断方法：看 `usbblstr.cat`/驱动 `.sys` 的签名证书是不是 2021 年前的旧证书。

## 五、长期方案

如果有条件，最干净的还是换新驱动：较新的 Quartus（23.x 及以后）发布的驱动做了 WHCP 签名，不会再被拦。但如果你用的是 Cyclone IV / MAX II 这类老器件，新版本 Quartus 未必支持，那这个「改名」方案就是最实用的办法。

## 参考

- [Advancing Windows driver security: Removing trust for the cross-signed driver program（微软官方博客）](https://techcommunity.microsoft.com/blog/windows-itpro-blog/advancing-windows-driver-security-removing-trust-for-the-cross-signed-driver-pro/4504818)
- [The Windows Driver Policy（微软支持文档，含关闭方法）](https://support.microsoft.com/en-us/windows/hardware/drivers/the-windows-driver-policy)
- [Deprecation of Software Publisher Certificates and Commercial Release Certificates](https://learn.microsoft.com/windows-hardware/drivers/install/deprecation-of-software-publisher-certificates-and-commercial-release-certificates)
