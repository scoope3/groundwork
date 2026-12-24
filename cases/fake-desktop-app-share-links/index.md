# Fake Desktop App Repos Chain Share Links to Deliver Credential-Stealing Installer

Category: infrastructure-setup-patterns  
Published: 2026-12-07  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-desktop-app-share-links

Links in a group of GitHub repositories lead to a large ZIP file with an installer inside, and each of the four installers I read carries an information stealer. The repositories seem to offer a desktop version of a paid program, usually under the name of a known one. The README has no command to paste, and the link, in the README or in the notes of a release, passes through one or two ordinary services first. Going by the files that were read, the promised program is not in the ZIP file, and the installer starts a program built to look for saved passwords, browser sessions, wallets and developer keys.

## The lure

The pictures below were captured on 2026-12-07, and no button was pressed on any of the pages. The first three are repositories from this case, one for each of the first three routes described below, and the other three are pages that such links lead to, though the pictures do not show where the links lead.

![screenshot of a github repository page](images/0451d2a77020.png)

*Top of a lure repository on the telegra\.ph to GitLab route\, captured 2026\-12\-07\, with a grey box over a contributor\'s name*

![screenshot of a github repository page](images/ca31428f9e16.png)

*Top of a lure repository on the Cloudflare Worker route\, captured 2026\-12\-07*

![screenshot of a github repository page](images/09a8de6f4724.png)

*Top of a lure repository on the route through uzbvidt\[\.\]club\, captured 2026\-12\-07\, with a grey box over a contributor\'s name*

![screenshot of a telegra\.ph page with a download offer](images/2496d91dbcfc.png)

*Top of a telegra\.ph page that a share link leads to\, captured 2026\-12\-07*

![screenshot of a telegra\.ph page with a download offer](images/99900616adf4.png)

*Top of a telegra\.ph page that links to the Cloudflare Worker address\, captured 2026\-12\-07*

![screenshot of a web page that offers a program for download](images/12b361476b50.png)

*A fake download page on alpharhymemound\[\.\]github\[\.\]io\, reached through a share link\, captured 2026\-12\-07*

## The attack

The links recorded here take five routes:

- **Through `uzbvidt[.]club`:** links from several repositories pass through this host to a ZIP file on GitLab. On 2026-12-07 the host led to one ZIP, and later to a different one holding a newer build.
- **Through one Cloudflare Worker address:** share links start a download from this address, and so do `telegra.ph` pages that other repositories link to, and the same link has given two different ZIP files.
- **Through `telegra.ph` to GitLab:** the two repositories listed here share one link with two repositories in [github-lure-page-hops](../github-lure-page-hops/). The Windows installer at the end of this route is packaged differently from the others, and the next section describes it.
- **Through a GitHub Pages site:** on 2026-12-07 five share links led to `alpharhymemound[.]github[.]io`, where one template draws download pages for several well-known programs. The template's settings file names the Cloudflare Worker address above, which ties the site to this case.
- **Through `frost92[.]b-cdn[.]net`:** share links also led to ZIP files on this host named after game mods. One ZIP retrieved on 2026-11-28 held 27 copies of a single Java file, with one class that names functions for decryption and for starting programs and one data file that cannot be read as it is. Nothing found so far ties this host to the other routes, and what the file does is not known.

The files behind these links change often, so the hash of any one ZIP is a poor indicator.

## The payload

Two of the four installers came from the first route and one came from each of the next two, and each carries its own build of an information stealer. When I compared two of the builds with each other, they looked like one program with different keys and servers. Three of the installers unpack Node.js and pass the stealer to it in memory, while the one on the `telegra.ph` route hides the stealer inside a packed program.

In the three Node.js installers, the ZIP file reached through the fake repository holds an MSI installer that unpacks Node.js. Its scripts unlock a helper, and that helper unpacks the stealer and a loader. The stealer is handed over in memory and is not saved as a program file. Node.js itself is a normal, harmless tool that the installer brings along so that its scripts can start the stealer.

The installer on the `telegra.ph` route works differently, and in the order of its code it first checks for a virtual machine and closes if it seems to be on one. It then asks for administrator rights again and again until the user says yes, and it tries to avoid Microsoft Defender by adding its own files to the list of things not to scan. Next it unlocks the stealer, a hidden program stored encrypted inside the installer, and starts it without a window. Last, it shows a false error message even if an earlier step failed, which can make it look as if nothing was installed.

## Infrastructure

Each build carries a main server address and two places where it can look up a replacement, a `telegra.ph` page and a smart contract on Polygon. I decrypted the stored values with the key from each build, and both places give the same server as the build itself.

All four contracts were created by the wallet already listed in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/), and they were made between 2026-11-18 and 2026-12-06. That suggests the stealer in that case and in this one comes from one source.

Both places were read for the four builds on 2026-12-09, and the picture below shows the server that each one gives.

![terminal text for four builds\. for each one a contract value and a telegra\.ph page decrypt to the same server\.](images/1e05b5f39449.png)

*Each build\'s Polygon value and telegra\.ph page\, read on 2026\-12\-09 and decrypted with its key\, with values shortened and no stealer server contacted*

The four stealer servers are `scheduler[.]aquacircle[.]work`, `audit0[.]maxpark82[.]wiki`, `lookup9[.]garden-commons[.]today` and `relay[.]lightsquare[.]website`. `scheduler[.]aquacircle[.]work` was registered on 2026-11-29, `audit0[.]maxpark82[.]wiki` on 2026-12-04 and `relay[.]lightsquare[.]website` on 2026-12-06, all through Dynadot. No registration record is on file for `lookup9[.]garden-commons[.]today`, and all four names and `uzbvidt[.]club` still answered with an address on 2026-12-11. The Cloudflare Worker address from the second route is the host in the indicator list that ends in `workers[.]dev`.

One of the repositories added on resemblance only, `GpuPremierOrder/russlabr`, has no link in its README. Its release archive has a Windows installer beside the same kinds of data files as an archive already examined in this case, and that installer was neither read nor run for this case.

### Reach

It is not known how many people downloaded or ran one of these installers. The closest figure is the public view counter of the `telegra.ph` page on the third route described above. It was read on 2026-12-07 and verified at 3,520 views since September 2026. It counts loads of one page on one of the five routes, and two repositories in [github-lure-page-hops](../github-lure-page-hops/) also lead to that page. One person or a researcher can account for several of those loads. On 2026-12-17 the 18 listed repositories not known to be gone had between 1 and 68 stars each. The highest count belongs to `GpuPremierOrder/russlabr`, which groups of accounts starred in bursts, so stars do not show how many people were reached. GitHub shows page views only to people with write access to a repository.

## Detection

These rows come from the loaded pages and the files that were read, and only one installer was started, in a sandbox without a network.

| Behaviour | Where to look | What it looks like |
|---|---|---|
| A repository for a paid desktop program that sends you elsewhere | GitHub README and release notes | No command to paste, only a link in the README or in the notes of a release that leads off GitHub |
| A download that hops through ordinary services | Proxy and DNS logs | Visits to `uzbvidt[.]club`, a `telegra.ph` page or a Cloudflare Worker address that end in a large ZIP file, on GitLab for two of the routes, or visits to `alpharhymemound[.]github[.]io` download pages |
| Node.js brought along by an installer | Files written by the MSI installer, process start records | An MSI from a downloaded ZIP that unpacks Node.js and runs scripts that start the stealer in memory, with no stealer program file saved |
| An installer that gives up on a virtual machine | Sandbox and analysis runs | The `telegra.ph` route installer closes when it seems to be on a virtual machine |
| Repeated requests for administrator rights | The user's screen | Prompts from the `telegra.ph` route installer that keep coming back until the user says yes |
| An attempted Microsoft Defender exclusion | Microsoft Defender exclusion list | The `telegra.ph` route installer tries to add its own files to the list of things not to scan |
| A hidden program started from inside the installer | Process start records | A program unlocked from encrypted data in the installer and started without a window |
| A false error at the end of the install | The user's screen | An error message shown even if an earlier step failed |
| A lookup of the stealer's server | Network and DNS logs | Reads of a `telegra.ph` page or of a smart contract on Polygon that hold the server address in encrypted form |

## Defense

**If you ran an installer from one of these repositories**

- Assume that the saved passwords, browser sessions, wallets and developer keys on that computer may have been taken, even if the installer ended with an error message.
- From a different device that you trust, change the saved passwords, sign out of every browser session and replace any developer keys that were on the computer.
- Move funds from any wallet that was on that computer to a new wallet set up on a clean device.
- If the installer came through a `telegra.ph` page, check the Microsoft Defender exclusion list for entries you did not add.

**For defenders**

- Treat a GitHub repository that offers a paid desktop program and sends you to an outside download as a warning sign, even when its README holds no command. A scanner that looks only for commands in the README would probably miss these repositories.
- Block or watch the hosts in the indicator list, and do not rely on ZIP hashes, because the files behind the links change often.
- Look for Defender exclusions that cover files from a downloaded installer, and for Node.js unpacked by an MSI installer on computers where nobody installed it.

## Background

I found these repositories in late 2026, and I opened pages and read downloads from them in isolated machines. Not every listed repository was checked this far, and some were added on resemblance only. One installer was also started in a hosted sandbox without a network, where its hidden program stopped by itself after a few seconds.

## Unknowns

No stealer server was contacted, and on the GitHub Pages site the download button was not pressed and no file was fetched. None of the four installers that were read came from the last two routes, and the Java file from `frost92[.]b-cdn[.]net` was not decrypted or run, so what it installs is not known. The three Node.js installers were not run either. What the stealer looks for is known mainly from the text and the calls inside it, and it was never observed doing so. Only two of the builds were compared with each other. The other two closely match their description, but their code was not compared with it.

The shared wallet does not show that the same people run the repositories in both cases, because a stealer that is rented out would use one wallet for many customers, and this case is not attributed to anybody.

## Indicators

You can find all 65 indicators for this case in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 35 |
| lure repository owner address (may belong to a victim) | 13 |
| dead-drop page | 4 |
| dead-drop smart contract | 4 |
| lure page download host | 4 |
| stealer command-and-control host | 4 |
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
