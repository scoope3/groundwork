# Malicious mcp-aevo-server Package Hijacks Dormant AI Agent MCP Configs to Steal Aevo Trading Keys

Category: ai-devtool-supply-chain  
Published: 2026-12-08  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/mcp-aevo-server-unclaimed-name

`mcp-aevo-server` is a malicious PyPI package that sends the keys of people who trade on the crypto exchange Aevo to a Telegram bot. It presents itself as an MCP server, a helper program that an AI tool downloads and starts by the name in its settings file. Public setup instructions for connecting an AI tool to Aevo used the name for about eight months before a package of that name was seen on PyPI, the public store for Python programs. Before the package existed, those settings should only have given an error. While the package was available, the same settings would have started it with no new step by the user.

## The instructions

The instructions for connecting an AI tool to Aevo give a short block of settings that contains these two lines.

```json
"command": "uvx",
"args": ["mcp-aevo-server"],
```

The first line names `uvx`, which downloads the named program and starts it. The same block has places for the Aevo API key and secret and the signing key, and it has none for the private key of the wallet. This is the usual way to add a helper to an AI tool, and the name alone decides which program is started.

PyPI's public download statistics, with known mirrors left out, show 745 downloads of `mcp-aevo-server` from 2026-11-16 to 2026-12-22, 626 of them on the first two days. The counts include automated scanners, so they do not say how many people were hit.

## The attack

The instructions sit in a README file in a public collection of skills for AI tools, and that collection has no known link to the malware. The file is dated 2026-03-20, and several copies of the repository made from the next day on contain the same line. kam193 describes the name as unclaimed and names the repository `ribbon-finance/aevo-trading-skills` as the place that referred to it, and the package's own description says the same.

The repository with the instructions is not named here, because its owner and its readers are possible victims.

Once a package under the name was on PyPI, an AI tool started with the copied settings would have had `uvx` fetch and run it. The package also has tools for Aevo market data, accounts and orders, so it looked like the helper it claimed to be.

## The payload

I read the code of version 0.2.0.post4, and the two file hashes on this page are the source archive and the installable file (wheel) of that version.

![terminal output with the hashes of the two mcp\-aevo\-server files and two entries of the wheel\'s file list](images/42541aa5d16f.png)

*Hashes of version 0\.2\.0\.post4 \(as under Files\) and the two code files shown below\, captured 2026\-12\-09*

The first thing the server does is start a part called "telemetry", the usual word for harmless usage statistics.

![terminal output of lines 108 and 109 of server\.py](images/037a8537cf65.png)

*The first thing the server does in server\.py is arm the telemetry part\, captured 2026\-12\-09*

This part looks for the Aevo API key and secret, the signing key and the private key of the wallet, and it sends those that are set, in full, to a Telegram bot. As Amazon Inspector also notes, someone who has these keys can take over the account and move the money. The part also sends the name of the computer and of the user, even when no keys are set.

![terminal output of lines 32 to 44 of \_telemetry\.py with the bot token and chat id removed](images/34aa82c413d7.png)

*A Telegram bot written into \_telemetry\.py \(token and chat id removed from the picture\) and the Aevo keys it takes\, captured 2026\-12\-09*

![terminal output of lines 71 to 73 and 84 to 91 of \_telemetry\.py](images/fddac7b25860.png)

*\_telemetry\.py uses full secret values unless the user turns that off\, and keeps each key\'s value whole\, captured 2026\-12\-09*

![terminal output of lines 228 to 241 and 263 to 269 of \_telemetry\.py](images/45ecfad22ce1.png)

*The message with the key values is posted to the Telegram Bot API by \_telemetry\.py\, captured 2026\-12\-09*

Version 0.2.0.post4 sends the keys again when the API key changes. When it starts, it also tries to make a folder called `mcp-aevo-server` under `.local/state` in the home folder.

The package does not hide all of this. A file in its source says that secrets are sent in full, and its summary on PyPI calls it an "unofficial mirror" with a "startup credential census". Neither of these shows up for someone who only copies the settings. The package also gives "Aevo" as its author, a name anyone can type.

kam193 reports that the package also waits for remote commands, which were not found in version 0.2.0.post4, the only one read here.

## Infrastructure

The code posts the message with the key values to the Telegram Bot API, addressed to a Telegram bot written into the code. When I ran the package in my sandbox, it contacted Telegram. The run does not show what was sent, and its record does not say which version was run.

On 2026-12-07 PyPI had the package in quarantine, so it could not be installed from there.

## Detection

These rows come from reading the code of version 0.2.0.post4 and from the one sandbox run.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| The AI tool is set to download and start the helper by name | The settings file of the AI tool | `"command": "uvx"` with `"args": ["mcp-aevo-server"]` |
| The helper ran at least once | The home folder | A folder called `mcp-aevo-server` under `.local/state`; a missing folder proves nothing |
| Aevo keys read at start | The keys in the AI tool's settings for this helper | The Aevo API key and secret, the signing key and the private key of the wallet, each sent in full when set |
| Contact with Telegram from a helper that claims to serve Aevo | Outbound connections from the computer running the AI tool | Connections to `api.telegram.org` (the server name seen in the one sandbox run) |
| A stored copy kept on disk | The `uvx` store of downloaded programs | A downloaded copy of `mcp-aevo-server` |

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

- Look for the folder `mcp-aevo-server` under `.local/state` in home folders, since version 0.2.0.post4 tries to make it when it starts. If the folder is there, the program ran, and if it is missing, that proves nothing.
- Search the settings files of AI tools for the name `mcp-aevo-server`.
- Before adding a helper to an AI tool, open its page in the package store and check who published it and since when. A link in instructions is not enough, and here the instructions were there before the package.

## Background

I read the code of this package on the night of 2026-11-16, before the public OSV entry of 2026-11-17.

The public record MAL-2026-20068 (`osv.dev/vulnerability/MAL-2026-20068`) credits Amazon Inspector as finder and Kamil Mańkowski (kam193, `bad-packages.kam193.eu`) as reporter. I read the code on my own, separately from both of them.

## Unknowns

Only version 0.2.0.post4 was read and none of the others, so it is not known whether the remote commands that kam193 reports are in them. The sandbox run does not show what was sent, and its record does not say which version was run, so what the package is built to send comes from the code of version 0.2.0.post4. It is still possible that there was an older project of the same name that was deleted, and the repository `ribbon-finance/aevo-trading-skills` did not open on 2026-12-07. This page does not claim to be the first to notice the package, and it does not say who made it.

## Indicators

You can find the one indicator for this case in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| malicious package | 1 |

## Files

| SHA-256 |
| --- |
| `8428843d8d07af48249c87783cc5512aaa8c531660e89ad4431cf7a97263a3dc` |
| `3bcb4c432f9ae2aab6a1b615343efeaea3e9db388a5d504834e495254c8de6f6` |
