# A Geofenced PowerShell Kit Behind Cracked-Software Lures

Category: infrastructure-setup-patterns  
Published: 2026-12-21  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/encrypted-powershell-kit

A README on GitHub offers a cracked program and one line to paste into PowerShell, and that line starts a kit of scripts. In the copies that were read, the kit checks which country the computer is in, sends a description of the computer and two screenshots to its server, and starts a program that, from reading it, stays on the computer and takes orders from a server. At the end the visitor sees an error message made up by the script.

The cracked-software lures of the [Windows Defender case](../windows-defender-cc-lure-repos/) that name `ps-ps[.]cc`, `power-shell[.]cc`, `git-software[.]cc` or `windows-defender[.]cc` lead to this kit. It also runs on `cmcfd[.]cfd` and `shcmd[.]cfd`, two hosts that the [Cyberpunk case](../github-game-lure-hidden-screenconnect/) lists as a second group, apart from its fake installer. Each of these two hosts has a known lure, a GitHub page about GTA 6 whose line holds the host name backwards. Four more repositories had a command with two other hosts of that group, `kernelscv[.]cfd` and `nkrnl[.]cfd`. The second script of `cmcfd[.]cfd` and `shcmd[.]cfd` is the one that was read in full, so the steps below come from their copies. An older version from `trust-soft[.]cc` follows them.

![hand\-drawn diagram with the lure route above and the steps of the second script below](images/da1d645484d5.png)

*The two ways into the kit\. The numbers show the order inside the second script\, which was read and not run to the end\. The command server was not contacted*

## The lure

The lure is usually the README of a cracked-program repository. Its line downloads a small first script, which then asks for the kit's second script with a fixed User-Agent. In most copies that is a string of 111 or 112 letters. Most public scans that asked for `/encrypted/update.ps1` without that string got an HTTP 403 answer.

This case lists 26 repositories whose README command names `github-software[.]su`, `true-soft[.]su` or `trust-soft[.]cc`. All 26 are forks, whose owners may only have copied a lure. The 27th offers a PC version of GTA 6. Its README links twice to a ZIP file on `gta-6-port[.]cc`, which answered 404 on 2026-12-27, and how a visitor gets from there to the script is not known.

## The scripts

The first script of `shcmd[.]cfd` is 675 bytes long, turns on TLS 1.2 and carries its real command as base64 text, which CyberChef decodes.

![cyberchef with base64 text as input and a six\-line powershell command as output](images/2e717439309d.png)

*The base64 text of shcmd\'s first script\, decoded\. \(1\) The second script\. \(2\) The fixed User\-Agent\. The host is live in the picture\, so don\'t open it*

Once decoded, the command downloads `shcmd[.]cfd/apix.ps1` with a User-Agent of 112 letters and runs the answer with `Invoke-Expression`. When I ran the first script on 2026-12-21, in a sandbox that blocks program starts, the second script arrived and ran until a call that works only on Windows stopped it, so no downloaded program ran.

The first script of `free-software[.]cc` is 8,892 bytes long and keeps its command under ten layers of encryption, all AES-256 in CBC mode. In front of each layer stand its key, a second key and a checksum (HMAC-SHA-256), and the text under it is compressed. The keys travel with the data, so the encryption only hides the command from somebody who reads the file. The error texts in the script name a tool called PSObfuscator.

![obfuscated powershell in an editor with the aes mode and the key and the decryption call marked](images/e2d682c1bb16.png)

*Lines 24 to 34 of free\-software\'s Setup\.ps1\, where it decrypts its command\. The notes in italics are mine*

The decrypted command is the same kind of request, for its own `/encrypted/update.ps1`. When I ran this first script the same day, the server answered 403, so its second script was not received. The User-Agent has 111 letters and is exactly the one in the copies of `/powershell/Loader.ps1` that urlscan.io stored from `true-soft[.]su` and from `power-shell[.]cc`, a host of the Windows Defender case.

### Loaders

On the hosts with `/encrypted/update.ps1` the ten layers came late in October. Before that the first script was a short text with its command as base64, 490 bytes long on `true-soft[.]su` and 494 bytes on `trust-soft[.]cc`. Public scans recorded the file of `trust-soft[.]cc`, byte for byte, on `ps-ps[.]cc` from 2026-10-05 and on `power-shell[.]cc` on 2026-10-19. These are two hosts of the Windows Defender case, and the file asks `trust-soft[.]cc` for `/encrypted/update.ps1`, so the lures that named them started this kit. On 2026-10-23 `power-shell[.]cc` had a copy that asks its own host.

From 2026-10-26 on public scans hold six more first scripts with ten layers, five of them from hosts of the Windows Defender case. I took them apart as text, without running them. Every checksum is right, and under the last layer stands the same request for `/encrypted/update.ps1`. Only the host and the User-Agent change:

| Host and path | Public scans | Second script from | User-Agent |
|---|---|---|---|
| `ps-ps[.]cc` and `power-shell[.]cc` /powershell/Loader.ps1 | 2026-10-26 to 2026-10-27 | `power-shell[.]cc` | the 111 letters |
| `git-software[.]cc` /ps/Setup.ps1 | 2026-11-01 to 2026-11-02 | `git-software[.]cc` | the 111 letters |
| `ps-ps[.]cc` /ps/Update.ps1 | 2026-11-05 | `git-software[.]cc` | the 111 letters |
| `windows-defender[.]cc` /updater/Fix.ps1 | 2026-11-09 to 2026-11-10 | `windows-defender[.]cc` | the 111 letters |
| `windows-defender[.]cc` /updater/KB5062087.ps1 | 2026-12-24 | `windows-defender[.]cc` | `DEFENDER` |
| `gta-6-port[.]cc` /powershell/Setup.ps1 | 2026-12-25 | `gta-6-port[.]cc` | `GTA-VI-PORT` |

On 2026-10-30 the daily report aiutil/github-researcher described the new wrapper on `git-software[.]cc` without decrypting it.

![editor with a table of ten layers and their checksums and the decrypted powershell request marked](images/b5829d8862fe.png)

*What my unpacking script wrote for the newest copy\. The mark shows the request under the tenth layer\. The hosts are written with brackets here*

The two newest copies use a short word that fits the lure in place of the long string, so a search for the long string misses them.

`cmcfd[.]cfd` had served its own `apix.ps1` on 2026-12-11. Compared line by line, the two copies differ in only two lines, the host name and the password of the archive.

![two versions of a script side by side with two changed lines highlighted](images/45a51115f363.png)

*Lines 31 to 42 of the two copies of apix\.ps1\. \(1\) The host\. \(2\) The archive password\. The hosts are live in the picture\, so don\'t open them*

### Geofence

The script asks ipwho.is where the computer is, and tries ipapi.co and then ipinfo.io only if it has no country yet. If none of them answers, it uses the region set in Windows. It stops if the country is Russia, Belarus, Ukraine, Kazakhstan, Kyrgyzstan, Tajikistan, Turkmenistan, Uzbekistan, Armenia, Azerbaijan or Moldova.

![powershell code in an editor with the country list and three lookup services and the exit line marked](images/9216221b93a7.png)

*Line 44 and lines 84 to 119 of shcmd\'s apix\.ps1\. The notes in italics are mine\. The other lines are the script\'s own*

### Steps

This is what the script is written to do, in order:

1. If it has administrator rights, it tells Microsoft Defender to skip its working folder, `%TEMP%\svc_` followed by a random number. This comes before the country check.
2. It checks the country.
3. It collects the serial number of drive C: or the machine UUID, the Windows version, the installed antivirus products, the PowerShell version, the computer name and the country, and sends them to `start.php` on its own host inside the web address.
4. It downloads `/assets/2.zip` and `/assets/7za.exe` from the same host into the working folder, where the archive is saved as `1.zip`.
5. It takes a screenshot of the whole screen and uploads it to `screen.php`.
6. It unpacks the archive with 7-Zip and the password, and starts `out\2\2.exe`.
7. It calls `end.php` with the same details. Then it shows a false error about kernel32.dll with a link to a Microsoft page about error 0xc0000135. Progress bars that measure nothing run between the steps.
8. It takes a second screenshot while the error is on the screen.
9. When the visitor presses Enter, it clears the PowerShell command history, deletes the history file and turns off saving.

The script also has code to run whatever `start.php` and `end.php` answer, but it discards the answer first, so as written that part does nothing.

Both scripts run in memory, and my sandbox run of the `cmcfd[.]cfd` copy recorded no written file before the script stopped.

### Older version

A public scan of 2026-09-27 stored the second script of `trust-soft[.]cc`, the one that the loaders on `ps-ps[.]cc` and `power-shell[.]cc` asked for. The three lookup services, the eleven countries, the working folder, the two screenshots, the false error and the clearing of the history are the same as in `apix.ps1`. It takes the archive and 7-Zip from `rabbids[.]cc`, unpacks with the password 1 and starts a program called `javaw.exe`. Besides the screenshots it sends only the computer name and the country, and its User-Agent is `GREETINGSFROMTHERABBIDSTEAM`. The archive itself is not in any copy I have.

The researcher Zero-winter described this version on 2026-09-04, as it came from `github-software[.]su` and `rabbitfuns[.]su`. The User-Agent and the password in that post are the same. The program is called `Helper.exe` there, and the false error names `keygen.dll`.

## The payload

The archive that `cmcfd[.]cfd` served on 2026-12-11 holds an unsigned 64-bit Windows program that calls itself Desktop Window Manager. Read in a REMnux virtual machine and not run, the program is written to quit at once when it sees signs of a virtual machine or an analysis sandbox.

Otherwise it creates the mutex `Global\RuntimeBrokerAds` and copies itself to `C:\ProgramData\Windows\Microsoft\dwm.exe` as a hidden system file. It creates four scheduled tasks with Microsoft-like names and asks Defender to skip two ProgramData folders.

The program talks to `moooooooooooops[.]cv` over a WebSocket and downloads tasks over port 408. It stores what it downloads in the user's registry in chunks of 200 KB, and its backup server names sit under duckdns.org. Neither layer of its hidden strings names passwords or wallets to steal. I did not read its main command loop, and from the rest I judge it to be a bot that waits for tasks. Socket's report of 2026-12-07 on Mops Stealer gives the same host and mutex, though another file name for the installed copy, so this program is likely that one, and in Socket's account it fetches a plugin that steals passwords and wallet data when its server sends the task.

Two newer archives were downloaded in a sandbox on 2026-12-21 and not opened, so it is not known whether they hold the same program.

| Archive | Size in bytes | Entries | SHA-256 |
|---|---|---|---|
| `pisichka[.]cc/encrypted/1.zip` | 625,587 | 2 | `14953bf267bd612d38b6af0eb6f0eedde3d647bf37d8c00e528436712e579051` |
| `shcmd[.]cfd/assets/2.zip` | 605,463 | 2 | `39c25669926b88c4e64a90462b17e16d729c495d5115503f2d1a8e0726563ee4` |

The `7za.exe` that public scans recorded on `rabbids[.]cc` and `pisichka[.]cc` is the same file (SHA-256 bfb34635f295df13...). It is the genuine 32-bit program from 7-Zip 26.02, byte for byte the copy in that release's official package, so finding that file on a server is not a sign of this kit.

## Infrastructure

The second script and the archive mostly keep the same paths, and those paths are the best pivot. This is one of the searches on urlscan.io:

```
filename:"encrypted/1.zip"
```

![urlscan search for the file name encrypted\/1\.zip with one result and its archive marked](images/32c7e014c7b4.png)

*The search on urlscan\.io on 2026\-12\-24\, limited to the last 30 days without an account\. Don\'t open the address in the picture*

Without an account the search goes back 30 days and finds one host. That scan, from 2026-12-19, recorded an archive of 563,172 bytes with the SHA-256 `91b9c1980d38770e7e99c7367fb4ffc8bd8b69181f69e7c36765adad931f8c4f`. The copy downloaded for this case from the same address two days later is a different file, so a hash finds only one version of the archive. With a longer history the public scans hold 15 versions between 2026-08-08 and 2026-12-19, and their hashes are in `files.csv`. Searches for the kit's paths returned these hosts:

| Host | Path seen | Address | Dates of the public scans |
|---|---|---|---|
| `verificator[.]cc` | /encrypted/1.zip | 192.162.199[.]184 | 2026-08-08 |
| `github-software[.]su` | /encrypted/1.zip | 192.162.199[.]22 | 2026-08-30 to 2026-08-31 |
| `rabbitfuns[.]su` | /encrypted/1.zip | 192.162.199[.]22, then 196.251.122[.]7 | 2026-09-01 to 2026-09-12 |
| `true-soft[.]su` | /powershell/Loader.ps1, /encrypted/update.ps1 (403) | 196.251.122[.]7 | 2026-09-10 to 2026-09-13 |
| `trust-soft[.]cc` | /powershell/Loader.ps1, /encrypted/update.ps1 | 196.251.107[.]72 | 2026-09-21 to 2026-10-19 |
| `rabbids[.]cc` | /encrypted/1.zip, /encrypted/7za.exe | 196.251.107[.]72 | 2026-09-21 to 2026-10-19 |
| `fucksociety[.]cc` | /encrypted/1.zip | 109.238.86[.]133 | 2026-11-03 |
| `free-software[.]cc` | /powershell/Setup.ps1 and /encrypted/update.ps1 (a check page, then 403) | 109.238.86[.]133, then 85.193.69[.]72 | 2026-11-19 to 2026-12-21 |
| `pisichka[.]cc` | /encrypted/1.zip, /encrypted/7za.exe | 85.193.69[.]72 for the archive, 185.7.214[.]205 for 7-Zip | 2026-12-19 |
| `gta-6-port[.]cc` | /powershell/Setup.ps1, /encrypted/update.ps1 (403) | 85.193.69[.]72, then 185.7.214[.]205 | 2026-12-25 |

The scripts link some of these hosts as well. The second script of `trust-soft[.]cc` takes its files from `rabbids[.]cc`. The loader on `ps-ps[.]cc` asked for the second script at `trust-soft[.]cc` first, at `power-shell[.]cc` from 2026-10-26 and at `git-software[.]cc` on 2026-11-05.

The servers lead back to the Windows Defender case. Until October the kit had its servers almost to itself. The newest 100 public scans of 196.251.107[.]72 show five names, `trust-soft[.]cc`, `rabbids[.]cc`, `fucksociety[.]cc`, `power-shell[.]cc` and `ps-ps[.]cc`, and all five belong to this kit or to that case. Two more names are likely hosts of the kit. `easy-soft[.]su` answered from the address of `true-soft[.]su` on 2026-09-08 with an empty page, and a public scan of 2026-08-05 asked `gitbase[.]su` for `/encrypted/7za.exe` and recorded no answer. No public scan shows a file on either, so they are not in the indicator file.

Since November most of the hosts have stood on servers that other sites use too, where a shared address says little. What ties them to the kit there is the script. `git-software[.]cc`, `ps-ps[.]cc`, `windows-defender[.]cc`, `fucksociety[.]cc` and `free-software[.]cc` were on 109.238.86[.]133 in November. In December `windows-defender[.]cc`, `free-software[.]cc`, `pisichka[.]cc` and `gta-6-port[.]cc` answered from 85.193.69[.]72 or 185.7.214[.]205, or from both. All three addresses probably belong to a protection service that calls itself Amper. Its check page is what `free-software[.]cc` sent to public scans from 109.238.86[.]133 on 2026-11-19 and from 85.193.69[.]72 on 2026-12-12.

![hand\-drawn board of seven server addresses with the host names seen on each](images/7e8a71012613.png)

*The kit\'s hosts by server address\, with hosts of the two linked cases\. Two addresses with one host each are left out*

`cmcfd[.]cfd` and `shcmd[.]cfd` shared the address 2.26.150[.]12, and the command server of the program from `cmcfd[.]cfd` had the address 192.162.199[.]167.

Six of the domains were registered through the registrar NICENIC. The first was `verificator[.]cc` on 2026-07-27, followed by `trust-soft[.]cc` and `rabbids[.]cc` on 2026-09-18, `fucksociety[.]cc` on 2026-10-14, `free-software[.]cc` on 2026-11-14 and `pisichka[.]cc` on 2026-12-13. `gta-6-port[.]cc` came on 2026-12-19 from another registrar, NameSilo. Each was in a public scan within three weeks of its registration.

![timeline of ten hosts from july to december with registration dates and scan periods](images/b6f0fe942c06.png)

*Registration and public scans of the kit\'s hosts in 2026\. A scan shows when somebody looked\, not when a host went live*

On 2026-12-22 `fucksociety[.]cc` used the name servers `coral[.]spicas[.]top` and `harbor[.]spicas[.]top`, which hosts in the Windows Defender case also used. `free-software[.]cc` and `pisichka[.]cc` shared `onyx[.]limerence[.]at` and `willow[.]limerence[.]at`, which a host in [github-lure-page-hops](../github-lure-page-hops/) also used. `willow[.]limerence[.]at` itself answered public scans from 185.7.214[.]205 in December, so the second pair probably belongs to the protection service. For the first pair it is not known whether it belongs to a provider or to the actor.

## Recap

1. The visitor finds a GitHub page that offers a cracked program and pastes its line into PowerShell.
2. The first script asks for the second one with a fixed User-Agent.
3. The second script stops in eleven countries.
4. Elsewhere it sends a description of the computer, downloads an archive and 7-Zip, and uploads a screenshot.
5. It starts the program from the archive, shows a false error, uploads a second screenshot and clears its traces in the PowerShell history.
6. The program from `cmcfd[.]cfd` is written to hide as `dwm.exe` and to fetch tasks from its operator's server, `moooooooooooops[.]cv`.

Steps 1 and 2 come from the README commands and the first scripts. Steps 3 to 5 were read in `apix.ps1`, and step 6 in the program of 2026-12-11.

## Detection

The two long User-Agent strings and most of the paths were seen in the sandbox or in public scans. The three short User-Agent values, `/assets/7za.exe`, the three PHP files and all other endpoint and network rows come from reading the scripts and the program, the README row comes from the lure commands, and none of the rows was tested on recorded events of the attack.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `-UserAgent` in one line with `/encrypted/update.ps1` or `/apix.ps1`, and one of the User-Agent values given under Network artifacts |
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `PSObfuscator`, a name in the error texts of the first scripts with ten layers |
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `irm` with `-join` and a quoted host written backwards, such as `"dfc[.]dmchs"[-1..-99]` |
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `ipwho.is`, `ipapi.co` and `ipinfo.io` in one script with `start.php` or `7za` |
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `Add-MpPreference -ExclusionPath $work` in a script that builds `$work` from `$env:TEMP` and `svc_` |
| Defender Operational | 5007 | `New Value` | A new exclusion for a folder `%TEMP%\svc_` followed by a number, only when the script has administrator rights |
| Sysmon | 1 | `Image`, `CommandLine` | `7za.exe` in `%TEMP%\svc_*` with `x` and a `-p` password |
| Sysmon | 1 | `Image` | `out\2\2.exe`, or `out\1\javaw.exe` in the older version, in the same folder |
| Sysmon | 11 | `TargetFilename` | `C:\ProgramData\Windows\Microsoft\dwm.exe` |
| Sysmon | 1 | `Image` | `C:\ProgramData\Windows\Microsoft\dwm.exe`. The real dwm.exe lives in System32 |
| Sysmon | 23 or 26 | `Image`, `TargetFilename` | `powershell.exe` deleting `ConsoleHost_history.txt` |
| Running computer, no log | none | Mutex name | `Global\RuntimeBrokerAds` |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Web proxy that reads encrypted traffic | none | User-Agent | `DEFENDER`, `GTA-VI-PORT` or `GREETINGSFROMTHERABBIDSTEAM` alone, or 111 or 112 letters that start with `aiz`, both strings below |
| Web proxy that reads encrypted traffic | none | URL | `/apix.ps1`, `/assets/2.zip`, `/assets/7za.exe`, `/encrypted/update.ps1`, `/encrypted/1.zip`, `/encrypted/7za.exe`, `/powershell/Setup.ps1`, `/powershell/Loader.ps1`, `/ps/Setup.ps1`, `/ps/Update.ps1`, `/updater/Fix.ps1` or `/updater/KB5062087.ps1` |
| Web proxy that reads encrypted traffic | none | URL | `start.php` or `end.php` with `pc=`, `country=`, `hwid=`, `osbuild=` and `av=` |
| Web proxy that reads encrypted traffic | none | Method, URL | POST to `screen.php` on the same host |
| Sysmon | 22 | `Image`, `QueryName` | `powershell.exe` asking for `ipwho.is`, and for `ipapi.co` or `ipinfo.io` if that gave no country |
| Sysmon | 22 | `QueryName` | `moooooooooooops[.]cv` |
| Sysmon | 3 | `Image`, `DestinationPort` | `C:\ProgramData\Windows\Microsoft\dwm.exe` and `408` |

These are the two long User-Agent strings, the first from `free-software[.]cc` and the second from `shcmd[.]cfd` and `cmcfd[.]cfd`:

```
aizkHkKtfNdzmaycOJfjhDPaNLCVYKMMpkAcUysyIpYjAUhNLqsQLGyVyIWfCgnEBiJYejrZLwCwhmVkEjIxKHePMYeeEMWXarInkmuwrUmzBIs
aizzHkKtfNdzmaycORjfhjDPaNCLVYKMMpkAcUysyIpYjAUhNLqsQLGyVyIWfCgnEBiJYejrZLwCwhmVkEjIxKHePMYeeEMWXarInkmuwrUmzBIs
```

### Repository artifacts

| Where | What to match |
|---|---|
| README | A PowerShell command that names `github-software[.]su`, `true-soft[.]su` or `trust-soft[.]cc`, or a link to `gta-6-port[.]cc` |
| README | `irm` with `-join` and a quoted host written backwards, such as `"dfc[.]dmchs"[-1..-99]` for `shcmd[.]cfd` |

### Sigma rule

PowerShell Checks, Decrypts, Unpacks and Runs Code in One Script Block, experimental. It matches the ten-layer first scripts, all seven copies, and was not tested on recorded events of the attack.

```yaml
title: PowerShell Checks, Decrypts, Unpacks and Runs Code in One Script Block
id: b3cb28f9-eefb-471e-b759-fa998af73f96
status: experimental
description: |
    One script block checks a keyed hash, decrypts data, unpacks it and holds a command that turns text into code.
    The scripts this rule comes from repeat that for several layers.
author: LOLHub
date: 2026-12-27
license: CC-BY-4.0
tags:
    - attack.execution
    - attack.stealth
    - attack.t1059.001
    - attack.t1140
    - attack.t1027.013
    - lolhub.readme-paste-trap
    - groundwork.encrypted-powershell-kit
logsource:
    product: windows
    category: ps_script
    definition: PowerShell script block logging must be switched on (event 4104)
detection:
    selection_decrypt:
        ScriptBlockText|contains|all:
            - 'HMACSHA256'
            - '.CreateDecryptor('
    selection_unpack:
        ScriptBlockText|contains:
            - 'GZipStream'
            - 'DeflateStream'
    selection_run:
        ScriptBlockText|re|i: '\.GetScriptBlock\(|\[scriptblock\]\s*::\s*Create\(|\b(iex|Invoke-Expression)\b'
    condition: all of selection_*
falsepositives:
    - Software whose maker protects its scripts with the same kind of packer
    - Large modules that hold encryption, compression and a script runner in one file
level: high
```

## Defense

- Block the hosts in the indicator file, and also `cmcfd[.]cfd`, `shcmd[.]cfd` and `moooooooooooops[.]cv`.
- Search proxy logs for the User-Agent and the paths in the table, and PowerShell logs for the three lookup services together.
- On the computers themselves, look for the `dwm.exe` copy in ProgramData and for the mutex.
- If a computer shows any of them, treat it as running a bot that takes orders from its operator. If it is Mops Stealer, as is likely, also assume that saved passwords and wallet data were taken.

## Unknowns

The shared code shows one kit, but it does not prove one operator, because a kit can be sold or copied. Nothing found so far shows the fake Cyberpunk installer itself leading to this kit.

When I asked `power-shell[.]cc` for its first script from the sandbox on 2026-12-21, the host took the connection and sent nothing. Every public scan that asked `windows-defender[.]cc`, `git-software[.]cc`, `power-shell[.]cc` or `gta-6-port[.]cc` for the second script got a 403, and no scan of `free-software[.]cc` holds it. Whether these hosts send the script that was read here is therefore not known.

There is no figure for how many people ran the kit's scripts. The pages of the two linked cases say what is known about the reach of their lures.

## Notes

- The dates in the host table come from public scans by other people, which show when a scan happened and not when a host went live. Most of these hosts no longer resolve.
- The first script of `free-software[.]cc` has the SHA-256 `0111700e58d5c284dcdb089eb03747f98b15f390a42e4e16d88a43c21d9cffa1`, and that of `shcmd[.]cfd` has `80404bc84994f772361ae12cc6344491080e43e3a89d5185d19174b808df81c1`.
- The archive passwords are 1352 in the copy from `cmcfd[.]cfd` and 13228 in the copy from `shcmd[.]cfd`.

## Indicators

You can find all 38 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `trust-soft[.]cc` | domain | loader script host |
| `true-soft[.]su` | domain | loader script host |
| `gta-6-port[.]cc` | domain | loader script host |
| `pc-software[.]cc` | domain | loader script host |
| `free-software[.]cc` | domain | next-stage host |
| `pisichka[.]cc` | domain | next-stage archive host |
| `rabbids[.]cc` | domain | next-stage archive host |
| `fucksociety[.]cc` | domain | next-stage archive host |
| `rabbitfuns[.]su` | domain | next-stage archive host |
| `github-software[.]su` | domain | next-stage archive host |
| `verificator[.]cc` | domain | next-stage archive host |
| `ckdals9/Ninja-Trader-2026` | GitHub repository | lure repository |
| `RockFreddyYT/Discord-Nitro-Tools` | GitHub repository | lure repository |
| `kbenyusuf1242-ai/Discord-Clone` | GitHub repository | lure repository |
| `Popechqu/Patreon-Viewer-Tool` | GitHub repository | lure repository |
| `Chamart2007/Discord-Nitro-Tools` | GitHub repository | lure repository |
| `cbpatel2790-cell/Cinebench-Software` | GitHub repository | lure repository |
| `Carl821/Acrobat-Pro-Software` | GitHub repository | lure repository |
| `vinayakraj7951-stack/Discord-Raid-Tool` | GitHub repository | lure repository |
| `imishbahu-commits/Adobe-After-Effects-2026` | GitHub repository | lure repository |
| `HacktheWorlld/Claude-Jailbreak-Prompt` | GitHub repository | lure repository |
| `Wolfgrid-source/Claude-Jailbreak-Prompt` | GitHub repository | lure repository |
| `Sudo306994/Acrobat-Pro-Software` | GitHub repository | lure repository |
| `bielbritob/Acrobat-Pro-Software` | GitHub repository | lure repository |
| `t3rr0rbit/CCleaner-Pro-for-Windows` | GitHub repository | lure repository |
| `painxme1/Voice-Mod-for-Windows` | GitHub repository | lure repository |
| `painxme1/Voice-Changer-for-Windows` | GitHub repository | lure repository |
| `listentoyoureyes/boris-fx-tools` | GitHub repository | lure repository |
| `alifaisaloda-commits/Discord-Quest-Completer` | GitHub repository | lure repository |
| `phlopbs-arch/Better-Discord` | GitHub repository | lure repository |
| `Whatox/Discord-Clone` | GitHub repository | lure repository |
| `GrieveMartis/Canva-Pro` | GitHub repository | lure repository |
| `tomasnovak22/Canva-Pro` | GitHub repository | lure repository |
| `Stajche/League-of-Legends-Menu` | GitHub repository | lure repository |
| `jsjsdhjdhddjskdhdhdkdjdjdj-png/AnyDesk` | GitHub repository | lure repository |
| `indra-boop/Claude-Jailbreak-Prompt` | GitHub repository | lure repository |
| `raiys16514-boop/Canva-Pro` | GitHub repository | lure repository |
| `Apparitioniupersist/GTA-VI-PC-PORT` | GitHub repository | lure repository |

## Files

| SHA-256 | What it is |
| --- | --- |
| `b5ff1db1e6383b718e62ff8c6b00836bbcacb5e6c044751da2787694e985c9ef` | loader script |
| `7840b0d3ccc90a410e3df5c08bbf055a9a5906cd8784e33732058891ebc4aa5b` | loader script |
| `35b810465791bf9aaae2263435e2e37208ec70f0f8fd3ee38b72b74ee6b4a3f8` | loader script |
| `0111700e58d5c284dcdb089eb03747f98b15f390a42e4e16d88a43c21d9cffa1` | loader script |
| `c66ae499eb9fd07c92f3256e2c9a966dc83f8013f73a6e12456803fae164c311` | loader script |
| `e217f6671a3d5f48302067784b264c3bb7ec52b6d782d2fc0a163e0aeb32099b` | archive |
| `489e20502e461d5325f761e6207956c50cdd2e92596e916d4cbda37163263ff4` | archive |
| `30772a3088b87e06e81b5ebb2705cb3537b6565dad80f31090273477301d5680` | archive |
| `8cfed5e41e6ac7f657500169882f0dc4445d75d311fe7e576ba3701c43e02361` | archive |
| `14195530629b0b3f20ecc3ee260290b2f811cc4c30640cffa30f187b29ca5e22` | archive |
| `a53eebcb14f13868054f179b723196b6fb40f5bdd1c640d2f827ec0c2006299f` | archive |
| `8623518ce79c47f5fed1c96b92d8c7f79deac52d76220aef0d40a782e6de4919` | archive |
| `cb5a2fbe974d5ff30b4d6e55d7c0066147974b0525ee27176e83c2fd158e2ba6` | archive |
| `c1d76e38446ae7f4430b2d622befac3f66057d523eb26d3507c14dcb825b5af5` | archive |
| `1d2284f75518ffdefd2a7c2daaf0d83b75786e7e85aed169403ba54aa427847f` | archive |
| `aa24fe14969327dca3d613f3987e9af2e5d464cac751baa0ba8d1df6cd915085` | archive |
| `a75127c64738ec3b1689de048fb152a3e4dde8dc24ab873b529df3b46b744bc8` | archive |
| `bd9b33823956f75392f8b774b650d1021030472f87eb54da88aa50ecccccfa6a` | archive |
| `b590165262c382e6c01dd8f7213c6adc71895d0d3525162c397fc6576d9a61f5` | archive |
| `91b9c1980d38770e7e99c7367fb4ffc8bd8b69181f69e7c36765adad931f8c4f` | archive |
| `14953bf267bd612d38b6af0eb6f0eedde3d647bf37d8c00e528436712e579051` | archive |
| `39c25669926b88c4e64a90462b17e16d729c495d5115503f2d1a8e0726563ee4` | archive |
