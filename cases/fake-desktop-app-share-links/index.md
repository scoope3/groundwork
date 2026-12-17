# Fake Desktop App Repos Chain Share Links to Deliver Credential-Stealing Installer

Category: infrastructure-setup-patterns  
Published: 2026-12-07  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-desktop-app-share-links

Someone who wants a desktop version of a paid program finds a GitHub repository that seems to offer it, usually under the name of a known program. The README has no command to paste, and the way on is a link in the README or in the notes of a release. That link passes through one or two ordinary services and ends in a large ZIP file with an installer inside. Going by the files we read, the promised program is not in that file, and the installer starts a program built to look for saved passwords, browser sessions, wallets and developer keys.

## What the reader sees

The Groundwork sandbox browser loaded these pages on 2026-12-07, and no button was pressed on any of them. The first three are repositories from this case, one for each of the first three routes described below, and the other three are pages that such links lead to. The links themselves are not visible in the pictures, so we read which route each page belongs to from the links the sandbox followed.

![Screenshot of a GitHub repository page](images/0451d2a77020.png)

*Lure repository on the telegra\.ph to GitLab route \(top of the page only\)\. Sandbox browser capture 2026\-12\-07\.*

![Screenshot of a GitHub repository page](images/ca31428f9e16.png)

*Lure repository on the Cloudflare Worker route \(top of the page only\)\. Sandbox browser capture 2026\-12\-07\.*

![Screenshot of a GitHub repository page](images/09a8de6f4724.png)

*Lure repository on the route through uzbvidt\[\.\]club \(top of the page only\)\. Sandbox browser capture 2026\-12\-07\.*

![Screenshot of a telegra\.ph page with a download offer](images/2496d91dbcfc.png)

*A telegra\.ph page that a share link leads to \(top of the page only\)\. Sandbox browser capture 2026\-12\-07\.*

![Screenshot of a telegra\.ph page with a download offer](images/99900616adf4.png)

*A telegra\.ph page that links to the Cloudflare Worker address \(top of the page only\)\. Sandbox browser capture 2026\-12\-07\.*

![Screenshot of a web page that offers a program for download](images/12b361476b50.png)

*A fake download page on alpharhymemound\[\.\]github\[\.\]io\, reached through a share link\. Sandbox browser capture 2026\-12\-07\.*

## How the attack works

We saw the links take five routes.

- **Through `uzbvidt[.]club`.** Links from several repositories pass through this host to a ZIP file on GitLab. On 2026-12-07 we saw the host lead to one ZIP and, about eleven hours later, to a different one holding a newer build.
- **Through one Cloudflare Worker address.** Share links start a download from this address, and so do `telegra.ph` pages that other repositories link to. The same link gave two different ZIP files about six hours apart.
- **Through `telegra.ph` to GitLab.** The two repositories listed here share one link with two repositories in [github-lure-page-hops](../github-lure-page-hops/). The Windows installer at the end of this route is packaged differently from the others, and we describe it in the next section.
- **Through a GitHub Pages site.** On 2026-12-07 five share links led to `alpharhymemound[.]github[.]io`, where one template draws download pages for several well-known programs. The template's settings file names the Cloudflare Worker address above, and that is what ties the site to this case.
- **Through `frost92[.]b-cdn[.]net`.** Share links also led to ZIP files on this host named after game mods. One ZIP we retrieved on 2026-11-28 held 27 copies of a single Java file, with one class that names functions for decryption and for starting programs and one data file that cannot be read as it is. Nothing found so far ties this host to the other routes, and we list it as context.

The files behind these links change often, so the hash of any one ZIP is a poor indicator.

## What gets installed

We read four installers, two from the first route and one from each of the next two, and each carries its own build of an information stealer. When we compared two of the builds with each other, they looked like one program with different keys and servers. Three of the installers unpack Node.js and pass the stealer to it in memory, while the one on the `telegra.ph` route hides the stealer inside a packed program.

In the three Node.js installers, the ZIP file reached through the fake repository holds an MSI installer that unpacks Node.js. Its scripts unlock a helper, and that helper unpacks the stealer and a loader. The stealer is handed over in memory and is not saved as a program file. Node.js itself is a normal, harmless tool that the installer brings along so that its scripts can start the stealer.

The installer on the `telegra.ph` route follows its own sequence, given here in the order of its code. It first checks for a virtual machine and closes if it seems to be on one. It then asks for administrator rights again and again until the user says yes, and it tries to avoid Microsoft Defender by adding its own files to the list of things not to scan. Next it unlocks the stealer, a hidden program stored encrypted inside the installer, and starts it without a window. Last, it shows a false error message even if an earlier step failed, so a reader who sees that message may think that nothing was installed.

## Infrastructure

Each build carries a main server address and two places where it can look up a replacement, a `telegra.ph` page and a smart contract on Polygon. We decrypted the stored values with the key from each build, and both places give the same server as the build itself.

All four contracts were created by the wallet already listed in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/), and they were made between 2026-11-18 and 2026-12-06. That suggests the stealer in that case and in this one comes from one source.

The terminal run below reads both places live for the four builds and decrypts them, and it also checks that the wallet made each contract.

![Terminal output for four builds\. Each shows the contract made by the wallet\, and a contract value and a telegra\.ph page that decrypt to the same server\.](images/2f5bb2349980.png)

*Terminal run on 2026\-12\-09\: each build\'s Polygon value and telegra\.ph page read live and decrypted with its key\. Values shortened\; no stealer server contacted\.*

On 2026-12-11 we looked up `uzbvidt[.]club` and the four stealer server names in DNS and RDAP. Three of the server domains were registered through Dynadot between 2026-11-29 and 2026-12-06, and RDAP returned no record for the fourth, while all five names still answered with an address.

![terminal output of dns and registration lookups for the case hosts](images/db81f6f77bc2.png)

*Screenshot\, 2026\-12\-11\. Live DNS answers and RDAP registration records for the hosts of this case looked up that day\. Hosts defanged\.*

The four stealer servers are `scheduler[.]aquacircle[.]work`, `audit0[.]maxpark82[.]wiki`, `lookup9[.]garden-commons[.]today` and `relay[.]lightsquare[.]website`. The Cloudflare Worker address from the second route is the host in the indicator list that ends in `workers[.]dev`.

One of the repositories added on resemblance, `GpuPremierOrder/russlabr`, holds no link in its README. Groups of accounts starred it in short bursts, and its release archive holds a Windows installer beside the same kinds of data files as an archive already examined in this case. That installer was not read or run by us at any point.

### Fingerprints

| host | fingerprint | value | source |
| --- | --- | --- | --- |
| alpharhymemound[.]github[.]io | public scan | no public scan | urlscan |
| alpharhymemound[.]github[.]io | registration | platform: no registration of its own | - |
| alpharhymemound[.]github[.]io | JARM | not collected (needs a connection to the host) | - |
| audit0[.]maxpark82[.]wiki | public scan | no public scan | urlscan |
| audit0[.]maxpark82[.]wiki | registration | registration: not shown | - |
| audit0[.]maxpark82[.]wiki | JARM | not collected (needs a connection to the host) | - |
| frost92[.]b-cdn[.]net | public scan | no public scan | urlscan |
| frost92[.]b-cdn[.]net | registration | registration: not shown | - |
| frost92[.]b-cdn[.]net | JARM | not collected (needs a connection to the host) | - |
| lookup9[.]garden-commons[.]today | address and country | 188[.]114[.]96[.]3 not available | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | AS number and name | AS13335 CLOUDFLARENET - Cloudflare, Inc., US | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | server header | cloudflare | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | page title | 403 Forbidden | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | HTTP status | 403 | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | PTR | not available | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | TLS issuer and valid from | YE2 2026-11-18 | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | certificate hash | not available from this source | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | SHA-256 of the main document | 75a19926926ca05320a0e01f38c5ac4e6931f6891b7fcaaa32973b73161b2020 | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | favicon SHA-256 and Shodan form | favicon hash: not verified | urlscan 2026-12-15 |
| lookup9[.]garden-commons[.]today | registration | registration: not shown | - |
| lookup9[.]garden-commons[.]today | JARM | not collected (needs a connection to the host) | - |
| relay[.]lightsquare[.]website | public scan | no public scan | urlscan |
| relay[.]lightsquare[.]website | registration | registration: not shown | - |
| relay[.]lightsquare[.]website | JARM | not collected (needs a connection to the host) | - |
| scheduler[.]aquacircle[.]work | public scan | no public scan | urlscan |
| scheduler[.]aquacircle[.]work | registration | registration: not shown | - |
| scheduler[.]aquacircle[.]work | JARM | not collected (needs a connection to the host) | - |
| square-lab-8f4d[.]giedriusjanonis376[.]workers[.]dev | public scan | no public scan | urlscan |
| square-lab-8f4d[.]giedriusjanonis376[.]workers[.]dev | registration | platform: no registration of its own | - |
| square-lab-8f4d[.]giedriusjanonis376[.]workers[.]dev | JARM | not collected (needs a connection to the host) | - |
| uzbvidt[.]club | public scan | no public scan | urlscan |
| uzbvidt[.]club | registration day and registrar | 2026-08-27 PDR Ltd. d/b/a PublicDomainRegistry[.]com | rdap 2026-12-17 |
| uzbvidt[.]club | status words | client transfer prohibited | rdap 2026-12-17 |
| uzbvidt[.]club | name servers | betty[.]ns[.]cloudflare[.]com, viddy[.]ns[.]cloudflare[.]com | rdap 2026-12-17 |
| uzbvidt[.]club | JARM | not collected (needs a connection to the host) | - |

Ready strings for other services (not run here):

| host | fingerprint | service | query |
| --- | --- | --- | --- |
| lookup9[.]garden-commons[.]today | address and country | Shodan | no documented query |
| lookup9[.]garden-commons[.]today | address and country | Censys | no documented query |
| lookup9[.]garden-commons[.]today | AS number and name | Shodan | no documented query |
| lookup9[.]garden-commons[.]today | AS number and name | Censys | no documented query |
| lookup9[.]garden-commons[.]today | server header | Shodan | no documented query |
| lookup9[.]garden-commons[.]today | server header | Censys | no documented query |
| lookup9[.]garden-commons[.]today | page title | Shodan | http.title:&#34;403 Forbidden&#34; |
| lookup9[.]garden-commons[.]today | page title | Censys | host.services.endpoints.http.html_title:&#34;403 Forbidden&#34; |
| lookup9[.]garden-commons[.]today | HTTP status | Shodan | http.status:403 |
| lookup9[.]garden-commons[.]today | HTTP status | Censys | no documented query |
| lookup9[.]garden-commons[.]today | PTR | Shodan | no documented query |
| lookup9[.]garden-commons[.]today | PTR | Censys | no documented query |
| lookup9[.]garden-commons[.]today | TLS issuer and valid from | Shodan | ssl.cert.issuer.cn:&#34;YE2&#34; |
| lookup9[.]garden-commons[.]today | TLS issuer and valid from | Censys | no documented query |
| lookup9[.]garden-commons[.]today | certificate hash | Shodan | not available from this source |
| lookup9[.]garden-commons[.]today | certificate hash | Censys | not available from this source |
| lookup9[.]garden-commons[.]today | SHA-256 of the main document | Shodan | not available from this source |
| lookup9[.]garden-commons[.]today | SHA-256 of the main document | Censys | not usable (error page) |
| lookup9[.]garden-commons[.]today | favicon SHA-256 and Shodan form | Shodan | not available |
| lookup9[.]garden-commons[.]today | favicon SHA-256 and Shodan form | Censys | not available |
| lookup9[.]garden-commons[.]today | registration and name servers | Shodan | no documented query |
| lookup9[.]garden-commons[.]today | registration and name servers | Censys | no documented query |
| lookup9[.]garden-commons[.]today | JARM | Shodan | not collected (needs a connection to the host) |
| lookup9[.]garden-commons[.]today | JARM | Censys | not collected (needs a connection to the host) |

### Pivots

| query | kind | run day | public hosts in the results | scans of them | first scan | last scan |
| --- | --- | --- | --- | --- | --- | --- |
| page.apexDomain: (for alpharhymemound[.]github[.]io) | sibling name (weak) | 2026-12-17 | not run: shared platform | - | - | - |
| page.apexDomain: (for audit0[.]maxpark82[.]wiki) | sibling name (weak) | 2026-12-17 | not run: registration not shown | - | - | - |
| page.apexDomain: (for frost92[.]b-cdn[.]net) | sibling name (weak) | 2026-12-17 | not run: registration not shown | - | - | - |
| hash: (for lookup9[.]garden-commons[.]today) | document hash | 2026-12-17 | not run: error page | - | - | - |
| page.ip: (for lookup9[.]garden-commons[.]today) | shared address (weak) | 2026-12-17 | not run: shared network | - | - | - |
| page.apexDomain: (for lookup9[.]garden-commons[.]today) | sibling name (weak) | 2026-12-17 | not run: registration not shown | - | - | - |
| page.apexDomain: (for relay[.]lightsquare[.]website) | sibling name (weak) | 2026-12-17 | not run: registration not shown | - | - | - |
| page.apexDomain: (for scheduler[.]aquacircle[.]work) | sibling name (weak) | 2026-12-17 | not run: registration not shown | - | - | - |
| page.apexDomain: (for square-lab-8f4d[.]giedriusjanonis376[.]workers[.]dev) | sibling name (weak) | 2026-12-17 | not run: shared platform | - | - | - |
| page.apexDomain:uzbvidt[.]club | sibling name (weak) | 2026-12-17 | none | 0 | - | - |

### Related names

| name | where | found by |
| --- | --- | --- |

Limits: urlscan shows only what somebody scanned, and scans are submitted by third parties; counts are scans, not victims; a hash that matches nothing proves little (scripts served only to non-browser requests are never scanned); shared hosting makes an address pivot weak; the Shodan and Censys strings were not run.

### Reach

We do not know how many people downloaded or ran one of these installers. The closest figure we have is the public view counter of the `telegra.ph` page on the third route described above. We read it on 2026-12-07 and verified 3,520 views since September 2026. It counts loads of one page on one of the five routes, a page that two repositories in [github-lure-page-hops](../github-lure-page-hops/) also lead to, and one person or a researcher can account for several of them. On 2026-12-17 we also asked GitHub's API about the 18 listed repositories that had not been marked as not found, and verified that they had between 1 and 68 stars each. The highest count belongs to `GpuPremierOrder/russlabr`, which groups of accounts starred in bursts, so stars do not show how many people were reached. GitHub shows page views only to people with write access to a repository.

## Behavioural indicators

These rows come from the pages we loaded and the files we read, and we started only one installer, in a sandbox without a network.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| A repository for a paid desktop program that sends readers elsewhere | GitHub README and release notes | No command to paste, only a link in the README or in the notes of a release that leads off GitHub |
| A download that hops through ordinary services | Proxy and DNS logs | Visits to `uzbvidt[.]club`, a `telegra.ph` page or a Cloudflare Worker address that end in a large ZIP file, on GitLab for two of the routes, or visits to `alpharhymemound[.]github[.]io` download pages |
| Node.js brought along by an installer | Files written by the MSI installer, process start records | An MSI from a downloaded ZIP that unpacks Node.js and runs scripts that start the stealer in memory, with no stealer program file saved |
| An installer that gives up on a virtual machine | Sandbox and analysis runs | The `telegra.ph` route installer closes when it seems to be on a virtual machine |
| Repeated requests for administrator rights | What the user sees | Prompts from the `telegra.ph` route installer that keep coming back until the user says yes |
| An attempted Microsoft Defender exclusion | Microsoft Defender exclusion list | The `telegra.ph` route installer tries to add its own files to the list of things not to scan |
| A hidden program started from inside the installer | Process start records | A program unlocked from encrypted data in the installer and started without a window |
| A false error at the end of the install | What the user sees | An error message shown even if an earlier step failed |
| A lookup of the stealer's server | Network and DNS logs | Reads of a `telegra.ph` page or of a smart contract on Polygon that hold the server address in encrypted form |

## What to do

**If you ran an installer from one of these repositories**

- Assume that the saved passwords, browser sessions, wallets and developer keys on that computer may have been taken, even if the installer ended with an error message.
- From a different device that you trust, change the saved passwords, sign out of every browser session and replace any developer keys that were on the computer.
- Move funds from any wallet that was on that computer to a new wallet set up on a clean device.
- If the installer came through a `telegra.ph` page, check the Microsoft Defender exclusion list for entries you did not add.

**For defenders**

- Treat a GitHub repository that offers a paid desktop program and sends readers to an outside download as a warning sign, even when its README holds no command.
- Block or watch the hosts in the indicator list, and do not rely on ZIP hashes, because the files behind the links change often.
- Look for Defender exclusions that cover files from a downloaded installer, and for Node.js unpacked by an MSI installer on computers where nobody installed it.

## How this was found

We found the repositories through accounts that star known lures. We opened the pages and the downloads in isolated virtual machines and read the files there with static tools. We also started one installer and its hidden program in a hosted sandbox set to run without a network, where the hidden program stopped by itself after a few seconds and we read its unpacked code from memory. The analysis was checked a second time against the recorded tool output, and the chain records were recomputed separately.

A scanner that looks only for commands in the README would probably miss these repositories. Most of them have their own link, so counting shared links finds few of them.

## Limits

We contacted no stealer server, and on the GitHub Pages site we did not press the download button or fetch any file. None of the four installers we read came from the last two routes, and the Java file from `frost92[.]b-cdn[.]net` was not decrypted or run, so we do not know what it installs. We did not run the three Node.js installers. What the stealer looks for is known mainly from the text and the calls inside it, and we never watched it doing so. Only two of the builds were compared with each other; the other two closely match their description, but we did not compare their code with it.

The shared wallet does not show that the same people run the repositories in both cases, because a stealer that is rented out would use one wallet for many customers. Nobody is attributed.

## Indicators

47 indicators, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 31 |
| dead-drop page | 4 |
| dead-drop smart contract | 4 |
| stealer command-and-control host | 4 |
| lure page download host | 3 |
| fake download page site | 1 |

## Files

| SHA-256 |
| --- |
| `a1745dc91b5c805694019637ce5bc7d12743a72d407f816384fc15984dcffd6f` |
| `3b724a64392a9684409ce5e2682c51318707823384f56e4f5fa5ed366c73602d` |
| `2fe2fd238845cdd208038ac55bbcd814391595e88bcb255d9b1d7b0d29e69fc8` |
| `fe12fb5a80e9d678f999c2b207800b617ac6a1296fca8f8b145e4d7f455e561b` |
| `150ed22367b93eabbd7df46725a22fa13e092b2e3ef9293bf6388fb1d50d7722` |
| `5bb13b08497a8a6ed51c722d187ab0973cdada447a7e0e7fba761e817ee9d399` |
| `cc03c61df98fd62e62cb3c168a7b5885c729691b2ccad8c035384f1b07de53cd` |
| `f10bc0e287db09c25e61479cd230da7fea36ca61e8f32effce966c13e0fef7aa` |
