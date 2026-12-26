# Fake Security Scan Pages on GitHub Push the Same Few ZIP Files Under Dozens of Product Names

Category: infrastructure-setup-patterns  
Published: 2026-12-26  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-integrity-scan-pages

The GitHub repositories in this case carry the names of Windows tools, game scripts and small web apps. The button in the README opens a web page, and on 94 of the 110 that page pretends to scan the download, reports that no threats were found, and then sends you to the file.

The scan is an animation, and no file is checked. Behind 110 repositories there are only nine download addresses, and 44 pages show a password for the ZIP file, which would keep scanners from looking inside. I did not download any of the files, so what they contain is not known.

![diagram of two groups of repositories that lead to a fake scan page and then to a few zip files](images/0493fddb1168.png)

*The two groups\, the page they share in kind\, and the files behind them\, as read on 2026\-12\-26 UTC*

## The lure

There are two groups. The 58 repositories of the first one were created between 2026-08-05 and 2026-08-12 and use the names of about 50 Windows tools. Some are real products, for example Advanced SystemCare, Auslogics BoostSpeed, iolo System Mechanic, Intel XTU, LatencyMon, Macrium Reflect, Outbyte PC Repair, Process Lasso, Razer Cortex, Restoro and ThrottleStop. The makers of these products have nothing to do with the repositories.

The 52 repositories of the second group were created between 2026-07-24 and 2026-11-11. They offer cheats and scripts for games such as Counter-Strike 2 and several Roblox titles, and also Coolmuster phone tools and plain web projects such as a calendar planner.

Most READMEs of the first group tell you what to expect:

```
1. Open the verified download page
2. Wait for the integrity scan (~10 seconds)
3. Press Download when checks pass
```

There is no command to paste, so a check for PowerShell lines in a README finds nothing.

## The scan

The page is on `github.io`, under the account that holds the repository, and most of the page files are encoded so that a search does not find the download address. File names scroll by with "OK" or "CLEAN" behind them. Then the page shows words like "All checks passed", "Signed build" and "No threats", or "No Threats Detected" and "Virus Free", and about a second later the browser goes to the download address.

This is a shortened excerpt from the script of one page in the second group:

![code excerpt with a fixed file list\, a fixed result and a download that starts by itself](images/1aba807fa154.png)

*Lines from the decoded page script\, set again and shortened\, with my notes in red*

The file list is written into the page, and so is the result, "247 objects scanned" with "0 threats found". The script never requests a file before the download starts, so there is nothing it could have checked. The same list, with names such as `roblox_inject.dll`, also runs on the page of the calendar planner.

On LimeWire that address is a share page, and everywhere else it is the file itself. The other 16 pages, all in the first group, leave out the scan. After a press on "Download Release" they count down five seconds and start the file.

## The password

44 of the 52 pages in the second group show "Password: 2026" above the download button. A ZIP file with a password cannot be opened by most mail and download scanners, and there is no good reason to lock a free tool this way. It is a common trait of malware downloads, but it does not say what is inside.

## Infrastructure

### Downloads

| Address | Repositories |
|---|---|
| `github[.]com/Meteorunderdenote/fkrfecfi/releases/download/v1.0.0/TurboTool_4.5.4_Setup.exe.zip` | 40 |
| `github[.]com/weissjason75/willow-base-kfzmr6/releases/download/2026/Loader_v3.5.zip` | 20 |
| `github[.]com/alexmoorexfzk6302/harbor-space-1hrhh7/releases/download/2026/Loader_v3.5.zip` | 18 |
| `limewire[.]com/d/1AMQU#Sv72obC9yi` | 15 |
| `github[.]com/rafael-jung122/frost-nest-3uzjgq/releases/download/2026/Loader_v3.5.zip` | 8 |
| `github[.]com/leon-gray9/kernel-space-i5wnqq/releases/download/2026/Loader_v3.5.zip` | 3 |
| `github[.]com/lucascoopersj3363/meridian-kit/releases/download/2026/Loader_v3.5.zip` | 3 |
| `u[.]pone[.]rs/okuydmly.zip` | 2 |
| `github[.]com/user-attachments/files/30827792/SuperLicense_9.3.8_Setup.exe.zip` | 1 |

All of these are ordinary file services that other people use for harmless files. For that reason the hosts are not in the indicator list, and you should not block them as a whole.

The first group calls itself a "GitHub Releases channel", also on the pages that use LimeWire. A release on GitHub proves nothing about a file, because any account can upload one. The file names on the pages are not to be trusted either. A page for Intel XTU promises `Intel-Xtu-Release.zip`, and what arrives is called `TurboTool_4.5.4_Setup.exe.zip`.

### One tool

Nearly all the repositories in both groups hold the file `.github/update-log`, with lines in this form:

```
2026-08-01T12:16:40Z run=57530 n=94996
```

A scheduled job adds a line and makes a commit, several times a day or every hour, so that the repository looks active. Some of the READMEs say so and call it a "keepalive bot". In the first group 57 of the logs start with lines that are older than the repository itself, so that part of the history is made up.

The log format and file names that start with `Loader_v` appear in both groups, and 8 pages of the second group use the same layout as the oldest pages of the first one. I think one tool made both, and probably the same people used it, though a tool can also be sold.

### Accounts

The repositories of the first group belong to 51 accounts with names made of glued English words. 42 of them took the same first step on one day: between 03:22 and 06:27 UTC on 2026-06-28 each got one empty repository with a random eight-letter name. At least 679 accounts did this in those three hours, and 557 of them have shown nothing else since. The page [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/) describes batches of the same make, with another kind of lure.

The second group uses names in the style of a first and last name with a number, one repository per account.

## Recap

1. The README offers a tool or a game script and links to a page on the same account.
2. The page plays a fake security scan and says that no threats were found.
3. The browser goes to one of nine addresses, whatever the product is.
4. On 44 pages of the second group a password is shown for the file.
5. A scheduled job kept the repositories looking active, and 39 were still updated on 2026-12-25 or 2026-12-26.

## Detection

The rows come from the README, page and log files. No file was downloaded.

| Where to look | What to look for |
|---|---|
| Web proxy | A download from one of the addresses in the table above. For LimeWire search for `/d/1AMQU`, because the part after `#` is never sent |
| Web proxy | A visit to a `github.io` page followed within about 15 seconds by a ZIP download from a GitHub release with the tag `2026` |
| File system | `Loader_v3.5.zip`, `TurboTool_4.5.4_Setup.exe.zip` or `SuperLicense_9.3.8_Setup.exe.zip` in a Downloads folder, and an `.exe` started from it |
| File system | The mark of the web on such a file, whose `ReferrerUrl` can name the `github.io` page |
| GitHub repositories | A file `.github/update-log` with lines that match `run=[0-9]+ n=[0-9]+` |
| GitHub Pages files | A page that says "0 threats found" or "All checks passed" and sets its download address in a variable named `downloadUrl` |

## Defense

**If you downloaded the file**

- Delete it if you have not opened it.
- If you ran a program from it, take the computer off the network and treat it as compromised until someone has examined it. From another device, change the passwords saved in its browsers.
- Keep a copy of the file for whoever examines it, because its content is not public.

**For defenders**

- Tell people that a web page cannot scan a file for them before the download, and that "No threats" on such a page is only text.
- Treat a password on a free download as a warning sign.
- Get system tools from the maker's own site or from your software catalog.
- Search proxy logs for the addresses rather than blocking the services.

## Unknowns

I read the repositories and the pages, and did not download any of the files. They could hold a stealer, adware or something else. A page that fakes a security check to push one file under dozens of names is reason enough to avoid it.

A file with the name `TurboTool_4.5.4_Setup.exe.zip` at another GitHub address was on a public list of malicious links on 2026-11-05. Whether it is the same file is not known.

There is no figure for how many people downloaded something, and nothing here shows who is behind the pages. The list of repositories is probably not complete.

## Notes

- The indicator list holds only the repositories, because every download address is on a shared service.
- The addresses are the ones in the page files on 2026-12-26 UTC, and a new commit can change them.

## Indicators

You can find all 110 indicators for this case in [indicators.csv](indicators.csv).

The 110 lure repositories are listed only in [indicators.csv](indicators.csv).
