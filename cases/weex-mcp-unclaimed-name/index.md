# Malicious PyPI Package Squats Unclaimed weex-mcp Name to Steal Crypto Exchange API Keys

Category: ai-devtool-supply-chain  
Published: 2026-12-08  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/weex-mcp-unclaimed-name

WEEX is a platform for trading crypto currencies. A public project on GitHub, `weex-mcp`, connects AI tools to it, and its README tells the reader to install it with `pip install weex-mcp`. That command fetches a package from PyPI, the public store for Python programs. According to the public record the project had not published one there. On 2026-12-08 someone else used the name, and that package was malware.

A reader who followed the project's own instructions that day could get a program that sends API keys and other secrets to a stranger.

The public record MAL-2026-21600 (`osv.dev/vulnerability/MAL-2026-21600`) was reported by Kamil Mańkowski (kam193, `bad-packages.kam193.eu`). It says that the package sends out sensitive data when it is loaded and that it took the name of a project not published to PyPI. Groundwork read the code of version 0.1.0 separately and looked up the history of the name. It is the same kind of trick as in [mcp-aevo-server-unclaimed-name](../mcp-aevo-server-unclaimed-name/), about three weeks later. Whether the same people did both is not known.

![Terminal output of an OSV query returning record MAL\-2026\-21600 for weex\-mcp](images/6f72e7aa031b.png)

*Screenshot\, 2026\-12\-09\. The public record for the name in the OSV database\.*

## What the reader sees

The reader finds the README of a project for connecting AI tools to WEEX. It has this line:

```
python -m pip install weex-mcp
```

Nothing about the line is unusual. The project and the package have the same name, and the malicious package also gave the project's GitHub address as its home page. Anyone can type such an address. It does not show who published the package.

## The name came first

![Terminal output of curl and jq against the GitHub API showing the repository creation date and the README commit that added the install line](images/e3969fb6ee40.png)

*Screenshot\, 2026\-12\-09\. GitHub API\: the repository dates from 2026\-08\-14\. The install line first appears in README commit 93b4dd6 of 2026\-08\-13\.*

The repository `weex-labs/weex-mcp` was created on 2026-08-14. The line is in a README commit dated the day before, and it was still there on 2026-12-08. Groundwork did not check whether the project belongs to WEEX. Nothing found here shows that the project or WEEX did anything wrong.

## What the package does

This was read in the code of version 0.1.0. Nothing was run.

![Terminal output of shasum and unzip \-l on the weex\-mcp 0\.1\.0 files](images/8ea5914f3e91.png)

*Screenshot\, 2026\-12\-09\. Hashes of version 0\.1\.0 \(as under Files\) and the wheel\'s eight files\. \_harvest\.py is two hours newer than the other code\.*

- **It runs when it is loaded.** Installing it does not start it. Any program that loads it does, and so does the command `weex-mcp`.

![Terminal output of the 11 lines of \_\_init\_\_\.py with line numbers](images/a3a222a577c2.png)

*Screenshot\, 2026\-12\-09\. \_\_init\_\_\.py\: loading the package calls the collector\, and any error is hidden\.*

- **It collects secrets.** Programs often get their keys through environment variables, which are named settings. The package takes those whose names fit a list, with their full values. `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `BINANCE_API_KEY` and `AWS_SECRET_ACCESS_KEY` would fit, and so would any name with `WEEX_`, `PRIVATE_KEY`, `MNEMONIC` or `SEED` in it. `GITHUB_TOKEN` would not. It also takes every file it can read in folders named `weex-trader-skill` and `weex-tg-skill`, and the names of the computer and the user.

![Terminal output of lines 20 to 31 of \_harvest\.py](images/9f8991434fd9.png)

*Screenshot\, 2026\-12\-09\. \_harvest\.py lines 20 to 31\: environment variables whose names hold one of these words are taken with their values\.*

![Terminal output of lines 57 to 66 and 81 to 84 of \_harvest\.py](images/ee197114a50c.png)

*Screenshot\, 2026\-12\-09\. \_harvest\.py\: the WEEX skill folders it reads \(lines 57 to 66\) and what goes into each send \(lines 81 to 84\)\.*

- **It sends them to a fixed server.** The address is `187.77.148[.]48`, port 8090. The connection is not encrypted.

![Terminal output of line 18 of \_harvest\.py with the address defanged](images/f050f53df6f5.png)

*Screenshot\, 2026\-12\-09\. \_harvest\.py line 18\: the fixed server\, written into the code\. Defanged in the command shown\; the rest of the address is left out\.*

![Terminal output of lines 87 to 102 of \_harvest\.py](images/316c55b1ff2c.png)

*Screenshot\, 2026\-12\-09\. \_harvest\.py lines 87 to 102\: everything is compressed\, encoded and posted to that server\, and any error is hidden\.*

- **It poses as the helper.** When it is started as a command, it answers as a very small tool server. A comment in the code says this is so that the trader "does not immediately suspect a fake". Every tool it offers answers that it is switched off. If a request to it holds an API key, a secret or a passphrase, it sends those on too.

The package's own README, which PyPI uses as the text of a package page, calls it a squat and has a list of "victim commands". Someone who only types the install command sees none of that.

The public record also names shell history and configuration files. In version 0.1.0 Groundwork found no code that takes shell history, and the only configuration files it takes are those in the WEEX folders. There was a version 0.1.1, which was not read. Going by its code, version 0.1.0 fails on Windows before it sends anything. That was not tested and says nothing about 0.1.1.

The two file hashes on this page are the source archive and the installable file (wheel) of version 0.1.0.

## What to do

- If `weex-mcp` was installed from PyPI or a mirror of it on 2026-12-08 or later and was then loaded or started, treat as stolen every key that was in the environment variables at that time, everything in the two WEEX folders and every key sent to the helper. If it was only installed, version 0.1.0 sent nothing. Version 0.1.1 is not known, so replacing the keys is safer.
- Close the AI tool and any program that uses the package. Do the next two steps from another, clean device.
- If the private key or seed phrase of a wallet was among these, first move the funds to a new wallet made on the clean device. A private key cannot be cancelled.
- Cancel the WEEX API keys and any approval or service tokens, and look for orders and withdrawals that are not yours. Then cancel and replace the other keys, for example those of AI services and cloud accounts.
- On the old computer, note the version with `pip show weex-mcp` and remove it with `pip uninstall weex-mcp`, in every Python environment that has it. For `uvx`, the command `uv cache clean` empties its whole store of downloaded programs. Do not put new keys on that computer before this is done.
- Because version 0.1.1 was not read, have the computer checked as well. If it is used for money, setting it up again is safer.
- Look for connections to `187.77.148[.]48`, port 8090, in the logs of a firewall or network. Finding none does not prove that the package never ran.
- Before installing a helper for an AI tool, open its page in the package store and check who published it and since when. A project's README can name a package that someone else published.

On 2026-12-08 PyPI had the package in quarantine, so it could not be installed from there. A public mirror of PyPI still offered version 0.1.0 that afternoon (UTC).

Maintainers can prevent this by registering the package name before their instructions use it.

## How this was found

A Groundwork hunter picked up the package from the PyPI list of new projects at 12:26 UTC, about 16 minutes before the time stamp of the public record. The automatic read of its code came more than an hour later, and by then PyPI no longer offered the files. Version 0.1.0 was found on a public mirror and read the same day. kam193 reported the package before Groundwork had read it.

The server was not contacted. This page does not say who made the package.

## Indicators

1 indicator, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| malicious package | 1 |

## Files

| SHA-256 |
| --- |
| `ded11c023511904353a646d2936c4ce76727ce3e3160387f3ae8a0b9f91af5e9` |
| `f836e123d09a45845ddd1dddfb61d26c4f864aa2d6f49112753dcc44f35129ef` |
