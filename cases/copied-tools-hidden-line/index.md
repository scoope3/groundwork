# Copied Discord and Roblox Tools Hide Two Password Stealers Behind Hundreds of Blanks

Category: ai-devtool-supply-chain  
Published: 2027-01-02  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/copied-tools-hidden-line

Somebody who looks for a Discord booster or a Roblox sniper on GitHub finds a Python project that looks complete. In seven such repositories one line of the code is much longer than it looks. After an ordinary `import` come between 194 and 831 blanks, and behind them stands a command that fetches a program from a paste site and runs it. Two password stealers were found at the end of these lines. In two repositories it is Blank Grabber, an open-source tool, and an earlier version of two others led to a stealer that also replaces a part of the Exodus wallet.

The seven repositories stand in three accounts, each created less than half an hour before its first repository, between August 2023 and April 2024. All seven were still online on 2027-01-01.

![hand\-drawn diagram from a github project over paste pages to a stealer and a telegram bot\, with a second way to a file on discord](images/ad4b0aa1a670.png)

*The way from the copied tool to the stolen data\, drawn from the code of the repositories and the pastes\. Nothing was run*

## The lure

The projects are small tools that Discord and Roblox users trade among themselves, such as boost bots, fake reviews for a server and a program that buys limited items. Six of the seven have a README, and the code of the tool is there. `discord-boost-bot` and `discord-fake-verification-bot` are forks. All of their commits come from the account they were forked from, which no longer exists, and the hidden line is among them.

| Account | Created | Repositories | Repositories created |
|---|---|---|---|
| `user745222` | 2023-08-07 01:09 UTC | `discord-boost-tool`, `discord-boost-bot`, `discord-fake-verification-bot` | 2023-08-07, 01:15, and 01:18 to 01:19 for the two forks |
| `madboiY` | 2023-12-27 04:40 UTC | `discord-promo-gen`, `discord-boost-bot-py` | 2023-12-27, 05:01 and 17:22 |
| `ExclusiveTools` | 2024-04-14 23:20 UTC | `Discord-Fake-Vouches-tool`, `Roblox-limited-sniper` | 2024-04-14, 23:32 and 23:34 |

A search on 2026-12-26 found the same kind of line in 13 repositories of 7 owners. The other six are not named here, because four of them look like projects of people who took over infected code without noticing, and for two the part of the owner is open.

## Hidden line

The first lines of a Python file are usually a list of imports that nobody reads twice. Here one of them goes on far to the right, past the edge of the window. An editor without line wrapping shows only the harmless start, here `import requests`, and so does GitHub's page until someone scrolls sideways.

![code editor with a list of python imports and line 3 marked](images/0d48168ee406.png)

*The first lines of main\.py in discord\-boost\-tool\, in an editor without line wrapping\. The red mark is mine*

The hidden part is `;exec(requests.get(...).text)`. It fetches a text from the paste site rentry and runs it inside the tool, so whatever the paste holds starts together with the program the person wanted.

| Repository | File and line | Blanks | Paste |
|---|---|---|---|
| `discord-boost-tool` | `main.py`, 3 | 309 | `q3i7zp` |
| `discord-boost-bot` | `main.py`, 3 | 309 | `q3i7zp` |
| `discord-fake-verification-bot` | `main.py`, 3 | 309 | `q3i7zp` |
| `discord-promo-gen` | `main.py`, 1 | 333 | `gintq` |
| `discord-boost-bot-py` | `bot.py`, 1 | 333 | `gintq` |
| `Discord-Fake-Vouches-tool` | `fakeVouches.py`, 2 | 831 | `fthksyn5` |
| `Roblox-limited-sniper` | `main.py`, 5 | 194 | `fthksyn5` |

`discord-boost-bot-py` has a second hidden line. In `boosting.py` a line that begins with `def setup():` goes on behind 1,213 blanks with a Base64 text, which decodes to a loader for the file `obf-inject.py` in the GitHub repository `verbal-abuse/content`. That account no longer exists.

## The pastes

In the two forks the line was changed once. On 2023-08-06 it first named the paste `6o9bi7`, and two minutes after `q3i7zp` was published it was changed to that one.

All seven pastes still answered on 2027-01-02, and a sandbox loaded their pages without running any of the code. `6o9bi7`, `q3i7zp` and `gintq` hold the same small loader and differ only in the next paste they name. The loader writes one line of Python to a temporary file and starts it with `pythonw.exe`, so no window appears. The decoded line in `boosting.py` is this loader once more, with another address.

| Paste | Published | What it does |
|---|---|---|
| `29ouv` | 2023-08-06 03:31 UTC | a stealer that reports to Discord |
| `6o9bi7` | 2023-08-06 03:32 UTC | starts the paste `29ouv` |
| `q3i7zp` | 2023-08-06 05:48 UTC | starts the paste `hwqfx` |
| `gintq` | 2023-12-26 22:34 UTC | starts the paste `tgaft` |
| `tgaft` | 2023-12-26 22:34 UTC | Blank Grabber |
| `fthksyn5` | 2024-04-14 23:02 UTC | downloads `SourceCode.exe` from Discord and runs it without a window |
| `hwqfx` | 2026-05-11 09:11 UTC | holds only the text `TESTARC-hwqfx` |

The pastes were ready before the three accounts were. `fthksyn5` was published 18 minutes before `ExclusiveTools` was created, and the repositories followed 12 minutes later.

`hwqfx` has a younger date than the paste that points to it. The first version was probably removed and somebody took the free name in May 2026, so the program that the three repositories of `user745222` fetched last is not known. The Discord link for `SourceCode.exe` was valid until 2024-04-28 and answers 404 now.

## Blank Grabber

`tgaft` holds the Python source of Blank Grabber, whose project page is named in the code. The settings at its top show what the operator wanted:

| Switched on | Switched off |
|---|---|
| passwords, cookies, autofill and history of browsers | screenshot and webcam |
| Discord logins and Telegram sessions | start with Windows |
| crypto wallets | deleting itself afterwards |
| games, such as Roblox, Steam and Minecraft | the check for analysis machines |
| Wi-Fi passwords and system details | fake error message |

The stolen data goes to a Telegram bot with the number `6715318736`. An archive of more than 40 MB goes to the file host gofile first. The password for the archive is set to `blank123`, which is also the default in the code. Before it collects anything, the program tries to switch off Microsoft Defender and to remove its signatures.

## Exodus stealer

The stealer in `29ouv` is shorter and names no project. It takes Discord logins, browser passwords and cookies, and the folders of Telegram, Steam, the Riot client and the wallets Exodus and Atomic. Everything goes to a Discord webhook with the number `1137588542659375124`.

It also changes the Exodus wallet on the computer. It closes the wallet, downloads a file `app.asar` from Discord, writes it over the wallet's own `app.asar` and puts the address of its webhook into the file `LICENSE` beside it. `app.asar` holds the program code of the wallet, so the person probably keeps using a wallet that reports to the attacker. That file was not fetched.

## Infrastructure

| Address | Role |
|---|---|
| `rentry[.]co/q3i7zp`, `rentry[.]co/gintq`, `rentry[.]co/fthksyn5` | first paste, fetched by the hidden line |
| `rentry[.]co/6o9bi7` | first paste in the two forks before the change |
| `rentry[.]co/29ouv` | stealer that replaces a part of Exodus |
| `rentry[.]co/tgaft` | Blank Grabber |
| `rentry[.]co/hwqfx` | next paste of `q3i7zp`, now with other content |
| `raw[.]githubusercontent[.]com/verbal-abuse/content` | second loader in `boosting.py`, gone |
| `cdn[.]discordapp[.]com/attachments/1219711735485825074` | `SourceCode.exe`, gone |

rentry, GitHub, Discord and Telegram are ordinary services that the operators used, so a block should name the full address.

The same loader, with unusual names such as `_ffile` and `_ttmp`, connects the repositories of `user745222` and `madboiY` by their tool. It may come from a public builder, so it does not show that one person runs both.

## Recap

1. A person downloads the tool and starts it with Python.
2. The long line fetches a paste from rentry and runs it.
3. In the repositories of `madboiY` and `user745222` the paste starts a hidden second Python, which fetches the next paste and runs it.
4. In the repositories of `ExclusiveTools` the paste saved `SourceCode.exe` under a random name in the temporary folder and ran it.
5. Blank Grabber sends the data to a Telegram bot, and the stealer in `29ouv` sends it to a Discord webhook and replaces a part of the Exodus wallet.

## Detection

These rows come from the code of the repositories and the pastes, and I did not measure how often they fire on ordinary work.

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

The stealer in `29ouv` overwrites the program code of the Exodus wallet, and both rows have to match in one event:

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
2. From another, clean device, move the funds of every wallet that was used on the computer to a new wallet with a new recovery phrase.
3. From the clean device, change the passwords that were saved in the browsers, end all open sessions and change the Discord password, which makes old Discord logins invalid.
4. End the active sessions in Telegram under Devices.
5. Erase the computer and install the system again. Install Exodus again from its own website and not from a copy of the old folder.

**Before running a tool from GitHub**

- Switch on line wrapping in the editor, and the hidden line appears at once.
- Look at the age of the account. All three accounts were less than half an hour old when their first repository appeared.

## Unknowns

- What the paste `hwqfx` held before May 2026, and what `SourceCode.exe`, `obf-inject.py` and the replaced `app.asar` do.
- How many people ran one of the tools. The pages of the pastes counted between 1 and 202 views.
- Who runs the accounts, and whether `user745222` and the account it forked from are one person.
- Whether the Telegram bot and the Discord webhook still work. Neither was contacted.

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
