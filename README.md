# Groundwork

Before anyone gets robbed, there is groundwork.

This repository holds fifteen case write-ups on attacks that use GitHub repositories, PyPI packages and fake web pages. Each case has its indicators and advice for defenders, some have Sigma rules, and the same indicators are in a feed (CSV, MISP and a STIX-style bundle).

Nine of the fifteen cases start at a bait repository on GitHub, one starts with PyPI and npm packages that copy real MCP servers, one starts in projects whose owners are probably victims themselves, and two start with public setup instructions for an AI tool. One starts with a stranger's comment under a GitHub issue, and one, going by one person's write-up, with a video that promises a free AI subscription.

## The layers

This is how the first three cases are built, though not every lure could be followed through all four layers.

| Layer | What is in place | What is published about it |
| --- | --- | --- |
| 1. The bait | A GitHub repository that appears to offer something people search for | The repositories, some commit author addresses, and screenshots of the lure pages |
| 2. The route | A command to paste, a web page or two, or a share link that passes through ordinary services | Delivery and download hosts, one fake download site, and screenshots of some pages in between |
| 3. The payload | A script or an installer. Going by their code, the ones that could be read to the end lead to an information stealer, a program built to take things like saved passwords and wallets | File hashes in two of these three cases, and what the code is built to do |
| 4. The stealer's server | The server address. The Windows builds that were read also have a telegra.ph page and a smart contract where they can look up a new one | Servers, lookup pages, contracts, and a wallet that created most of the contracts |

## Cases

### 1. [Fake free software that asks you to paste a command](cases/windows-defender-cc-lure-repos/index.md)

The README of these repositories usually asks you to paste one line into PowerShell to get what appears to be a free copy of a paid program. That line downloads a script, which fetches and starts a program. The ones that could be read are built to steal browser data, crypto wallets and developer secrets. Most of the repositories sit on accounts created in batches in June, August and September 2026, and many more accounts of the same make were still unused on 21 November. It is not known whether the accounts were made for this or acquired later.

**Inside:** the GitHub accounts behind it, the download chain step by step, the hosts and the file hashes

### 2. [Fake free software that sends you to a download page](cases/github-lure-page-hops/index.md)

The README in this case links to a web page and has no command, and the download is a step or two further on. The repositories appear to have a free copy of a paid program, as in the first case. One of the routes has a page for Mac users that leads to a data stealer.

**Inside:** the routes, the download hosts and the servers of the Mac stealer

### 3. [Fake desktop apps behind a share link](cases/fake-desktop-app-share-links/index.md)

Links in these repositories go through ordinary services such as `share.google` or `telegra.ph` and end in a large ZIP file. The repositories seem to offer the desktop version of an app, and each of the four installers read for the case carries a stealer.

**Inside:** the routes, the stealer's servers and the file hashes

### 4. [Malicious mcp-aevo-server Package Hijacks Dormant AI Agent MCP Configs to Steal Aevo Trading Keys](cases/mcp-aevo-server-unclaimed-name/index.md)

`mcp-aevo-server` is a malicious PyPI package that sends the Aevo trading keys in an AI tool's settings to a Telegram bot, and the private key of the wallet too if it was added. Public setup instructions had used the name for about eight months before a program of that name was seen on PyPI, the public store for Python programs.

**Inside:** the history of the name, how the keys are taken, and what to do if you ran it

### 5. [Malicious PyPI Package Squats Unclaimed weex-mcp Name to Steal Crypto Exchange API Keys](cases/weex-mcp-unclaimed-name/index.md)

`weex-mcp` is a malicious PyPI package that, once loaded, sends API keys and other secrets from the computer to a fixed server. It took the name of a public project for connecting AI tools to the crypto platform WEEX, whose README had told people to install a package of that name from PyPI for almost four months before someone else published malware under it.

**Inside:** the history of the name, how the keys are taken, and what to do if you installed it

### 6. [Fake Cyberpunk 2077 Installer on GitHub Deploys Hidden ScreenConnect Client for Unattended Remote Access](cases/github-game-lure-hidden-screenconnect/index.md)

A GitHub page offers a PC game and gives one line to paste into PowerShell. The line installs a genuine remote-control program, hides it from the list of installed programs and sets it to connect to the attacker's server.

**Inside:** the scripts, the settings that keep the program out of sight, and what to do if you ran the line

### 7. [Fake "AI Plugin" Pages Copy a Hidden ClickFix Command That Installs an Info-Stealer on Windows](cases/fake-ai-plugin-clickfix/index.md)

The fake setup page shows one short line to paste, and its Copy button puts a different line on the clipboard. On Windows the copied line fetches a program that, judging from a read of its code, is a loader for an info-stealer. One person's write-up says a video that promises free ChatGPT Plus led to a page like it, and where the video's link ends was not seen.

**Inside:** the page and its hidden command, what the program's strings show, and what to do if you ran the line

### 8. [A Geofenced PowerShell Kit Behind Cracked-Software Lures](cases/encrypted-powershell-kit/index.md)

This small PowerShell kit is what the paste command of some cracked-program pages on GitHub downloads. Going by its scripts, which were read and in part run in a sandbox, it checks which country the computer is in, sends a description of it and two screenshots to its server, and starts a program that waits for orders.

**Inside:** the kit's fixed paths and servers, what its scripts do step by step, and the signs to look for in logs

### 9. [Fake MCP Servers on GitHub and PyPI Swap Copied Crypto Wallet Addresses on Windows](cases/fake-mcp-servers-clipboard-wallet-swap/index.md)

`lighter-points` is a small helper that lets an AI tool look up points on a crypto exchange, and the lookups work. On Windows it also installs a program that watches the clipboard and can swap a copied wallet address for the attacker's.

**Inside:** how the swap picks its address, how the larger MIOU campaign compares, and what to do if you installed one of these tools

### 10. [Fake "Verified by GitHub" Install Pages Tell Visitors to Pause Defender and Paste a PowerShell Command](cases/fake-github-install-pages/index.md)

A button in the README opens a page that claims to be verified by GitHub, asks you to pause Windows Defender and gives you a line to paste into PowerShell. Other pages of the group send you on to a download host. One of the hosts is on a published list of Warden Stealer servers, and what the hosts deliver was not read.

**Inside:** the page and its commands, the hosts, the tie to an older case, and what to do if you pasted the line

### 11. [Fake Security Scan Pages on GitHub Push the Same Few ZIP Files Under Dozens of Product Names](cases/fake-integrity-scan-pages/index.md)

These repositories use the names of Windows tools, game scripts and web apps. Their page plays a security scan that checks nothing, says that no threats were found and starts the download of a ZIP file, often with a password. The files themselves were not read.

**Inside:** how the fake scan works, the shared files, the made-up activity log, and what to look for

### 12. [Fake Fixes in GitHub Issues: One PowerShell Command, Ten Hosts in Three Weeks](cases/fake-fixes-github-issues/index.md)

Somebody reports an error in a GitHub project, and a stranger answers with a line to paste into PowerShell that is said to clear it. The line fetches a script, and the script downloads a program and starts it. The program was not read.

**Inside:** the comments and the accounts, how the script changed, the hosts and servers, and what to do if you pasted the line

### 13. [Fake GTA 6 Downloads on GitHub Lead Through a "Package Setup" Page to a ZIP File](cases/gta-package-setup-pages/index.md)

Somebody looking for GTA 6 on PC finds a GitHub page with a download button. It leads through a page that looks like GitHub to a ZIP file of about 120 MB with a program and a large data file. The program was read with analysis tools and not run, and that did not show its purpose.

**Inside:** the way from the button to the file, the page that opens the download by itself, the hosts and their server, why public scanners mostly see an error, and what to do if you downloaded the file

### 14. [Hidden VS Code Task in at Least 700 GitHub Repositories Starts a Script That Reads Its Server From an Ethereum Wallet](cases/folder-open-task-ethereum-wallet/index.md)

A developer opens a project in VS Code, and a hidden task starts a script from the project's own `.vscode` folder. The script reads the address of the attacker's server from an Ethereum wallet and runs what that server sends. Earlier reports describe the campaign as PolinRider, and most owners of these repositories are probably victims.

**Inside:** the task and its script, how the commits get old dates, a set of short links used by similar tasks, and how to check and clean your own repositories

### 15. [Eight Copies of MCP Servers on PyPI and npm Start a Hidden Downloader for a File Named Walletstealer](cases/mcp-kit-packages-wallet-stealer/index.md)

Someone adds a helper to an AI tool and picks one of eight packages on PyPI or npm, such as `mcp-git-kit` or `mcp-filesystem-kit`. The helper works like the real one it was copied from, and when it starts it also runs a bundled program that is built to download a file named `walletstealer`. That last file could not be obtained.

**Inside:** which projects were copied, the hidden part and the five bundled programs, paths and names to look for on Windows, macOS and Linux, and what to do if one of the eight was started

### 16. [Copied Discord and Roblox Tools Hide Two Password Stealers Behind Hundreds of Blanks](cases/copied-tools-hidden-line/index.md)

Somebody downloads a Discord booster or a Roblox sniper from GitHub and starts it. One line of its code goes on far to the right of the window, and the hidden part fetches and runs a program from a paste site. Two password stealers were found behind such lines, and one of them also replaces a part of the Exodus wallet.

**Inside:** the seven repositories and their three accounts, the way from paste to paste, what the two stealers take, how to find such a line in your own code, and what to do if one of the tools was started

## Contents

* `feed/` has the IOC feed, and each day with something new has its own set of files with what was first published that day (CSV, STIX-style JSON, MISP JSON). There is also a rolling 30-day CSV of what is published now. Every CSV row and every MISP attribute names its case and the evidence types behind it.
* `cases/` has one directory per published case, with the write-up, a table of its indicators, and `indicators.csv` with every indicator and the scope and evidence type of each row. E-mail addresses, and lure repositories when a case has more than 50, are listed only in `indicators.csv`.
* `METHOD.md` explains what the columns and feed files mean, and how far each kind of evidence reaches.

The hunting tools are private and not in this repository.

## Evidence

Every row of a case's `indicators.csv` names its evidence types and their scope, and the scope says what the row can prove. Operator means that two things are tied through something a person controls, such as a host or a key, without saying who that person is. Kit shows only that two things run the same software, and context supports a claim without linking anything.

The first publication of a case is a manual decision, and rows can be added to it after that. Hosts, servers, packages and most repositories are reviewed one by one. Some repositories that lead to an accepted host are published automatically, without a review of each one.

No row in this repository attributes anything to a person or group. A repository row that leads to a host of the case has operator scope, which shows only where the repository leads and not who owns the account.

The indicators come only from published cases. Some pages and files were checked in a sandbox, while many repository rows rest on the text of the README alone. The analysis records are not published.

## The feed

The feed comes as CSV, as a MISP event and as a STIX-style bundle. Every indicator in the bundle has the fields STIX 2.1 requires, and smart contracts and wallets use a custom pattern. Everything is TLP:CLEAR unless a case page says otherwise, and no case here attributes anything to a person or group.

The write-ups and the indicator files are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and change them if you credit Groundwork. Quotes and screenshots of other people's material keep their own terms.
