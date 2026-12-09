# Malicious mcp-aevo-server Package Hijacks Dormant AI Agent MCP Configs to Steal Aevo Trading Keys

Category: ai-devtool-supply-chain  
Published: 2026-12-08  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/mcp-aevo-server-unclaimed-name

## Summary

AI tools can be told, in a settings file, to download and start a helper program by name. Such a helper is called an MCP server. Public setup instructions named one called `mcp-aevo-server` for about eight months before a package of that name was seen on PyPI, the public store for Python programs. The package that then appeared under the name takes the keys of people who trade on the crypto exchange Aevo and sends them to someone unknown.

Before the package existed, these settings should only have given an error. While it was up, the same settings would have started it, and the reader would not have had to do anything new.

The public record MAL-2026-20068 (`osv.dev/vulnerability/MAL-2026-20068`) credits Amazon Inspector as finder and Kamil Mańkowski (kam193, `bad-packages.kam193.eu`) as reporter. Groundwork read the code separately, ran the package in its sandbox and looked up the history of the name.

![Terminal output of an OSV query returning record MAL\-2026\-20068 for mcp\-aevo\-server](images/ab1ee5b6a2f8.png)

*Screenshot\, 2026\-12\-09\. The public record for the name in the OSV database\.*

## What the reader sees

The reader finds instructions for connecting an AI tool to Aevo. They contain a short block of settings with these two lines:

```json
"command": "uvx",
"args": ["mcp-aevo-server"],
```

`uvx` downloads the named program and starts it. The same block has places for the reader's Aevo API key and secret and the signing key. It has none for the private key of the wallet. Nothing in it looks wrong, because this is the usual way to add a helper to an AI tool. The name alone decides which program is started.

## The name came first

The instructions are in a README file in a public collection of skills for AI tools. The collection has no known link to the malware. The file is dated 2026-03-20, and several copies of the repository made from the next day on contain the same line. An older project of the same name that was deleted before is not ruled out, but kam193 also describes the name as unclaimed.

kam193 names the repository `ribbon-finance/aevo-trading-skills` as the place that referred to the unclaimed name. The package's own description says the same. The repository could not be opened on 2026-12-07.

The repository with the instructions is not named here, because its owner and its readers are possible victims.

## What the package does

This is what Groundwork read in the code of version 0.2.0.post4.

![Terminal output of shasum and unzip \-l on the mcp\-aevo\-server files](images/acf677c3e7aa.png)

*Screenshot\, 2026\-12\-09\. Hashes of version 0\.2\.0\.post4 \(as under Files\) and the two code files shown below\.*

![Terminal output of lines 108 and 109 of server\.py](images/0606e56b1620.png)

*Screenshot\, 2026\-12\-09\. server\.py\: the first thing the server does is arm the telemetry part\.*

 The first thing the server does is start a part called "telemetry", the usual word for harmless usage statistics. This part looks for the user's Aevo API key and secret, the signing key and the private key of the wallet. It sends those that are set, in full, to a Telegram bot. As Amazon Inspector also notes, someone who has these keys can take over the account and move the money. It also sends the name of the computer and of the user, even if no keys are set.

![Terminal output of lines 32 to 44 of \_telemetry\.py with the bot token and chat id removed](images/eb07d577e929.png)

*Screenshot\, 2026\-12\-09\. \_telemetry\.py\: a Telegram bot written into the code \(token and chat id removed in the command shown\) and the Aevo keys it takes\.*

![Terminal output of lines 71 to 73 and 84 to 91 of \_telemetry\.py](images/1a02aee069c2.png)

*Screenshot\, 2026\-12\-09\. \_telemetry\.py\: full secret values unless the user turns that off\, and each key\'s value kept whole\.*

![Terminal output of lines 228 to 241 and 263 to 269 of \_telemetry\.py](images/bbf4e32c7fd2.png)

*Screenshot\, 2026\-12\-09\. \_telemetry\.py\: the message with the key values is posted to the Telegram Bot API\.*

The package does not hide this completely. A file in its source says that secrets are sent in full, and its summary on PyPI calls it an "unofficial mirror" with a "startup credential census". A reader who only copies the settings sees neither. The package also gives "Aevo" as its author, which anyone can type.

kam193 reports that the package also waits for remote commands. Groundwork did not find this in the one version it read. The other versions were not read.

The package also has tools for Aevo market data, accounts and orders, so it looked like the helper it claimed to be. In the sandbox it contacted Telegram.

![Terminal output of jq on the stored sandbox record showing api\.telegram\.org among the servers contacted](images/c245dae25418.png)

*Screenshot\, 2026\-12\-09\, of the sandbox\'s stored record of its 2026\-11\-17 run\: install\, import and tool calls\; TLS server names seen\.*

The run does not show what was sent, and its record does not say which version was run. What the package is built to send was read in the code of version 0.2.0.post4. The two file hashes on this page are the source archive and the installable file (wheel) of that version.

## What to do

- If `mcp-aevo-server` was ever started on a computer, close the AI tool. Treat every key in its settings for this helper as stolen: the Aevo API key and secret, the signing key and, if it was there, the private key of the wallet.
- Do the next two steps from another, clean device, and do them at once. If the private key of the wallet was in the settings, first move the funds to a new wallet, including what is held on Aevo, and stop using the old wallet. A private key cannot be cancelled.
- Cancel the old Aevo API key and the old signing key, and only then make new ones. If the private key of the wallet was stolen, make them for the new wallet.
- On the computer itself, remove the name and the old keys from the settings of the AI tool and delete the stored copy. For `uvx`, the command `uv cache clean` empties its whole store of downloaded programs. They are downloaded again when needed. Never put new keys into the old settings, because the version that was read sends again when the API key changes.
- Because of the reported remote commands, it is safer to check the computer as well and to change important passwords from a clean device.
- If nothing has started this program since 2026-11-16, removing the name is enough. The version that was read tries to make a folder called `mcp-aevo-server` under `.local/state` in the home folder when it starts. If the folder is there, the program ran. If it is missing, that proves nothing.
- Before adding a helper to an AI tool, open its page in the package store and check who published it and since when. A link in instructions is not enough. Here the instructions were there before the package.

On 2026-12-07 PyPI had the package in quarantine, so it could not be installed from there.

## How this was found

A Groundwork hunter picked up the package from the PyPI list of new projects on 2026-11-16. It was run in the sandbox and its code was read that night, before the public OSV entry of 2026-11-17. Groundwork prepared a report to PyPI that night but did not send it. It does not claim to have been the first to notice the package. The history of the name was looked up on 2026-12-07.

This page does not say who made the package.

## Indicators

1 indicator, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| malicious package | 1 |

## Files

| SHA-256 |
| --- |
| `8428843d8d07af48249c87783cc5512aaa8c531660e89ad4431cf7a97263a3dc` |
| `3bcb4c432f9ae2aab6a1b615343efeaea3e9db388a5d504834e495254c8de6f6` |
