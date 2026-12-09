# GitHub Pages Redirect Chains Keep Software Piracy Lures Out of the README

Category: infrastructure-setup-patterns  
Published: 2026-11-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/github-lure-page-hops

## Summary

Someone looking for a free copy of paid software or a game trainer finds a GitHub repository that appears to offer it. The README has no command to paste. It links to a web page instead, and the download sits one or two steps further on. A scanner that looks only for commands in the README would probably miss these repositories.

## What the reader sees

The Groundwork sandbox browser loaded these pages on 2026-11-29. The first two are lure repositories for paid software. The third is the GitHub Pages site of a lure repository that offers a gameplay enhancer for a video game. Where each page led next is not visible in the pictures. It was read from the recorded page text, and the `linked_to` column of `indicators.csv` gives it for each repository where it was recorded.

![Screenshot of a GitHub repository page](images/ff5765d9646b.png)

*Example page\-hop lure repository \(top of the page only\)\. Sandbox browser capture 2026\-11\-29\.*

![Screenshot of a GitHub repository page](images/64d36f0b0139.png)

*A second page\-hop lure repository \(top of the page only\)\. Sandbox browser capture 2026\-11\-29\.*

![Screenshot of a GitHub Pages site](images/06b9587a0d6b.png)

*GitHub Pages site of a lure repository\. The host it leads to is not visible in the picture\. Sandbox browser capture 2026\-11\-29\.*

## The routes seen so far

- **A GitHub Pages site.** Twelve of the repositories link to a `github.io` page on the same account. That page sets one of the hosts in this case as its download address: `activation-gateway[.]com` or `activation-gateway[.]cc`. The `linked_to` column names, for each of them, the host its page led to when it was looked at. Both domains were young when they were recorded, and the registration dates are listed with each host.
- **A share link.** Two of the repositories link to a `share.google` short link. It leads to a `telegra.ph` page, which links to a ZIP file of about 100 MB hosted on GitLab. The file was downloaded in an isolated virtual machine. Its file list was read, and nothing was unpacked for this case. The list shows one Windows program, two text files and one other large file. A Windows installer from the same route was read later and is described in [fake-desktop-app-share-links](../fake-desktop-app-share-links/).

**The macOS page.** The `telegra.ph` page of the share-link route also leads to a page for macOS. Its command downloads a script from `toolset17[.]tools`, and a command-line request gets a script that downloads a program and starts it. The program was retrieved and read without being run. It is a data stealer for macOS, and its decoded configuration holds the four servers listed here. Its code uses that list to send data out and to fetch more programs. No server was contacted. Programs like this can be rented, so the servers are listed as kit evidence and do not show who runs the repositories.

Read in its code, the program shows a false System Settings box that asks for the password, copies the keychain, where macOS keeps passwords, and collects browser data, Notes and Telegram data. It collects certain files from Desktop, Documents and Downloads and uploads what it collected. It can replace the Ledger wallet app, downloads a second program and adds a startup entry, probably to run it, and shows a false error message. Discord and a list of crypto wallets are named in the program, but the code that would copy that data was not read. The program was not run, so none of this was seen happening.

`activation-suite[.]xyz` and `unlock-tool[.]cc` were found earlier, on 2026-11-26, as the download address of such pages. Two of those pages were looked at again on 2026-11-28 and 2026-11-29. By then one pointed at `activation-gateway[.]com` and the other at `activation-gateway[.]cc`.

## Relation to the README-command lures

These repositories were found through the accounts that star the lures in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/). This case does not claim one operator runs both. It is listed separately because the route to the download is different, and so is the way a defender finds it.

## How these were found

Each repository was looked at in an isolated virtual machine: a screenshot and the page text of the repository, then of the page its download link leads to. Nothing was installed or run for this case. One installer from the share-link route was later started in a hosted sandbox set to run without a network, as [fake-desktop-app-share-links](../fake-desktop-app-share-links/) describes. Nobody is attributed.

## Indicators

23 indicators, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 14 |
| lure page download host | 5 |
| stealer command-and-control host | 4 |
