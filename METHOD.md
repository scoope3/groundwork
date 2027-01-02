# Method

What the columns in the published files mean, and how much each kind of evidence can show.

## Publishing

Hosts, servers and packages are reviewed one by one before they go in. Some repositories that lead to an accepted host are published automatically, so not every repository row had its own review. Nothing is attributed to an operator automatically.

The first publication of a case is a manual decision. Cases that turned out to be noise are left out.

## Evidence scope

| Scope | What it can establish |
| --- | --- |
| operator | two things are tied by something a person controls, such as a host or a key. It does not say who that person is, and it does not show that everything in a case belongs to one person or group |
| kit | two things run the same software or kit, which does not by itself mean the same operator |
| context | the claim is more plausible, but on its own links nothing |

The case page shows enough of the signals behind a row to judge it. Kit or context evidence alone is not enough to tie anything to an operator.

## Case pages

A case page lists the indicators of the case in a table with their type and role. Host names, IPv4 addresses and web addresses are defanged there, a lure repository is shown as `owner/name`, and some types are written in plainer words than in the files, such as "wallet address" for `crypto_address`. The roles are explained in the table under "Indicator columns". The table does not show whether a repository is still online.

E-mail addresses are never in the table, because they may belong to victims. Lure repositories are left out when a case has more than 50 of them. A value that is very long or has unusual characters is left out too, and the table ends after 200 entries. The page says how many of each kind it leaves out. Every indicator is in `indicators.csv`, where it has a row with its scope, evidence type and `description` sentence.

Scripts and programs are read as code. Where a sample was run in a sandbox, the page says so. Servers of the attackers are not contacted beyond fetching a page or file.

## Detection rules

The Detection section of a case page lists artifacts by log, event ID, field and value, and some pages also carry Sigma rules. The rows and the rules are made from commands, scripts and program code that were read for the case. Some rows also rest on sandbox runs, on public records or on reports by other researchers, who are credited on the page. A rule that looks for text in a command or a script is matched against those collected texts, and a rule for another log, such as the registry, rests on the code alone. Every rule is then run over ordinary scripts and over events recorded on ordinary Windows computers, to see what it hits there by mistake. None of these steps shows that a rule fires during a real attack, so a rule keeps the status experimental until it is proven on recorded events of the behaviour it describes.

## Indicator columns

Each case directory holds `indicators.csv`, the full current list of what is published for that case. The first four columns name the indicator and the evidence behind it. The next six describe the indicator, and they come only from accepted evidence of that case, except the repository status that `details` can end with. A row with no accepted evidence of a type listed below has those six cells empty. The last column, `source_detail`, is about the repository's README and is described under "Source".

| Column | Meaning |
| --- | --- |
| type | The kind of indicator, one of domain, ip, package, publisher_account, url, email, asn, contract_address or crypto_address. |
| value | The indicator itself, written in full, with hostnames left undefanged in this file. |
| evidence_types | The evidence types behind the row now, separated by semicolons when there are several. |
| scopes | The scopes of that evidence (operator, kit or context), separated by semicolons when there are several. |
| role | A fixed name for what the indicator does in the case, taken from the table below for each evidence type. |
| description | A fixed sentence for each evidence type, taken from the table below and never from text an attacker wrote. |
| linked_to | The host name of another indicator in the same file that this one points at, or for an email address the lure repositories whose commits carry it, filled only as described below. |
| recorded | The day the earliest observation behind the row was recorded, as a UTC day. |
| details | A short list of `key=value` pairs separated by semicolons, with only the keys listed below. |
| source | One or more fixed words for the kind of material the indicator was read from, as listed under "Source" below, or empty. |
| source_detail | A short list of `key=value` pairs about a read of the repository's README, with only the keys listed under "Source" below. |

`recorded` is not a sighting. Many rows can share one day, because they were recorded together.

For a lure repository, `linked_to` can hold the delivery host recorded for it in the evidence. When the repository's README names no host, it can hold the lure page download host that a link in the README or in the notes of a release leads to, directly or through a web page. For a dead-drop page it can hold the command-and-control host that the page's encrypted value decrypts to. For a lure repository or a dead-drop page the cell only ever holds a host name, and it is filled only when that host is itself a row of the same file with the matching evidence type.

For an email address it holds the address of the lure repository whose commits carry it, matched by the repository id on record for that row (described under the status words below), and only when that repository is itself a row of the same file. Several repositories are joined with ` | `, and in every other case the cell is empty and the sentence says nothing about a link. A dead-drop value that decrypts to an IP address or to anything else that is not a host name gives no link. A row that carries two evidence types that could each hold a link has no link at all, except an email address, which keeps its repositories.

When a linked host is taken back, the link and its sentence leave the rows that named it at the next publication. When a lure repository is taken back, its link leaves the email address row at the next publication, and when it was the last published repository on record for that address, the address leaves the list with it. The daily files of earlier days are not rewritten, so they still hold the address.

| Evidence type | role | description | details keys |
| --- | --- | --- | --- |
| lure_repo | lure repository | "GitHub repository recorded as a lure for the delivery host in linked_to" when `linked_to` is filled with a delivery host, "GitHub repository with a link that leads directly or through a web page to the download host in linked_to" when it is filled with a lure page download host, and "GitHub repository accepted as a lure of this case" when it is empty | owner_account_created, status, status_since |
| lure_delivery_domain | delivery host | "Domain that lure repository READMEs named as the place to download from" | registered, registrar |
| lure_page_host | lure page download host | "Download host that a link in a lure repository leads to directly or through a web page" | registered, registrar |
| lure_page_site | fake download page site | "Site with fake download pages that a link in a lure repository leads to directly or through other pages" | none |
| next_stage_host | next-stage host | "Host the first-stage script fetched its next stage from" | none |
| archive_path_host | next-stage archive host | "Host that public scan records show serving this case's next-stage archive path" | none |
| same_page_host | host with the same page | "Host whose public scan record holds the same main document, byte for byte, as hosts of this case; the match alone does not show that it delivered anything" | none |
| clickfix_page_host | fake plugin page host | "Host that public scan records or a sandbox page load show serving this case's fake plugin page, which copies a hidden install command for you" | none |
| loader_script_host | loader script host | "Host that a lure command of this case fetches its install script from, or that public scan records show serving the same loader paths" | none |
| decoded_server | decoded server name | "Server name decoded from the strings of a program that a loader of this case downloads; its role is inferred" | none |
| installer_host | installer download host | "Host that a script of this case names as the place to download an installer from" | none |
| remote_access_relay | remote-access server | "Server that the remote-access client in an installer of this case is preset to call" | port, contacted_by_me |
| backdoor_c2 | command-and-control host | "Command-and-control host read in the decoded strings of a program that a script of this case downloads and starts" | port, contacted_by_me |
| stealer_c2 | stealer command-and-control host | "Command-and-control host recovered by decrypting a value stored in the sample" | port, contacted_by_me |
| stealer_config_c2 | stealer command-and-control host | "Command-and-control host read in the decoded configuration of the sample" | port, contacted_by_me |
| lure_commit_author | lure commit author address (may belong to a victim) | "Author address on the earliest commit that added the lure command; the address can be forged or the account taken over, so it may belong to a victim" | none |
| lure_repo_owner | lure repository owner address (may belong to a victim) | "Address on a commit that GitHub links to the account that owns the lure repository; it is not known whether this address added the lure, and the account may have been taken over, which was not checked, so it may belong to a victim" | none |
| third_party_c2 | command-and-control host (third-party report) | "Reported in a third-party publication; not verified here" | reported |
| dead_drop | dead-drop page | "Public page holding an encrypted pointer to the command-and-control host in linked_to" when `linked_to` is filled, and "Public page holding an encrypted pointer to a command-and-control host" when it is empty | none |
| resolver_contract | dead-drop smart contract | "Smart contract holding an encrypted pointer to a command-and-control host" | chain, created, selector |
| deployer_wallet | contract deployer wallet | "Wallet recorded as the deployer of a dead-drop smart contract" | chain |
| malicious_package | malicious package | "Package in a public package registry that was found to be malicious by reading its code" | public_record, first_release |

A row with two or more evidence types joins their roles with ` | ` and joins their sentences with ` | `, both in alphabetical order of the evidence type names. A role that two of them share is printed once. When two of those evidence types give the same key, the key is printed once, from the first type in that order whose value has the expected shape.

| Key | Meaning |
| --- | --- |
| owner_account_created | The day the GitHub account that owns the lure repository was created, as recorded with the evidence. |
| registered | The day the delivery host's domain was registered, as recorded with the evidence. |
| registrar | The short name of the domain's registrar, as recorded with the evidence. |
| port | The port number in the server address that was read from the sample, from 1 to 65535. |
| contacted_by_me | This key reads `no`, and it appears only when the evidence says the host was never contacted. |
| reported | The day the third-party publication reported the host, as recorded with the evidence. |
| chain | The name of the blockchain that holds the contract or the wallet, in lower case. |
| created | The day the dead-drop contract was created on its chain, as recorded with the evidence. |
| selector | The four-byte function selector recorded for the dead-drop contract in the evidence, in lower-case hex. |
| public_record | The number of the package's entry in the public OSV database of malicious packages, such as `MAL-2026-1`. |
| first_release | The day the first version of the package was uploaded to its registry, as recorded with the evidence. |

If several evidence rows of one type give the same key, the value comes from the row written latest. The one exception is `contacted_by_me`, and it is printed only when every evidence row of the host that records it, of any type, says the host was never contacted. A key whose stored value does not have its expected shape is left out of the row. Days are printed as `YYYY-MM-DD` exactly as they were stored. A stored day without a time carries no time zone, and a stored time gives its day only when that time is written in UTC. Only a lure repository row can carry a status, and nothing in these columns shows whether the other indicators are still online, which is not checked regularly. Paths, file names and account numbers are left out of these columns.

### Repository status

A lure repository row can end its `details` with two more keys, `status` and `status_since`. They say whether the repository still answered at its address on GitHub when it was last checked.

| status | Meaning |
| --- | --- |
| up | The address answered with the repository id on record, under the same owner and name, ignoring letter case. |
| moved | The repository id on record answered under another owner or name, and the new name is not published. |
| replaced | The address answered with a different repository id from the one on record, or with a repository created after the row was recorded. |
| not_found | GitHub answered "not found", and a later check confirmed it. |
| unverified | The address answers with a repository created on or before the row was recorded, but there is no id on record to confirm it is the same one. |

`status_since` is the UTC day on which the current status was established, and the change itself can be older. For `not_found` it is the day of the check that confirmed it. A row with no `status` has not been given one yet.

The id on record is GitHub's numeric id of the repository. It comes from the row's accepted evidence, when that evidence has one. For a row recorded without an id, it can be the id of the repository that later answered at the address, but only when GitHub reports it was created on or before the day the address was first recorded as a lure. In that case a repository put at the address before the first check cannot be told apart from the original. It is also possible that a row stays without an id.

A status describes the address and says nothing about what the repository holds today. `up` does not mean the lure text is still in the README, and `not_found` does not say whether the owner, GitHub or anyone else removed it. A repository can be made private and public again, so a status is not a reason to stop blocking an indicator. The status keys appear only in `indicators.csv`, and the feed files, the STIX files and the MISP files do not carry them.

### Source

`source` says what kind of material an indicator was read from, and it does not say how that material was found. The cell holds one of the fixed words below, or several joined by ` | ` when the evidence supports more than one. The cell is empty when the accepted evidence of a row does not record what it was read from, so an empty cell says nothing about the row.

| Word | Meaning |
| --- | --- |
| readme command | The indicator is a repository recorded with the delivery host its README named, or a host that lure repository READMEs named as the download place. |
| lure page | The host was read from a web page that a lure repository links to, or from where the repository's link led when it was opened. On a lure repository row, `linked_to` names that host. |
| script read | A retrieved script names paths on this host. |
| sandbox run | The next-stage host was seen on the wire during a run in a sandbox. |
| scan record | The host was seen in public scan records (urlscan.io), either serving the path its row describes or holding the same main document as hosts of the case; no file was retrieved from it here for that row. The row rests on those records alone, also where the case page describes a later download from the host. |
| static analysis | The value was taken from the analysis of a sample, such as an address recovered by decryption or read in its decoded configuration, or a page or contract that the sample reads. For a package it means that the package's code was read. |
| chain record | The value comes from public blockchain records, such as the deployer of a contract. |
| commit record | The address was read from the author field of a commit in a lure repository. |
| third-party report | The value was reported in another researcher's publication and was not verified here. |

For a lure repository, `source_detail` can hold `readme_sha256` and `readme_read`. The first is the SHA-256 of the README found at the repository's address, and the second is the UTC day on which that README was read. The pair is printed only when the README held the row's current `linked_to` host. It describes the README on that day, which can be later than the day the repository was first recorded. When a row has no pair, that says nothing about its README.

## Checks

Some pages and files were opened in an isolated sandbox that records what they do, and others were only read. The recordings are not published.

## Corrections

Mistakes are corrected in place. A retracted indicator leaves `rolling-30d.csv` at the next publication, and the case's `indicators.csv` as long as the case still has other indicators. When every indicator of a case is withdrawn, its page comes down too. The day files (CSV, STIX, MISP) are a dated record of first publication. They normally stay as they are after their own day, but some corrections and the layout change have rewritten earlier day files. Check an old day file, and anything read from the STIX or MISP files, against `rolling-30d.csv` or the case's `indicators.csv`.

## Feed columns

The day CSV files and `rolling-30d.csv` share the seven columns below, and each kind of file then adds columns of its own.

| Column | Meaning |
| --- | --- |
| published_at | The time the indicator was first published for that case, in UTC. |
| entity_type | The kind of indicator, one of domain, ip, package, publisher_account, url, email, asn, contract_address, crypto_address or sha256 (a file hash). |
| value | The indicator itself, written in full, with hostnames left undefanged in the feed files. |
| category | The research category that the case belongs to, as named on the case page. |
| case | The name of the case directory under `cases/` that holds the write-up. |
| evidence_types | The evidence types behind the row, separated by semicolons when there are several. |
| first_seen | The earliest time on record for the entity, in UTC. For a lure repository that is the time it was first recorded. For some other sources it is the first-seen time the source itself reported. |

A day CSV file adds `role`, `linked_to` and `source`, with the meanings given under "Indicator columns". A row first published on or after 2026-11-26 keeps the three cells of the last publication made on its own day, and later publications leave them as they are. `rolling-30d.csv` adds `role`, `description`, `linked_to`, `source` and `details`, and it is rebuilt at every publication, so its cells show each row as it is now. The feed files never carry `status` or `status_since`, and the current status of a repository is in the case's `indicators.csv`. File-hash rows in the feed files have the added cells empty, and the case's `files.csv` describes each file. The STIX and MISP day files are unchanged by these columns, except that an email address carries its `description` sentence there. In the STIX file an email address does not have the `malicious-activity` label, because it may belong to the victim of a taken-over account. A host whose only evidence is a page match or a server name decoded from a program carries its `description` sentence in the STIX and MISP files too, has no `malicious-activity` label, and is not marked for detection in MISP.

Until the layout change of 2026-11-24 the feed files had three more columns about first finding, and every day file in that layout was rewritten once to drop them. On 2026-11-26 every day CSV file published before that day was rewritten once to add `role`, `linked_to` and `source`. Those cells hold the values each row had when the rewrite was made on 2026-11-26, and they are empty for file-hash rows and for rows that were no longer published then. No row was added to or removed from a day file by either rewrite.

## File hashes

A case directory can hold `files.csv`, with one row for each file whose hash is published for the case. Each of these files is part of the attack the case describes, so its hash can be used for detection.

| Column | Meaning |
| --- | --- |
| sha256 | The SHA-256 of the file. |
| kind | A fixed word for what the file is, one of loader script, archive, installer, stealer build or macOS binary, or empty when no fixed word is recorded. The case page shows it under "Type", with "info-stealer program" for stealer build and "macOS program" for macOS binary. |
| delivered_by | The host recorded as serving the file, filled only when that host is a delivery host or next-stage host row of the same case. |
| source | How the file was obtained, one of sandbox run, retrieved script or static analysis (taken out of another file without running it), or empty when no fixed word is recorded. |

`files.csv` has no file names, because a file name is text chosen by whoever served the file. A case page can mention one where that is useful.
