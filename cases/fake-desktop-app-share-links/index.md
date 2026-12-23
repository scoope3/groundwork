# Fake Desktop App Repos Chain Share Links to Deliver Credential-Stealing Installer

Category: infrastructure-setup-patterns  
Published: 2026-12-07  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-desktop-app-share-links

Someone who wants a desktop version of a paid program finds a GitHub repository that seems to offer it, usually under the name of a known program. The README has no command to paste, and the way on is a link in the README or in the notes of a release. That link passes through one or two ordinary services and ends in a large ZIP file with an installer inside. Going by the files we read, the promised program is not in that file, and the installer starts a program built to look for saved passwords, browser sessions, wallets and developer keys.

## What the reader sees

These pages were captured on 2026-12-07, and no button was pressed on any of them. The first three are repositories from this case, one for each of the first three routes described below, and the other three are pages that such links lead to. Where the links lead is not visible in the pictures.

![Screenshot of a GitHub repository page](images/0451d2a77020.png)

*Lure repository on the telegra\.ph to GitLab route \(top of the page only\)\. The grey box covers a contributor\'s name\. Captured 2026\-12\-07\.*

![Screenshot of a GitHub repository page](images/ca31428f9e16.png)

*Lure repository on the Cloudflare Worker route \(top of the page only\)\. Captured 2026\-12\-07\.*

![Screenshot of a GitHub repository page](images/09a8de6f4724.png)

*Lure repository on the route through uzbvidt\[\.\]club \(top of the page only\)\. The grey box covers a contributor\'s name\. Captured 2026\-12\-07\.*

![Screenshot of a telegra\.ph page with a download offer](images/2496d91dbcfc.png)

*A telegra\.ph page that a share link leads to \(top of the page only\)\. Captured 2026\-12\-07\.*

![Screenshot of a telegra\.ph page with a download offer](images/99900616adf4.png)

*A telegra\.ph page that links to the Cloudflare Worker address \(top of the page only\)\. Captured 2026\-12\-07\.*

![Screenshot of a web page that offers a program for download](images/12b361476b50.png)

*A fake download page on alpharhymemound\[\.\]github\[\.\]io\, reached through a share link\. Captured 2026\-12\-07\.*

## How the attack works

We saw the links take five routes.

- **Through `uzbvidt[.]club`.** Links from several repositories pass through this host to a ZIP file on GitLab. On 2026-12-07 we saw the host lead to one ZIP, and later to a different one holding a newer build.
- **Through one Cloudflare Worker address.** Share links start a download from this address, and so do `telegra.ph` pages that other repositories link to. The same link has given two different ZIP files.
- **Through `telegra.ph` to GitLab.** The two repositories listed here share one link with two repositories in [github-lure-page-hops](../github-lure-page-hops/). The Windows installer at the end of this route is packaged differently from the others, and we describe it in the next section.
- **Through a GitHub Pages site.** On 2026-12-07 five share links led to `alpharhymemound[.]github[.]io`, where one template draws download pages for several well-known programs. The template's settings file names the Cloudflare Worker address above, and that is what ties the site to this case.
- **Through `frost92[.]b-cdn[.]net`.** Share links also led to ZIP files on this host named after game mods. One ZIP we retrieved on 2026-11-28 held 27 copies of a single Java file, with one class that names functions for decryption and for starting programs and one data file that cannot be read as it is. Nothing found so far ties this host to the other routes, and we do not know what the file does.

The files behind these links change often, so the hash of any one ZIP is a poor indicator.

## What gets installed

We read four installers, two from the first route and one from each of the next two, and each carries its own build of an information stealer. When we compared two of the builds with each other, they looked like one program with different keys and servers. Three of the installers unpack Node.js and pass the stealer to it in memory, while the one on the `telegra.ph` route hides the stealer inside a packed program.

In the three Node.js installers, the ZIP file reached through the fake repository holds an MSI installer that unpacks Node.js. Its scripts unlock a helper, and that helper unpacks the stealer and a loader. The stealer is handed over in memory and is not saved as a program file. Node.js itself is a normal, harmless tool that the installer brings along so that its scripts can start the stealer.

The installer on the `telegra.ph` route follows its own sequence, given here in the order of its code. It first checks for a virtual machine and closes if it seems to be on one. It then asks for administrator rights again and again until the user says yes, and it tries to avoid Microsoft Defender by adding its own files to the list of things not to scan. Next it unlocks the stealer, a hidden program stored encrypted inside the installer, and starts it without a window. Last, it shows a false error message even if an earlier step failed, so a reader who sees that message may think that nothing was installed.

## Infrastructure

Each build carries a main server address and two places where it can look up a replacement, a `telegra.ph` page and a smart contract on Polygon. We decrypted the stored values with the key from each build, and both places give the same server as the build itself.

All four contracts were created by the wallet already listed in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/), and they were made between 2026-11-18 and 2026-12-06. That suggests the stealer in that case and in this one comes from one source.

The picture below shows both places for the four builds, read on 2026-12-09, with the server that each one gives.

![Terminal text for four builds\. For each one a contract value and a telegra\.ph page decrypt to the same server\.](images/1e05b5f39449.png)

*Each build\'s Polygon value and telegra\.ph page\, read on 2026\-12\-09 and decrypted with its key\. Values shortened\; no stealer server contacted\.*

The four stealer servers are `scheduler[.]aquacircle[.]work`, `audit0[.]maxpark82[.]wiki`, `lookup9[.]garden-commons[.]today` and `relay[.]lightsquare[.]website`. `scheduler[.]aquacircle[.]work` was registered on 2026-11-29, `audit0[.]maxpark82[.]wiki` on 2026-12-04 and `relay[.]lightsquare[.]website` on 2026-12-06, all through Dynadot. We have no registration record for `lookup9[.]garden-commons[.]today`. All four names and `uzbvidt[.]club` still answered with an address on 2026-12-11. The Cloudflare Worker address from the second route is the host in the indicator list that ends in `workers[.]dev`.

One of the repositories added on resemblance only, `GpuPremierOrder/russlabr`, holds no link in its README. Its release archive holds a Windows installer beside the same kinds of data files as an archive already examined in this case. That installer was not read or run by us at any point.

### Reach

We do not know how many people downloaded or ran one of these installers. The closest figure we have is the public view counter of the `telegra.ph` page on the third route described above. We read it on 2026-12-07 and verified 3,520 views since September 2026. It counts loads of one page on one of the five routes, a page that two repositories in [github-lure-page-hops](../github-lure-page-hops/) also lead to, and one person or a researcher can account for several of them. On 2026-12-17 the 18 listed repositories not known to be gone had between 1 and 68 stars each. The highest count belongs to `GpuPremierOrder/russlabr`, which groups of accounts starred in bursts, so stars do not show how many people were reached. GitHub shows page views only to people with write access to a repository.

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

- Treat a GitHub repository that offers a paid desktop program and sends readers to an outside download as a warning sign, even when its README holds no command. A scanner that looks only for commands in the README would probably miss these repositories.
- Block or watch the hosts in the indicator list, and do not rely on ZIP hashes, because the files behind the links change often.
- Look for Defender exclusions that cover files from a downloaded installer, and for Node.js unpacked by an MSI installer on computers where nobody installed it.

## How this was found

Groundwork found these repositories in late 2026. We opened pages and read downloads from them in isolated machines, but not every listed repository was checked this far, and some were added on resemblance only. One installer was also started in a hosted sandbox without a network, where its hidden program stopped by itself after a few seconds.

## Limits

We contacted no stealer server, and on the GitHub Pages site we did not press the download button or fetch any file. None of the four installers we read came from the last two routes, and the Java file from `frost92[.]b-cdn[.]net` was not decrypted or run, so we do not know what it installs. We did not run the three Node.js installers. What the stealer looks for is known mainly from the text and the calls inside it, and we never watched it doing so. Only two of the builds were compared with each other; the other two closely match their description, but we did not compare their code with it.

The shared wallet does not show that the same people run the repositories in both cases, because a stealer that is rented out would use one wallet for many customers. Nobody is attributed.

## Indicators

62 indicators, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 33 |
| lure repository owner address (may belong to a victim) | 13 |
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
