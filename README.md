# groundwork

Published findings from my adversary-infrastructure research. Each case here documents a cluster of lure and stealer infrastructure (repositories, domains, web pages, smart contracts, wallets and commit author addresses) with the evidence that links it, the scope of each piece of evidence, and with the role of each indicator and the day its evidence was recorded.

The tooling that produces these findings is not in this repository.

## What is here

* `feed/` the IOC feed: one set of files per day holding what was first published that day (CSV, STIX-style JSON, MISP JSON), plus a rolling 30-day CSV of what is published now. Every CSV row and every MISP attribute names its case and the evidence types behind it.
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
