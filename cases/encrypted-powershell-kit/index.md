# A Geofenced PowerShell Kit Behind Cracked-Software Lures

Category: infrastructure-setup-patterns  
Published: 2026-12-21  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/encrypted-powershell-kit

This PowerShell kit checks which country a machine is in, sends a description of the machine and two screenshots to its server, and starts a program that stays and waits for orders. The cracked-software lure repositories of the [Windows Defender case](../windows-defender-cc-lure-repos/) lead to it, and it keeps its files under fixed paths such as /encrypted/update.ps1 and /encrypted/1.zip. It also runs on `cmcfd[.]cfd` and `shcmd[.]cfd`, two hosts that the [Cyberpunk case](../github-game-lure-hidden-screenconnect/) lists as a second group, apart from its fake installer.

## The lure

The lure is the README of a cracked-program repository, which gives one line to paste into PowerShell. That line downloads a small first script, and the first script downloads the kit's second script while sending a fixed User-Agent string of 111 or 112 letters. Most public scans that asked for /encrypted/update.ps1 without that string got an HTTP 403 answer.

## The attack

Public scans on urlscan.io have copies of the first script, which `power-shell[.]cc`, a host of [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/), and `true-soft[.]su` both served at /powershell/Loader.ps1. The copies decode to a request for /encrypted/update.ps1 with a fixed User-Agent string. On 2026-12-21 I ran the first script of `free-software[.]cc` in my sandbox, and it sends exactly the same string when it asks for its own /encrypted/update.ps1. That server refused the sandbox with an HTTP 403 answer, so its second script was not received. The first script is 8,892 bytes long and has the SHA-256 `0111700e58d5c284dcdb089eb03747f98b15f390a42e4e16d88a43c21d9cffa1`.

![terminal output of a sandbox run of the free\-software Setup\.ps1 script](images/a383ef3bebbf.png)

*Selected lines from a sandbox run of free\-software\'s Setup\.ps1\, 2026\-12\-21\, with its hash\, what it decoded and ran\, and the 403 for the second script*

The first script of `shcmd[.]cfd` ran in the same sandbox on the same day. It is 675 bytes long (SHA-256 `80404bc84994f772361ae12cc6344491080e43e3a89d5185d19174b808df81c1`) and decodes a short command that downloads `shcmd[.]cfd/apix.ps1` with a User-Agent of 112 letters, slightly different from free-software's. The second script arrived and ran in the sandbox until a call that works only on Windows stopped it. Program starts are blocked in the sandbox, so no downloaded program ran.

![terminal output of a sandbox run of the 675\-byte first script](images/0e2e442f8f32.png)

*Selected lines from a sandbox run of shcmd\'s 675\-byte first script\, 2026\-12\-21\, program starts blocked\, with its hash and the second script it asked for*

The two copies of apix.ps1, received from `cmcfd[.]cfd` on 2026-12-11 and later from `shcmd[.]cfd`, name the same outside addresses. Those are ipapi.co, ipinfo.io, ipwho.is and learn.microsoft.com, and each copy also names three addresses on its own host. A copy of `trust-soft[.]cc/encrypted/update.ps1` that urlscan.io stored from a public scan in September names the same three lookup services, a Microsoft Q&A page about error code 0xc0000135, and `rabbids[.]cc`.

## Infrastructure

The kit keeps its files at fixed paths, and public urlscan.io scans recorded them on these hosts.

| Host | Path seen | Address | Dates of the public scans |
| --- | --- | --- | --- |
| `verificator[.]cc` | /encrypted/1.zip | 192.162.199.184 | 2026-08-08 |
| `github-software[.]su` | /encrypted/1.zip | 192.162.199.22 | 2026-08-30 to 2026-08-31 |
| `rabbitfuns[.]su` | /encrypted/1.zip | 192.162.199.22, 196.251.122.7 | 2026-09-01 to 2026-09-12 |
| `true-soft[.]su` | /powershell/Loader.ps1, /encrypted/update.ps1 (403) | 196.251.122.7 | 2026-09-10 to 2026-09-13 |
| `trust-soft[.]cc` | /powershell/Loader.ps1, /encrypted/update.ps1 | 196.251.107.72 | 2026-09-21 to 2026-10-19 |
| `rabbids[.]cc` | /encrypted/1.zip, /encrypted/7za.exe | 196.251.107.72 | 2026-09-21 to 2026-10-19 |
| `fucksociety[.]cc` | /encrypted/1.zip | 109.238.86.133 | 2026-11-03 |
| `free-software[.]cc` | /powershell/Setup.ps1, /encrypted/update.ps1 | 85.193.69.72, earlier 109.238.86.133 | 2026-11-19 to 2026-12-20 |
| `pisichka[.]cc` | /encrypted/1.zip (85.193.69.72), /encrypted/7za.exe (185.7.214.205) | 85.193.69.72, 185.7.214.205 | 2026-12-19 |

Two of these servers also carried hosts of the cracked-software case. `fucksociety[.]cc` and, in November, `free-software[.]cc` answered from 109.238.86.133, the address of `git-software[.]cc`. `trust-soft[.]cc` and `rabbids[.]cc` answered from 196.251.107.72, the address of `power-shell[.]cc`.

On 2026-12-22 `fucksociety[.]cc` used the name servers `coral[.]spicas[.]top` and `harbor[.]spicas[.]top`, which hosts in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/) also used. It is not known whether these name servers belong to a provider or to the actor. On the same day `free-software[.]cc` and `pisichka[.]cc` shared the name servers `onyx[.]limerence[.]at` and `willow[.]limerence[.]at`, which a host in [github-lure-page-hops](../github-lure-page-hops/) also used, and whether those belong to a provider or to the actor is not known either.

`cmcfd[.]cfd` and `shcmd[.]cfd` shared the address 2.26.150.12, and the command server of the program that `cmcfd[.]cfd` served had the address 192.162.199.167.

Six of the domains were registered through the registrar NICENIC. The first was `verificator[.]cc` on 2026-07-27, followed by `trust-soft[.]cc` and `rabbids[.]cc` on 2026-09-18, `fucksociety[.]cc` on 2026-10-14, `free-software[.]cc` on 2026-11-14 and `pisichka[.]cc` on 2026-12-13.

On 2026-12-21 two archives were downloaded in a sandbox and not opened. One was `pisichka[.]cc/encrypted/1.zip`, a ZIP archive of 625,587 bytes with two entries, and the other was `shcmd[.]cfd/assets/2.zip`, a ZIP archive of 605,463 bytes with two entries. The SHA-256 of `1.zip` is `14953bf267bd612d38b6af0eb6f0eedde3d647bf37d8c00e528436712e579051`, and that of `2.zip` is `39c25669926b88c4e64a90462b17e16d729c495d5115503f2d1a8e0726563ee4`.

![terminal output of two archive downloads measured in the sandbox](images/cd6f68c59031.png)

*The unopened archives of pisichka \(top\) and shcmd \(below\)\, 2026\-12\-21\, with size and hash measured in the VM and the entry count each archive claims*

The `7za.exe` that public scans recorded on `rabbids[.]cc` and `pisichka[.]cc` is the same file (SHA-256 bfb34635f295df13...). It is the genuine 32-bit 7za.exe from 7-Zip 26.02, byte for byte the copy in that release's official package, so the kit brings a real copy of 7-Zip to unpack its password-protected archive. Seeing that file on a server is not a sign of this kit.

### Reach

No figure was found for how many people ran the kit's scripts. This case lists hosts, files and 26 repositories whose README command names `github-software[.]su`, `true-soft[.]su` or `trust-soft[.]cc`. All 26 are forks, whose owners may only have copied a lure. The pages of the two linked cases say what is known about the reach of their lure repositories.

## The payload

The line from the README runs two scripts in memory. The first turns on TLS 1.2, decodes a short base64 command, downloads the second script with the fixed User-Agent string and runs it with Invoke-Expression. My run of the `cmcfd[.]cfd` copy wrote no file at this stage.

I read the second script, apix.ps1, from the copy `cmcfd[.]cfd` served on 2026-12-11. The copy `shcmd[.]cfd` served on 2026-12-21 matches it closely, but the number 1352, which the older copy passes to 7-Zip as the archive password, is not in the newer one. In the order it runs, the older copy:

1. asks ipwho.is, ipapi.co or ipinfo.io where the machine is, and stops if the country is Russia, Belarus, Ukraine, Kazakhstan, Kyrgyzstan, Tajikistan, Turkmenistan, Uzbekistan, Armenia, Azerbaijan or Moldova;
2. collects the serial number of drive C: or the machine UUID, the Windows version, the installed antivirus products, the PowerShell version and the computer name, and sends them to start.php on its own host;
3. downloads /assets/2.zip and /assets/7za.exe from the same host, writing them to disk;
4. takes a screenshot of the whole screen and uploads it to screen.php;
5. unpacks the archive with 7za and a password, then starts the program inside it (out\2\2.exe);
6. shows fake progress bars and a fake error about kernel32.dll (the script also names a Microsoft page about error 0xc0000135);
7. takes a second screenshot, calls end.php, and clears the PowerShell command history (PSReadLine).

When the script runs with administrator rights, it also tells Microsoft Defender to skip a folder in %TEMP% whose name starts with svc_.

The program from the archive `cmcfd[.]cfd` served on 2026-12-11 was opened in a REMnux virtual machine. It is an unsigned 64-bit Windows program that calls itself Desktop Window Manager, and it quits at once when it sees signs of a virtual machine or an analysis sandbox. Otherwise it creates the mutex Global\RuntimeBrokerAds, copies itself to C:\ProgramData\Windows\Microsoft\dwm.exe as a hidden system file, creates four scheduled tasks with Microsoft-like names, and asks Defender to skip two ProgramData folders.

The program talks to `moooooooooooops[.]cv` over a WebSocket, downloads tasks over port 408, and stores what it downloads in the user's registry in chunks of 200 KB, and its backup server names sit under duckdns.org. Neither layer of its hidden strings names passwords or wallets to steal, and its main command loop was not read. I read it as a bot that waits for tasks, and since the archives from `shcmd[.]cfd` and `pisichka[.]cc` were not opened, it is not known whether they hold the same program.

## Detection

| Where to look | What to look for |
| --- | --- |
| Web proxy | A User-Agent of 111 or 112 letters that starts with `aiz` |
| Web proxy | Requests for `/apix.ps1`, `/assets/2.zip`, `/assets/7za.exe`, `/encrypted/update.ps1`, `/encrypted/1.zip`, `/encrypted/7za.exe`, `/powershell/Setup.ps1`, `/powershell/Loader.ps1` |
| Web proxy | Requests to `start.php`, `screen.php` and `end.php` on one host, with a POST to `screen.php` |
| DNS | powershell.exe looking up one or more of ipwho.is, ipapi.co and ipinfo.io |
| PowerShell script block logs (event 4104) | One script that names ipwho.is, ipapi.co and ipinfo.io together with start.php or 7za |
| PowerShell script block logs (event 4104) | Add-MpPreference -ExclusionPath on a %TEMP% folder whose name starts with svc_ |
| Process creation | 7za.exe started with `x` and a `-p` password, followed by a process from a folder named out\2 |
| File system | C:\ProgramData\Windows\Microsoft\dwm.exe, hidden and marked as a system file (the real dwm.exe lives in System32) |
| File system | The PSReadLine history file (ConsoleHost_history.txt) emptied or removed after a PowerShell session |
| Windows objects | A mutex named Global\RuntimeBrokerAds |
| Network | Outbound connections to port 408, or a WebSocket to `moooooooooooops[.]cv` |

## Defense

Block the hosts in the indicator file, and search proxy logs for the User-Agent and the paths in the table, and PowerShell logs for the lookup trio. On the machines themselves, look for the dwm.exe copy in ProgramData and the mutex. If a machine shows any of them, treat it as running an unknown bot that takes orders from its operator.

## Background

I came to this kit while studying the two linked cases, ran its first scripts in my sandbox and read its second script and the program it starts.

## Unknowns

The shared code shows one kit, but it does not prove one operator, because a kit can be sold or copied. Nothing collected here shows the fake Cyberpunk installer itself leading to this kit, and the tie to that case is the hosts it lists beside the installer. The copy of free-software's update.ps1 that urlscan.io stored is 107 KB long and does not name the lookup services, so its tie rests on the User-Agent and the paths. Most of the hosts in the table no longer resolve. The archives were not opened, so it is not known whether the program inside is the same as the one `cmcfd[.]cfd` served. The dates come from public scans by other people, which show when a scan happened, not when a host went live.

A later Loader.ps1 build of 8,872 bytes, stored by urlscan.io for `ps-ps[.]cc` and `power-shell[.]cc`, is packed differently, as base64 text in 19 pieces, XOR with a key the script builds when it runs, then gzip, and it was not decoded. On a request for it from the sandbox on 2026-12-21, `power-shell[.]cc` took the connection and sent nothing.

## Indicators

You can find all 35 indicators for this case in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 26 |
| next-stage archive host | 6 |
| loader script host | 2 |
| next-stage host | 1 |
