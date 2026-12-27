# Fake Security Scan Pages on GitHub Push the Same Few ZIP Files Under Dozens of Product Names

Category: infrastructure-setup-patterns  
Published: 2026-12-26  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-integrity-scan-pages

The GitHub repositories in this case carry the names of Windows tools, game scripts and small web apps. Each README leads to a page on `github[.]io`, and on 94 of the 110 that page plays a scan of the download, reports that no threats were found, and then sends the browser to a download address.

No file is checked. All 110 repositories lead to only nine download addresses. On 2026-12-26 six of them, behind 92 repositories, returned 404. Scan pages looked at around the same time still played the scan. No file was opened or run, so what the downloads contain is not known.

![drawing of two repository groups leading to a fake scan page\, nine download addresses and the visitor\'s computer](images/aa89664d3b17.png)

*Both groups\, the page on github\[\.\]io and the nine addresses\, as read on 2026\-12\-26\. No file was opened*

The page rests on what was collected from 110 repositories: the READMEs, the page files, the update logs and the creation dates, plus screenshots of some pages taken in a sandbox on 2026-12-26.

## The lure

There are two groups. The 58 repositories of the first one were created between 2026-08-05 and 2026-08-12 and use the names of about 50 Windows tools. Some are names of real products, for example Advanced SystemCare, Auslogics BoostSpeed, iolo System Mechanic, Intel XTU, LatencyMon, Macrium Reflect, Outbyte PC Repair, Process Lasso, Razer Cortex, Restoro and ThrottleStop. Nothing suggests that the makers of these products have anything to do with the repositories.

The 52 repositories of the second group were created between 2026-07-24 and 2026-11-11. They offer cheats and scripts for games such as Counter-Strike 2 and several Roblox titles, and also Coolmuster phone tools and plain web projects such as a calendar planner.

Most READMEs of the first group, 40 of the 58, tell the visitor what to expect before the page opens.

![README with a list\: open the verified download page\, wait for the integrity scan\, press download](images/b3b7f8a7ccc9.png)

*The three steps a first\-group README promises\. Red numbers added*

There is no command to paste, so a search for PowerShell lines in the README finds nothing.

## The scan

The page sits under the same account as the repository. In 94 of the 110 repositories the page file is encoded, which likely keeps the download address out of a plain search. Decoded offline, a scan page is an animation on a timer with the download address written next to it.

The visitor sees a progress bar, an object count and a list of file names.

![card titled Tweakbit Pcspeedup Optimizer with a progress bar at 42 percent\, 122 of 292 objects and a file list](images/963bd2e3f7fe.png)

*The scan on a first\-group page\, about three seconds after loading\. Red box added*

This page names the build `Loader_v3.4.zip`, while the script behind it sends the browser to a file called `TurboTool_4.5.4_Setup.exe.zip`.

Two pages of the second group, which offer different things, show the same file list at the same 60 percent.

![two Security Verification cards with different product names and identical file lists at 60 percent](images/89663ac46e63.png)

*Two second\-group pages side by side\, same file list\, same 60 percent\. Red line added*

The file names come from a list written into the script, the same one for a game script and for the calendar planner, with entries such as `roblox_inject.dll`. The result is written in as well.

![editor lines 275 to 283 with No Threats Detected\, 247 objects scanned\, 0 threats found and Password\: 2026](images/d9b978ecb0dd.png)

*The result and the password\, written into a decoded second\-group page before any scan runs*

Every row is marked "CLEAN" by one fixed line, and the script requests no file before the download starts, so it has nothing it could check. When the list ends, the download starts by itself.

![editor lines 391 to 424 with a fixed CLEAN label and a timer that calls the download function](images/7a6b809e3d1f.png)

*Script of the same page\: every name is marked CLEAN\, then the download starts without a click*

In short, the script prints a fixed list, announces a fixed result and then sends the browser to one address. The address sits in the page as a constant, so whether the file still exists makes no difference to what the visitor sees. The three pages in the screenshots above point at addresses that returned 404 on 2026-12-26, yet they were scanning in screenshots taken within minutes of that check, which shows that the scan checks nothing.

The other 16 pages, all in the first group, leave out the scan. After a press on the download button they count down five seconds and start the file.

## The password

44 of the 52 pages in the second group show "Password: 2026" above the download button, as line 279 above does. It appears only after the scan ends. A password on a ZIP file likely keeps mail and download scanners from looking inside, and a free tool has little reason to need one. It is a common trait of malware downloads, but it does not say what is inside.

## Infrastructure

### History

Nearly all the repositories, 109 of 110, hold the file `.github/update-log`, with lines in this form:

```
2026-08-01T12:16:40Z run=57530 n=94996
```

A scheduled job added a line and made a commit, several times a day or every hour, so that the repository looked active. Some of the READMEs say so and call it a "keepalive bot". On 2026-12-26, 39 repositories, all in the first group, still had a push that day. The other 71 had none after 2026-12-05.

![GitHub commit history with commits by github\-actions bot\, four on December 26](images/004e97d6016e.png)

*Automatic commits to the update log of one first\-group repository\. The red box marks four on one day*

In the first group all 57 logs start with lines that are more than a day older than the repository itself, so that part of the history is made up.

### Addresses

The decoded pages lead to nine addresses, whatever the product is.

![flow chart from two groups to nine download addresses with counts of 40\, 15\, 2\, 1\, 20\, 18\, 8\, 3 and 3](images/da35d17bf157.png)

*110 repositories by group and download address\. Colours show the answers of 2026\-12\-26*

On LimeWire the address is a share page, and everywhere else it points at the file itself. LimeWire was not checked. The two addresses that still answered on 2026-12-26 each gave a ZIP. Their hashes are listed under Indicators, and neither file was unpacked or run.

A search on urlscan.io for the first group's most used file name gave a second view of it:

```
filename:"TurboTool_4.5.4_Setup.exe.zip"
```

It returned four public scans, dated 2026-11-05 to 2026-11-12, that ended on GitHub's file storage. A file with that name at another GitHub address was also on a public list of malicious links on 2026-11-05. Whether either is the same file is not known.

The same search for the second group's file name returned one scan, dated 2026-07-28:

```
filename:"Loader_v3.5.zip"
```

It belongs to a page, since removed, that led to a release download with the tag `2026`. That download already answered 404 then, and the link still shows that the second group's scheme was likely running by the end of July.

### One tool

The log format and file names that start with `Loader_v` appear in both groups, and 8 pages of the second group use the same layout as the oldest pages of the first one. One tool likely made both, though a tool can also be sold.

### Accounts

The creation dates separate the two groups.

![bar chart by day\: the first group clusters in early August\, the second spreads from July to November](images/1cdedffc458b.png)

*Creation dates of the repositories in both groups*

The repositories of the first group belong to 51 accounts with names made of glued English words. 50 of them took the same first step on one day: between 03:22 and 06:33 UTC on 2026-06-28 each got one repository with a random eight-letter name and nothing in it but a one-line README. The first group shares this pattern, accounts prepared in batches with a placeholder repository, with [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/), which has another kind of lure.

The second group uses names in the style of a first and last name with a number, one listed repository per account.

### Reach

The case covers 110 repositories. GitHub Pages was switched on for 109 of them on 2026-12-26, and 39 had a push that day. There is no victim count: nothing here shows how many people opened a page or downloaded a file.

## Recap

1. A README offers a tool or a game script and links to a page on the same account.
2. On 94 pages a fake scan reports that no threats were found, and on 16 a countdown follows a press on the download button.
3. The browser goes to one of nine addresses, whatever the product is.
4. On 44 pages of the second group a password is shown for the file.
5. A scheduled job added commits so that the repository looked maintained. 39 repositories, all in the first group, still had a push on 2026-12-26, and the others had none after 2026-12-05.
6. On 2026-12-26 six of the nine addresses returned 404, and scan pages looked at that day still played the scan.

## Detection

These rows rest on the README, page and log files and on the hashes of two ZIP files that were not opened. None was tested on a running computer or on recorded events of the attack.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 11 | `TargetFilename` | `Loader_v3.5.zip`, `TurboTool_4.5.4_Setup.exe.zip` or `SuperLicense_9.3.8_Setup.exe.zip` |
| Sysmon | 15 | `TargetFilename`, `Contents` | One of these names, with a `github[.]io` page after `ReferrerUrl` |
| Windows file system | none | SHA-256 | `9fab5672e812e60a43f4eb5908f05f39fbde1b6ad86a0fed40202ce0fed993a5` or `1b210e8eb796602a3cd9ba32c2a294d540c98600a448080fad3937a63a4d36c9` |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Web proxy that reads encrypted traffic | none | URL | `/releases/download/2026/Loader_v3.5.zip` |
| Web proxy that reads encrypted traffic | none | URL | `/releases/download/v1.0.0/TurboTool_4.5.4_Setup.exe.zip` |
| Web proxy that reads encrypted traffic | none | URL | `/user-attachments/files/30827792/SuperLicense_9.3.8_Setup.exe.zip` |
| Web proxy that reads encrypted traffic | none | URL | `u[.]pone[.]rs/okuydmly.zip` |
| Web proxy that reads encrypted traffic | none | URL | `limewire[.]com/d/1AMQU`. The part after `#` is never sent |

### Repository artifacts

| Where | What to match |
|---|---|
| `.github/update-log` | Lines that match `run=[0-9]+ n=[0-9]+` |
| Page file, after decoding | `0 threats found` or `All checks passed`, with the download address in `downloadUrl` |
| Page file, after decoding | `Password: 2026` above a download button |

## Defense

The file names and addresses differ by group, which helps when searching logs.

![two columns listing file names\, hosting places and state for the first and second group](images/45a7bf16e5af.png)

*File names and addresses by group\. The services themselves are not to be blocked*

**If you downloaded the file**

- Delete it if you have not opened it.
- If you ran a program from it, take the computer off the network and treat it as compromised until someone has examined it. From another device, change the passwords saved in its browsers.
- Keep a copy of the file for whoever examines it, because its content is not public.

**For defenders**

- Tell people that a progress bar on a web page is no scan of the file, and that "No threats" there is only text.
- Treat a password on a free download as a warning sign.
- Get system tools from the maker's own site or from your software catalog.
- Search proxy logs for the addresses and do not block the services as a whole.

## Unknowns

The content of the downloads is not known. They could hold a stealer, adware or something else. Six addresses were already gone on 2026-12-26, and when they were taken down is not known. A page that fakes a security check in front of a download is reason enough to avoid the file.

Nothing here shows who is behind the pages. The list of repositories is probably not complete.

## Notes

- The indicator list holds only the repositories, because every download address is on a shared service.
- The addresses are the ones in the page files on 2026-12-26 UTC, and a new commit can change them.

## Downloads

The repositories are in [indicators.csv](indicators.csv). The download addresses, by role:

| Download address | Role | Repositories | On 2026-12-26 |
|---|---|---|---|
| `github[.]com/Meteorunderdenote/fkrfecfi/releases/download/v1.0.0/TurboTool_4.5.4_Setup.exe.zip` | first-group download | 40 | 404 |
| `limewire[.]com/d/1AMQU#Sv72obC9yi` | first-group share page | 15 | not checked |
| `u[.]pone[.]rs/okuydmly.zip` | first-group download | 2 | ZIP served |
| `github[.]com/user-attachments/files/30827792/SuperLicense_9.3.8_Setup.exe.zip` | first-group download | 1 | ZIP served |
| `github[.]com/weissjason75/willow-base-kfzmr6/releases/download/2026/Loader_v3.5.zip` | second-group download | 20 | 404 |
| `github[.]com/alexmoorexfzk6302/harbor-space-1hrhh7/releases/download/2026/Loader_v3.5.zip` | second-group download | 18 | 404 |
| `github[.]com/rafael-jung122/frost-nest-3uzjgq/releases/download/2026/Loader_v3.5.zip` | second-group download | 8 | 404 |
| `github[.]com/leon-gray9/kernel-space-i5wnqq/releases/download/2026/Loader_v3.5.zip` | second-group download | 3 | 404 |
| `github[.]com/lucascoopersj3363/meridian-kit/releases/download/2026/Loader_v3.5.zip` | second-group download | 3 | 404 |

The two ZIP files that were still served:

| SHA-256 | Size in bytes | Address |
|---|---|---|
| `9fab5672e812e60a43f4eb5908f05f39fbde1b6ad86a0fed40202ce0fed993a5` | 3,068,787 | `u[.]pone[.]rs` |
| `1b210e8eb796602a3cd9ba32c2a294d540c98600a448080fad3937a63a4d36c9` | 765,550 | `github[.]com` attachment |

## Indicators

You can find all 110 indicators for this case in [indicators.csv](indicators.csv).

The 110 lure repositories are listed only in [indicators.csv](indicators.csv).
