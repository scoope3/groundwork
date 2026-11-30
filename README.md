# groundwork

Published findings from my adversary-infrastructure research. Each case here documents a cluster of malicious infrastructure (packages, accounts, domains, hosting) with the evidence that links it, the scope of each piece of evidence, and with the role of each indicator and the day its evidence was recorded.

The tooling that produces these findings is not in this repository.

## What is here

* `feed/` the IOC feed: one set of files per day holding what was first published that day (CSV, STIX 2.1, MISP JSON), plus a rolling 30-day CSV of what is published now. Every row names its case and the evidence types behind it.
* `cases/` one directory per published case, with the write-up, one indicator table, `indicators.csv` with the scope and evidence type of each row and the timeline.
* `CHANGELOG.md` corrections, retractions and re-gradings, dated. If something here turns out to be wrong, that is where it is said.
* `METHOD.md` how a case is built and graded, what the columns mean, and how to consume the feed.

Long-form write-ups of the larger cases are on Substack and linked from each case page.

## Reading a case

Every row of a case's `indicators.csv` names its evidence types and their scope, so you can weigh it yourself. The scope says what a row can prove. Operator-scope evidence can link infrastructure to the same operator, kit-scope evidence can only say two things run the same software, and context evidence supports a claim without linking anything.

A case only reaches this repository after it has run the full path from a scored candidate to a decision I made by hand.

```mermaid
flowchart LR
  seed["seed<br/>scored candidate"] --> opened["auto-opened<br/>two independent sources"]
  opened --> triaging["triaging<br/>I start labelling"]
  triaging --> active["active<br/>links decided"]
  active --> published["published<br/>feed + case page"]
  opened -. "untouched" .-> noise["closed as noise"]
  triaging -. "untouched" .-> noise
```

An operator-level link is never created automatically. It needs accepted operator-scope evidence behind it, and only I can assert one.

Indicators are published only from cases I have decided, after sandbox verification where a package or page was involved. Verification bundles are kept privately, and their SHA-256 hashes are published with the case so an artefact can be requested and checked.

## Using the feed

The CSV and the MISP event import directly into MISP; the STIX bundle imports into OpenCTI and anything that reads STIX 2.1. Everything is TLP:CLEAR unless a case page says otherwise. Attribution statements are mine and are worded as what the evidence supports, never more.

No licence has been chosen yet for the write-ups; the indicator files may be used freely with a link back.
