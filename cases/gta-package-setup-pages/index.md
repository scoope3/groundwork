# Fake GTA 6 Downloads on GitHub Lead Through a "Package Setup" Page to a ZIP File

Category: infrastructure-setup-patterns  
Published: 2026-12-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/gta-package-setup-pages

Somebody looking for GTA 6 on PC finds a GitHub page with a download button. The button opens a second page that looks like GitHub, shows a short progress list under the words "Preparing your package" and then starts a download without another click. The file is a ZIP of 118 to 130 MB with two files in it, `setup.exe` and `data.bin`. `setup.exe` is a 64-bit Windows program written in Go. It was not run, and what it does is not known.

Mavic-Pro described the same "Package Setup" page on 2026-12-20 in the public collection full-auto-malware-feed, there as the target of 25 GitHub organisations that offer game cheats. That report names the address hidden in the page and did not visit it. The GTA 6 pages lead through the same page, and on 2026-12-27 a sandbox followed the address to the ZIP file.

![hand\-drawn diagram from a github profile page over a redirect host and a fake github page to a zip file on the visitor\'s computer](images/5edb4ef24bae.png)

*The way from a GitHub page to the ZIP file\, drawn from the sandbox visits of 2026\-12\-27 and 2026\-12\-29*

## The lure

The GTA 6 pages are mostly profile pages of GitHub organisations that were made for this one purpose. A visitor sees the name of the game, a description, often a list of system requirements, and a link or button for the download.

62 repositories made between 2026-12-10 and 2026-12-27 carry a link that ended on the "Package Setup" page in the sandbox, and these 62 are listed in the indicator file of this case. With the repositories that use the same link hosts or short links, or were filled by the same accounts, there are 118, and most of the links in the others were not opened. Six older repositories, made between 2026-11-21 and 2026-12-01, link straight to `hzwbl[.]com/s/file` and are not counted in the 118. The commit lists name 26 accounts for 115 of them, and a single account filled 20 organisations within 22 minutes.

## The page

The button opens a redirect host, on many pages through a link host or a public short link first, and the redirect host sends the browser to GitHub Pages. The page therefore stands under `github[.]io`, a name that belongs to GitHub and carries many honest project pages.

![dark page that looks like github with a progress list named package setup and the words preparing your package marked](images/163e8069c9c2.png)

*The page in the sandbox after its two steps\. The red box marks the words shown while the download starts\. Box added*

The page has no form and asks for nothing. Its script holds the next address as base64, decodes it with `atob`, ticks off the two steps "Start setup" and "Setup is ready" and calls `window.location.replace` with the result:

```
const targetUrlBase64 = 'aHR0cHM6Ly9jeW50aGlhLWhheW5lcy5jb20va2wvZHlodWl5aW5nMw==';
const targetUrl = atob(targetUrlBase64);
```

Decoded, this is `cynthia-haynes[.]com/kl/dyhuiying3`. Three copies of the page were read on 2026-12-27, and each has its own ending in that place: `stealth-jet`, `dyhuiying3` or `Delta-Ruby`.

![code editor with javascript lines\, a base64 value at the top and a location replace call at the end marked](images/70b72120afab.png)

*Parts of the page\'s script\, own line numbers\. Red bars\: the hidden address and the line that opens it\. Bars and notes added*

A public scan of 2026-11-27 holds a "Package Setup" page on another `github[.]io` name, and it differs from the copy of 2026-12-22 in one line, the encoded address. In November that line led to `sh-mylike[.]com/kl/dyhuiying3`, with the same ending as in December. The November scan also ended in a ZIP file, sent by `yingjiesh[.]com`.

## The download

`cynthia-haynes[.]com` answers with a redirect to `nfduewjg[.]one/gd?t=` and a token that is different each time. That host sends the ZIP file. All three endings gave the same pair of names, `data.bin` and `setup.exe`, but each ZIP has its own size and hash. The hashes also change with time. Early on 2026-12-29 the three endings sent files of exactly the same sizes as two days before with three new hashes. Two of them were asked again later that day and sent larger files with new hashes. The hash of one download therefore does not find the next.

![bar with a thin part for setup\.exe and a long part for data\.bin above a table of three zip files with size and hash](images/7ae72160ef8e.png)

*The two files of one ZIP drawn to scale\, and the three ZIP files of 2026\-12\-27*

In the ZIP from `stealth-jet` of 2026-12-27, `setup.exe` has 2,820,048 bytes and `data.bin` 124,857,600, so nearly all of the download is `data.bin`.

The three ZIP files fetched early on 2026-12-29 were read with analysis tools and not run. Of the two larger ones only the file names were listed. `setup.exe` is a 64-bit Windows program written in Go, and its own functions are unusually large, which is probably obfuscation. `data.bin` looks like random data from the first to the last block, so it is probably encrypted. What it is for was not found.

## Infrastructure

### Redirect and download hosts

| Host | Role | Registered | First seen | Last seen |
|---|---|---|---|---|
| `quexhv[.]rest` | redirect at `/s/file` | 2026-11-29 | 2026-12-10 | 2026-12-29 |
| `dyhuiying[.]com` | redirect at `/s/file` | 2011-12-28 | 2026-11-12 | 2026-12-27 |
| `hzwbl[.]com` | redirect at `/s/file` | 2009-01-13 | 2026-11-21 | 2026-12-29 |
| `cynthia-haynes[.]com` | address hidden in the page, `/kl/` | 2012-02-07 | 2026-12-13 | 2026-12-29 |
| `nfduewjg[.]one` | sends the ZIP file, `/gd?t=` | 2026-11-28 | 2026-12-27 | 2026-12-29 |
| `sh-mylike[.]com` | address hidden in the page of November, `/kl/` | 2015-01-14 | 2026-11-24 | 2026-12-07 |
| `yingjiesh[.]com` | sent a ZIP file in November, `/gd` | 2013-01-29 | 2026-11-27 | 2026-11-27 |

`cynthia-haynes[.]com` reads like the name of a person. The domain is from 2012 and its registration record changed on 2026-12-12, one day before the first public scan with a `/kl/` address. It was probably bought or taken over, and the name says nothing about who runs it now. `dyhuiying[.]com`, `hzwbl[.]com`, `sh-mylike[.]com` and `yingjiesh[.]com` are old names too, so the age of a domain is no sign that it is safe here. How they came into this chain is not known, and an earlier owner may have nothing to do with it. The registry records show the last two on hold on 2026-12-27.

![hand\-drawn diagram with one server address in the middle and boxes of host names around it](images/79e43ec2e9c0.png)

*Names that answered from the server\, by day\. For dyhuiying\[\.\]com and hzwbl\[\.\]com this is inferred from the addresses contacted*

In the sandbox `quexhv[.]rest`, `cynthia-haynes[.]com` and `nfduewjg[.]one` answered from `2[.]26[.]172[.]85`. `dyhuiying[.]com` and `hzwbl[.]com` did too, because the only other addresses contacted on those visits belonged to the link in front and to GitHub Pages. The public scans of that address lead to more names. `sh-mylike[.]com`, the address in the page of November, was there on 2026-11-29 and 2026-12-07. On 2026-11-24 it had stood on another server and already used the endings `dyhuiying3` and `Delta-Ruby`. `shenzhenzhuce[.]com` answered from `2[.]26[.]172[.]85` on 2026-11-24 at `/gd?t=`, the path of the December download, so it probably belongs to the chain as well.

`kerodef[.]com` stood on the same address in public scans from 2026-12-11 to 2026-12-25 and in the sandbox on 2026-12-27. Four GTA 6 pages of 2026-12-27 hide a link to `kerodef[.]com/s/org`, but in the sandbox that link ended on `beget[.]com/ru/404`, the error page that scanners get from the redirect hosts, so what it leads to is not known.

### Pages on GitHub

| Page | Hidden address | Seen |
|---|---|---|
| `tgnllqvbzqhl[.]github[.]io/dyhuingrealnew/` | `sh-mylike[.]com/kl/dyhuiying3` | 2026-11-24 to 2026-11-27 |
| `xmwtlhckgvvu[.]github[.]io/dhyun/` | `cynthia-haynes[.]com/kl/dyhuiying3` | 2026-12-22 to 2026-12-27 |
| `epkjgpjmwyoe[.]github[.]io/ruby/` | `cynthia-haynes[.]com/kl/Delta-Ruby` | 2026-12-21 to 2026-12-29 |
| `windowcodesplit[.]github[.]io/uaplunkz/` | `cynthia-haynes[.]com/kl/stealth-jet` | 2026-12-27 to 2026-12-29 |

### Link hosts

Part of the GTA 6 pages put one more host in front: `buildledger[.]dev`, `cutl[.]lol`, `dwfile[.]my`, `elqor[.]cc`, `fstlk[.]cc`, `gozip[.]lol`, `tini[.]my` and `uplora[.]link`. Whether they belong to the attacker or to a link service that others can use too is not known, so they stand in none of the tables here.

The registration times suggest that several were bought together. `cutl[.]lol`, `gozip[.]lol` and `fstlk[.]cc` were registered in the same second on 2026-12-17, and `elqor[.]cc` and `uplora[.]link` in the same second on 2026-12-19. GTA 6 pages with links to the last two were made less than five hours later. `buildledger[.]dev` and `gozip[.]lol` answered from one address in the sandbox, and the link opened on each led to `dyhuiying[.]com/s/file`. A link service that keeps buying fresh names for its customers would leave the same signs.

No public scan exists for any of the eight, their front pages were not opened, and the only links known are those of the GTA 6 pages and of the cheat pages in Mavic-Pro's report.

The GTA 6 pages also use `is[.]gd/ykaYN1`, `u[.]to/jjLkIg` and `tinyurl[.]com/3fcza4s9`. These three services are open to everybody, so only the full link is a sign of this chain. Two more links, `bit[.]ly/4m1MmNr` and `bit[.]ly/4ADvG2B`, stopped in the sandbox on a page of Bitly that names `hzwbl[.]com/s/file` as the target.

## Scanners

Public scanners mostly see an error page. Of the 13 public scans found on 2026-12-27 that asked `quexhv[.]rest`, `dyhuiying[.]com` or `hzwbl[.]com`, eleven were passed on to `beget[.]com/ru/404`, an error page of a hosting company, one ended without an answer and one reached the "Package Setup" page. The two scans of `cynthia-haynes[.]com` got a 404. The sandbox came through to the ZIP file on 2026-12-27. What decides who gets through is not known, but an error in a scan does not clear these hosts.

Six of the hosts were already on public lists. `cynthia-haynes[.]com`, `nfduewjg[.]one` and `sh-mylike[.]com` are on the URLhaus list, seen in a public copy, and `quexhv[.]rest`, `dyhuiying[.]com` and `hzwbl[.]com` are in the blocklist collection CombinedPrivacyBlockLists by bongochong.

![hand\-drawn diagram\, eleven of thirteen public scans end on an error page\, the sandbox reaches the zip file](images/4590263ca7b9.png)

*What public scanners got from the three redirect hosts\, and what the sandbox got*

## Timeline

![bar chart of pages a day from december 10 to 27 with most of them on december 20\, 22\, 25 and 26](images/4ab82e8ba922.png)

*The 118 counted pages by the day they were made\, in UTC\. Six older pages\, 21 November to 1 December\, are not in the chart*

The oldest GTA 6 page with a link to one of the redirect hosts was made on 2026-11-21 and points to `hzwbl[.]com`. `quexhv[.]rest` follows on 2026-12-10, most of the link hosts on 2026-12-20 and the three short links above on 2026-12-22. The newest page that leads to one of these hosts was made on 2026-12-27, and on 2026-12-29 `quexhv[.]rest` and `hzwbl[.]com` still led to the "Package Setup" page and `cynthia-haynes[.]com` still led to a ZIP file. `dyhuiying[.]com` reset the connection that day.

## Recap

1. A GitHub page offers GTA 6 for PC and carries a download link.
2. The link leads, often over a link host or a short link, to a redirect host with the path `/s/file`.
3. The redirect host sends the browser to a fake GitHub page named "Package Setup" on GitHub Pages.
4. The page decodes an address with `/kl/` and opens it without a click.
5. That address redirects to `nfduewjg[.]one/gd?t=`, which sends a ZIP file with `setup.exe` and `data.bin`.

## Detection

These rows are experimental. They rest on the pages, the redirects and the file lists that were read, and none was tested on events from this malware. Nothing here covers what happens after `setup.exe` starts.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 15 | Contents | `HostUrl=` with `nfduewjg[.]one/gd?t=`, if the browser records where a download came from |
| Sysmon | 11 | TargetFilename | `\setup.exe` and `\data.bin` in the same new folder within a minute. Honest installers can look the same, so this is only a lead |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | QueryName | `quexhv[.]rest`, `dyhuiying[.]com`, `hzwbl[.]com`, `cynthia-haynes[.]com`, `nfduewjg[.]one`, `sh-mylike[.]com`, `yingjiesh[.]com`, and likely `kerodef[.]com` and `shenzhenzhuce[.]com` |
| Sysmon | 22 | QueryName | `windowcodesplit[.]github[.]io`, `xmwtlhckgvvu[.]github[.]io`, `epkjgpjmwyoe[.]github[.]io`, `tgnllqvbzqhl[.]github[.]io` |
| Sysmon | 3 | DestinationIp | `2[.]26[.]172[.]85` |
| Proxy, W3C format | none | cs-host | the names of the rows above |
| Proxy, W3C format | none | cs-uri-stem | `/s/file` or a path that begins with `/kl/`, on one of these names |
| Proxy, W3C format | none | cs-uri-stem, cs-uri-query | `/gd` with a query that begins with `t=`, answered with `application/zip` |

## Defense

**If you downloaded the file**

- Delete the ZIP file and do not start `setup.exe`.
- If you started it, take the computer off the network. From another device, change the passwords that were stored on it and sign out of all sessions. This is caution, because what the program does is not known.

**For defenders**

- Block the redirect and download hosts and the server above. Block the four GitHub pages by their full names, since `github[.]io` itself serves many honest projects.
- Search the proxy log for the order `/s/file`, a `github[.]io` page, `/kl/`, `/gd?t=`. It stayed the same while the names changed.
- Treat an error page in a public scan of these hosts as no answer.

**If you look for a game on GitHub**

- An organisation that is a few days old and holds nothing but a profile page with a download button is a warning sign, whatever its name says.
- GitHub shows no "Package Setup" page of this kind before a download. A real release downloads from the project's own page on `github.com`.

## Downloaded files

| Day | From | What | SHA-256 |
|---|---|---|---|
| 2026-12-27 | `cynthia-haynes[.]com/kl/stealth-jet` | ZIP, 127,677,888 bytes | `3724f3684f3d62b195bdfa37a01cbccc64771240fcc79d7ae179b24ceae7382d` |
| 2026-12-27 | `cynthia-haynes[.]com/kl/dyhuiying3` | ZIP, 127,673,280 bytes | `d05aaa17cc13ea01248ae6def8ecdbb6c86e4c3facd2e1cede9a60e2c0079fcf` |
| 2026-12-27 | `cynthia-haynes[.]com/kl/Delta-Ruby` | ZIP, 117,668,672 bytes | `35d491b5286a4f893477ce1f16156e6369c285fb631eb8e298f5dcf97db6cafd` |
| 2026-12-29 | `cynthia-haynes[.]com/kl/stealth-jet` | ZIP, 130,241,456 bytes | `27e44d04ce0799e30d0ffebf1577e75b99ae3b08b6007c03f2fa29aa78431877` |
| 2026-12-29 | `cynthia-haynes[.]com/kl/dyhuiying3` | ZIP, 130,261,424 bytes | `70c1da74a1055ecffd1652c7e019191e315586e81c4c6246929810c87b4492a9` |
| 2026-12-29 | `cynthia-haynes[.]com/kl/stealth-jet` | ZIP, 127,677,888 bytes | `f034cfcfcf30e65a68fe474e523c4289604b67956c2f8c2f095c2d81238ff6bd` |
| 2026-12-29 | `cynthia-haynes[.]com/kl/dyhuiying3` | ZIP, 127,673,280 bytes | `403d5ef0b59c1879c9fd5351ee02f18c02df8658930fe6c26e3dd1ee1dfe4993` |
| 2026-12-29 | `cynthia-haynes[.]com/kl/Delta-Ruby` | ZIP, 117,668,672 bytes | `cbb3f350071573207d31f230d45d06f15be02dbb9f8f4b99c115e5602c3281ee` |
| 2026-12-29 | the ZIP file `f034cfcf...` | `setup.exe` | `0e1f8d9a3ddd5d32f1e14c987d316184097e17cdb96433e603741f12f5439eb2` |
| 2026-12-29 | the ZIP file `403d5ef0...` | `setup.exe` | `b8c33e81ab769009c05045fb6fcc246446b288a2f1f24fc6728fe10950b87f92` |
| 2026-12-29 | the ZIP file `cbb3f350...` | `setup.exe` | `ed21ba6b8a668121cfa8e07249ec77590e22de726a17ad2fe698d91b4e288784` |
| 2026-12-22 | `xmwtlhckgvvu[.]github[.]io/dhyun/` | "Package Setup" page | `3dc1e90f266678a9e2a6d0ba81c9e674aa6cd6507e02c5b807a3a558e96dae6b` |
| 2026-11-27 | `tgnllqvbzqhl[.]github[.]io/dyhuingrealnew/` | "Package Setup" page | `25cc1241aa8058386a67f7be3cdda8f999ea5bf042035e1220160bde9874163b` |

## Unknowns

What `setup.exe` does and what `data.bin` holds is not known. Neither file was run, and the reading of `setup.exe` gave no answer. The ZIP file of November was not fetched, so whether it held the same pair is open.

Nothing here shows who runs the chain. One operator behind the redirect hosts, the page and the server is likely, given the shared address, the same paths and two copies of the page from different months that differ in one line. 16 more GTA 6 pages of 2026-11-29 link to `shanxisaide[.]com/s/file`. The path is the same, but no visit reached a page or a file from there, so they are not counted here. Other fake GTA 6 downloads on GitHub lead to other hosts and files, and no firm tie between them and this chain was found.

How many people downloaded the file is not known.

## Notes

- First and last seen are the days of a public scan, of a GitHub page with the link, or of the sandbox visit. A host can have been in use for longer. For `sh-mylike[.]com` the first day is the first scan with a `/kl/` address, and a scan of 2026-11-05 shows only its front page on another server.
- The links were opened in a sandbox, and no downloaded program was run.
- The report by Mavic-Pro carries the hash of the "Package Setup" page, and the copy in the public scan of 2026-12-22 has the same one.
- Times are UTC.

## Indicators

You can find all 72 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `quexhv[.]rest` | domain | lure page download host |
| `dyhuiying[.]com` | domain | lure page download host |
| `hzwbl[.]com` | domain | lure page download host |
| `cynthia-haynes[.]com` | domain | lure page download host |
| `nfduewjg[.]one` | domain | lure page download host |
| `sh-mylike[.]com` | domain | next-stage host |
| `yingjiesh[.]com` | domain | next-stage archive host |
| `windowcodesplit[.]github[.]io` | domain | fake download page site |
| `xmwtlhckgvvu[.]github[.]io` | domain | fake download page site |
| `epkjgpjmwyoe[.]github[.]io` | domain | fake download page site |

The 62 lure repositories are listed only in [indicators.csv](indicators.csv).

## Files

| SHA-256 | What it is |
| --- | --- |
| `3724f3684f3d62b195bdfa37a01cbccc64771240fcc79d7ae179b24ceae7382d` | archive |
| `d05aaa17cc13ea01248ae6def8ecdbb6c86e4c3facd2e1cede9a60e2c0079fcf` | archive |
| `35d491b5286a4f893477ce1f16156e6369c285fb631eb8e298f5dcf97db6cafd` | archive |
| `3dc1e90f266678a9e2a6d0ba81c9e674aa6cd6507e02c5b807a3a558e96dae6b` | (see the text) |
| `25cc1241aa8058386a67f7be3cdda8f999ea5bf042035e1220160bde9874163b` | (see the text) |
| `f034cfcfcf30e65a68fe474e523c4289604b67956c2f8c2f095c2d81238ff6bd` | archive |
| `403d5ef0b59c1879c9fd5351ee02f18c02df8658930fe6c26e3dd1ee1dfe4993` | archive |
| `cbb3f350071573207d31f230d45d06f15be02dbb9f8f4b99c115e5602c3281ee` | archive |
| `27e44d04ce0799e30d0ffebf1577e75b99ae3b08b6007c03f2fa29aa78431877` | archive |
| `70c1da74a1055ecffd1652c7e019191e315586e81c4c6246929810c87b4492a9` | archive |
| `0e1f8d9a3ddd5d32f1e14c987d316184097e17cdb96433e603741f12f5439eb2` | (see the text) |
| `b8c33e81ab769009c05045fb6fcc246446b288a2f1f24fc6728fe10950b87f92` | (see the text) |
| `ed21ba6b8a668121cfa8e07249ec77590e22de726a17ad2fe698d91b4e288784` | (see the text) |
