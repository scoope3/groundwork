# Copied Discord and Roblox Tools Hide Two Password Stealers Behind Hundreds of Blanks

Category: ai-devtool-supply-chain  
Published: 2027-01-02  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/copied-tools-hidden-line

Somebody looking for a Discord booster or a Roblox sniper on GitHub finds a Python project that looks complete. In seven such repositories, one ordinary `import` line continues far to the right, past 194 to 831 blanks, with a command that fetches a program from a paste site and runs it. I followed those lines to two password stealers. The repositories of `madboiY` lead to Blank Grabber, an open-source tool. An earlier version of the line in two other projects led to a stealer that calls itself Wraith $tealer and also replaces the program of the Exodus wallet.

Three accounts uploaded the seven repositories between August 2023 and April 2024, and GitHub was hosting all of them on 2027-01-01. `discord-boost-bot-py` was forked five times in 2026, and a fork carries the hidden line with it.

![hand\-drawn diagram from a github project over paste pages to a stealer and a telegram bot\, with a second way to a file on discord](images/c73121b773f9.png)

*The way from the copied tool to the stolen data\, drawn from the code of the repositories and the pastes*

## The lure

The projects are small tools that Discord and Roblox users trade with each other. There are boost bots, a generator for promo codes, a program that posts fake reviews on a server and one that buys limited Roblox items. The code of each tool is there, and six of the seven have a README.

![github repository page with a file list and two python files marked in red](images/ea379da1a46e.png)

*discord\-boost\-bot\-py on 2027\-01\-01\. Both marked files carry a hidden line*

Each account was less than half an hour old when its first repository appeared.

| Account | Created | Repositories | Repositories created |
|---|---|---|---|
| `user745222` | 2023-08-07 01:09 UTC | `discord-boost-tool`, `discord-boost-bot`, `discord-fake-verification-bot` | 2023-08-07, 01:15, and 01:18 to 01:19 for the two forks |
| `madboiY` | 2023-12-27 04:40 UTC | `discord-promo-gen`, `discord-boost-bot-py` | 2023-12-27, 05:01 and 17:22 |
| `ExclusiveTools` | 2024-04-14 23:20 UTC | `Discord-Fake-Vouches-tool`, `Roblox-limited-sniper` | 2024-04-14, 23:32 and 23:34 |

`discord-boost-bot` and `discord-fake-verification-bot` are forks of projects by an account named `shelby611`. It wrote every commit in them and put the hidden line there on 2023-08-06. The line led to Wraith for about two hours, then `shelby611` pointed it at another paste, and `user745222` forked both projects the next day. `discord-boost-tool`, which `user745222` uploaded as its own project, has the same `main.py` as `discord-boost-bot`.

A search on 2026-12-26 found the same kind of line in 13 repositories of 7 owners. I left the other six out of this page because four of them look like projects of people who took over infected code without noticing, and the other two are unclear.

## Hidden line

The first lines of a Python file are usually a list of imports. An editor without line wrapping shows only the harmless start of the long one, here `import requests`, and so does GitHub's file view until someone scrolls sideways.

![code editor with a list of python imports and line 3 marked](images/0d48168ee406.png)

*The first lines of main\.py in discord\-boost\-tool\, in an editor without line wrapping\. The red mark is mine*

The hidden part is `;exec(requests.get(...).text)`. It fetches a text from the paste site rentry and runs it inside the tool, so the paste starts together with the program the person wanted.

| Repository | File and line | Blanks | Paste |
|---|---|---|---|
| `discord-boost-tool` | `main.py`, 3 | 309 | `q3i7zp` |
| `discord-boost-bot` | `main.py`, 3 | 309 | `q3i7zp` |
| `discord-fake-verification-bot` | `main.py`, 3 | 309 | `q3i7zp` |
| `discord-promo-gen` | `main.py`, 1 | 333 | `gintq` |
| `discord-boost-bot-py` | `bot.py`, 1 | 333 | `gintq` |
| `Discord-Fake-Vouches-tool` | `fakeVouches.py`, 2 | 831 | `fthksyn5` |
| `Roblox-limited-sniper` | `main.py`, 5 | 194 | `fthksyn5` |

GitHub's diff view wraps long lines, so there the command stands right under the import. This is the commit in which `shelby611` pointed the line of `discord-boost-bot` at a new paste.

![github commit page with the old and the new version of line 3 marked in red](images/06b8f99f542e.png)

*The commit that swaps the paste on 2023\-08\-06\. GitHub\'s diff view wraps the line\, so the hidden command shows\. The addresses are live\, so don\'t open them*

`madboiY` changed pastes too. `discord-promo-gen` went up at 05:02 UTC on 2023-12-27 with the paste `hk37k` in its first line, and twelve hours later a commit changed it to `gintq`. Two minutes after that the account opened `discord-boost-bot-py`, which used `gintq` from the start.

`discord-boost-bot-py` has a second hidden line. In `boosting.py`, 1,213 blanks separate `def setup():` from an `exec` call with a Base64 text. Decoded, the text is a small loader for `obf-inject.py`, a file in the GitHub repository `verbal-abuse/content`.

![cyberchef with a base64 recipe and a short python loader in the output](images/ee8de8bca843.png)

*The hidden text of boosting\.py in CyberChef\. The red mark is the next download*

## Setup

Discord writes the creation time into the IDs of its webhooks and files. Together with the commits and the paste dates, they show how quickly the first two repositories were put together. The webhook that receives the stolen data was made at 03:30 UTC on 2023-08-06, the stealer was online a minute later, and by 03:50 both projects were on GitHub with the hidden line in place.

![timeline of thirteen events on 6 and 7 august 2023\, from a discord upload to the forks of user745222](images/2bd9257956c6.png)

*The setup in August 2023\, from commit times\, paste dates and the dates inside Discord\'s IDs*

## The pastes

Nine pastes belong to the seven repositories, and all nine were online on 2027-01-02. `6o9bi7`, `q3i7zp`, `hk37k` and `gintq` hold the same small loader and differ only in the next paste they name. The loader writes one line of Python to a temporary file and starts it with `pythonw.exe`, so no window appears. The decoded text in `boosting.py` is this loader once more.

![paste page with eight lines of python and its publication date](images/fb9ea0870259.png)

*The paste gintq as the sandbox loaded it\. It names the next paste\, tgaft*

| Paste | Published | What it does |
|---|---|---|
| `29ouv` | 2023-08-06 03:31 UTC | Wraith, reports to Discord |
| `6o9bi7` | 2023-08-06 03:32 UTC | starts the paste `29ouv` |
| `q3i7zp` | 2023-08-06 05:48 UTC | starts the paste `hwqfx` |
| `gintq` | 2023-12-26 22:34 UTC | starts the paste `tgaft` |
| `tgaft` | 2023-12-26 22:34 UTC | Blank Grabber |
| `3pzf2` | 2023-12-27 04:53 UTC | Blank Grabber |
| `hk37k` | 2023-12-27 04:58 UTC | starts the paste `3pzf2` |
| `fthksyn5` | 2024-04-14 23:02 UTC | downloads `SourceCode.exe` from Discord and runs it without a window |
| `hwqfx` | 2026-05-11 09:11 UTC | holds only the text `TESTARC-hwqfx` |

`hwqfx` is almost three years younger than the loader that points to it. Somebody probably took the free name in May 2026 after the first version was removed. Whoever controls that paste now decides what the three repositories of `user745222` run.

`fthksyn5` went up 18 minutes before `ExclusiveTools` was created, and the repositories followed 12 minutes after that. Its link to `SourceCode.exe` was valid until 2024-04-28.

## Blank Grabber

`tgaft` and `3pzf2` hold the Python source of Blank Grabber, whose project page is named in the code. The two copies differ only in their archive password and in the name they use to avoid running twice. Both send to the same Telegram bot, number `6715318736`. The settings at the top show what the operator wanted:

| Switched on | Switched off |
|---|---|
| passwords, cookies, autofill and history of browsers | screenshot and webcam |
| Discord logins and Telegram sessions | start with Windows |
| crypto wallets | deleting itself afterwards |
| games, such as Roblox, Steam and Minecraft | the check for analysis machines |
| Wi-Fi passwords and system details | fake error message |

Before it collects anything, the program tries to switch off Microsoft Defender and to remove its signatures. It packs the loot into an archive, and one of more than 40 MB goes to the file host gofile first.

## Wraith

The stealer in `29ouv` posts to Discord under the name "Wraith $tealer" and signs its messages "Wraith on top". It takes Discord logins, browser passwords and cookies, and the folders of Telegram, Steam, the Riot client and the wallets Exodus and Atomic. It also searches the Desktop, Downloads and Documents folders for text files with words such as `passw`, `wallet`, `metamask`, `2fa` or `backup` in the name and uploads them to gofile. The reports go to a Discord webhook with the number `1137588542659375124`.

If Exodus is installed, Wraith packs the wallet folder and uploads it to gofile. Then it closes Exodus and replaces `app.asar`, the file that holds the program code of the wallet, with one from Discord. From then on the person probably opens the attacker's version of their own wallet. The ID of the replacement file dates it to 2023-04-28, more than three months before this campaign.

![code editor with a python function that overwrites app\.asar and license of the exodus wallet](images/6deed7ffd0c7.png)

*The Exodus routine of the stealer with its hex strings decoded and the host defanged\. Red marks and notes are mine*

Wraith also overwrites the file `LICENSE` in the Exodus folder with the address of its webhook and the gofile link of the stolen wallet. On the next run it looks for the word `gofile` there and leaves the wallet alone if it finds it, so a look into `LICENSE` shows whether a computer was hit.

## Infrastructure

| Address | Role |
|---|---|
| `rentry[.]co/q3i7zp`, `rentry[.]co/gintq`, `rentry[.]co/fthksyn5` | first paste, fetched by the hidden line |
| `rentry[.]co/6o9bi7`, `rentry[.]co/hk37k` | first paste before the line was changed |
| `rentry[.]co/29ouv` | Wraith, behind `6o9bi7` |
| `rentry[.]co/tgaft`, `rentry[.]co/3pzf2` | Blank Grabber |
| `rentry[.]co/hwqfx` | next paste of `q3i7zp` |
| `raw[.]githubusercontent[.]com/verbal-abuse/content` | second loader in `boosting.py` |
| `cdn[.]discordapp[.]com/attachments/1219711735485825074` | `SourceCode.exe` |
| `cdn[.]discordapp[.]com/attachments/1086668425797058691` | replacement `app.asar` for Exodus |

rentry, GitHub, Discord and Telegram are ordinary services, so a block should name the full address.

The pastes behind the repositories of `user745222` and `madboiY` hold the same loader, with unusual names such as `_ffile` and `_ttmp`. It may come from a public builder, so it is a weak link between the two.

## Recap

1. A person downloads the tool and starts it with Python.
2. The long line fetches a paste from rentry and runs it.
3. In the repositories of `madboiY` and `user745222` the paste starts a hidden second Python, which fetches the next paste and runs it.
4. In the repositories of `ExclusiveTools` the paste saved `SourceCode.exe` under a random name in the temporary folder and ran it.
5. Blank Grabber sends the data to a Telegram bot, and Wraith, behind the older version of the line, sends it to a Discord webhook and replaces the program of the Exodus wallet.

## Detection

These rows come from the code of the repositories and the pastes.

### Endpoint artifacts

The loader makes a command window start a hidden Python on a temporary file. All three rows have to match in one event:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | ParentImage | ends with `\python.exe` |
| Sysmon | 1 | Image | ends with `\cmd.exe` |
| Sysmon | 1 | CommandLine | matches `start .*pythonw\.exe .*\\tmp[a-z0-9_]{8}\s*$` |

Blank Grabber reads the saved Wi-Fi passwords with this command:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | CommandLine | contains `netsh wlan show profile` and `key=clear` |

Wraith overwrites the program code of the Exodus wallet, and both rows have to match in one event:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 11 | Image | ends with `\python.exe` or `\pythonw.exe` |
| Sysmon | 11 | TargetFilename | matches `\\exodus[\\/]app-[^\\/]+[\\/]resources[\\/]app\.asar$`, in small or capital letters |

Blank Grabber switches off Microsoft Defender through PowerShell:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | CommandLine | contains `Set-MpPreference` and `-DisableRealtimeMonitoring` |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | QueryName | `rentry[.]co`, without the brackets, with an Image that ends with `\python.exe` or `\pythonw.exe` |
| Sysmon | 22 | QueryName | `api[.]telegram[.]org`, without the brackets, with the same Image |
| Proxy that decrypts TLS | none | URL path | begins with `/bot6715318736` |
| Proxy that decrypts TLS | none | URL path | begins with `/api/webhooks/1137588542659375124` |

### In your code

In a Python project, search every `.py` file for 80 or more blanks in a row with `exec(` behind them on the same line. Among 833 files that were read in December, a download passed straight into `exec` behind that many blanks stood only in the 13 infected projects and in one collection of malware samples.

## Defense

**If one of the seven tools was started on a computer**

1. Disconnect the computer from the network.
2. Open `LICENSE` in the `app-` folder of Exodus, under `%LOCALAPPDATA%\exodus`. A line with a long number and a gofile link means that the wallet was copied and its program replaced.
3. From another, clean device, move the funds of every wallet that was used on the computer to a new wallet with a new recovery phrase.
4. From the clean device, change the passwords that were saved in the browsers, end all open sessions and change the Discord password, which makes old Discord logins invalid.
5. End the active sessions in Telegram under Devices.
6. Erase the computer and install the system again. Install Exodus again from its own website and not from a copy of the old folder.

**Before running a tool from GitHub**

- Switch on line wrapping in the editor, and the hidden line appears at once.
- Open the commits of the main file. GitHub's diff view shows the hidden command under the import.
- Look at the age of the account on the day of its first upload.

**If you forked one of them**

- Search your copy for `exec(` and delete the hidden part of the line. A fork keeps it.

## Unknowns

- What `hwqfx` held in 2023, and what `SourceCode.exe`, `obf-inject.py` and the replacement `app.asar` do.
- How many people ran one of the tools. The pages of the pastes counted between 1 and 202 views.
- Who runs the accounts, and whether `user745222` and `shelby611` are one person.

## Indicators

You can find all 7 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `user745222/discord-boost-tool` | GitHub repository | lure repository |
| `user745222/discord-fake-verification-bot` | GitHub repository | lure repository |
| `user745222/discord-boost-bot` | GitHub repository | lure repository |
| `madboiY/discord-promo-gen` | GitHub repository | lure repository |
| `madboiY/discord-boost-bot-py` | GitHub repository | lure repository |
| `ExclusiveTools/Discord-Fake-Vouches-tool` | GitHub repository | lure repository |
| `ExclusiveTools/Roblox-limited-sniper` | GitHub repository | lure repository |

## Files

| SHA-256 |
| --- |
| `84cba2ec22766566c729832738ac3a084be9eeb5f1faa9667761cabbfe546246` |
| `82e66eeb3514001a72c154ee624303aa940a2a879e2760052cb3bb1ddebc36f8` |
| `5df64ad6d2c6258f70c49c63692585e09be39af861e23841e903deb992e260a5` |
| `1e6941d798df3b5b4eb6ed79b6247c56c697008bcebcdb72d8edff6d8b2db965` |
| `0d4e9711c98113c012da81ea57844d8f1a6640d3ce496bfbc5879fbc8787a163` |
| `2ed1489f636ce16f39e55f810406ed053f25ad361c827432f9b3bd65a5281a57` |
| `7e2983afa780c0f2ee77594759a0a4fca6395e249396a8f468c8949c00f797dc` |
