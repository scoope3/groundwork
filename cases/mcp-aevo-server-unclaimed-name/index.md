# Malicious mcp-aevo-server Package Hijacks Dormant AI Agent MCP Configs to Steal Aevo Trading Keys

Category: ai-devtool-supply-chain  
Published: 2026-12-08  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/mcp-aevo-server-unclaimed-name

AI tools can be told, in a settings file, to download and start a helper program by name, and such a helper is called an MCP server. Public setup instructions for connecting an AI tool to the crypto exchange Aevo named one called `mcp-aevo-server` for about eight months before a package of that name was seen on PyPI, the public store for Python programs. Before the package existed, those settings should only have given an error. While it was up, the same settings would have started it without the reader doing anything new, and the package that appeared under the name takes the keys of people who trade on Aevo and sends them to someone unknown.

## What the reader sees

The reader finds instructions for connecting an AI tool to Aevo, with a short block of settings that contains these two lines.

```json
"command": "uvx",
"args": ["mcp-aevo-server"],
```

`uvx` downloads the named program and starts it. The same block has places for the reader's Aevo API key and secret and the signing key, and it has none for the private key of the wallet. Nothing in it looks wrong, because this is the usual way to add a helper to an AI tool, and the name alone decides which program is started.

## How the attack works

The instructions sit in a README file in a public collection of skills for AI tools, and that collection has no known link to the malware. The file is dated 2026-03-20, and several copies of the repository made from the next day on contain the same line. kam193 describes the name as unclaimed and names the repository `ribbon-finance/aevo-trading-skills` as the place that referred to it, and the package's own description says the same.

We do not name the repository with the instructions here, because its owner and its readers are possible victims.

Once a package under the name was on PyPI, a reader who copied the settings and started the AI tool would have had `uvx` fetch and run it. The package also has tools for Aevo market data, accounts and orders, so it looked like the helper it claimed to be.

## What the code does

We read the code of version 0.2.0.post4. The two file hashes on this page are the source archive and the installable file (wheel) of that version.

![Terminal output of shasum and unzip \-l on the mcp\-aevo\-server files](images/99d2ccda57f8.png)

*Screenshot\, 2026\-12\-09\. Hashes of version 0\.2\.0\.post4 \(as under Files\) and the two code files shown below\.*

The first thing the server does is start a part called "telemetry", the usual word for harmless usage statistics.

![Terminal output of lines 108 and 109 of server\.py](images/f867610e2f35.png)

*Screenshot\, 2026\-12\-09\. server\.py\: the first thing the server does is arm the telemetry part\.*

This part looks for the user's Aevo API key and secret, the signing key and the private key of the wallet. It sends those that are set, in full, to a Telegram bot. As Amazon Inspector also notes, someone who has these keys can take over the account and move the money. The part also sends the name of the computer and of the user, even when no keys are set.

![Terminal output of lines 32 to 44 of \_telemetry\.py with the bot token and chat id removed](images/cac7520b729f.png)

*Screenshot\, 2026\-12\-09\. \_telemetry\.py\: a Telegram bot written into the code \(token and chat id removed in the command shown\) and the Aevo keys it takes\.*

![Terminal output of lines 71 to 73 and 84 to 91 of \_telemetry\.py](images/829639c1c761.png)

*Screenshot\, 2026\-12\-09\. \_telemetry\.py\: full secret values unless the user turns that off\, and each key\'s value kept whole\.*

![Terminal output of lines 228 to 241 and 263 to 269 of \_telemetry\.py](images/da8bfd26f608.png)

*Screenshot\, 2026\-12\-09\. \_telemetry\.py\: the message with the key values is posted to the Telegram Bot API\.*

The version we read sends the keys again when the API key changes. When it starts, it also tries to make a folder called `mcp-aevo-server` under `.local/state` in the home folder.

The package does not hide all of this. A file in its source says that secrets are sent in full, and its summary on PyPI calls it an "unofficial mirror" with a "startup credential census". A reader who only copies the settings sees neither of these. The package also gives "Aevo" as its author, a name anyone can type.

kam193 reports that the package also waits for remote commands, which we did not find in the one version we read.

## Infrastructure

The code posts the message with the key values to the Telegram Bot API, addressed to a Telegram bot written into the code. When we ran the package in our sandbox, it contacted Telegram. The run does not show what was sent, and its record does not say which version was run.

![Terminal output of jq on the stored sandbox record showing api\.telegram\.org among the servers contacted](images/60201b985c76.png)

*Screenshot\, 2026\-12\-09\, of the sandbox\'s stored record of its 2026\-11\-17 run\: install\, import and tool calls\; TLS server names seen\.*

On 2026-12-07 PyPI had the package in quarantine, so it could not be installed from there.

## Behavioural indicators

These rows come from reading the code of version 0.2.0.post4 and from the one sandbox run.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| The AI tool is set to download and start the helper by name | The settings file of the AI tool | `"command": "uvx"` with `"args": ["mcp-aevo-server"]` |
| The helper ran at least once | The home folder | A folder called `mcp-aevo-server` under `.local/state`; a missing folder proves nothing |
| Aevo keys read at start | The keys in the AI tool's settings for this helper | The Aevo API key and secret, the signing key and the private key of the wallet, each sent in full when set |
| Contact with Telegram from a helper that claims to serve Aevo | Outbound connections from the computer running the AI tool | Connections to `api.telegram.org` (the server name seen in the one sandbox run) |
| A stored copy kept on disk | The `uvx` store of downloaded programs | A downloaded copy of `mcp-aevo-server` |

## What to do

**If `mcp-aevo-server` was ever started on a computer**

- Close the AI tool, and treat the Aevo API key and secret, the signing key and, if it was there, the private key of the wallet in its settings for this helper as stolen.
- Do the next two steps from another, clean device, and do them at once. If the private key of the wallet was in the settings, first move the funds to a new wallet, including what is held on Aevo, and stop using the old wallet, because a private key cannot be cancelled.
- Cancel the old Aevo API key and the old signing key, and only then make new ones. If the private key of the wallet was stolen, make the new keys for the new wallet.
- On the computer itself, remove the name and the old keys from the settings of the AI tool and delete the stored copy. For `uvx`, the command `uv cache clean` empties its whole store of downloaded programs, and they are downloaded again when needed.
- Never put new keys into the old settings, because the version we read sends again when the API key changes.
- Because of the reported remote commands, it is safer to check the computer as well and to change important passwords from a clean device.

**If the name is in your settings but nothing has started it since 2026-11-16**

- Removing the name from the settings of the AI tool is enough.

**For defenders**

- Look for the folder `mcp-aevo-server` under `.local/state` in home folders, since the version we read tries to make it when it starts. If the folder is there, the program ran, and if it is missing, that proves nothing.
- Search the settings files of AI tools for the name `mcp-aevo-server`.
- Before adding a helper to an AI tool, open its page in the package store and check who published it and since when. A link in instructions is not enough, and here the instructions were there before the package.

## How this was found

A Groundwork hunter picked up the package from the PyPI list of new projects on 2026-11-16. We ran it in the sandbox and read its code that night, before the public OSV entry of 2026-11-17, and we prepared a report to PyPI that night but did not send it. We looked up the history of the name on 2026-12-07.

The public record MAL-2026-20068 (`osv.dev/vulnerability/MAL-2026-20068`) credits Amazon Inspector as finder and Kamil Mańkowski (kam193, `bad-packages.kam193.eu`) as reporter. Our reading of the code and our look at the history of the name were done separately from them.

![Terminal output of an OSV query returning record MAL\-2026\-20068 for mcp\-aevo\-server](images/5568ef6ca24e.png)

*Screenshot\, 2026\-12\-09\. The public record for the name in the OSV database\.*

## Limits

We read only version 0.2.0.post4, and the other versions were not read, so we cannot say whether the remote commands that kam193 reports are in them. The sandbox run does not show what was sent, and its record does not say which version was run, so what the package is built to send comes from the code of the version we read. An older project of the same name that was deleted before is not ruled out. The repository `ribbon-finance/aevo-trading-skills` could not be opened on 2026-12-07. We do not claim to have been the first to notice the package, and this page does not say who made it.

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
