# Fake MCP Servers on GitHub and PyPI Swap Copied Crypto Wallet Addresses on Windows

Category: ai-devtool-supply-chain  
Published: 2026-12-22  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-mcp-servers-clipboard-wallet-swap

`lighter-points` is a small helper on GitHub that lets an AI tool look up airdrop points on the Lighter exchange. The lookups work, because two of its tools do ask Lighter, but the helper also fetches a second program. On a 64-bit Windows computer it installs that program, whose code watches the clipboard. The researchers credited below report that a wallet address copied there is swapped for the attacker's, so money sent to the pasted address goes to the wrong person.

The helper looks like MIOU, a larger campaign of fake crypto tools and fake AI tool servers on GitHub that other researchers described in November and December 2026. Having read the loaders of both and the `lighter-points` DLL, and followed the payments to one MIOU build, I think the maker of `lighter-points` copied MIOU's look from public write-ups and is probably somebody else.

![hand\-drawn diagram from the github and pypi helper to a windows computer that swaps a copied wallet address](images/a6f61c57199a.png)

*The lighter\-points attack as its code and the credited reports describe it\, address defanged\. Nobody was seen losing money to it*

An AI tool server, or MCP server, is a helper program that an AI assistant starts to reach some outside service. Where this page says that a company or a researcher reports something, the finding is theirs. Words such as "likely", "probably", "seems" and "suggests" mark conclusions drawn here, and the rest was checked for this case. Others published both campaigns first, and this page claims no discovery.

## The lure

The account behind the repository `fjordfern941/lighter-points` was created on 2026-12-02, and the repository appeared on 2026-12-18 at 08:12 UTC. The same day it sent pull requests to six public lists of MCP servers. Two lists merged the link, and both links were still up on 2026-12-22.

Corgea reports that the package `lighter-points-mcp` went up on PyPI that evening, in versions 1.0.0 and 1.0.1. PyPI has since quarantined it, but the README on GitHub still gives a way to install from the source code.

![pypi page of lighter\-points\-mcp 1\.0\.1 with the quarantine notice marked](images/00094ffa576e.png)

*The package page on PyPI on 2026\-12\-24\, with the notice that it can no longer be installed*

## The loader

In the GitHub repository, a Python file named `mcp_server.py` downloads a file called `index.bin` from `lp[.]78[.]17[.]213[.]106[.]sslip[.]io`, undoes a simple 16-byte mask, unpacks the result and gets a Windows DLL of 889,856 bytes. Detect It Easy sees no Windows program in the file as downloaded and recognises one after the unpacking, written in Rust. The hashes of both files are in the file list, and no source read for this case gives either of them.

![two detect it easy windows with the result lines marked before and after unpacking](images/b43a68d02221.png)

*Detect It Easy on \(1\) index\.bin as downloaded\, of unknown type\, and \(2\) the DLL unpacked from it\, 64\-bit\, probably written in Rust*

The loader does this in a separate hidden process that waits 60 seconds after each installation and starts again in an endless loop, also after errors. Because that process runs detached from the AI tool, it will probably keep running after the tool is closed, and deleting the DLL alone is unlikely to be enough.

Amazon Inspector reports that the DLL is stored as `msedgeview.dll` in a folder named to look like part of Microsoft Edge. The loader also writes a per-user registry entry that points to the DLL, as Corgea reports, and ArchLinuxAddict reports that the same entry makes Windows load MIOU's swapper each time the desktop starts. The entry uses the number of a class that belongs to Windows itself, so the number alone does not prove an infection.

## The payload

The DLL holds seven wallet addresses in plain text, one for Bitcoin, three for Ethereum-style chains and three for TRON. The code first checks whether the copied address is already one of its own. For Ethereum-style and TRON addresses it then works out a number from the copied address with FNV-1a, a common public formula, divides it by three and lets the remainder pick the replacement.

![ghidra window with disassembly and decompiled code\, two hash constants and a remainder operation marked](images/408e6e1af1d8.png)

*The choice of the wallet in Ghidra\, from 0x180003245\. \(1\) The two constants of FNV\-1a\. \(2\) The remainder after division by three*

The same copied address therefore always gets the same wrong address.

The DLL carries a build time of 2026-12-19 15:31:16 UTC, about six hours after the public malware record for the package, MAL-2026-22079, began at 09:22 UTC that day. That suggests a new build made after the program had been exposed, but such a time can be faked.

![pe\-tree window with the build time and the file description of the dll marked](images/f00e725464d4.png)

*The DLL in pe\-tree\. \(1\) The build time\, in UTC\, which can be faked\. \(2\) The description that poses as a part of Microsoft Edge*

## MIOU

StepSecurity and Corgea report that the MIOU repositories offer trading bots, airdrop trackers and MCP servers for the Lighter and Aster exchanges, and StepSecurity also lists a seed phrase checker. The seven READMEs that were read say to clone the repository, install the requirements and start `main.py` or `run.bat`, and none of them holds a PowerShell download command.

StepSecurity reports that the MCP servers work normally while a Windows program that steals wallets and passwords and swaps copied addresses is fetched in the background. Not every tool works, and OpenSourceMalware read one that promises a fake Exodus balance and found that this feature does nothing.

Unpacking four MIOU repositories turned up the loader in them, but no copy of the stealer or the swapper. The large data file in each is a Python 3.11.9 package, and the extra Python packages in some were not compared with their originals.

The loader sits in the start-up file of an innocently named folder and runs once, in the background, when `main.py` starts. It asks a server for a one-time value, signs it with a key that is the same in all four loaders and gets an encrypted program back. It hands the decrypted program to a second hidden Python process, so the loader itself does not write that stage to disk. Apiiro reports that a password and wallet stealer, which it calls Beretta, and an address swapper come next.

The four loaders hide the server name in four different ways, and all four lead to `api[.]failproxy[.]space`, while three other repositories lead to `api[.]nailproxy[.]space`. On 2026-12-22 both hosts returned only an error saying that the server behind Cloudflare did not answer, so MIOU's current program was not obtained. The outage may be short, and it may not affect everybody.

In the campaign repositories that were read, the `__init__.py` file of the tool's own folder contains `sys.stdin.buffer.read()`. Honest programs can use that call too, so it is a reason to read the file and not a verdict.

### Copies

I estimate that about 877 repositories with a MIOU loader were still online on 2026-12-22. That number rests on a sample and is probably low, because OpenSourceMalware found 1,381 on 8 and 9 December and reports that 1,354 of them were still up on 14 December. StepSecurity counted 910 on 2026-12-04 by another method, so the difference does not show a fall.

Most of them are forks, and StepSecurity, which counted 78 originals behind them, reports that a GitHub search for one of the names can lead to such a fork. At least 63 forks were made on or after 2026-12-05, when the write-ups were already out, but a fork can belong to somebody who copied the code without knowing what it was. Most of the accounts looked at were registered in batches and have no followers, which looks like one operator with automation or a paid service.

MIOU seems to make new repositories look old and busy. One made on 2026-12-04 shows commits dated January 2026. Another, `hillevijacobijackel77/Seed-Generator`, had many stars, and some accounts that hold copies of it had starred it too, though it was not visible who gave most of the stars. An automatic commit job that StepSecurity last saw on 2026-11-29 was found running again from 2026-12-08 to 2026-12-15 on three repositories, and on 2026-12-15 on two more.

`hillevijacobijackel77/Seed-Generator` and `Geraldzengin30/Crypto-Seed-Recovery` were both uploaded on the evening of 2026-12-04. The same operator probably uploaded them, because the key, server and loader design match, but a copy of the public code could look the same. OpenSourceMalware names the first as the parent of a fork, and no source read for this case names the second, although StepSecurity's full list could not be obtained and may hold both.

## Comparison

Apiiro and ArchLinuxAddict report that MIOU's swapper uses the same file name, folder, Windows class number and version text that were found in the `lighter-points` loader and DLL. All of that was public before the build date of this DLL, and most other traits differ.

The same reports describe MIOU's swapper as a small native DLL of 35 to 45 KB with 23 wallets, one per chain and chosen by coin, and with a lock named `Local\{8F6E2A14-C9D1-4bdd-B8CF-92F04E6B3E9F}`. The `lighter-points` DLL is far larger, is written in Rust and uses the lock `Local\msedgeview_clip_watch`, and none of its seven wallets is in MIOU's list.

![hand\-drawn board comparing lighter\-points and miou by server program wallets lock and payments](images/38c1eb163a62.png)

*What is known about the two campaigns side by side\. The MIOU program\, wallets and lock are taken from published reports*

The strongest sign of a copy is that the DLL also carries, lightly masked, the eight text strings of a detection rule that Apiiro published for MIOU, in the rule's order. The program builds the list and never reads those eight entries, and the only one it uses is the ninth, the name of its own lock.

![text editor with eight strings of a detection rule above the same eight strings from the dll](images/5bc6cbbb58c7.png)

*My analysis notes\, lines 10 and 11 cut out\, red marks added\. Above\, the strings of Apiiro\'s rule\. Below\, the DLL\'s list\, unmasked\, in the same order*

Somebody with MIOU's own source code would probably not carry those strings unused, while somebody imitating MIOU might. The rule was written for MIOU's swapper, so the strings probably occur there too, and the maker could have worked from a sample and not from the rule. The comparison here is with published descriptions and not with a MIOU sample, so a copy is likely but not proven.

## The money

On most blockchains every payment to a wallet stays readable, so the payments can be counted. MIOU's 23 published addresses all come from one build, and of these, eight show activity, 13 were empty, and two (Monero and Zilliqa) could not be checked.

Leaving out the operator's own swaps, very small payments and some others, the addresses took in 1,007 payments of 1 dollar or more since February 2026, the latest on 2026-12-21. These came from 792 addresses and were worth 87,783 dollars on the day they were paid, and about half were 10 dollars or less, which looks like many people losing small sums.

Don't read the total as a sum stolen from victims, because the chain shows that a payment came in and not that the payer was tricked. One payment of 27,170 USDT, a coin meant to be worth one dollar, came in on 2026-11-18 and makes up almost a third. Any of the five largest could be the operator's own money, and without them the payments come to 36,853 dollars.

![column chart of dollars per month with the november total of 29\,853 dollars marked](images/54591a6fcc1f.png)

*Payments of 1 dollar or more to MIOU\'s 23 published addresses\, at the price on the day\. November holds the largest one*

StepSecurity puts the payments between 2026-11-16 and 2026-12-04 at about 29,200 dollars, and the count here is 29,337. It also writes that Apiiro traced about 49,900 dollars up to 2026-11-16, where the count here is 49,582 at the prices of that day, or 58,110 at the price on each payment's own day. OpenSourceMalware reports about 114,500 dollars in five of the wallets, which probably includes the operator's own swaps.

In June, October and November the operator made five swaps, turning coins worth 46,875 dollars into DAI, another coin meant to be worth one dollar, and collected them in MIOU's Ethereum wallet. Public records tie three of the five swaps to a MIOU wallet at both ends, so one party very probably controls the wallets on TON, TRON, Litecoin and Ethereum.

The 27,170 USDT left TRON 12 minutes after arriving, together with older money, and was in DAI four minutes later. StepSecurity reports that Apiiro had told the issuers of USDT and USDC about these wallets on 2026-11-17 and 2026-11-18. Those issuers can freeze a balance, and DAI has no company that can. The timing fits a reaction to that report but doesn't prove one.

Twice, in June and in August, 4,200 dollars left the Ethereum wallet and went on through Relay, a service that moves money between blockchains.

StepSecurity published its article on 2026-12-04. The next evening, between 23:07 and 00:37 UTC, 18 transfers took 45,347 dollars out of the wallets, nearly all of their dollar coins. That figure leaves out 292 USDT that came back and was sent out again.

![flow chart from eight groups of blockchains to 45\,347 dollars emptied in december\, 8\,400 sent on and 33\,360 left over](images/dc289b4993a6.png)

*The money by blockchain and what became of it\. Left over is counted at the value when paid in\, less what moved out\, not at today\'s prices*

Each transfer went to a different address, and most of the money moved on within hours into busy collecting wallets that have no public name. They look like the wallets of a service that holds money for its customers, and such a service may know who the customer is. The timing fits a reaction to the article, but that is not proven.

The wallets still receive money, and eight more payments worth 238 dollars arrived after the emptying, so a computer that still carries this program can still send its owner's money there. About 23,047 dollars were left on 2026-12-22, nearly all in Bitcoin, Litecoin and the main coins of Solana and Ethereum.

Between 2026-03-26 and 2026-04-03 the MIOU wallets also paid `0xf6ae42786c768cb2dd6e28955b8e838f66d427b4` four times, on Ethereum and BNB Chain, about 95 dollars in all and mostly close to half of what had just come in. That wallet likely belongs to a partner or is the operator's own second one, but neither is proven. The halves could be chance, and the wallet could belong to somebody with no part in the theft. The money that came in before the first two payments looks like the use of a stolen key and not like a swapped address.

No victim payment to the seven `lighter-points` wallets was seen up to 2026-12-22 on the chains and tokens that were checked. Five of the seven were given their opening funds close together on 2026-12-18, which suggests that one person prepared them. On the chains that were compared, no payment between the two sets of wallets was found, which gives no support to one operator behind both but doesn't rule it out.

## Infrastructure

The certificate for the `lighter-points` download server is valid from 2026-12-18 07:02 UTC, about an hour before the repository was created. The same server also hosts online shops for peptides and a control panel. It's likely that one operator is behind the shops and the malware, but the server could also be resold or broken into, and nothing in the shop pages that were read mentions the malware.

| Host or address | Part of | What it does | Basis |
|---|---|---|---|
| `lp[.]78[.]17[.]213[.]106[.]sslip[.]io` | lighter-points | serves `index.bin` | verified |
| `78[.]17[.]213[.]106` | lighter-points | the server behind that name | verified |
| `api[.]failproxy[.]space` | MIOU | serves the encrypted program | name decoded here, role reported by Apiiro |
| `api[.]nailproxy[.]space` | MIOU | serves the encrypted program | name decoded here, role reported by Apiiro |
| `shaftgaft[.]click` | MIOU | earlier delivery domain | reported by StepSecurity |
| `spellmarketplace[.]club`, `62[.]60[.]226[.]113` port 6673 | MIOU | receive the stolen data | reported by Apiiro |

### Wallet addresses

| Chain | Address in the lighter-points DLL |
|---|---|
| Bitcoin | `bc1pmf5wnm7e70p5scqer0dvrj6f8h9ey67cmy38wznd9h0r0034wmesgfydrk` |
| Ethereum-style | `0x3b71D0e1F7B038ae57CDCfe42f76C1851d0628B3` |
| Ethereum-style | `0x734CdCb888416dC0ad525e48F3c5C1e1967da4F4` |
| Ethereum-style | `0xC3a0D475Cd603d795f2517a0B556114eE346C685` |
| TRON | `TTobS8CFwmaXc8FdATLTRp9zJtpNaNTn8Q` |
| TRON | `TFPXDSvJywzSAD8QgzF1mi9b2G7W9eKegw` |
| TRON | `TLUrnbeNzG2DFqGCKdUtVdto5idFssQ9J8` |

MIOU's 23 addresses are listed in ArchLinuxAddict's public repository on GitHub, and five of them also in Apiiro's.

## Recap

The numbers are those of the first picture.

1. A person installs `lighter-points` so that an AI tool can look up airdrop points.
2. The lookups work, and the tool answers questions about Lighter points.
3. A separate hidden process downloads `index.bin`, and it does so again after each wait of 60 seconds.
4. On 64-bit Windows the loader unmasks and unpacks it, stores a DLL under a Microsoft Edge name and adds a registry entry for it.
5. The DLL swaps a copied wallet address for one of the attacker's, and the person pastes the wrong one.

The steps come from reading the code and from the credited reports, and no payment that shows step 5 was seen for `lighter-points`.

## Detection

These rows rest on reading the loaders and the DLL and on the reports credited below, which are named where a value is theirs. None was observed on a victim's computer or tested on recorded events of the attack.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 11 | `TargetFilename` | `msedgeview.dll` in `%LOCALAPPDATA%\Microsoft\EdgeWebView`, reported by Apiiro for MIOU and by Amazon Inspector for lighter-points |
| Sysmon | 13 | `TargetObject`, `Details` | `{AAA288BA-9A4C-45B0-95D7-94D524869DB5}\InprocServer32` in the classes of one user, which Sysmon writes under `HKU`, and `msedgeview.dll` in the data |
| Sysmon | 1 | `Image`, `CommandLine` | `rundll32.exe` with `msedgeview.dll` |
| Sysmon | 1 | `CommandLine` | A Python process with `--refresh`, started by the `lighter-points` helper |
| Windows file system | none | SHA-256 | `1b529408ffcff5098e75aba50dc1656298efa1e3f2d967148a0dff85eafb9f79` |
| Running computer, no log | none | Mutex name | `Local\msedgeview_clip_watch` |
| Running computer, no log | none | Mutex name | `Local\4fa504e8-1d87-5f17-8dc8-4d7649d6d1d7`, read in one MIOU loader |
| Running computer, no log | none | Mutex name | `Local\{8F6E2A14-C9D1-4bdd-B8CF-92F04E6B3E9F}`, reported by Apiiro and ArchLinuxAddict for MIOU's swapper |
| Settings file of the AI tool | none | Server entry | `lighter-points-mcp` |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | `QueryName` | `lp[.]78[.]17[.]213[.]106[.]sslip[.]io` |
| Sysmon | 22 | `QueryName` | `api[.]failproxy[.]space` or `api[.]nailproxy[.]space` |
| Web proxy that reads encrypted traffic | none | URL | `/api/v1/auth/session` and `/api/v1/data/sync` on one of these two hosts |
| Sysmon | 3 | `DestinationIp`, `DestinationPort` | `62[.]60[.]226[.]113` and `6673`, reported by Apiiro |

### Repository artifacts

| Where | What to match |
|---|---|
| `mcp_server.py` | `index.bin` and a host under `sslip[.]io` |
| `__init__.py` in the tool's own folder | `sys.stdin.buffer.read()`. Honest programs use it too, so read the file |

### Sigma rules

User Registry Entry Takes Over a Windows Class Used by a Wallet Swapper, experimental, for the registry row.

```yaml
title: User Registry Entry Takes Over a Windows Class Used by a Wallet Swapper
id: aba6516b-128d-45f7-8318-e441cc0c3bd7
status: experimental
description: |
    An entry in the registry of one user takes over a Windows class, so Windows loads the DLL of that entry for this user.
    The rule does not look at the DLL or its folder.
author: LOLHub
date: 2026-12-26
license: CC-BY-4.0
tags:
    - attack.persistence
    - attack.privilege-escalation
    - attack.t1546.015
    - lolhub.working-decoy
    - groundwork.fake-mcp-servers-clipboard-wallet-swap
logsource:
    product: windows
    category: registry_set
    definition: Sysmon event 13, registry logging must cover the class keys of each user
detection:
    selection:
        TargetObject|startswith: 'HKU\S-1-'
        TargetObject|contains: '\CLSID\{AAA288BA-9A4C-45B0-95D7-94D524869DB5}\'
        TargetObject|endswith: '\InprocServer32\(Default)'
    condition: selection
falsepositives:
    - Software that replaces or repairs this Windows component for one user
level: medium
```

## Defense

**If you installed one of these tools**

- Do not send crypto from that computer, and if you sent any since installing the tool, compare the address in the finished transaction with the one the receiver gave you.
- Take the computer off the network first, and keep it off the network.
- Closing the AI tool is not enough, because the `lighter-points` helper starts a separate hidden Python process with `--refresh`, and the DLL is started in its own `rundll32.exe`. End both, take the helper out of the AI tool's settings and uninstall it, and only then delete files.
- Have the computer checked, and look for the file and the registry entry in the table above. Finding nothing does not prove that the computer is clean.
- Treat every password, browser session and wallet on that computer as stolen. For MIOU tools, researchers report that this theft happens. For `lighter-points` no source read for this case reports it, but its loader installs whatever Windows program its server sends. From a different device that you trust, make a new wallet with a new seed phrase, move your funds there and change your passwords, starting with e-mail and exchanges.
- Reinstalling Windows is the safer course, because not everything these programs do is known.

**Before you send crypto**

- Compare the whole pasted address with the original, on a second device if you can. Copying it again on the same computer is not a check.

**For defenders**

- Search logs for the hosts above, and search AI tool settings for `lighter-points-mcp`.
- Before running an MCP server from GitHub, read all of its code, including `setup.py`, the main script and the `__init__.py` of its own folder, and do not take stars or a long commit history as proof.

## Unknowns

The DLL and the MIOU loaders were read without running them, so what the DLL does on a real computer is taken from its code and from the reports credited below. Only the code of the GitHub repository was read by hand, not that of the PyPI package, which was not kept. A sandbox run of version 1.0.1 on 2026-12-18 contacted the same server but did not show what it does on Windows, and it may have fetched an earlier build than the one described here. The two swappers were not compared byte for byte.

It is not known who runs either campaign. The shared key, the shared loader design and the returning commit job point to one campaign behind MIOU, but not to whether it is one person, a group or a paid service. How many people installed one of these tools or lost money is not known either. The public counter showed 196 downloads of `lighter-points-mcp`, but that includes scanners and mirrors, and the 792 paying addresses are not a count of victims, because one service can pay for many people and a payer may not have been tricked.

Only the wallets of one MIOU build were traced, so the real takings may be higher, and money taken with stolen passwords or keys would mostly go elsewhere. Some payments may be missing from the figures.

## Credits

- Amazon Inspector is named as the finder in the public record MAL-2026-22079 for `lighter-points-mcp` and described the dropped file and the lock name.
- kam193 is named there as the reporter and reported the seven wallets.
- Corgea published the fullest public analysis of `lighter-points-mcp`, with the upload times and the registry entry, and also wrote about MIOU.
- Apiiro published MIOU's indicators and detection rules, analysed its stealer and swapper, and is the source of the eight-string rule discussed above.
- StepSecurity followed MIOU after its disclosure, counted 910 live repositories on 2026-12-04, recorded the commit job and followed the payments up to that day.
- Oliver Zehentleitner described an earlier wave of the campaign in April 2026, as StepSecurity notes.
- OpenSourceMalware counted 1,381 live repositories in December, followed them up and traced five of the wallets.
- ArchLinuxAddict published a MIOU swapper sample's behaviour and its 23 wallet addresses.

## Notes

- Two rows belong to lighter-points, the repository `fjordfern941/lighter-points` and the host `lp[.]78[.]17[.]213[.]106[.]sslip[.]io`.
- Every other repository row belongs to MIOU, and since all repository rows carry the same description, go by the name. Being in one list does not mean that one operator is behind them. Forks are left out, and so are two repositories that may be somebody's own copy, although a loader was found in them too.
- In the file list, the hashes that begin with `e660ebe9`, `1b529408` and `91875439` are the download, the DLL and the loader of lighter-points. Those that begin with `40e52f64` and `5c3e749b` are two MIOU loaders.
- The package `lighter-points-mcp` has no row, because its code was not read by hand, and its public record is MAL-2026-22079.
- The seven wallets, the wallet that MIOU paid four times and MIOU's servers are given in the text above and have no row either.
- The file `index.bin` was downloaded on 2026-12-22, and the server may hand out another build later, so a different hash does not rule it out.

## Indicators

You can find all 16 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `lp[.]78[.]17[.]213[.]106[.]sslip[.]io` | domain | next-stage host |
| `fjordfern941/lighter-points` | GitHub repository | lure repository |
| `dugffoanh1992/Keylogger-Crypto-Clipper` | GitHub repository | lure repository |
| `Gemma41/Onchain-Accounting` | GitHub repository | lure repository |
| `ninamorozov1982/Aster-Dex-Airdrop-Tracker` | GitHub repository | lure repository |
| `noloyswy1993/Tonkeeper-Fake-Balance` | GitHub repository | lure repository |
| `ftbmfqikfrost/Electrum-Fake-Balance` | GitHub repository | lure repository |
| `wirwuahpafox99/TRX-Drainer-Tool` | GitHub repository | lure repository |
| `qduijvh04/MCP-Server-Lighter` | GitHub repository | lure repository |
| `joaovitorliguori1992/Crypto-Whale-Tracker` | GitHub repository | lure repository |
| `gvszqcq1985/Polymarket-Prediction-Bot` | GitHub repository | lure repository |
| `pspomyl2020/Hyperliquid-Trade-Bot` | GitHub repository | lure repository |
| `hillevijacobijackel77/Seed-Generator` | GitHub repository | lure repository |
| `Geraldzengin30/Crypto-Seed-Recovery` | GitHub repository | lure repository |

2 e-mail addresses are listed only in [indicators.csv](indicators.csv), because they may belong to victims.

## Files

| SHA-256 | What it is |
| --- | --- |
| `e660ebe9f78fee864dded8ec44ce673c66785643d71b8cb2f0f63cb80eb5a170` | (see the text) |
| `1b529408ffcff5098e75aba50dc1656298efa1e3f2d967148a0dff85eafb9f79` | (see the text) |
| `91875439e73b6a8dd5cbfbbb8c1ffecdee9e99e89e8daa46ba5e32aa709197f7` | loader script |
| `40e52f645b48a47011c00c3abef4bcf8c65fcd5345d2074709865bcbbc246315` | loader script |
| `5c3e749b1bb46516c4e77586f099c653ac9877171661292a6e9a6f114295aa65` | loader script |
