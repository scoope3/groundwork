# Fake MCP Servers on GitHub and PyPI Swap Copied Crypto Wallet Addresses on Windows

Category: ai-devtool-supply-chain  
Published: 2026-12-22  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-mcp-servers-clipboard-wallet-swap

`lighter-points` is a small helper on GitHub that lets an AI tool look up airdrop points on the Lighter exchange, and it was also on PyPI as `lighter-points-mcp`. The lookups work, because two of its tools do ask Lighter, but the helper also fetches a second program. On a 64-bit Windows computer it installs that program, and the program's code watches the clipboard. The researchers credited below report that a wallet address copied there is swapped for the attacker's.

The helper looks like MIOU, a larger campaign of fake crypto tools and fake AI tool servers on GitHub that other researchers described in November and December 2026. My reading is that the maker of `lighter-points-mcp` copied MIOU's look from public write-ups and is probably somebody else.

I estimate that about 877 MIOU repositories were still online on 2026-12-22, more than two weeks after two security companies had described the campaign. The real number is probably higher, because OpenSourceMalware found 1,381 in early December. The wallets of one MIOU build have taken in payments worth 87,783 dollars since February, and I followed that money from the first small payments to the transfers in December that took out nearly all of its dollar coins. Both numbers need care, because the repository count rests on a sample and the payments do not show that the payers were tricked.

An AI tool server, or MCP server, is a helper program that an AI assistant starts to reach some outside service. Where this page says that a company or a researcher reports something, the finding is theirs. Words such as "likely", "probably", "seems" and "suggests" mark conclusions drawn here, and the rest was checked for this case.

## The lure

The account behind the GitHub repository `fjordfern941/lighter-points` was created on 2026-12-02, and the repository appeared on 2026-12-18 at 08:12 UTC. It presents itself as an MCP server that reports airdrop points for Lighter. The same day it sent pull requests to six public lists of such servers, and two lists merged the link. Both links were still up in those lists on 2026-12-22. Corgea reports that the package went up on PyPI that evening, in versions 1.0.0 and 1.0.1. PyPI has since quarantined it, and the README still gives a way to install from the source code.

StepSecurity and Corgea report that the MIOU repositories offer trading bots, airdrop trackers and MCP servers for the Lighter and Aster exchanges, and StepSecurity also lists a seed phrase checker. The seven READMEs that were read say to clone the repository, install the requirements and start `main.py` or `run.bat`, and none of the seven holds a PowerShell download command. StepSecurity reports that the MCP servers work normally while a Windows program that steals wallets and passwords and swaps copied addresses is fetched in the background, and Corgea found a working server in the Aster repository it read. Not every tool works, though, and OpenSourceMalware read one that promises a fake Exodus balance and found that this feature does nothing.

## The attack

In `lighter-points`, a Python file named `mcp_server.py` downloads a file called `index.bin` from `lp[.]78[.]17[.]213[.]106[.]sslip[.]io`. It undoes a simple 16-byte mask, unpacks the result and gets a Windows DLL of 889,856 bytes. The SHA-256 of that `index.bin` is `e660ebe9f78fee864dded8ec44ce673c66785643d71b8cb2f0f63cb80eb5a170`, and that of the DLL is `1b529408ffcff5098e75aba50dc1656298efa1e3f2d967148a0dff85eafb9f79`. No source read for this case gives either hash, and the loader described here is the copy in the GitHub repository. The package from PyPI was not kept, but in a sandbox it contacted the same server.

![detect it easy window showing index\.bin as an unknown binary file](images/4ca7e110ed41.png)

*Detect It Easy does not recognise index\.bin as downloaded\, 402 KiB\, as a Windows program\, because the content is still masked*

The loader starts a separate hidden process that fetches the payload, installs it, waits 60 seconds and starts again in an endless loop, and it carries on after errors. That process runs detached from the AI tool, so it will probably keep running after the tool is closed, and deleting the DLL alone is unlikely to be enough.

Amazon Inspector reports that the DLL is stored as `msedgeview.dll` in a folder named to look like part of Microsoft Edge. The loader also writes a per-user registry entry that points to the DLL, as Corgea reports. ArchLinuxAddict reports that the same entry makes Windows load MIOU's swapper each time the desktop starts. That entry uses the number of a class that belongs to Windows itself, so the number alone does not prove an infection.

![detect it easy window with details of the dll](images/cadbfc8e8d58.png)

*Detect It Easy reads the unpacked DLL as a 64\-bit Windows program written in Rust*

The DLL holds seven wallet addresses in plain text, one for Bitcoin, three for Ethereum-style chains and three for TRON.

![ghidra window with the first characters of a bitcoin address stored in the program](images/6cb1c9c31a9c.png)

*Start of the Bitcoin address\, stored in plain text in the DLL at 0x1800a7485\, seen in Ghidra*

For Ethereum-style and TRON addresses it has three replacements each and does not pick at random. The code checks whether the copied address is already one of its own.

![ghidra window with the code that checks a copied address against three stored addresses](images/738914cd4e94.png)

*Check of the copied address against the program\'s own three Ethereum\-style addresses\, in the DLL at 0x1800031d4\, seen in Ghidra*

It then works out a short number from the copied address with FNV-1a, a common public formula.

![ghidra window with the code that starts a hash calculation over the copied address](images/3819fb329fad.png)

*Start of the FNV\-1a calculation at 0x180003245 over the copied address\, seen in Ghidra*

It divides that number by three and the remainder picks the replacement, so the same copied address always gets the same wrong address. Copying it a second time will probably show the same wrong text.

![ghidra window with the code that takes a remainder and reads a table](images/99fade94d800.png)

*At 0x180003440 the remainder after division by three selects one of three wallets from a table\, seen in Ghidra*

The DLL carries a build time of 2026-12-19 15:31:16 UTC, and the public malware record for the package began at 09:22 UTC that day, about six hours earlier. That suggests a new build made after the program had been exposed, but such a time can be faked.

![pe\-tree window with the structure of the dll](images/9278191a3c57.png)

*pe\-tree shows the DLL\'s sections and its build time\, 2026\-12\-19 15\:31\:16 UTC\, which can be faked*

## Delivery

I unpacked four MIOU repositories and found the loader in them, but no copy of the stealer or the swapper. The large data file in each is a Python 3.11.9 package. Some also hold extra Python packages, which were not compared with their originals. The loader's code fetches the harmful program from a server. The loader sits in the start-up file of an innocently named folder and runs once, in the background, when `main.py` starts. It asks a server for a one-time value, signs it with a key that is the same in all four loaders, and gets an encrypted program back. It hands the decrypted program to a second hidden Python process, so the loader itself does not write that stage to disk. Apiiro reports that a password and wallet stealer, which it calls Beretta, and an address swapper come next.

The four loaders hide the server name in four different ways, and all four lead to `api[.]failproxy[.]space`, while three other repositories lead to `api[.]nailproxy[.]space`. On 2026-12-22 both hosts returned only an error saying that the server behind Cloudflare did not answer, so MIOU's current program was not obtained. The outage may be short, and it may not affect everybody.

## The copies

Most of what is left of MIOU on GitHub is forks, copies of the original repositories under other account names, and StepSecurity counted 78 originals behind them. Taking down an original leaves its forks in place, and StepSecurity reports that a GitHub search for one of the names can lead to such a fork.

The estimate of about 877 repositories with a MIOU loader still online on 2026-12-22 rests on a sample and is probably low. It also does not mean 877 pieces of work by one operator, because a fork can belong to somebody who copied the code without knowing what it was. StepSecurity counted 910 live repositories on 2026-12-04 by another method, so the difference does not show a fall. OpenSourceMalware found 1,381 on 8 and 9 December and reports that 1,354 of them were still up on 14 December, so 877 is probably well below the real number. At least 63 of the forks were made on or after 2026-12-05, when the write-ups were already out.

Most of the accounts looked at were registered in batches and have no followers. That looks like one operator with automation, or a paid service that does the same, and which of the two is not known.

## The disguise

MIOU seems to make new repositories look old and busy. One repository made on 2026-12-04 shows commits dated January 2026. Another, `hillevijacobijackel77/Seed-Generator`, had many stars, and some accounts that hold copies of it had starred it too. That suggests such accounts are used to make a few originals look popular, though it was not visible who gave most of the stars. An automatic commit job adds activity, and StepSecurity reports that it last saw that job on 2026-11-29. It was found running again from 2026-12-08 to 2026-12-15 on three repositories, and on 2026-12-15 on two more.

Two MIOU repositories with stars, `hillevijacobijackel77/Seed-Generator` and `Geraldzengin30/Crypto-Seed-Recovery`, were both uploaded on the evening of 2026-12-04. OpenSourceMalware names the first as the parent of a fork, and no source read for this case names the second. StepSecurity reports 910 live repositories that day, and its full list, which may hold both, could not be obtained. The same operator probably uploaded them, because the key, server and loader design match, though a copy of the public code could look the same.

In the campaign repositories that were read, the `__init__.py` file of the tool's own folder contains `sys.stdin.buffer.read()`. Honest programs can use that call too, so it is a reason to read the file and not a verdict.

## Payload comparison

Apiiro and ArchLinuxAddict report that MIOU's swapper uses the same file name, folder, Windows class number and version text that were found in the `lighter-points` loader and DLL. All of that was public before the `lighter-points` DLL's build date, and most other traits differ.

| Trait | MIOU swapper (published reports) | lighter-points DLL (verified here) |
|---|---|---|
| Size | 35 to 45 KB | 889,856 bytes |
| Language | small native DLL | Rust |
| Wallets | 23, one per chain | 7, none of them in MIOU's list |
| Choice of wallet | by coin | by a number worked out from the copied address |
| Name of its lock | `Local\{8F6E2A14-C9D1-4bdd-B8CF-92F04E6B3E9F}` | `Local\msedgeview_clip_watch` |

The DLL carries, lightly masked, the eight text strings of a detection rule that Apiiro published for MIOU, in the rule's order. The program builds that list and never reads those eight entries. My reading is that somebody with MIOU's own source code would probably not carry them unused, while somebody imitating MIOU might. The rule was written for MIOU's swapper, so the strings probably occur there too, and the maker could have worked from a sample and not from the rule. I compared my file with published descriptions and not with a MIOU sample, so a copy is likely but not proven.

## The money

On most blockchains every payment to a wallet stays readable, with its time and its amount, and the figures below come from those records.

### Money in

MIOU's 23 published addresses all come from one build, and eight of them show activity. Another 13 were empty, and two (Monero and Zilliqa) could not be checked. Payments have come in since February 2026, and the latest one seen came on 2026-12-21.

The count leaves out the operator's own swaps, very small payments and some others. That leaves 1,007 payments of 1 dollar or more from 792 addresses, worth 87,783 dollars on the day they were paid.

![column chart of dollars per month\, with peaks in june\, october and november that come from the five largest payments](images/497d6273e87e.png)

*Payments of 1 dollar or more to MIOU\'s 23 published addresses\, at the price on the day\, drawn from the payment ledger of this case*

Don't read that as a sum stolen from victims, because the chain shows that a payment came in and not that the payer was tricked. One payment of 27,170 USDT, a coin meant to be worth one dollar, came in on 2026-11-18 and makes up almost a third. Any of the five largest could be the operator's own money. Without those five, the payments come to 36,853 dollars in all.

About half of all payments are 10 dollars or less, which looks like many people losing small sums.

![column chart of payment sizes\, with 314 payments of 1 to 5 dollars and 183 of 5 to 10 dollars](images/b796cf366dc4.png)

*The same 1\,007 payments sorted by size\, drawn from the same ledger*

Three companies had counted earlier, and the figures here come out close to those of StepSecurity and Apiiro. StepSecurity puts the payments between 2026-11-16 and 2026-12-04 at about 29,200 dollars, and the count here is 29,337. It also writes that Apiiro traced about 49,900 dollars up to 2026-11-16. The count here is 49,582 for that time at the prices of that day, or 58,110 at the price on each payment's own day. OpenSourceMalware reports about 114,500 dollars in five of the wallets. That probably includes the operator's own swaps described below, so part of it is counted twice.

### Money out

For most of the year the operator did little with the money. In June, October and November, coins worth 46,875 dollars were swapped into DAI, another coin meant to be worth one dollar, and came back as 46,483 dollars to MIOU's own Ethereum wallet. Public records tie three of those five swaps to a MIOU wallet at both ends, so one party very probably controls MIOU's wallets on four blockchains, TON, TRON, Litecoin and Ethereum. These swaps are left out of the takings, because counting them would count the same money twice.

![flow chart from eight groups of wallets to 45\,347 dollars emptied in december\, 8\,400 sent on through a bridge\, 33\,360 left over](images/12ada20a7fda.png)

*The money by blockchain on the left and what became of it on the right\, drawn from the same ledger*

The 27,170 USDT arrived on 2026-11-18 at 10:11:39 UTC and left TRON at 10:23:48 together with older money, and it was in DAI at 10:27:23. StepSecurity reports that Apiiro had told the issuers of USDT and USDC about these wallets on 2026-11-17 and 2026-11-18. Those issuers can freeze a balance, and DAI has no company that can. The timing fits a reaction to that report, but it doesn't prove one.

Twice, in June and in August, 4,200 dollars left the Ethereum wallet and went on through Relay, a service that moves money between blockchains.

### December 5

StepSecurity published its article on 2026-12-04, and the next evening the wallets were emptied of nearly all their dollar coins. The first transfer left at 23:07 UTC and the last at 00:37, and 45,347 dollars went out in that time. Three transfers made up most of it, of 12,000, 11,400 and 11,301 DAI. One small transfer of 292 USDT came back and was sent out again.

![step chart that rises from 0 at 23\:07 to 45\,347 dollars at 00\:37 utc\, with three steps of over 11\,000 dollars](images/46de63e7274a.png)

*Running total of the transfers out of the MIOU wallets\, drawn from the same ledger*

Each of the 18 transfers went to a different address, and most of the money moved on within hours into busy collecting wallets that have no public name. They look like the wallets of a service that holds money for its customers, and such a service may know who the customer is. The timing fits a reaction to the article, but that is not proven.

The Bitcoin, the Litecoin and the main coins of Solana and Ethereum were left where they were. Everything still in the wallets was worth about 23,047 dollars on 2026-12-22, nearly all of it in those four coins. The wallets still receive money, and eight more payments worth 238 dollars arrived after the emptying. A computer that still carries this program can therefore still send its owner's money there.

### Unexplained wallet

Between 2026-03-26 and 2026-04-03 the MIOU wallets paid `0xf6ae42786c768cb2dd6e28955b8e838f66d427b4` four times, on Ethereum and BNB Chain, about 95 dollars in all. Most of the payments were close to half of what had just come in.

The wallet likely belongs to a partner or is the operator's own second one, but which of the two is not known and neither is proven. The sums are tiny, the halves could be chance, and the wallet could belong to somebody with no part in the theft. The money that came in before the first two payments was probably not a swapped address either and looks like the use of a stolen key.

### Lighter-points wallets

No victim payment to the seven `lighter-points` wallets was seen up to 2026-12-22 on the chains and tokens that were checked. Five of the seven were given their opening funds close together on 2026-12-18, which suggests one person prepared them.

On the chains that were compared, no payment between the two sets of wallets was found, which gives no support to one operator behind both but doesn't rule it out.

## Operators unknown

It is not known who runs either of them, but the two look like separate operators, which is likely though not proven.

For `lighter-points`, the code in the GitHub repository names the download server. The certificate for that server name is valid from 2026-12-18 07:02 UTC, about an hour before the repository was created. The same server also hosts online shops for peptides and a control panel. It's likely that one operator is behind the shops and the malware, but the server could also be resold or broken into. Nothing in the shop pages that were read mentions the malware.

For MIOU, the shared key, the shared loader design and the returning commit job point to one campaign. Whether that is one person, a group or a paid service is not known.

## Infrastructure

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

### Reach

It is not known how many people installed `lighter-points-mcp` or ran a MIOU tool. The public download counter showed 196 downloads of the package, but that includes scanners and mirrors and is not a count of victims. The payer count for MIOU's wallets, 792 addresses, is not a count of victims either, because one service can pay for many people and a payer may not have been tricked. Stars and forks are not a measure, since the campaign seems to make its own.

## Detection

None of these was observed on a victim's computer, and the last column says where each one comes from.

| Behaviour | Where to look | What it looks like | Basis |
|---|---|---|---|
| A fake Edge file | `%LOCALAPPDATA%\Microsoft\EdgeWebView` | `msedgeview.dll` | reported by Apiiro for MIOU and Amazon Inspector for lighter-points |
| Start at login | Registry, `HKCU\Software\Classes\CLSID\{AAA288BA-9A4C-45B0-95D7-94D524869DB5}\InprocServer32` | the entry points to that DLL | read in the loader, also reported by Corgea |
| The swapper is running | Named locks (mutexes) | `Local\msedgeview_clip_watch` | verified in the DLL, also reported by Amazon Inspector |
| The payload is fetched | DNS and proxy logs | `lp[.]78[.]17[.]213[.]106[.]sslip[.]io` | host verified |
| A MIOU loader asks for its program | DNS and proxy logs | `api[.]failproxy[.]space` or `api[.]nailproxy[.]space`, paths `/api/v1/auth/session` and `/api/v1/data/sync` | host names decoded here, paths read in four loaders and reported by Apiiro |
| A newer MIOU loader is running | Named locks (mutexes) | `Local\4fa504e8-1d87-5f17-8dc8-4d7649d6d1d7` | verified in one loader |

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

## Background

Others published both of these earlier, and the credits below say who. This page claims no discovery, and I read the loaders, the `lighter-points` DLL and the public payment records myself.

## Unknowns

The DLL and the MIOU loaders were read without running them. Only the code of the GitHub repository was read by hand, not that of the PyPI package. The sandbox run of version 1.0.1 on 2026-12-18 did not show what it does on Windows, and it may also have fetched an earlier build than the one described here. What the DLL does on a real computer is taken from its code and from the reports credited here.

MIOU's current program was not obtained, the two swappers were not compared byte for byte, and what else its server hands out was not seen. The number of live repositories is an estimate from a sample. Only the wallets of one MIOU build were traced, so the real takings may be higher, and money taken with stolen passwords or keys would mostly go elsewhere. Some payments may be missing from the figures, and it is not known who is behind either campaign or how many people lost money.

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
- The seven wallets, the unexplained wallet and MIOU's servers are given in the text above and have no row either.
- The file `index.bin` was downloaded on 2026-12-22, and the server may hand out another build later, so a different hash does not rule it out.

## Indicators

You can find all 16 indicators for this case in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 13 |
| lure repository owner address (may belong to a victim) | 2 |
| next-stage host | 1 |

## Files

| SHA-256 |
| --- |
| `e660ebe9f78fee864dded8ec44ce673c66785643d71b8cb2f0f63cb80eb5a170` |
| `1b529408ffcff5098e75aba50dc1656298efa1e3f2d967148a0dff85eafb9f79` |
| `91875439e73b6a8dd5cbfbbb8c1ffecdee9e99e89e8daa46ba5e32aa709197f7` |
| `40e52f645b48a47011c00c3abef4bcf8c65fcd5345d2074709865bcbbc246315` |
| `5c3e749b1bb46516c4e77586f099c653ac9877171661292a6e9a6f114295aa65` |
