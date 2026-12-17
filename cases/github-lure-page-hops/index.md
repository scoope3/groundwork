# GitHub Pages Redirect Chains Keep Software Piracy Lures Out of the README

Category: infrastructure-setup-patterns  
Published: 2026-11-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/github-lure-page-hops

Someone looking for a free copy of paid software or a game trainer finds a GitHub repository that appears to offer it. The README carries no command to paste, and its link leads to a web page, with the download sitting one or two steps further on. On one of these routes a page for Mac users offers a command whose script downloads and starts a data stealer. Read in its code, the program asks for the password and copies the keychain, browser data and certain files. A scanner that looks only for commands in the README would probably miss these repositories.

## What the reader sees

The Groundwork sandbox browser loaded these pages on 2026-11-29. The first two are lure repositories for paid software.

![Screenshot of a GitHub repository page](images/ff5765d9646b.png)

*Example page\-hop lure repository \(top of the page only\)\. Sandbox browser capture 2026\-11\-29\.*

![Screenshot of a GitHub repository page](images/64d36f0b0139.png)

*A second page\-hop lure repository \(top of the page only\)\. Sandbox browser capture 2026\-11\-29\.*

The third is the GitHub Pages site of a lure repository that offers a gameplay enhancer for a video game. Where each page led next is not visible in the pictures, so we read it from the recorded page text.

![Screenshot of a GitHub Pages site](images/06b9587a0d6b.png)

*GitHub Pages site of a lure repository\. The host it leads to is not visible in the picture\. Sandbox browser capture 2026\-11\-29\.*

## How the attack works

We have seen two routes from the repository to the download so far.

In the first route, twelve of the repositories link to a `github.io` page on the same account. That page sets one of the hosts in this case as its download address, either `activation-gateway[.]com` or `activation-gateway[.]cc`.

In the second route, two of the repositories link to a `share.google` short link. It leads to a `telegra.ph` page, and that page links to a ZIP file of about 100 MB hosted on GitLab. We downloaded the file in an isolated virtual machine and read its file list without unpacking anything for this case. The list shows one Windows program, two text files and one other large file. A Windows installer from the same route was read later and is described in [fake-desktop-app-share-links](../fake-desktop-app-share-links/).

The `telegra.ph` page of the share-link route also leads to a page for macOS. Its command downloads a script from `toolset17[.]tools`, and when we made a command-line request we got a script that downloads a program and starts it.

## What the code does

We retrieved the program and read it without running it. It is a data stealer for macOS, and its decoded configuration holds four servers. Its code uses that list to send data out and to fetch more programs.

The program shows a false System Settings box that asks for the password. It copies the keychain, where macOS keeps passwords, and collects browser data along with Notes and Telegram data. It also collects certain files from Desktop, Documents and Downloads and uploads what it collected.

The program can replace the Ledger wallet app. It downloads a second program and adds a startup entry, probably to run it, and shows a false error message. Discord and a list of crypto wallets are named in the program, but we did not read the code that would copy that data.

## Infrastructure

Both `activation-gateway[.]com` and `activation-gateway[.]cc` were young domains when we recorded them, and the registration dates are listed with each host.

We first found `activation-suite[.]xyz` and `unlock-tool[.]cc` on 2026-11-26 as the download address of such pages. When we looked at two of those pages again on 2026-11-28 and 2026-11-29, one pointed at `activation-gateway[.]com` and the other at `activation-gateway[.]cc`.

![urlscan\.io result page for activation\-gateway\[\.\]cc marked potentially malicious](images/2d8ff7049665.png)

*Screenshot\, 2026\-12\-17 \(UTC\)\. Public urlscan\.io scan of activation\-gateway\[\.\]cc\, 2026\-11\-27\, when Cloudflare already showed a malware warning\. Page cropped\.*

The macOS route runs through a `telegra.ph` page and a script on `toolset17[.]tools`, and the four servers in the stealer's configuration are listed with the indicators. Programs like this can be rented, so those servers do not show who runs the repositories.

On 2026-12-11 we repeated the DNS and RDAP lookups for the five download hosts named above and the four stealer servers. The hosts `activation-suite[.]xyz`, `unlock-tool[.]cc`, `activation-gateway[.]com` and `activation-gateway[.]cc` were all registered between 2026-10-30 and 2026-11-26, and by that day only `activation-gateway[.]com` among them still answered with an address.

![terminal output of dns and registration lookups for the case hosts](images/9f83acc738f4.png)

*Screenshot\, 2026\-12\-11\. Live DNS answers and RDAP registration records for the hosts of this case looked up that day\. Hosts defanged\.*

The four servers in the stealer's configuration are `lewokodwqko[.]icu`, `shopguoerve[.]pro`, `dfsjfisafosdikfos[.]info` and `isosissisisossfiof[.]com`.

The indicator list also has three domains and one address with the role "host with the same page", namely `kweokdqlwpldpqldpqldq[.]com`, `owqkoqoqoqoqoqqoqoo[.]info`, `wdqoqwdkoqdw[.]info` and `196.251.107[.]171`. Public urlscan.io scans recorded the same main document on them, byte for byte, as on the four stealer servers. That match alone does not show that they delivered anything.

### Fingerprints

| host | fingerprint | value | source |
| --- | --- | --- | --- |
| activation-gateway[.]cc | address and country | 188[.]114[.]97[.]3 not available | urlscan 2026-11-27 |
| activation-gateway[.]cc | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-11-27 |
| activation-gateway[.]cc | server header | cloudflare | urlscan 2026-11-27 |
| activation-gateway[.]cc | page title | Suspected Malware &#124; Cloudflare | urlscan 2026-11-27 |
| activation-gateway[.]cc | HTTP status | 403 | urlscan 2026-11-27 |
| activation-gateway[.]cc | PTR | not available | urlscan 2026-11-27 |
| activation-gateway[.]cc | TLS issuer and valid from | YE2 2026-10-30 | urlscan 2026-11-27 |
| activation-gateway[.]cc | certificate hash | not available from this source | urlscan 2026-11-27 |
| activation-gateway[.]cc | SHA-256 of the main document | 2d465d965d7ffaed48a1ab3df88a56d7a5027698daa15fc09377113a4b4f0070 | urlscan 2026-11-27 |
| activation-gateway[.]cc | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-11-27 |
| activation-gateway[.]cc | registration day and registrar | 2026-10-30 NICENIC INTERNATIONAL GROUP CO., LIMITED | rdap 2026-12-17 |
| activation-gateway[.]cc | status words | client delete prohibited, client hold, client transfer prohibited | rdap 2026-12-17 |
| activation-gateway[.]cc | name servers | rihana[.]ns[.]cloudflare[.]com, tim[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| activation-gateway[.]cc | JARM | not collected (needs a connection to the host) | - |
| activation-gateway[.]com | public scan | no public scan submitted for this host | urlscan |
| activation-gateway[.]com | registration day and registrar | 2026-11-17 Dominet (HK) Limited | rdap 2026-12-17 |
| activation-gateway[.]com | status words | active | rdap 2026-12-17 |
| activation-gateway[.]com | name servers | a[.]nsdrive[.]net, b[.]nsdrive[.]net, c[.]nsdrive[.]net, d[.]nsdrive[.]net | rdap 2026-12-17 |
| activation-gateway[.]com | JARM | not collected (needs a connection to the host) | - |
| activation-suite[.]xyz | public scan | no public scan submitted for this host | urlscan |
| activation-suite[.]xyz | registration day and registrar | 2026-11-26 PDR Ltd. d/b/a PublicDomainRegistry[.]com | rdap 2026-12-17 |
| activation-suite[.]xyz | status words | server hold, server transfer prohibited, client transfer prohibited | rdap 2026-12-17 |
| activation-suite[.]xyz | name servers | meilani[.]ns[.]cloudflare[.]com, trevor[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| activation-suite[.]xyz | JARM | not collected (needs a connection to the host) | - |
| dfsjfisafosdikfos[.]info | address and country | 188[.]114[.]96[.]3 not available | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | server header | cloudflare | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | page title | dfsjfisafosdikfos[.]info &#124; 522&#58; Connection timed out | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | HTTP status | 522 | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | PTR | not available | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | TLS issuer and valid from | WE1 2026-11-04 | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | certificate hash | not available from this source | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | SHA-256 of the main document | fc8047fce9f560c7022991ca8d14e0f2664ceb2ede5834721a1a3df457b36aef | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-12-09 |
| dfsjfisafosdikfos[.]info | registration | not available: the registry did not answer | - |
| dfsjfisafosdikfos[.]info | JARM | not collected (needs a connection to the host) | - |
| isosissisisossfiof[.]com | address and country | 188[.]114[.]96[.]3 not available | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | server header | cloudflare | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | page title | MioLab &#92;u2014 &#92;u0412&#92;u0445&#92;u043e&#92;u0434 | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | HTTP status | 200 | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | PTR | not available | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | TLS issuer and valid from | WE1 2026-10-17 | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | certificate hash | not available from this source | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | SHA-256 of the main document | 325a997f6fb1ef2d97af7afbe11f5250240c8aa84bf77c4ccb8a73b832d30e39 | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-11-26 |
| isosissisisossfiof[.]com | registration day and registrar | 2026-08-19 Dominet (HK) Limited | rdap 2026-12-17 |
| isosissisisossfiof[.]com | status words | active | rdap 2026-12-17 |
| isosissisisossfiof[.]com | name servers | fatima[.]ns[.]cloudflare[.]com, jaxson[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| isosissisisossfiof[.]com | JARM | not collected (needs a connection to the host) | - |
| lewokodwqko[.]icu | address and country | 104[.]21[.]7[.]202 not available | urlscan 2026-12-09 |
| lewokodwqko[.]icu | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-09 |
| lewokodwqko[.]icu | server header | cloudflare | urlscan 2026-12-09 |
| lewokodwqko[.]icu | page title | not available | urlscan 2026-12-09 |
| lewokodwqko[.]icu | HTTP status | 200 | urlscan 2026-12-09 |
| lewokodwqko[.]icu | PTR | not available | urlscan 2026-12-09 |
| lewokodwqko[.]icu | TLS issuer and valid from | WE1 2026-11-04 | urlscan 2026-12-09 |
| lewokodwqko[.]icu | certificate hash | not available from this source | urlscan 2026-12-09 |
| lewokodwqko[.]icu | SHA-256 of the main document | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | urlscan 2026-12-09 |
| lewokodwqko[.]icu | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-12-09 |
| lewokodwqko[.]icu | registration day and registrar | 2026-07-09 PDR Ltd. d/b/a PublicDomainRegistry[.]com | rdap 2026-12-17 |
| lewokodwqko[.]icu | status words | client transfer prohibited | rdap 2026-12-17 |
| lewokodwqko[.]icu | name servers | audrey[.]ns[.]cloudflare[.]com, quinton[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| lewokodwqko[.]icu | JARM | not collected (needs a connection to the host) | - |
| shopguoerve[.]pro | address and country | 172[.]67[.]164[.]79 not available | urlscan 2026-12-06 |
| shopguoerve[.]pro | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-06 |
| shopguoerve[.]pro | server header | cloudflare | urlscan 2026-12-06 |
| shopguoerve[.]pro | page title | shopguoerve[.]pro &#124; 522&#58; Connection timed out | urlscan 2026-12-06 |
| shopguoerve[.]pro | HTTP status | 522 | urlscan 2026-12-06 |
| shopguoerve[.]pro | PTR | not available | urlscan 2026-12-06 |
| shopguoerve[.]pro | TLS issuer and valid from | WE1 2026-11-04 | urlscan 2026-12-06 |
| shopguoerve[.]pro | certificate hash | not available from this source | urlscan 2026-12-06 |
| shopguoerve[.]pro | SHA-256 of the main document | be0063f605c6abda41158476aef02f16d52ac13274579a8efaf0d507254b3009 | urlscan 2026-12-06 |
| shopguoerve[.]pro | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-12-06 |
| shopguoerve[.]pro | registration | not available: the registry did not answer | - |
| shopguoerve[.]pro | JARM | not collected (needs a connection to the host) | - |
| toolset17[.]tools | address and country | 104[.]21[.]56[.]242 not available | urlscan 2026-11-10 |
| toolset17[.]tools | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-11-10 |
| toolset17[.]tools | server header | cloudflare | urlscan 2026-11-10 |
| toolset17[.]tools | page title | not available | urlscan 2026-11-10 |
| toolset17[.]tools | HTTP status | 200 | urlscan 2026-11-10 |
| toolset17[.]tools | PTR | not available | urlscan 2026-11-10 |
| toolset17[.]tools | TLS issuer and valid from | YE2 2026-11-01 | urlscan 2026-11-10 |
| toolset17[.]tools | certificate hash | not available from this source | urlscan 2026-11-10 |
| toolset17[.]tools | SHA-256 of the main document | not available | urlscan 2026-11-10 |
| toolset17[.]tools | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-11-10 |
| toolset17[.]tools | registration | not available: the registry did not answer | - |
| toolset17[.]tools | JARM | not collected (needs a connection to the host) | - |
| unlock-tool[.]cc | address and country | 172[.]67[.]194[.]172 not available | urlscan 2026-11-23 |
| unlock-tool[.]cc | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-11-23 |
| unlock-tool[.]cc | server header | cloudflare | urlscan 2026-11-23 |
| unlock-tool[.]cc | page title | Could Their No You Way | urlscan 2026-11-23 |
| unlock-tool[.]cc | HTTP status | 200 | urlscan 2026-11-23 |
| unlock-tool[.]cc | PTR | not available | urlscan 2026-11-23 |
| unlock-tool[.]cc | TLS issuer and valid from | YE2 2026-11-23 | urlscan 2026-11-23 |
| unlock-tool[.]cc | certificate hash | not available from this source | urlscan 2026-11-23 |
| unlock-tool[.]cc | SHA-256 of the main document | 960b5875f25c8fff5ad8b4cb5bfc2294bb59a7c2d8216fafc159bb74625474fe | urlscan 2026-11-23 |
| unlock-tool[.]cc | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-11-23 |
| unlock-tool[.]cc | registration day and registrar | 2026-11-23 PDR Ltd. d/b/a PublicDomainRegistry[.]com | rdap 2026-12-17 |
| unlock-tool[.]cc | status words | client delete prohibited, client hold, client renew prohibited, client transfer prohibited, client update prohibited | rdap 2026-12-17 |
| unlock-tool[.]cc | name servers | ns1[.]suspended-domain[.]com, ns2[.]suspended-domain[.]com | rdap 2026-12-17 |
| unlock-tool[.]cc | JARM | not collected (needs a connection to the host) | - |

Ready strings for other services (not run here):

| host | fingerprint | service | query |
| --- | --- | --- | --- |
| activation-gateway[.]cc | address and country | Shodan | no documented query |
| activation-gateway[.]cc | address and country | Censys | no documented query |
| activation-gateway[.]cc | AS number and name | Shodan | no documented query |
| activation-gateway[.]cc | AS number and name | Censys | no documented query |
| activation-gateway[.]cc | server header | Shodan | no documented query |
| activation-gateway[.]cc | server header | Censys | no documented query |
| activation-gateway[.]cc | page title | Shodan | http.title:&#34;Suspected Malware &#124; Cloudflare&#34; |
| activation-gateway[.]cc | page title | Censys | host.services.endpoints.http.html_title:&#34;Suspected Malware &#124; Cloudflare&#34; |
| activation-gateway[.]cc | HTTP status | Shodan | http.status:403 |
| activation-gateway[.]cc | HTTP status | Censys | no documented query |
| activation-gateway[.]cc | PTR | Shodan | no documented query |
| activation-gateway[.]cc | PTR | Censys | no documented query |
| activation-gateway[.]cc | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| activation-gateway[.]cc | TLS issuer and valid from | Censys | no documented query |
| activation-gateway[.]cc | certificate hash | Shodan | not available from this source |
| activation-gateway[.]cc | certificate hash | Censys | not available from this source |
| activation-gateway[.]cc | SHA-256 of the main document | Shodan | not available from this source |
| activation-gateway[.]cc | SHA-256 of the main document | Censys | not usable (error page) |
| activation-gateway[.]cc | favicon SHA-256 and Shodan form | Shodan | not available |
| activation-gateway[.]cc | favicon SHA-256 and Shodan form | Censys | not available |
| activation-gateway[.]cc | registration and name servers | Shodan | no documented query |
| activation-gateway[.]cc | registration and name servers | Censys | no documented query |
| activation-gateway[.]cc | JARM | Shodan | not collected (needs a connection to the host) |
| activation-gateway[.]cc | JARM | Censys | not collected (needs a connection to the host) |
| dfsjfisafosdikfos[.]info | address and country | Shodan | no documented query |
| dfsjfisafosdikfos[.]info | address and country | Censys | no documented query |
| dfsjfisafosdikfos[.]info | AS number and name | Shodan | no documented query |
| dfsjfisafosdikfos[.]info | AS number and name | Censys | no documented query |
| dfsjfisafosdikfos[.]info | server header | Shodan | no documented query |
| dfsjfisafosdikfos[.]info | server header | Censys | no documented query |
| dfsjfisafosdikfos[.]info | page title | Shodan | no query (text cut, escaped or with a host name) |
| dfsjfisafosdikfos[.]info | page title | Censys | no query (text cut, escaped or with a host name) |
| dfsjfisafosdikfos[.]info | HTTP status | Shodan | http.status:522 |
| dfsjfisafosdikfos[.]info | HTTP status | Censys | no documented query |
| dfsjfisafosdikfos[.]info | PTR | Shodan | no documented query |
| dfsjfisafosdikfos[.]info | PTR | Censys | no documented query |
| dfsjfisafosdikfos[.]info | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;WE1&#34; |
| dfsjfisafosdikfos[.]info | TLS issuer and valid from | Censys | no documented query |
| dfsjfisafosdikfos[.]info | certificate hash | Shodan | not available from this source |
| dfsjfisafosdikfos[.]info | certificate hash | Censys | not available from this source |
| dfsjfisafosdikfos[.]info | SHA-256 of the main document | Shodan | not available from this source |
| dfsjfisafosdikfos[.]info | SHA-256 of the main document | Censys | not usable (error page) |
| dfsjfisafosdikfos[.]info | favicon SHA-256 and Shodan form | Shodan | not available |
| dfsjfisafosdikfos[.]info | favicon SHA-256 and Shodan form | Censys | not available |
| dfsjfisafosdikfos[.]info | registration and name servers | Shodan | no documented query |
| dfsjfisafosdikfos[.]info | registration and name servers | Censys | no documented query |
| dfsjfisafosdikfos[.]info | JARM | Shodan | not collected (needs a connection to the host) |
| dfsjfisafosdikfos[.]info | JARM | Censys | not collected (needs a connection to the host) |
| isosissisisossfiof[.]com | address and country | Shodan | no documented query |
| isosissisisossfiof[.]com | address and country | Censys | no documented query |
| isosissisisossfiof[.]com | AS number and name | Shodan | no documented query |
| isosissisisossfiof[.]com | AS number and name | Censys | no documented query |
| isosissisisossfiof[.]com | server header | Shodan | no documented query |
| isosissisisossfiof[.]com | server header | Censys | no documented query |
| isosissisisossfiof[.]com | page title | Shodan | no query (text cut, escaped or with a host name) |
| isosissisisossfiof[.]com | page title | Censys | no query (text cut, escaped or with a host name) |
| isosissisisossfiof[.]com | HTTP status | Shodan | http.status:200 |
| isosissisisossfiof[.]com | HTTP status | Censys | no documented query |
| isosissisisossfiof[.]com | PTR | Shodan | no documented query |
| isosissisisossfiof[.]com | PTR | Censys | no documented query |
| isosissisisossfiof[.]com | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;WE1&#34; |
| isosissisisossfiof[.]com | TLS issuer and valid from | Censys | no documented query |
| isosissisisossfiof[.]com | certificate hash | Shodan | not available from this source |
| isosissisisossfiof[.]com | certificate hash | Censys | not available from this source |
| isosissisisossfiof[.]com | SHA-256 of the main document | Shodan | not available from this source |
| isosissisisossfiof[.]com | SHA-256 of the main document | Censys | host.services.endpoints.http.body_hash_sha256:325a997f6fb1ef2d97af7afbe11f5250240c8aa84bf77c4ccb8a73b832d30e39 |
| isosissisisossfiof[.]com | favicon SHA-256 and Shodan form | Shodan | not available |
| isosissisisossfiof[.]com | favicon SHA-256 and Shodan form | Censys | not available |
| isosissisisossfiof[.]com | registration and name servers | Shodan | no documented query |
| isosissisisossfiof[.]com | registration and name servers | Censys | no documented query |
| isosissisisossfiof[.]com | JARM | Shodan | not collected (needs a connection to the host) |
| isosissisisossfiof[.]com | JARM | Censys | not collected (needs a connection to the host) |
| lewokodwqko[.]icu | address and country | Shodan | no documented query |
| lewokodwqko[.]icu | address and country | Censys | no documented query |
| lewokodwqko[.]icu | AS number and name | Shodan | no documented query |
| lewokodwqko[.]icu | AS number and name | Censys | no documented query |
| lewokodwqko[.]icu | server header | Shodan | no documented query |
| lewokodwqko[.]icu | server header | Censys | no documented query |
| lewokodwqko[.]icu | page title | Shodan | not available |
| lewokodwqko[.]icu | page title | Censys | not available |
| lewokodwqko[.]icu | HTTP status | Shodan | http.status:200 |
| lewokodwqko[.]icu | HTTP status | Censys | no documented query |
| lewokodwqko[.]icu | PTR | Shodan | no documented query |
| lewokodwqko[.]icu | PTR | Censys | no documented query |
| lewokodwqko[.]icu | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;WE1&#34; |
| lewokodwqko[.]icu | TLS issuer and valid from | Censys | no documented query |
| lewokodwqko[.]icu | certificate hash | Shodan | not available from this source |
| lewokodwqko[.]icu | certificate hash | Censys | not available from this source |
| lewokodwqko[.]icu | SHA-256 of the main document | Shodan | not available from this source |
| lewokodwqko[.]icu | SHA-256 of the main document | Censys | not usable (empty body) |
| lewokodwqko[.]icu | favicon SHA-256 and Shodan form | Shodan | not available |
| lewokodwqko[.]icu | favicon SHA-256 and Shodan form | Censys | not available |
| lewokodwqko[.]icu | registration and name servers | Shodan | no documented query |
| lewokodwqko[.]icu | registration and name servers | Censys | no documented query |
| lewokodwqko[.]icu | JARM | Shodan | not collected (needs a connection to the host) |
| lewokodwqko[.]icu | JARM | Censys | not collected (needs a connection to the host) |
| shopguoerve[.]pro | address and country | Shodan | no documented query |
| shopguoerve[.]pro | address and country | Censys | no documented query |
| shopguoerve[.]pro | AS number and name | Shodan | no documented query |
| shopguoerve[.]pro | AS number and name | Censys | no documented query |
| shopguoerve[.]pro | server header | Shodan | no documented query |
| shopguoerve[.]pro | server header | Censys | no documented query |
| shopguoerve[.]pro | page title | Shodan | no query (text cut, escaped or with a host name) |
| shopguoerve[.]pro | page title | Censys | no query (text cut, escaped or with a host name) |
| shopguoerve[.]pro | HTTP status | Shodan | http.status:522 |
| shopguoerve[.]pro | HTTP status | Censys | no documented query |
| shopguoerve[.]pro | PTR | Shodan | no documented query |
| shopguoerve[.]pro | PTR | Censys | no documented query |
| shopguoerve[.]pro | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;WE1&#34; |
| shopguoerve[.]pro | TLS issuer and valid from | Censys | no documented query |
| shopguoerve[.]pro | certificate hash | Shodan | not available from this source |
| shopguoerve[.]pro | certificate hash | Censys | not available from this source |
| shopguoerve[.]pro | SHA-256 of the main document | Shodan | not available from this source |
| shopguoerve[.]pro | SHA-256 of the main document | Censys | not usable (error page) |
| shopguoerve[.]pro | favicon SHA-256 and Shodan form | Shodan | not available |
| shopguoerve[.]pro | favicon SHA-256 and Shodan form | Censys | not available |
| shopguoerve[.]pro | registration and name servers | Shodan | no documented query |
| shopguoerve[.]pro | registration and name servers | Censys | no documented query |
| shopguoerve[.]pro | JARM | Shodan | not collected (needs a connection to the host) |
| shopguoerve[.]pro | JARM | Censys | not collected (needs a connection to the host) |
| toolset17[.]tools | address and country | Shodan | no documented query |
| toolset17[.]tools | address and country | Censys | no documented query |
| toolset17[.]tools | AS number and name | Shodan | no documented query |
| toolset17[.]tools | AS number and name | Censys | no documented query |
| toolset17[.]tools | server header | Shodan | no documented query |
| toolset17[.]tools | server header | Censys | no documented query |
| toolset17[.]tools | page title | Shodan | not available |
| toolset17[.]tools | page title | Censys | not available |
| toolset17[.]tools | HTTP status | Shodan | http.status:200 |
| toolset17[.]tools | HTTP status | Censys | no documented query |
| toolset17[.]tools | PTR | Shodan | no documented query |
| toolset17[.]tools | PTR | Censys | no documented query |
| toolset17[.]tools | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| toolset17[.]tools | TLS issuer and valid from | Censys | no documented query |
| toolset17[.]tools | certificate hash | Shodan | not available from this source |
| toolset17[.]tools | certificate hash | Censys | not available from this source |
| toolset17[.]tools | SHA-256 of the main document | Shodan | not available |
| toolset17[.]tools | SHA-256 of the main document | Censys | not available |
| toolset17[.]tools | favicon SHA-256 and Shodan form | Shodan | not available |
| toolset17[.]tools | favicon SHA-256 and Shodan form | Censys | not available |
| toolset17[.]tools | registration and name servers | Shodan | no documented query |
| toolset17[.]tools | registration and name servers | Censys | no documented query |
| toolset17[.]tools | JARM | Shodan | not collected (needs a connection to the host) |
| toolset17[.]tools | JARM | Censys | not collected (needs a connection to the host) |
| unlock-tool[.]cc | address and country | Shodan | no documented query |
| unlock-tool[.]cc | address and country | Censys | no documented query |
| unlock-tool[.]cc | AS number and name | Shodan | no documented query |
| unlock-tool[.]cc | AS number and name | Censys | no documented query |
| unlock-tool[.]cc | server header | Shodan | no documented query |
| unlock-tool[.]cc | server header | Censys | no documented query |
| unlock-tool[.]cc | page title | Shodan | http.title:&#34;Could Their No You Way&#34; |
| unlock-tool[.]cc | page title | Censys | host.services.endpoints.http.html_title:&#34;Could Their No You Way&#34; |
| unlock-tool[.]cc | HTTP status | Shodan | http.status:200 |
| unlock-tool[.]cc | HTTP status | Censys | no documented query |
| unlock-tool[.]cc | PTR | Shodan | no documented query |
| unlock-tool[.]cc | PTR | Censys | no documented query |
| unlock-tool[.]cc | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| unlock-tool[.]cc | TLS issuer and valid from | Censys | no documented query |
| unlock-tool[.]cc | certificate hash | Shodan | not available from this source |
| unlock-tool[.]cc | certificate hash | Censys | not available from this source |
| unlock-tool[.]cc | SHA-256 of the main document | Shodan | not available from this source |
| unlock-tool[.]cc | SHA-256 of the main document | Censys | host.services.endpoints.http.body_hash_sha256:960b5875f25c8fff5ad8b4cb5bfc2294bb59a7c2d8216fafc159bb74625474fe |
| unlock-tool[.]cc | favicon SHA-256 and Shodan form | Shodan | not available |
| unlock-tool[.]cc | favicon SHA-256 and Shodan form | Censys | not available |
| unlock-tool[.]cc | registration and name servers | Shodan | no documented query |
| unlock-tool[.]cc | registration and name servers | Censys | no documented query |
| unlock-tool[.]cc | JARM | Shodan | not collected (needs a connection to the host) |
| unlock-tool[.]cc | JARM | Censys | not collected (needs a connection to the host) |

### Pivots

| query | kind | run day | public hosts in the results | scans of them | first scan | last scan |
| --- | --- | --- | --- | --- | --- | --- |
| hash: (for activation-gateway[.]cc) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for activation-gateway[.]cc) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:activation-gateway[.]cc | sibling name (weak) | 2026-12-17 | activation-gateway[.]cc | 19 | 2026-11-06 | 2026-11-27 |
| page.apexDomain:activation-gateway[.]com | sibling name (weak) | 2026-12-17 | public host(s) not confirmed | 0 | - | - |
| page.apexDomain:activation-suite[.]xyz | sibling name (weak) | 2026-12-17 | public host(s) not confirmed | 0 | - | - |
| hash: (for dfsjfisafosdikfos[.]info) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for dfsjfisafosdikfos[.]info) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:dfsjfisafosdikfos[.]info | sibling name (weak) | 2026-12-17 | dfsjfisafosdikfos[.]info | 28 | 2026-07-29 | 2026-12-09 |
| hash:325a997f6fb1ef2d97af7afbe11f5250240c8aa84bf77c4ccb8a73b832d30e39 | document hash | 2026-12-17 | 196[.]251[.]107[.]171, dfsjfisafosdikfos[.]info, isosissisisossfiof[.]com, kweokdqlwpldpqldpqldq[.]com, lewokodwqko[.]icu, owqkoqoqoqoqoqqoqoo[.]info, shopguoerve[.]pro, wdqoqwdkoqdw[.]info | 117 | 2026-04-23 | 2026-11-26 |
| page.ip: (for isosissisisossfiof[.]com) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:isosissisisossfiof[.]com | sibling name (weak) | 2026-12-17 | isosissisisossfiof[.]com | 19 | 2026-09-27 | 2026-11-26 |
| hash: (for lewokodwqko[.]icu) | document hash | 2026-12-17 | not run: empty body | - | - | - |
| page.ip: (for lewokodwqko[.]icu) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:lewokodwqko[.]icu | sibling name (weak) | 2026-12-17 | lewokodwqko[.]icu | 40 | 2026-07-29 | 2026-12-09 |
| hash: (for shopguoerve[.]pro) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for shopguoerve[.]pro) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:shopguoerve[.]pro | sibling name (weak) | 2026-12-17 | shopguoerve[.]pro | 44 | 2026-07-11 | 2026-12-09 |
| page.ip: (for toolset17[.]tools) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:toolset17[.]tools | sibling name (weak) | 2026-12-17 | toolset17[.]tools | 4 | 2026-11-10 | 2026-11-10 |
| hash:960b5875f25c8fff5ad8b4cb5bfc2294bb59a7c2d8216fafc159bb74625474fe | document hash | 2026-12-17 | unlock-tool[.]cc | 1 | 2026-11-23 | 2026-11-23 |
| page.ip: (for unlock-tool[.]cc) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:unlock-tool[.]cc | sibling name (weak) | 2026-12-17 | unlock-tool[.]cc | 1 | 2026-11-23 | 2026-11-23 |

### Related names

| name | where | found by |
| --- | --- | --- |
| 196[.]251[.]107[.]171 | in this case | document hash |
| activation-gateway[.]cc | in this case | sibling name |
| dfsjfisafosdikfos[.]info | in this case | document hash, sibling name |
| isosissisisossfiof[.]com | in this case | document hash, sibling name |
| kweokdqlwpldpqldpqldq[.]com | in this case | document hash |
| lewokodwqko[.]icu | in this case | document hash, sibling name |
| owqkoqoqoqoqoqqoqoo[.]info | in this case | document hash |
| shopguoerve[.]pro | in this case | document hash, sibling name |
| toolset17[.]tools | in this case | sibling name |
| unlock-tool[.]cc | in this case | document hash, sibling name |
| wdqoqwdkoqdw[.]info | in this case | document hash |

Limits: urlscan shows only what somebody scanned, and scans are submitted by third parties; counts are scans, not victims; a hash that matches nothing proves little (scripts served only to non-browser requests are never scanned); shared hosting makes an address pivot weak; the Shodan and Censys strings were not run.

### Reach

We found no figure for how many people downloaded the ZIP file or ran the macOS command. The closest one is the public view counter of the `telegra.ph` page for macOS, which we read on 2026-12-07 and verified at 7,211 views since May 2026. Most of those views came before November 2026, and the host in the command we saw was registered on 2026-11-01, so they probably predate that command. The counter shows page loads, and one person or a researcher can account for several of them. This case shares the `share.google` link of the second route with [fake-desktop-app-share-links](../fake-desktop-app-share-links/), where we give the public view count of the `telegra.ph` page behind it. We checked the repositories through GitHub's API on 2026-12-17 and verified that 13 of the 14 answered, with between 1 and 11 stars each, but a star does not show that anyone followed the link. GitHub shows page views only to people with write access to a repository. The number of public scans on urlscan.io is not a number of victims either.

## Behavioural indicators

The first four rows come from the repositories, pages and ZIP file list recorded in isolated machines, and the rest come from reading the macOS program's code, which was never run.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| A software or trainer README with no command that links to a page on the same account | The GitHub repository README | A link to the account's own `github.io` page, which sets `activation-gateway[.]com` or `activation-gateway[.]cc` as its download address |
| A README that sends the reader through a short link | The GitHub repository README | A `share.google` short link that leads to a `telegra.ph` page and then to a ZIP file of about 100 MB on GitLab |
| A ZIP file from the share-link route | The file list of the downloaded ZIP | One Windows program, two text files and one other large file |
| A macOS command offered on the share-link route | The macOS page linked from the `telegra.ph` page | A command that downloads a script from `toolset17[.]tools`, which downloads a program and starts it |
| A false password prompt | The Mac's screen | A box made to look like System Settings that asks for the password |
| Saved passwords and personal data taken | The keychain, browser data, Notes, Telegram data and certain files in Desktop, Documents and Downloads | Copied and uploaded, as written in the program's code |
| The wallet app swapped | The Ledger wallet app | Can be replaced by the program, as written in its code |
| A second program set to start | macOS startup entries | A new startup entry, probably to run a second program it downloads. The program also shows a false error message |
| Outbound connections to the stealer's servers | Network logs | Any of the four servers listed with the indicators |

## What to do

**If you ran the macOS command**

- Take the Mac off the network, and assume that the passwords in its keychain, its browser data, Notes, Telegram data and certain files from Desktop, Documents and Downloads were copied.
- From a different device that you trust, change the passwords that were saved on that Mac.
- If you use a Ledger wallet, do not trust the Ledger app on that Mac, since the program can replace it.
- Treat the Mac as compromised, because the program downloads a second program and adds a startup entry.

**If you downloaded the ZIP file**

- Delete it without opening it, and do not run the Windows program inside it.

**For defenders**

- Block the hosts in the indicator list and search for past connections to them, including the four servers from the stealer's configuration. A connection to a host with the role "host with the same page" does not by itself show that a computer was infected.
- Treat a free software or trainer repository whose README links to a `github.io` page or a `share.google` short link as a lure candidate, because a check that looks only for commands in the README would probably miss it.
- Treat a page that asks people to paste a command into a Mac terminal to get free software as a warning sign, and tell users the same.

## How this was found

We found these repositories through the accounts that star the lures in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/). This case is listed separately because the route to the download is different, and so is the way a defender finds it.

We looked at each repository in an isolated virtual machine, taking a screenshot and the page text of the repository and then of the page its download link leads to. One installer from the share-link route was later started in a hosted sandbox set to run without a network, as [fake-desktop-app-share-links](../fake-desktop-app-share-links/) describes.

## Limits

Nothing was installed or run for this case, and we did not unpack the ZIP file. We read the macOS program without running it, so none of its behaviour was seen happening, and we did not read the code that would copy Discord or wallet data. We contacted none of the four stealer servers, and the pictures do not show where each page led. This case does not claim that one operator runs both these repositories and the README-command lures, and nobody is attributed.

## Reading the indicators

- The `linked_to` column of `indicators.csv` gives, for each repository where it was recorded, the host its page led to when it was looked at.
- The registration dates of the `activation-gateway` domains are listed with each host.
- The four servers from the macOS program are listed as kit evidence, and they do not show who runs the repositories.
- The rows with the role "host with the same page" are also kit evidence, and they rest only on the page match described under Infrastructure.

## Indicators

27 indicators, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 14 |
| lure page download host | 5 |
| host with the same page | 4 |
| stealer command-and-control host | 4 |
