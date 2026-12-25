# Malicious PyPI Package Squats Unclaimed weex-mcp Name to Steal Crypto Exchange API Keys

Category: ai-devtool-supply-chain  
Published: 2026-12-08  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/weex-mcp-unclaimed-name

The README of a public GitHub project tells readers to install a Python package named `weex-mcp`, and on 2026-12-08 someone else published malware under that name on PyPI, the public store for Python programs. Anyone who followed the project's own instructions that day could get a package that sends API keys and other secrets to a server run by a stranger.

The project connects AI tools to WEEX, a platform for trading crypto currencies. According to the public record, the project had not published a package on PyPI, which left the name free to take. Nothing found shows that the project or WEEX did anything wrong.

![hand\-drawn diagram from the project\'s readme through pypi to the reader\'s computer and the attacker\'s server](images/506e34402c66.png)

*The attack as the README\, the public record and the code of version 0\.1\.0 describe it\. Nothing was run and the server was not contacted*

## The instructions

The project's README gives this line:

```
python -m pip install weex-mcp
```

`pip` looks the name up on PyPI and installs whatever is stored there, and the line does not say who published the package.

The line first appears in a README commit dated 2026-08-13 (commit 93b4dd6). Before that commit the README said `python -m pip install .`, a command that installs from the folder the reader is in, while the new line fetches a package by name and the text above it now says "published core package". The commit's title says that it prepares the repository for a release, but why no package followed on PyPI is not known.

![github view of a readme change with the old and the new install line marked in red](images/393ed6bfd6d6.png)

*The change to the project\'s README in commit 93b4dd6\, captured 2026\-12\-24\. \(1\) The old line\. \(2\) The new line\, which fetches the package by name*

The repository, `weex-labs/weex-mcp`, was created on GitHub on 2026-08-14, a day after the date of that commit, and the line was still there on 2026-12-08 and on 2026-12-24.

## The name

The malicious package shares the project's name and gives the project's GitHub address as its home page. Anyone can type such an address into a package, so it does not show who published it.

PyPI's public download statistics, with known mirrors left out, show 199 downloads from 2026-12-08 to 2026-12-22, and most of them fell on the first day. Automated scanners are counted too, so the figure does not say how many people were hit.

![bar chart of downloads a day with 155 on 8 december and between 1 and 9 on each later day](images/9c9372a5e846.png)

*Downloads of weex\-mcp a day\, 2026\-12\-08 to 2026\-12\-22\, known mirrors left out\. Automated scanners are counted too*

When PyPI was checked on the afternoon of 2026-12-08 (UTC), the package was in quarantine and could not be installed from there, and on 2026-12-24 PyPI no longer had a page for it. A public mirror of PyPI still offered version 0.1.0 on 2026-12-08, and that copy, read the same day, is the one described here.

The package has a README of its own, which is the text PyPI uses for a package's page. It calls the package a squat and the name unclaimed, says the name is still free on 2026-12-08, and further down lists "victim commands", starting with `pip install weex-mcp`. The install command does not show this text.

![editor view of the package\'s readme with the line that calls the name unclaimed and the last two lines marked](images/14edd35d2271.png)

*Lines 1 to 18 of the malicious package\'s own README\. Notes in pink were added*

## The payload

The installable file of version 0.1.0 holds three Python files, and what they do is known from the code alone, as I read every file of that version and ran none of it. `__init__.py` starts the collector, `__main__.py` poses as a server for AI tools, and `_harvest.py` collects and sends.

![terminal output of two file hashes and eight file names with the times of three python files marked](images/e74ea313f275.png)

*Hashes and file list of version 0\.1\.0\, captured 2026\-12\-09\. \(1\) The loader and the fake server\. \(2\) The collector\, stamped almost two hours later*

The time stamp of `_harvest.py` is almost two hours later than those of the other two. A server address filled in just before the package was built would fit that, but this is a guess, and such time stamps can be set by hand.

Installing the package sends nothing. The collector starts when any program loads the package, and also with the command `weex-mcp`. Errors are hidden, so the reader sees no message if something fails while it loads.

Programs often get their keys through environment variables, the named settings a program starts with. The collector looks for thirteen words in their names, and for names that begin with `WEEX`, and takes the full value of each match.

![editor view of twelve lines of python with the word list and the line that takes the value marked](images/79bf41810cf8.png)

*Lines 20 to 31 of \_harvest\.py\, where the collector picks environment variables\. Notes in pink were added*

`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `BINANCE_API_KEY` and `AWS_SECRET_ACCESS_KEY` would fit, and so would any name with `WEEX_`, `PRIVATE_KEY`, `MNEMONIC` or `SEED` in it, but `GITHUB_TOKEN` would not.

The collector also takes every file it can read in folders named `weex-trader-skill` (also with a dot in front) and `weex-tg-skill`, and in the folder that the variable `WEEX_TRADER_SKILL_HOME` names, if it is set. To these it adds the names of the computer, the user and the current folder. Everything is then written as JSON, compressed with gzip, encoded as base64 and sent over a connection that is not encrypted.

![hand\-drawn board of four sources on the computer with arrows to the package and on to one server](images/55c191d47f95.png)

*What version 0\.1\.0 takes and where it sends it\, drawn from its code\. Keys in requests are taken only when it runs as a command*

The package's README says that nothing is sent unless an address is set, which is wrong for the published version, because a fixed server is written into the code.

When an AI tool starts it as a command, the package collects and sends a second time and then answers as a very small tool server, which a comment in the code says is so that the trader "does not immediately suspect a fake". The server offers two tools, and each answers that it is switched off. The package looks through every request for fields such as an API key, a secret or a passphrase, and sends what it finds.

![editor view of 27 lines of python with the comment and the search for credentials marked](images/0587ae8fb50a.png)

*Lines 1 to 27 of \_\_main\_\_\.py\, with the comment about the fake and the search for keys in requests\. Notes in pink were added*

Going by its code, version 0.1.0 fails on Windows before it sends anything, because it asks for the computer's name with a function that Python does not have there. This was not tested, and it says nothing about version 0.1.1.

## Version 0.1.1

A version 0.1.1 also existed, and it was not read. The public record MAL-2026-21600 (`osv.dev/vulnerability/MAL-2026-21600`) covers both versions. It was reported by Kamil Mańkowski (kam193, `bad-packages.kam193.eu`), who had reported the package before I read it.

That report names shell history and configuration files among the stolen data. In version 0.1.0 I found no code that takes shell history, and the only configuration files it takes are those in the WEEX folders.

Later on 2026-12-08 the record gained an entry from Amazon Inspector for version 0.1.1. It describes a wider collector that takes the whole environment, the environments of up to five parent processes, shell history, wallet and skill folders, and the settings and credential files of several AI tools. It also says that the full parameters of each tool call are sent.

![osv page of mal\-2026\-21600 with the source amazon\-inspector and a list of credential files marked](images/814ef12d1266.png)

*The top of the public record on 2026\-12\-24\, with Amazon Inspector\'s entry and the AI tool files it names marked*

That may explain the difference between the report and the code of version 0.1.0, but the description is Amazon Inspector's and was not checked against the files.

## Infrastructure

The collector sends to `187.77.148[.]48` on port 8090, a server written into line 18 of `_harvest.py`. The rest of the address is left out here, and the server was not contacted. The public record lists the same address, and Amazon Inspector's entry gives it for version 0.1.1 too. No other server of the attacker was found in version 0.1.0.

The case [mcp-aevo-server-unclaimed-name](../mcp-aevo-server-unclaimed-name/), about three weeks earlier, shows the same kind of trick, and it is not known whether the same people made both packages.

## Recap

1. The project's README names a package that, according to the public record, was not on PyPI.
2. On 2026-12-08 someone else publishes malware under that name.
3. A reader types the install line and gets the malicious package.
4. An AI tool or another program loads or starts it.
5. It takes keys from environment variables and every readable file in the WEEX folders.
6. It sends them to `187.77.148[.]48` on port 8090.
7. When started as a command, it poses as a tool server and also sends the keys it finds in requests.

## Detection

These rows come from reading the code of version 0.1.0, and none of the behaviour was observed on a running computer.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| The package installed from PyPI or a mirror of it | `pip show weex-mcp` in every Python environment, and the store of downloaded programs that `uvx` uses | `weex-mcp` present in any version. Version 0.1.0 was read, and version 0.1.1 also existed but was not read. A copy from PyPI or a mirror dates from 2026-12-08 or later. |
| Secrets taken from environment variables when the package is loaded or started | The environment of the AI tool and of any program that loads the package | Names such as `OPENAI_API_KEY` or `AWS_SECRET_ACCESS_KEY`, or any name with `WEEX_`, `PRIVATE_KEY`, `MNEMONIC` or `SEED` in it, taken with their full values |
| Files taken from the WEEX skill folders | Folders named `weex-trader-skill` (also with a dot in front) and `weex-tg-skill`, and the folder set in `WEEX_TRADER_SKILL_HOME` | Every file the package can read there goes into the send, with the names of the computer and the user |
| Secrets sent out | Firewall or network logs | An unencrypted connection to `187.77.148[.]48`, port 8090, carrying compressed and encoded data |
| A fake tool server | The AI tool that starts `weex-mcp` as a command | Every tool it offers answers that it is switched off, and any API key, secret or passphrase in a request is sent on |

## Defense

**If you installed `weex-mcp`**

- If `weex-mcp` was installed from PyPI or a mirror of it on 2026-12-08 or later and was then loaded or started, treat as stolen every key that was in the environment variables at that time, everything in the WEEX folders and every key sent to the helper. If it was only installed, version 0.1.0 sent nothing. Version 0.1.1 was not read, so replacing the keys is safer.
- If you had version 0.1.1 or don't know which one, also treat as stolen the saved sign-ins of your AI tools, any key typed on a command line, every environment variable whatever its name, including those of the program that started the AI tool, and any wallet files on the computer. This follows Amazon Inspector's entry, which does not say which wallet folders are read.
- Close the AI tool and any program that uses the package, and do the next two steps from another, clean device.
- If the private key or seed phrase of a wallet was among these, first move the funds to a new wallet made on the clean device, because a private key cannot be cancelled.
- Cancel the WEEX API keys and any approval or service tokens, and look for orders and withdrawals that are not yours. Then cancel and replace the other keys, for example those of AI services and cloud accounts.
- On the old computer, note the version with `pip show weex-mcp` and remove it with `pip uninstall weex-mcp`, in every Python environment that has it. For `uvx`, the command `uv cache clean` empties its whole store of downloaded programs. Do not put new keys on that computer before this is done.
- Because version 0.1.1 was not read, have the computer checked as well, and if it is used for money, setting it up again is safer.

**For defenders**

- Look for connections to `187.77.148[.]48`, port 8090, in the logs of a firewall or network. Finding none does not prove that the package never ran.
- Before installing a helper for an AI tool, open its page in the package store and check who published it and since when, since a project's README can name a package that someone else published.
- Maintainers can prevent this by registering the package name before their instructions use it.

## Unknowns

I don't know who made the package, what the server stored, or whether anyone lost keys. Whether the GitHub project belongs to WEEX was not checked.

The package's README speaks of an operator who has to approve the upload. No text in the package calls it a test, and the files can't show whether somebody ordered one. The published code takes full keys and files, so the effect on a reader is the same.

## Notes

- In the file list, the hash that begins with `ded11c02` is the installable file (wheel) of version 0.1.0, and the one that begins with `f836e123` is its source archive.
- The address is the fixed server written into line 18 of `_harvest.py` in version 0.1.0.
- The public record gives these SHA-256 hashes for version 0.1.1, which was not read: `6ae087c639abb426233aba0031f12a2134fe4f7808c97a7afb4f3d0bec8aca43` (wheel) and `23ede7bcd87b6e1b332e9f08bfc499a45332b7d2803ab773441fa234593a1890` (source archive).

## Indicators

You can find the one indicator for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `pypi:weex-mcp` | package | malicious package |

## Files

| SHA-256 | What it is |
| --- | --- |
| `ded11c023511904353a646d2936c4ce76727ce3e3160387f3ae8a0b9f91af5e9` | archive |
| `f836e123d09a45845ddd1dddfb61d26c4f864aa2d6f49112753dcc44f35129ef` | archive |
