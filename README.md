# Groundwork

Before anyone gets robbed, there is groundwork.

In June, August and September 2026, GitHub accounts were created in batches. Each got one placeholder repository with a random name and was left alone. From 1 October at the latest, some of them began to promise free copies of paid software, with a line to paste into PowerShell. I don't know whether they were made for this or acquired later. On 21 November, thousands more accounts of the same make were still untouched.

Groundwork is my record of that kind of preparation: what was set up, where it leads when I could follow it, and how the pieces connect. In every case so far, the reader starts at a bait repository on GitHub.

## The layers of groundwork

Not every lure here could be followed through all four.

| Layer | What is in place | What I publish about it |
| --- | --- | --- |
| 1. The bait | A GitHub repository that appears to offer something people search for | The repositories, some commit author addresses, and screenshots of what the reader sees |
| 2. The route | A command to paste, a web page or two, or a share link that passes through ordinary services | Delivery and download hosts, one fake download site, and screenshots of some pages in between |
| 3. The payload | A script or an installer. Going by their code, the ones I could read to the end lead to an information stealer, a program built to take things like saved passwords and wallets | File hashes in two of the three cases, and what the code is built to do |
| 4. The stealer's server | The server address. The Windows builds I read also have a telegra.ph page and a smart contract where they can look up a new one | Servers, lookup pages, contracts, and a wallet that created most of the contracts |

## Cases

* **[Paste one line](cases/windows-defender-cc-lure-repos/index.md)**: most READMEs ask the reader to paste a command into PowerShell. Most of these repositories sit on the batch-made accounts.
* **[One page further](cases/github-lure-page-hops/index.md)**: the README has no command. It links to a web page, and the download sits one or two steps further on.
* **[Through a share link](cases/fake-desktop-app-share-links/index.md)**: most of these repositories pose as the desktop version of a known program. The link passes through one or two ordinary services. On the routes I could read to the end, it finishes in a large ZIP with an installer.

**Next dig:** AI coding tools, the packages they install and the servers they connect to. I am looking for the same kind of groundwork there, and no case about it is published yet.

The tooling that produces these findings is not in this repository.

## What is here

* `feed/` the IOC feed: one set of files for each day with something new, holding what was first published that day (CSV, STIX-style JSON, MISP JSON), plus a rolling 30-day CSV of what is published now. Every CSV row and every MISP attribute names its case and the evidence types behind it.
* `cases/` one directory per published case, with the write-up, a count of its indicators by role, and `indicators.csv` with the scope and evidence type of each row.
* `CHANGELOG.md` corrections, retractions and re-gradings, dated. If something here turns out to be wrong, that is where it is said.
* `METHOD.md` how a case is built and graded, and what the columns and feed files mean.

## Reading a case

Every row of a case's `indicators.csv` names its evidence types and their scope, so you can weigh it yourself. The scope says what a row can prove. Operator-scope evidence ties two things through something a person controls, such as a host or a key, without saying who that person is. Kit-scope evidence can only say two things run the same software, and context evidence supports a claim without linking anything.

I decide by hand when a case is first published. The cases here so far were opened by me or imported from my own research. After that, rows can be added in two ways. I add hosts, servers and most repositories by hand. A standing rule can also add a repository whose README or page leads to a host I have already accepted, and such a row can be published without my looking at it first.

No rule attributes anything to a person or group. The repository rows a rule adds do have operator scope. On such a row that means only that the repository leads to a host I accepted. It does not show who owns the account.

Indicators are published only from cases I have decided to publish. Some pages and files were checked in a sandbox. Many repository rows rest on the text of the README alone. I keep the analysis records privately and do not publish their hashes at present.

## Using the feed

The feed comes as CSV, as a MISP event and as a STIX-style bundle. The indicators in the bundle have no `modified` time, which STIX 2.1 requires, so a strict reader may refuse it. Smart contracts and wallets use a custom pattern. Everything is TLP:CLEAR unless a case page says otherwise. No case here attributes anything to a person or group.

No licence has been chosen yet for the write-ups; the indicator files may be used freely with a link back.
