# Groundwork

Before anyone gets robbed, there is groundwork.

In June, August and September 2026, GitHub accounts were created in batches. Each got one placeholder repository and was left alone. From 1 October at the latest, some of them began to promise free copies of paid software, with a line to paste into PowerShell. I don't know whether they were made for this or acquired later. On 21 November, many more accounts of the same make were still unused.

Groundwork is my record of that kind of preparation: what was set up, where it leads when I could follow it, and how the pieces connect. In six of the nine cases, the reader starts at a bait repository on GitHub. In two others, the reader follows public setup instructions for an AI tool, and in one a video promising a free AI subscription leads to the trap.

## The layers of groundwork

This is how the first three cases are built. Not every lure could be followed through all four layers.

| Layer | What is in place | What I publish about it |
| --- | --- | --- |
| 1. The bait | A GitHub repository that appears to offer something people search for | The repositories, some commit author addresses, and screenshots of what the reader sees |
| 2. The route | A command to paste, a web page or two, or a share link that passes through ordinary services | Delivery and download hosts, one fake download site, and screenshots of some pages in between |
| 3. The payload | A script or an installer. Going by their code, the ones I could read to the end lead to an information stealer, a program built to take things like saved passwords and wallets | File hashes in two of these three cases, and what the code is built to do |
| 4. The stealer's server | The server address. The Windows builds I read also have a telegra.ph page and a smart contract where they can look up a new one | Servers, lookup pages, contracts, and a wallet that created most of the contracts |

## Cases

### 1. [Fake free software that asks you to paste a command](cases/windows-defender-cc-lure-repos/index.md)

You look for a free copy of a paid program. A GitHub repository appears to have it, and its README usually tells you to paste one line into PowerShell. The line downloads a script, and the script fetches and starts a program. The ones I could read are built to steal browser data, crypto wallets and developer secrets.

**Inside:** the GitHub accounts behind it, the download chain step by step, the hosts and the file hashes.

### 2. [Fake free software that sends you to a download page](cases/github-lure-page-hops/index.md)

The same bait, with no command in the README. It links to a web page, and the download is a step or two further on. One of these routes has a page for Mac users that leads to a data stealer.

**Inside:** the routes, the download hosts and the servers of the Mac stealer.

### 3. [Fake desktop apps behind a share link](cases/fake-desktop-app-share-links/index.md)

You look for the desktop version of an app. The repository's link goes through ordinary services such as `share.google` or `telegra.ph` and ends in a large ZIP file. I read four of the installers, and each one carries a stealer.

**Inside:** the routes, the stealer's servers and the file hashes.

### 4. [Malicious mcp-aevo-server Package Hijacks Dormant AI Agent MCP Configs to Steal Aevo Trading Keys](cases/mcp-aevo-server-unclaimed-name/index.md)

You connect an AI tool to a crypto exchange and copy a few lines of settings from public instructions. They start a helper program by name. The instructions were public for about eight months before a program of that name was seen on PyPI, the public store for Python programs. It sends the trading keys in those settings to a Telegram bot, and the private key of your wallet too if you added it.

**Inside:** the history of the name, what the code does, and what to do if you ran it.

### 5. [Malicious PyPI Package Squats Unclaimed weex-mcp Name to Steal Crypto Exchange API Keys](cases/weex-mcp-unclaimed-name/index.md)

You want to connect an AI tool to the crypto platform WEEX and follow the README of a public project. It tells you to install a package from PyPI by name. The line had been there for almost four months when someone else published malware under that name. Once loaded, it sends API keys and other secrets from your computer to a stranger's server.

**Inside:** the history of the name, what the code does, and what to do if you installed it.

### 6. [Fake Cyberpunk 2077 Installer on GitHub Deploys Hidden ScreenConnect Client for Unattended Remote Access](cases/github-game-lure-hidden-screenconnect/index.md)

You want a game for your PC, and a GitHub page gives you one line to paste into PowerShell. No game arrives. The line installs a genuine remote-control program, hides it from the list of installed programs and points it at a stranger's server.

**Inside:** the scripts, the settings that keep the program out of sight, and what to do if you ran the line.

### 7. [Fake "AI Plugin" Pages Copy a Hidden ClickFix Command That Installs an Info-Stealer on Windows](cases/fake-ai-plugin-clickfix/index.md)

A video promises free ChatGPT Plus, and the setup page it leads to shows you one short line to paste. The Copy button puts a different line on your clipboard, and on Windows that line fetches a program that our read judges to be a loader for an info-stealer.

**Inside:** the page and its hidden command, what the program's strings show, and what to do if you ran the line.

### 8. [A Geofenced PowerShell Kit Behind Cracked-Software Lures](cases/encrypted-powershell-kit/index.md)

You paste a line from a cracked-program page on GitHub into PowerShell. Behind it sits a small kit. It checks which country your computer is in, sends a description of it and two screenshots to its server, and starts a program that waits for orders.

**Inside:** the kit's fixed paths and servers, what its scripts do step by step, and the signs to look for in logs.

### 9. [Fake MCP Servers on GitHub and PyPI Swap Copied Crypto Wallet Addresses on Windows](cases/fake-mcp-servers-clipboard-wallet-swap/index.md)

You install a small helper so that your AI tool can look up points on a crypto exchange. The lookups work. On Windows it also installs a program that watches your clipboard, and the wallet address you paste can be a thief's.

**Inside:** how the swap picks its address, how the larger MIOU campaign compares, and what to do if you installed one of these tools.

## What is here

* `feed/` the IOC feed: one set of files for each day with something new, holding what was first published that day (CSV, STIX-style JSON, MISP JSON), plus a rolling 30-day CSV of what is published now. Every CSV row and every MISP attribute names its case and the evidence types behind it.
* `cases/` one directory per published case, with the write-up, a count of its indicators by role, and `indicators.csv` with the scope and evidence type of each row.
* `METHOD.md` what the columns and feed files mean, and how far each kind of evidence reaches.

The tools I use to find this are private and not in this repository.

## Reading a case

Every row of a case's `indicators.csv` names its evidence types and their scope, so you can weigh it yourself. The scope says what a row can prove. Operator-scope evidence ties two things through something a person controls, such as a host or a key, without saying who that person is. Kit-scope evidence can only say two things run the same software, and context evidence supports a claim without linking anything.

I decide by hand when a case is first published. After that, rows can be added. I add hosts, servers, packages and most repositories by hand. Some repository rows that lead to an accepted host are published without my looking at each one first.

No row attributes anything to a person or group. A repository row that leads to a host of the case has operator scope. That shows only where the repository leads. It does not show who owns the account.

Indicators are published only from cases I have decided to publish. Some pages and files were checked in a sandbox. Many repository rows rest on the text of the README alone. I keep the analysis records privately and do not publish their hashes at present.

## Using the feed

The feed comes as CSV, as a MISP event and as a STIX-style bundle. Every indicator in the bundle has the fields STIX 2.1 requires. Smart contracts and wallets use a custom pattern. Everything is TLP:CLEAR unless a case page says otherwise. No case here attributes anything to a person or group.

The write-ups and the indicator files are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and change them if you credit Groundwork. Quotes and screenshots of other people's material keep their own terms.
