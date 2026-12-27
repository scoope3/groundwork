# A Geofenced PowerShell Kit Behind Cracked-Software Lures

Category: infrastructure-setup-patterns  
Published: 2026-12-21  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/encrypted-powershell-kit

A README on GitHub offers a cracked program and one line to paste into PowerShell, and that line starts a kit of scripts. In the copies that were read, the kit checks which country the computer is in, sends a description of the computer and two screenshots to its server, and starts a program that, from reading it, stays on the computer and takes orders from a server. At the end the visitor sees an error message made up by the script.

The cracked-software lures of the [Windows Defender case](../windows-defender-cc-lure-repos/) lead to this kit. It also runs on `cmcfd[.]cfd` and `shcmd[.]cfd`, two hosts that the [Cyberpunk case](../github-game-lure-hidden-screenconnect/) lists as a second group, apart from its fake installer. No lure page is known for those two hosts, although four repositories had a command with two other hosts of that group, `kernelscv[.]cfd` and `nkrnl[.]cfd`. The second script of `cmcfd[.]cfd` and `shcmd[.]cfd` is the one that was read in full, so the steps below come from their copies.

![hand\-drawn diagram with the lure route above and the steps of the second script below](images/08797b702e1a.png)

*The two ways into the kit\. The numbers show the order inside the second script\, which was read and not run to the end\. The command server was not contacted*

## The lure

The lure is the README of a cracked-program repository. Its line downloads a small first script, which then asks for the kit's second script with a fixed User-Agent of 111 or 112 letters. Most public scans that asked for `/encrypted/update.ps1` without that string got an HTTP 403 answer.

This case lists 26 repositories whose README command names `github-software[.]su`, `true-soft[.]su` or `trust-soft[.]cc`. All 26 are forks, whose owners may only have copied a lure.

## The scripts

The first script of `shcmd[.]cfd` is 675 bytes long, turns on TLS 1.2 and carries its real command as base64 text, which CyberChef decodes.

![cyberchef with base64 text as input and a six\-line powershell command as output](images/2e717439309d.png)

*The base64 text of shcmd\'s first script\, decoded\. \(1\) The second script\. \(2\) The fixed User\-Agent\. The host is live in the picture\, so don\'t open it*

Once decoded, the command downloads `shcmd[.]cfd/apix.ps1` with a User-Agent of 112 letters and runs the answer with `Invoke-Expression`. When I ran the first script on 2026-12-21, in a sandbox that blocks program starts, the second script arrived and ran until a call that works only on Windows stopped it, so no downloaded program ran.

The first script of `free-software[.]cc` is 8,892 bytes long and keeps its command encrypted with AES-256 in CBC mode. The key is stored in the same block of data, in the 32 bytes in front, so the encryption only hides the command from somebody who reads the file. The error texts in the script name a tool called PSObfuscator.

![obfuscated powershell in an editor with the aes mode and the key and the decryption call marked](images/e2d682c1bb16.png)

*Lines 24 to 34 of free\-software\'s Setup\.ps1\, where it decrypts its command\. The notes in italics are mine*

The decrypted command is the same kind of request, for its own `/encrypted/update.ps1`. When I ran this first script the same day, the server answered 403, so its second script was not received. The User-Agent has 111 letters and is exactly the one in the copies of `/powershell/Loader.ps1` that urlscan.io stored from `true-soft[.]su` and from `power-shell[.]cc`, a host of the Windows Defender case.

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

The kit keeps its files under fixed paths, and those paths are the best pivot. This is one of the searches on urlscan.io:

```
filename:"encrypted/1.zip"
```

![urlscan search for the file name encrypted\/1\.zip with one result and its archive marked](images/32c7e014c7b4.png)

*The search on urlscan\.io on 2026\-12\-24\, limited to the last 30 days without an account\. Don\'t open the address in the picture*

Without an account the search goes back 30 days and finds one host. That scan, from 2026-12-19, recorded an archive of 563,172 bytes with the SHA-256 `91b9c1980d38770e7e99c7367fb4ffc8bd8b69181f69e7c36765adad931f8c4f`. The copy downloaded for this case from the same address two days later is a different file, so a hash finds only one version of the archive. With a longer history, searches for the kit's paths returned these:

| Host | Path seen | Address | Dates of the public scans |
|---|---|---|---|
| `verificator[.]cc` | /encrypted/1.zip | 192.162.199[.]184 | 2026-08-08 |
| `github-software[.]su` | /encrypted/1.zip | 192.162.199[.]22 | 2026-08-30 to 2026-08-31 |
| `rabbitfuns[.]su` | /encrypted/1.zip | 192.162.199[.]22, then 196.251.122[.]7 | 2026-09-01 to 2026-09-12 |
| `true-soft[.]su` | /powershell/Loader.ps1, /encrypted/update.ps1 (403) | 196.251.122[.]7 | 2026-09-10 to 2026-09-13 |
| `trust-soft[.]cc` | /powershell/Loader.ps1, /encrypted/update.ps1 | 196.251.107[.]72 | 2026-09-21 to 2026-10-19 |
| `rabbids[.]cc` | /encrypted/1.zip, /encrypted/7za.exe | 196.251.107[.]72 | 2026-09-21 to 2026-10-19 |
| `fucksociety[.]cc` | /encrypted/1.zip | 109.238.86[.]133 | 2026-11-03 |
| `free-software[.]cc` | /powershell/Setup.ps1, /encrypted/update.ps1 | 109.238.86[.]133, then 85.193.69[.]72 | 2026-11-19 to 2026-12-20 |
| `pisichka[.]cc` | /encrypted/1.zip, /encrypted/7za.exe | 85.193.69[.]72 for the archive, 185.7.214[.]205 for 7-Zip | 2026-12-19 |

The scripts link some of these hosts as well. A copy of `trust-soft[.]cc/encrypted/update.ps1` that urlscan.io stored in September names `rabbids[.]cc`, the same three lookup services as `apix.ps1` and a Microsoft Q&A page about the same error code.

The addresses lead back to the Windows Defender case. `trust-soft[.]cc` and `rabbids[.]cc` answered from the address of `power-shell[.]cc`. `fucksociety[.]cc` and, in November, `free-software[.]cc` answered from the address of `git-software[.]cc`, which refused a public scan of its own `/encrypted/update.ps1` with a 403 on 2026-11-02.

![hand\-drawn board of six server addresses with the host names seen on each](images/ee1ad0fcedc8.png)

*The kit\'s hosts by server address\, with hosts of the two linked cases\. Three addresses with one host or file each are left out*

`cmcfd[.]cfd` and `shcmd[.]cfd` shared the address 2.26.150[.]12, and the command server of the program from `cmcfd[.]cfd` had the address 192.162.199[.]167.

Six of the domains were registered through the registrar NICENIC. The first was `verificator[.]cc` on 2026-07-27, followed by `trust-soft[.]cc` and `rabbids[.]cc` on 2026-09-18, `fucksociety[.]cc` on 2026-10-14, `free-software[.]cc` on 2026-11-14 and `pisichka[.]cc` on 2026-12-13. Each was in a public scan within three weeks of its registration.

![timeline of nine hosts from july to december with registration dates and scan periods](images/4efe7e7bb6a3.png)

*Registration and public scans of the kit\'s hosts in 2026\. A scan shows when somebody looked\, not when a host went live*

On 2026-12-22 `fucksociety[.]cc` used the name servers `coral[.]spicas[.]top` and `harbor[.]spicas[.]top`, which hosts in the Windows Defender case also used. `free-software[.]cc` and `pisichka[.]cc` shared `onyx[.]limerence[.]at` and `willow[.]limerence[.]at`, which a host in [github-lure-page-hops](../github-lure-page-hops/) also used. It is not known whether these name servers belong to a provider or to the actor.

## Recap

1. The visitor finds a GitHub page that offers a cracked program and pastes its line into PowerShell.
2. The first script asks for the second one with the fixed User-Agent.
3. The second script stops in eleven countries.
4. Elsewhere it sends a description of the computer, downloads an archive and 7-Zip, and uploads a screenshot.
5. It starts the program from the archive, shows a false error, uploads a second screenshot and clears its traces in the PowerShell history.
6. The program from `cmcfd[.]cfd` is written to hide as `dwm.exe` and to fetch tasks from its operator's server, `moooooooooooops[.]cv`.

Steps 1 and 2 come from the README commands and the first scripts. Steps 3 to 5 were read in `apix.ps1`, and step 6 in the program of 2026-12-11.

## Detection

The User-Agent and most of the paths in the second row were seen in the sandbox or in public scans. `/assets/7za.exe`, the three PHP files and the other rows come from reading the second script and the program, and were not observed on a running Windows computer.

| Where to look | What to look for |
|---|---|
| Web proxy | A User-Agent of 111 or 112 letters that starts with `aiz` |
| Web proxy | Requests for `/apix.ps1`, `/assets/2.zip`, `/assets/7za.exe`, `/encrypted/update.ps1`, `/encrypted/1.zip`, `/encrypted/7za.exe`, `/powershell/Setup.ps1`, `/powershell/Loader.ps1` |
| Web proxy | Requests to `start.php` and `end.php` on one host with `pc=`, `country=`, `hwid=`, `osbuild=` and `av=` in the address, and a POST to `screen.php` |
| DNS | powershell.exe looking up one or more of ipwho.is, ipapi.co and ipinfo.io |
| PowerShell script block logs (event 4104) | One script that names ipwho.is, ipapi.co and ipinfo.io together with `start.php` or `7za` |
| PowerShell script block logs (event 4104) | One script that contains `Add-MpPreference -ExclusionPath $work` and builds `$work` from `$env:TEMP` and `svc_` |
| Process creation | `7za.exe` started from `%TEMP%\svc_*` with `x` and a `-p` password, followed by a process from a folder named `out\2` |
| File system | `C:\ProgramData\Windows\Microsoft\dwm.exe`, hidden and marked as a system file (the real dwm.exe lives in System32) |
| File system | The PSReadLine history file (`ConsoleHost_history.txt`) removed or emptied after a PowerShell session |
| Windows objects | A mutex named `Global\RuntimeBrokerAds` |
| Network | Outbound connections to port 408, or a WebSocket to `moooooooooooops[.]cv` |

These are the two User-Agent strings, the first from `free-software[.]cc` and the second from `shcmd[.]cfd` and `cmcfd[.]cfd`:

```
aizkHkKtfNdzmaycOJfjhDPaNLCVYKMMpkAcUysyIpYjAUhNLqsQLGyVyIWfCgnEBiJYejrZLwCwhmVkEjIxKHePMYeeEMWXarInkmuwrUmzBIs
aizzHkKtfNdzmaycORjfhjDPaNCLVYKMMpkAcUysyIpYjAUhNLqsQLGyVyIWfCgnEBiJYejrZLwCwhmVkEjIxKHePMYeeEMWXarInkmuwrUmzBIs
```

## Defense

- Block the hosts in the indicator file, and also `cmcfd[.]cfd`, `shcmd[.]cfd` and `moooooooooooops[.]cv`.
- Search proxy logs for the User-Agent and the paths in the table, and PowerShell logs for the three lookup services together.
- On the computers themselves, look for the `dwm.exe` copy in ProgramData and for the mutex.
- If a computer shows any of them, treat it as running a bot that takes orders from its operator. If it is Mops Stealer, as is likely, also assume that saved passwords and wallet data were taken.

## Unknowns

The shared code shows one kit, but it does not prove one operator, because a kit can be sold or copied. Nothing found so far shows the fake Cyberpunk installer itself leading to this kit.

The copy of `free-software[.]cc/encrypted/update.ps1` that urlscan.io stored is 107 KB long and does not name the lookup services in its readable text, so that host is tied to the kit by the User-Agent and the paths.

A later build of `/powershell/Loader.ps1`, 8,872 bytes long, was stored by urlscan.io for `ps-ps[.]cc` and `power-shell[.]cc`. It is packed as base64 text in 19 pieces, XOR with a key the script builds when it runs, then gzip, and I did not decode it. Asked for that build from the sandbox on 2026-12-21, `power-shell[.]cc` took the connection and sent nothing.

There is no figure for how many people ran the kit's scripts. The pages of the two linked cases say what is known about the reach of their lures.

## Notes

- The dates in the host table come from public scans by other people, which show when a scan happened and not when a host went live. Most of these hosts no longer resolve.
- The first script of `free-software[.]cc` has the SHA-256 `0111700e58d5c284dcdb089eb03747f98b15f390a42e4e16d88a43c21d9cffa1`, and that of `shcmd[.]cfd` has `80404bc84994f772361ae12cc6344491080e43e3a89d5185d19174b808df81c1`.
- The archive passwords are 1352 in the copy from `cmcfd[.]cfd` and 13228 in the copy from `shcmd[.]cfd`.

## Indicators

You can find all 37 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `trust-soft[.]cc` | domain | loader script host |
| `true-soft[.]su` | domain | loader script host |
| `gta-6-port[.]cc` | domain | loader script host |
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
