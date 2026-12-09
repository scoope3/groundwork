# Fake Desktop App Repos Chain Share Links to Deliver Credential-Stealing Installer

Category: infrastructure-setup-patterns  
Published: 2026-12-07  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-desktop-app-share-links

## Summary

Someone looking for a desktop version of a paid program finds a GitHub repository that appears to offer it. Most of these repositories are named after a known program. The README has no command to paste. A link in the README, or in the notes of a release, leads on. The link passes through one or two ordinary services and ends in a large ZIP file with an installer inside. Going by the files that were read, the promised program is not in it. The installer starts a program built to look for saved passwords, browser sessions, wallets and developer keys.

A scanner that looks only for commands in the README would probably miss these repositories. Most of them have their own link, so counting shared links finds few of them.

## What the reader sees

The Groundwork sandbox browser loaded these pages on 2026-12-07. The first three are repositories of this case, one for each of the first three routes below. The other three are pages that such links lead to. No button was pressed. The links themselves are not visible in the pictures. Which route each page belongs to was read from the links the sandbox followed.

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

## The routes seen

- **Through `uzbvidt[.]club`.** Links from several repositories pass through this host to a ZIP file on GitLab. On 2026-12-07 the host was seen leading to one ZIP and, about eleven hours later, to a different one with a newer build.
- **Through one Cloudflare Worker address.** Share links, and `telegra.ph` pages that other repositories link to, start a download from it. The same link gave two different ZIP files about six hours apart.
- **Through `telegra.ph` to GitLab.** The two repositories listed here share one link with two repositories in [github-lure-page-hops](../github-lure-page-hops/). The Windows installer on this route checks for virtual machines, asks for administrator rights until it gets them, tries to exclude itself from Microsoft Defender, starts a hidden program and then shows a false error message.
- **Through a GitHub Pages site.** Five share links led to `alpharhymemound[.]github[.]io` on 2026-12-07. One template there draws download pages for several well-known programs. Its settings file names the Cloudflare Worker address above, which is what ties it to this case. The download button was not pressed and no file was fetched from the site.
- **Through `frost92[.]b-cdn[.]net`.** Share links also led to ZIP files named after game mods on this host. One ZIP retrieved on 2026-11-28 held 27 copies of a single Java file. That file has one class, which names functions for decryption and for starting programs, and one data file that cannot be read as it is. It was not decrypted or run, so what it installs is not known. Nothing found so far ties this host to the other routes, and it is listed as context.

The files change often, so the hash of a ZIP is a poor indicator.

## What the routes deliver

Four installers were read: two from the first route and one from each of the next two. No file from the last two routes is among them. Each carries its own build of an information stealer. Two of the builds were compared with each other and look like one program with different keys and servers. The other two closely match its description, but their code was not compared with it. Three of the installers unpack Node.js and pass the stealer to it in memory. The one on the `telegra.ph` route is packaged differently and hides the stealer inside a packed program.

Three of the four installers use Node.js. Each comes as a ZIP file reached through a link in the fake repository. The MSI installer inside unpacks Node.js, and its scripts unlock a helper, which unpacks the stealer and a loader. The stealer is handed over in memory and is not saved as a program file. Node.js itself is a normal, harmless tool. The installer brings it along so that its scripts can start the stealer. These three installers were not run.

The installer on the `telegra.ph` route works differently. In the order of its code, it checks for a virtual machine and closes if it seems to be on one. It asks for administrator rights again and again, until the user says yes. It tries to avoid Microsoft Defender by adding its own files to the list of things not to scan. It unlocks a hidden program stored encrypted inside the installer, the stealer, and starts it without a window. Last, it shows a false error message, even if an earlier step failed, so a reader who sees it may think that nothing was installed.

What the stealer looks for is known mainly from the text and the calls inside it. It was not watched doing it.

Each build carries a main server address and two places to look up a replacement: a `telegra.ph` page and a smart contract on Polygon. The stored values were decrypted with the key from each build, and both places give the same server as the build itself. No server was contacted.

The terminal run below reads both places live for the four builds and decrypts them. It also checks that the wallet made each contract. The contracts were made between 2026-11-18 and 2026-12-06.

![Terminal output for four builds\. Each shows the contract made by the wallet\, and a contract value and a telegra\.ph page that decrypt to the same server\.](images/a663b7cf6c4f.png)

*Terminal run on 2026\-12\-09\: each build\'s Polygon value and telegra\.ph page read live and decrypted with its key\. Values shortened\; no stealer server contacted\.*

## Relation to the README-command lures

All four contracts were created by the wallet already listed in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/). That suggests the stealer in both cases comes from one source. It does not show that the same people run the repositories: a stealer that is rented out would use one wallet for many customers. Nobody is attributed.

## How this was found

The repositories were found through accounts that star known lures. Pages and downloads were opened in isolated virtual machines, and the files were read there with static tools. One installer and its hidden program were also started in a hosted sandbox set to run without a network. The hidden program stopped by itself after a few seconds, and its unpacked code was read from memory. The analysis was checked a second time against the recorded tool output, and the chain records were recomputed separately.

## Indicators

37 indicators, listed in [indicators.csv](indicators.csv).

| Role | Count |
| --- | --- |
| lure repository | 21 |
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
