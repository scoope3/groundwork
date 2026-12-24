# GitHub Pages Redirect Chains Keep Software Piracy Lures Out of the README

Category: infrastructure-setup-patterns  
Published: 2026-11-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/github-lure-page-hops

In this case the README of a GitHub repository has no command to paste and links to a web page, and the download is one or two steps further on. The repositories appear to offer a free copy of paid software or a game trainer. One of the routes leads to a macOS page with a command that, if you run it, downloads a script, which downloads and starts a data stealer. Going by the stealer's code, it asks for the password and copies the keychain, browser data and certain files. A scanner that looks only for commands in the README would probably miss these repositories.

## The lure

These pages were captured on 2026-11-29, and the first two are lure repositories for paid software.

![screenshot of a github repository page](images/ff5765d9646b.png)

*Top of a page\-hop lure repository\, captured 2026\-11\-29*

![screenshot of a github repository page](images/64d36f0b0139.png)

*Top of a second page\-hop lure repository\, captured 2026\-11\-29\, with a grey box over a contributor\'s name*

The third is the GitHub Pages site of a lure repository that offers a gameplay enhancer for a video game. The pictures do not show where each page led next.

![screenshot of a github pages site](images/06b9587a0d6b.png)

*GitHub Pages site of a lure repository\, captured 2026\-11\-29\, where the picture does not show the host it leads to*

## The attack

Two routes from the repository to the download have been seen so far.

In the first route, the repository links to a `github.io` page on the same account. On the earlier repositories, that page sets either `activation-gateway[.]com` or `activation-gateway[.]cc` as its download address. A larger group from December, described under Infrastructure, uses three newer hosts.

In the second route, two of the repositories link to a `share.google` short link. It leads to a `telegra.ph` page, and that page links to a ZIP file of about 100 MB hosted on GitLab. I downloaded the file in an isolated virtual machine and read its file list without unpacking anything for this case. The list shows one Windows program, two text files and one other large file. A Windows installer from the same route was read later and is described in [fake-desktop-app-share-links](../fake-desktop-app-share-links/).

The `telegra.ph` page of the share-link route also leads to a page for macOS. Its command downloads a script from `toolset17[.]tools`, and that script downloads a program and starts it.

## The payload

I retrieved the program and read it without running it. It is a data stealer for macOS, and its decoded configuration holds four servers. Its code uses that list to send data out and to fetch more programs.

The program shows a false System Settings box that asks for the password. It copies the keychain, where macOS keeps passwords, and collects browser data along with Notes and Telegram data. It also collects certain files from Desktop, Documents and Downloads and uploads what it collected.

The program can replace the Ledger wallet app, and it also downloads a second program, adds a startup entry, probably to run it, and shows a false error message. Discord and a list of crypto wallets are named in the program, but the code that would copy that data was not read.

## Infrastructure

Both `activation-gateway[.]com` and `activation-gateway[.]cc` were young domains when they were recorded, and the registration dates are listed with each host.

On 2026-11-26 such pages used `activation-suite[.]xyz` and `unlock-tool[.]cc` as the download address. By 2026-11-29 one of two such pages pointed at `activation-gateway[.]com` and the other at `activation-gateway[.]cc`. On 2026-11-27 Cloudflare already showed a malware warning on `activation-gateway[.]cc/update/ps-release`.

The macOS route runs through a `telegra.ph` page and a script on `toolset17[.]tools`, and the four servers in the stealer's configuration are listed with the indicators. Programs like this can be rented, so those servers do not show who runs the repositories.

The hosts `activation-suite[.]xyz`, `unlock-tool[.]cc`, `activation-gateway[.]com` and `activation-gateway[.]cc` were all registered between 2026-10-30 and 2026-11-26. On 2026-12-11 only `activation-gateway[.]com` among them still answered with an address, `150.241.66[.]246`, and by 2026-12-22 the other three were on hold.

Three more download hosts appeared in December 2026. By 2026-12-24 there were 3,750 recorded repositories that open a page on one of them, 1,997 for `verify-node[.]cc`, 1,175 for `verify-unlock[.]cc` and 578 for `bot-protect[.]cc`. The repositories belong to 3,736 accounts and were created between 2023-05-09 and 2026-12-23. At least 20 of them are forks, whose owners may only have copied a lure. The count is not complete, because the search reached only part of the repositories without stars. It is not known whether those accounts were made for this or taken from other people, and not every site was checked to be online. All three names were registered through NameSilo, `verify-unlock[.]cc` on 2026-12-15 and the other two on 2026-12-09.

The sites carry an encoded screen that asks you to copy a PowerShell command, and the pages on all three hosts ask you to verify before a command is unlocked. `verify-unlock[.]cc` and `verify-node[.]cc` answered from the same server address with the same human check, and public scan records show both names on `57.129.159[.]50` and on `51.161.177[.]225`. The page on `bot-protect[.]cc` was behind an anti-bot check, and its template and its server, `185.7.214[.]205`, differ from those of the other two. Other sites may use any of these three addresses too. On 2026-12-22 `bot-protect[.]cc` used the name servers `onyx[.]limerence[.]at` and `willow[.]limerence[.]at`, which hosts in [encrypted-powershell-kit](../encrypted-powershell-kit/) also used, and whether these name servers belong to a provider or to the actor is not known.

The four servers in the stealer's configuration are `lewokodwqko[.]icu`, `shopguoerve[.]pro`, `dfsjfisafosdikfos[.]info` and `isosissisisossfiof[.]com`. Of these, `lewokodwqko[.]icu` was registered on 2026-07-09 and `isosissisisossfiof[.]com` on 2026-08-19. On 2026-11-26 the page on the latter had the title "MioLab" with the Russian word for login, and whether that is the name of the stealer is not known.

The indicator list also has `kweokdqlwpldpqldpqldq[.]com`, `owqkoqoqoqoqoqqoqoo[.]info`, `wdqoqwdkoqdw[.]info` and `196.251.107[.]171`, three domains and one address with the role "host with the same page". Public urlscan.io scans recorded the same main document on them, byte for byte, as on the four stealer servers. That match alone does not show that they delivered anything.

### Reach

No figure was found for how many people downloaded the ZIP file or ran the macOS command. The closest one is the public view counter of the `telegra.ph` page for macOS, which was read on 2026-12-07 and verified at 7,211 views since May 2026. Most of those views came before November 2026, and the host in the recorded command was registered on 2026-11-01, so they probably predate that command. The counter shows page loads, and one person or a researcher can account for several of them. This case shares the `share.google` link of the second route with [fake-desktop-app-share-links](../fake-desktop-app-share-links/), which gives the public view count of the `telegra.ph` page behind it. On 2026-12-17, 13 of 14 repositories checked were online, with between 1 and 11 stars each, but a star does not show that anyone followed the link. GitHub shows page views only to people with write access to a repository.

## Detection

The first four rows come from the repositories, pages and ZIP file list recorded in isolated machines. The rest come from reading the code of the macOS program, which was never run.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| A software or trainer README with no command that links to a page on the same account | The GitHub repository README | A link to the account's own `github.io` page, which sets `activation-gateway[.]com` or `activation-gateway[.]cc` as its download address |
| A README that sends you through a short link | The GitHub repository README | A `share.google` short link that leads to a `telegra.ph` page and then to a ZIP file of about 100 MB on GitLab |
| A ZIP file from the share-link route | The file list of the downloaded ZIP | One Windows program, two text files and one other large file |
| A macOS command offered on the share-link route | The macOS page linked from the `telegra.ph` page | A command that downloads a script from `toolset17[.]tools`, which downloads a program and starts it |
| A false password prompt | The Mac's screen | A box made to look like System Settings that asks for the password |
| Saved passwords and personal data taken | The keychain, browser data, Notes, Telegram data and certain files in Desktop, Documents and Downloads | Copied and uploaded, as written in the program's code |
| The wallet app swapped | The Ledger wallet app | Can be replaced by the program, as written in its code |
| A second program set to start | macOS startup entries | A new startup entry, probably to run a second program it downloads. The program also shows a false error message |
| Outbound connections to the stealer's servers | Network logs | Any of the four servers listed with the indicators |

## Defense

**If you ran the macOS command**

- Take the Mac off the network, and assume that the passwords in its keychain, its browser data, Notes, Telegram data and certain files from Desktop, Documents and Downloads were copied.
- From a different device that you trust, change the passwords that were saved on that Mac.
- If you use a Ledger wallet, do not trust the Ledger app on that Mac, since the program can replace it.
- Treat the Mac as compromised, because the program downloads a second program and adds a startup entry.

**If you downloaded the ZIP file**

- Delete it without opening it, and do not run the Windows program inside it.

**For defenders**

- Block the hosts in the indicator list and search for past connections to them, including the four servers from the stealer's configuration. A connection to a host with the role "host with the same page" does not by itself show that a computer was infected.
- Treat a free software or trainer repository whose README links to a `github.io` page or a `share.google` short link as a warning sign, because a check that looks only for commands in the README would probably miss it.
- Treat a page that asks people to paste a command into a Mac terminal to get free software as a warning sign, and tell users the same.

## Background

I found these repositories in November and December 2026, opened pages of the earlier group in an isolated machine, and read the page files of the December group on GitHub. This case is separate from [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/) because the route to the download is different.

## Unknowns

Nothing was installed or run for this case, and the ZIP file was not unpacked. The macOS program was read without running it, so none of its behaviour was observed, and the code that would copy Discord or wallet data was not read. For the three hosts from December 2026, neither the command that follows the human check nor any malware file was seen. None of the four stealer servers was contacted, and the pictures do not show where each page led. This case does not claim that one operator runs both these repositories and the README-command lures, and it is not attributed to anybody.

## Notes

- The `linked_to` column of `indicators.csv` gives, for each repository where it was recorded, the host its page led to when it was looked at.
- The registration dates of the `activation-gateway` domains are listed with each host.
- The four servers from the macOS program are listed as kit evidence, and they do not show who runs the repositories.
- The rows with the role "host with the same page" are also kit evidence, and they rest only on the page match described under Infrastructure.

## Indicators

You can find all 3790 indicators for this case in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 3764 |
| lure repository owner address (may belong to a victim) | 10 |
| lure page download host | 8 |
| host with the same page | 4 |
| stealer command-and-control host | 4 |
