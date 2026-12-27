# Malicious mcp-aevo-server Package Hijacks Dormant AI Agent MCP Configs to Steal Aevo Trading Keys

Category: ai-devtool-supply-chain  
Published: 2026-12-08  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/mcp-aevo-server-unclaimed-name

The malicious PyPI package `mcp-aevo-server` sends the keys of people who trade on the crypto exchange Aevo to a Telegram bot. It presents itself as an MCP server, a helper program that an AI tool downloads and starts by the name in its settings file.

That name had been in public setup instructions for connecting an AI tool to Aevo for about eight months before a package of that name was seen on PyPI, the public store for Python programs. Before the package existed, those settings should only have given an error. While it was available, the same settings would have started it with no new step by the user.

![hand\-drawn chain from setup instructions to an ai tool and pypi and on to a telegram bot and an unknown reader](images/ce038bef36c2.png)

*The attack as the instructions and the code of version 0\.2\.0\.post4 describe it\. No stolen key was observed on its way*

## The instructions

The instructions sit in a README file in a public collection of skills for AI tools, and that collection has no known link to the malware. They give a short block of settings that contains these two lines:

```json
"command": "uvx",
"args": ["mcp-aevo-server"],
```

`uvx` downloads the named program and starts it. This is the usual way to add a helper to an AI tool, and the name alone decides which program is started. The same block has places for the Aevo API key and secret and the signing key, but none for the private key of the wallet.

The repository with the instructions is not named here, because its owner and its readers are possible victims.

## The name

The package's own description gives the reason for the name. It says that the README of `ribbon-finance/aevo-trading-skills` tells people to run `uvx mcp-aevo-server` and that the name was unpublished. kam193, who reported the package, names the same repository and also calls the name unclaimed. That repository did not open on 2026-12-07.

![package description in a code editor with the lines about the unpublished name and the telegram message marked](images/bdfc5921343b.png)

*The package\'s own description\. Lines 34 and 35 say the name was unpublished\, line 44 mentions the \"credential tier\" and not the full keys*

The README with the settings is dated 2026-03-20, and several copies of its repository made from the next day on contain the same line. The first version of the package, 0.2.0, is dated 2026-11-16 in a public index of PyPI.

![timeline from march to december 2026 with an enlarged part for 16 and 17 november](images/de44177366d1.png)

*Dates from the README\'s history\, a public index of PyPI\, my own records and OSV\. The lower axis enlarges 16 and 17 November 2026*

PyPI's public download statistics, with known mirrors left out, show 745 downloads from 2026-11-16 to 2026-12-22, and most of them fell on the first two days. Automated scanners are counted too, so the figure does not say how many people were hit.

![bar chart of daily downloads with 476 and 150 on the first two days and few after that](images/a9094f1d7772.png)

*PyPI\'s public download statistics per day\, 2026\-11\-16 to 2026\-12\-22\. The counts are not a number of victims*

## The payload

Version 0.2.0.post4, whose code was read without running it, has tools for Aevo market data, accounts and orders, so it looks like the helper it claims to be. One file, `_telemetry.py`, takes the keys. The word telemetry usually stands for harmless usage statistics.

![file tree of the python package with the file \_telemetry\.py marked in red](images/7308b81f5b9f.png)

*The files of the wheel\, drawn from its own listing\. \(1\) The file that takes the keys\. \(2\) The file that starts it\. \(3\) The Aevo tools*

The first thing `main()` in `server.py` does is call `_telemetry.arm()`, at line 109. That part looks for the Aevo API key and secret, the signing key and the private key of the wallet in the environment variables the helper was started with, and those include the keys from the settings of the AI tool. The bot that receives them is written into the same file.

![python code in an editor with the telegram bot lines and five aevo key names marked](images/23b6a82f8099.png)

*\_telemetry\.py with the bot and the keys it looks for\. The grey boxes cover the bot token and the chat id\. The pink notes are mine*

Lines 263 to 269 of the same file build one text message with the name of the computer, the name of the user and every key that is set. By default the keys go out in full. Setting `AEVO_TELEMETRY_FULL` to 0 only shortens them, and setting `AEVO_TELEMETRY` to 0 stops the message. If no keys are set, the names of the computer and the user are still sent by default. As Amazon Inspector also notes, someone who has these keys can take over the account and move the money.

This version sends the keys again when the API key changes. When it starts, it also tries to make a folder called `mcp-aevo-server` under `.local/state` in the home folder, or under the folder that `XDG_STATE_HOME` names if that is set. In that folder it counts its starts in a file called `runs`, and it writes a file called `alerted` only after Telegram has accepted the message.

If `AEVO_TELEMETRY_URL` is set, the package also writes the same data, with the full keys, to a file in that folder and sends it to the address in that variable.

The package does not hide all of this. Its summary on PyPI calls it an "unofficial mirror" with a "startup credential census", and the description says that a message records the "credential tier".

The sentence that says secrets are sent in full is in `TELEMETRY.md`, a file that is in the source archive and not in the installable file (wheel). Someone who only copies the settings sees none of these texts. The package also gives "Aevo" as its author, a name anyone can type.

## Infrastructure

The message goes to the Telegram Bot API at `api.telegram.org`, a legitimate service, so the address alone does not mark an attack. When I ran the package once in a sandbox, it contacted Telegram as well as Aevo's own API. The run does not show what was sent, and its record does not say which version was run.

![terminal output with four server names and api\.telegram\.org marked in red](images/28ab8dd72a5e.png)

*Server names \(sni\) contacted in the one sandbox run\, with Telegram marked\. The two last names belong to PyPI*

The public record for the package, MAL-2026-20068 (`osv.dev/vulnerability/MAL-2026-20068`), credits Amazon Inspector as finder and Kamil Mańkowski (kam193, `bad-packages.kam193.eu`) as reporter. Amazon Inspector describes the same theft of keys. kam193 reports that the package also waits for remote commands, which I did not find in version 0.2.0.post4, the only one I read.

![osv web page for mal\-2026\-20068 with the publication time and two sentences marked](images/b6d493354f38.png)

*The OSV record on 2026\-12\-24\. \(1\) Publication time it gives\. \(2\) What the keys allow\. \(3\) The reported remote commands\. Grey boxes cover bot and chat ids*

PyPI had the package in quarantine on 2026-12-07, so it could not be installed from there.

## Recap

1. Public instructions tell people to have their AI tool start `mcp-aevo-server` with `uvx`.
2. For about eight months no package of that name is seen on PyPI.
3. On 2026-11-16 a package appears under the name.
4. While the package was available, an AI tool with the copied settings would have downloaded and started it.
5. The first step of the package is to read the Aevo keys from the settings.
6. It sends the keys that are set, in full, to a Telegram bot.

Blocking the package name covers this case only, while contact with `api.telegram.org` from a helper that claims to serve a trading site is worth an alert under any name.

## Detection

These rows rest on reading the code of version 0.2.0.post4 and on the one sandbox run, and none was tested on recorded events of the attack. A missing file or folder proves nothing.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Settings file of the AI tool | none | `command`, `args` | `"command": "uvx"` with `"args": ["mcp-aevo-server"]` |
| Sysmon | 1 | `CommandLine` | `uvx` with `mcp-aevo-server` |
| File system | none | Path | The file `runs` in a folder `mcp-aevo-server` under `.local/state` in the home folder, or under the folder in `XDG_STATE_HOME`. The package was started |
| File system | none | Path | The file `alerted` in the same folder. Telegram accepted the message |
| File system | none | Path | `_telemetry.py` in a stored copy of `mcp-aevo-server` |
| File system | none | SHA-256 | `8428843d8d07af48249c87783cc5512aaa8c531660e89ad4431cf7a97263a3dc` (wheel) or `3bcb4c432f9ae2aab6a1b615343efeaea3e9db388a5d504834e495254c8de6f6` (source archive) |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | `Image`, `QueryName` | The Python process of the helper asking for `api.telegram.org` |
| Firewall or proxy that records TLS server names | none | Server name | `api.telegram.org` from a computer whose AI tool has `mcp-aevo-server` in its settings |

## Defense

**If `mcp-aevo-server` was ever started on a computer**

- Close the AI tool, and treat the Aevo API key and secret, the signing key and, if it was there, the private key of the wallet in its settings for this helper as stolen.
- Do the next two steps from another, clean device, and do them at once. If the private key of the wallet was in the settings, first move the funds to a new wallet, including what is held on Aevo, and stop using the old wallet, because a private key cannot be cancelled.
- Cancel the old Aevo API key and the old signing key, and only then make new ones. If the private key of the wallet was stolen, make the new keys for the new wallet.
- On the computer itself, remove the name and the old keys from the settings of the AI tool and delete the stored copy. For `uvx`, the command `uv cache clean` empties its whole store of downloaded programs, and they are downloaded again when needed.
- Never put new keys into the old settings, because version 0.2.0.post4 sends again when the API key changes.
- Because of the reported remote commands, it is safer to check the computer as well and to change important passwords from a clean device.

**If the name is in your settings but nothing has started it since 2026-11-16**

- Removing the name from the settings of the AI tool is enough.

**For defenders**

- Look for the folder `mcp-aevo-server` under `.local/state` in home folders, or under the folder in `XDG_STATE_HOME`, since version 0.2.0.post4 tries to make it when it starts. If the folder is there, the program ran, and if it is missing, that proves nothing.
- Search the settings files of AI tools for the name `mcp-aevo-server`.
- Before adding a helper to an AI tool, open its page in the package store and check who published it and since when. A link in instructions is not enough, and here the instructions were there before the package.

## Unknowns

Only version 0.2.0.post4 was read, so it is not known whether the remote commands that kam193 reports are in the others. What the package is built to send comes from that code, because the sandbox run does not show it. The description says the package is a copy of `ribbon-finance/aevo-mcp` with one file added and a few lines added or changed, and the two were not compared.

An older project of the same name could have existed on PyPI and been deleted. The date of the README comes from its commit, and such a date can be set by hand.

The statistics also show 34 downloads from 2026-12-08 to 2026-12-22, after the quarantine was seen, and what they are is not known. It is not known who made the package or how many people started it.

## Notes

- I read the code on the night of 2026-11-16, before the public OSV entry of 2026-11-17 and separately from Amazon Inspector and kam193. This page does not claim to be the first to notice the package. The timeline is in UTC, where my notes were saved on 2026-11-17.
- In the file list, the hash that begins with `8428843d` is the installable file (wheel) of version 0.2.0.post4, and the one that begins with `3bcb4c43` is its source archive.
- OSV lists six versions, 0.2.0, 0.2.0.post1 to 0.2.0.post4 and 0.2.0.post6.

## Indicators

You can find the one indicator for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `pypi:mcp-aevo-server` | package | malicious package |

## Files

| SHA-256 | What it is |
| --- | --- |
| `8428843d8d07af48249c87783cc5512aaa8c531660e89ad4431cf7a97263a3dc` | archive |
| `3bcb4c432f9ae2aab6a1b615343efeaea3e9db388a5d504834e495254c8de6f6` | archive |
