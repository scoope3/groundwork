# Fake Desktop App Repos Chain Share Links to Deliver Credential-Stealing Installer

Category: infrastructure-setup-patterns  
Published: 2026-12-07  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/fake-desktop-app-share-links

The GitHub repositories in this case seem to offer a desktop version of a paid program, usually under the name of a known program, to people who are looking for one. The link is in the README or in the notes of a release, and it passes through one or two ordinary services before it reaches a large ZIP file with an installer inside.

I read four installers for this case, and each carries an information stealer. Going by the files, the promised program is not in the ZIP, and the installer starts a program built to look for saved passwords, browser sessions, wallets and developer keys.

![hand\-drawn diagram of five routes from a github repository to installers and stealer servers](images/891fb3879319.png)

*The five routes as the links\, files and code show them\. Four installers were read\. Routes 4 and 5 were not followed to a stealer*

## The lure

The repository below uses the name of Guitar Pro and, like the others in this case, turned up in late 2026. In the capture from 2026-12-07, the address on the right, under About, is a `share.google` link.

![github repository page with a share\.google address under about marked in red](images/bcdf0f6cdfc8.png)

*The top of the repository on 2026\-12\-07\. The marked address is a share link on route 3\, and a grey box covers the end of it*

Further down, the README describes a small Python tool and then offers a "desktop build", an installer for Windows and macOS on a "setup page". It gives no command to paste, so a scanner that looks only for commands in the README would probably miss repositories like this one.

One repository named after Affinity Designer has tags that end in "setup-failed-fix", and I take them to be there for somebody who searches for help because their own installation went wrong. In one that uses the name of ChatGPT, most of the files had not changed for three weeks when I checked it, but an automated commit called "keepalive update" had been made 11 hours earlier, probably to make the repository look maintained.

## The links

I opened links from these repositories in an isolated machine, and the recorded links take five routes. The numbers are the ones in the drawing.

**Route 1, through `uzbvidt[.]club`.** Links from several repositories pass through this host to a ZIP file on GitLab. On 2026-12-07 it led to one ZIP, and later that day to another one with a newer build.

**Route 2, through a Cloudflare Worker.** Share links start a download from one Worker address, the host in the indicator list that ends in `workers[.]dev`, and the same link has given two different ZIP files. Other repositories link to a page on `telegra.ph` first, a public service where anyone can post a page. The one below offers an "Adobe Illustrator AI" and says that the file was verified and scanned.

![telegra\.ph page for adobe illustrator ai with the download link and a safety claim marked](images/c141e5b21cd2.png)

*Part of a telegra\.ph page on route 2\, captured 2026\-12\-07\. \(1\) The link to the Worker address\. \(2\) The claim that the file was scanned*

`telegra.ph` also gives out its pages as data, and there the download link can be read without following it. It goes to the same Worker.

**Route 3, through `telegra.ph` to GitLab.** The Guitar Pro repository and one named after KeyShot share a single link with two repositories in [github-lure-page-hops](../github-lure-page-hops/). It opens a `telegra.ph` page called "Setup Center" with two links. The one for Windows leads to a ZIP on GitLab, and the one for macOS leads to another page, which is described in the other case.

**Route 4, through a GitHub Pages site.** On 2026-12-07 five share links led to `alpharhymemound[.]github[.]io`, where one template draws download pages for several well-known programs. The settings file of the template names the Worker address from route 2, which ties the site to this case.

![web page that offers adobe illustrator with the download button and three safety claims marked](images/fe25fdefdb1f.png)

*A fake download page on alpharhymemound\[\.\]github\[\.\]io on 2026\-12\-07\. \(1\) The button\, which was not pressed\. \(2\) The page\'s own safety claims*

I did not press the button or fetch a file from this site.

**Route 5, to ZIP files named after game mods.** Share links also led to `frost92[.]b-cdn[.]net`. One ZIP retrieved there on 2026-11-28 held 27 copies of a single Java file, with one class that names functions for decryption and for starting programs, and one data file that cannot be read as it is. A second host, `mine-mods[.]b-cdn[.]net`, was added on 2026-12-24 and also served a ZIP named after a game mod when it was fetched that day. I found no tie between these hosts and the other routes, and I don't know what their files do.

## The payload

Two of the four installers came from route 1, one from route 2 and one from route 3. The first build from route 1 and the one from route 2 look like one program with different keys and servers.

### Node.js

The installers from routes 1 and 2 are MSI files, and the two from route 1 are named `InstaIler.msi`, with a capital I where the first l should be. Most of the size of those ZIPs is filler, files of random-looking data next to the installer.

The MSI unpacks Node.js, a normal and harmless tool for running scripts, into a folder under `%LOCALAPPDATA%`. Then it runs its own scripts with it, through two commands in its table of custom actions. This is the table of the later MSI from route 1. The long numbers stand for `node.exe` and the scripts, and `WixQuietExec` runs them without a window.

![terminal with the customaction table of an msi file and two rows marked that start node\.js with scripts](images/ee30413bcd25.png)

*The custom actions of the later MSI\. \(1\) Node\.js with the script that unlocks the files\. \(2\) Node\.js with the script that starts the next one*

The second command first runs a small script that waits under three seconds and then starts the one called the second script here:

1. The first script unlocks the other files.
2. The second script stops if the computer has less than 2 GB of memory or fewer than two processors.
3. It unlocks a helper, and the helper unpacks the stealer and a loader.
4. The loader gets the stealer in memory, so the stealer is not saved as a program file.

The last step can be read in the second script. It takes the stealer out of the unpacked pack, hands it to the loader as a buffer in memory, overwrites that buffer and calls the execute function of the loader. The lines are shuffled in the file, so the numbers give the order in which they run.

![code editor with four javascript lines marked that take the stealer and hand it to a loader in memory](images/64fd705afd29.png)

*Part of the second script from the first MSI of route 1\, in my decoded copy\. The numbers give the order in which the lines run*

From the code I judge that the stealer then runs inside Node.js.

### Setup.exe

The installer on route 3 is packaged differently. I started it in the public Triage sandbox without a network, and it unpacked a program called `dtaozk.exe` into the temporary folder. That program appears to be a renamed copy of Electron, a common framework for desktop programs. It runs the scripts of the installer, and it started PowerShell with an encoded command.

![triage sandbox report with setup\.exe and dtaozk\.exe and an encoded powershell command marked](images/60fd2989ffcb.png)

*Process list of the public Triage run on 2026\-12\-07\. \(1\) The installer\. \(2\) The program it unpacks\. \(3\) The encoded PowerShell command*

The encoding is only Base64 over UTF-16 text, and CyberChef turns it back into a script. That script asks Windows for the graphics card, and further down for fans, temperature sensors, memory modules and other parts that virtual machines often don't have.

In the sandbox the installer got as far as a second PowerShell command, which checks for administrator rights. Then it closed, within about 12 seconds of the start, and its hidden program never appeared. I don't know why it stopped there, so the rest comes from its code, in this order:

1. It checks for a virtual machine and closes if it seems to be on one.
2. It asks for administrator rights, and after a refusal it waits one second and asks again, until the user says yes.
3. It tries to add three entries to the list of things that Microsoft Defender does not scan: the folder under `%LOCALAPPDATA%` where it puts the stealer, every program in that folder, and its own program. For that it runs `Add-MpPreference` in PowerShell, once for each entry.
4. It unlocks the stealer, which is stored encrypted inside the installer, and starts it without a window.
5. It shows a false Windows error, for example about a missing `MSVCP140.dll`, even if an earlier step failed.

In the installer's code, steps 2 and 3 look like this:

![code editor with the loop that asks for administrator rights and the defender exclusions marked](images/15bed4fa335c.png)

*Part of main\.js from Setup\.exe\, in my decoded copy\. Long lines are cut at the right edge\. The notes in light red are mine*

The error at the end can make it look as if nothing was installed.

### The stealer

The text inside the builds is encrypted. Decoded, it names browsers, wallets, password managers, messengers such as Telegram and Signal, and the places where developers keep keys, such as `.ssh` and `.aws`. It also has tasks that a server can send, to download a file or to run a command, so a computer could get more than the stealer.

Detect It Easy marks the hidden program from route 3 as probably packed. I started it by itself in a second Triage run, where it stopped after a few seconds. Triage saved its memory during that run, and in that copy the stealer's own code is unpacked.

![detect it easy window with two red lines about protection and a packer marked](images/62e8467bc4b2.png)

*The hidden program of Setup\.exe in Detect It Easy\. The marked lines are its guesses that the file is protected and packed*

One function in the memory copy makes four checks in a row. It looks for the name of a hypervisor in the processor, the maker of a virtual display adapter, a marker of a Windows test lab and a screen of exactly 800 by 600 pixels. One hit is enough to end the program.

![ghidra function graph with four checks one after the other that all lead to the same block](images/decf250ab696.png)

*The checks in Ghidra\. \(1\) Hypervisor name\. \(2\) Display adapter\. \(3\) Test lab\. \(4\) Screen size\. \(5\) The answer after any hit*

The check of the display adapter is the most likely reason why the hidden program stopped in the second run. The memory copy does not show which adapter it matched.

The payload of the later MSI from route 1 can be read as soon as it is out of the installer. Its header gives April 2019 as the date it was compiled, but the installer and the files that load it carry times from 2026-12-07, so I take the date to be false.

![pe\-tree window with colored parts of a windows program and the compile date 2019\-04\-22 marked](images/530ad8dbc8a0.png)

*The payload of the later MSI in pe\-tree\. The marked date in the header is probably false*

capa lists encryption, hashing and the reading of program headers in this payload, and nothing about browsers or wallets, whose names are encrypted in the file. It also finds code that looks up Windows functions while the program runs, so the list of imported functions does not show all that the stealer uses.

![capa table with seven capabilities such as aes and rc4 encryption and one row marked](images/d3d638798a21.png)

*The capabilities capa finds in the same payload\. The mark shows the lookup of Windows functions at run time*

## Infrastructure

Each build carries the address of its main server, encrypted, and two places where it can look up a replacement. One is a `telegra.ph` page and the other is a smart contract on Polygon, a public blockchain. The stealer tries them when the main server does not answer, so a changed value there could send it to a new server without a new installer.

One function of the route 3 build holds this order. It takes the address in the build first, then asks `telegra.ph`, then the contract. If none of them works, it waits 20 seconds and asks the last two again.

![ghidra decompiler with four calls marked that try three sources for a server address and then wait](images/45821b2f57d6.png)

*The choice of a server in Ghidra\. \(1\) The address in the build\. \(2\) telegra\.ph\. \(3\) The contract\. \(4\) The wait\, after which it goes back to \(2\)*

All these values are stored in the same way. The first 16 bytes are the IV, the start value for the decryption, and the rest is the address, encrypted with AES in CBC mode. This is the value inside the later build from route 1, decrypted with the key from that build:

![cyberchef with an aes decrypt recipe and a stealer server address as output](images/4701249c5176.png)

*The server value of the later build from route 1 in CyberChef\. \(1\) Its first 16 bytes are the IV\. \(2\) The server\. A grey box covers the key*

On 2026-12-09 both places gave the same server as the build itself, for all four builds.

| Build | Server | `telegra.ph` page |
|---|---|---|
| Setup.exe, route 3 | `lookup9[.]garden-commons[.]today` | `Ridge-brief-11-18` |
| First MSI, route 1 | `scheduler[.]aquacircle[.]work` | `Record-garden-review-grove-11-29` |
| MSI, route 2 | `audit0[.]maxpark82[.]wiki` | `Field-willow-coast-memo-12-04` |
| Later MSI, route 1 | `relay[.]lightsquare[.]website` | `Trail-fresh-spring-ledger-12-06` |

The page names end in a month and a day, and the contract of each build was made on the day in its page name. Three of the server domains were registered through Dynadot on those same days, `scheduler[.]aquacircle[.]work` on 2026-11-29, `audit0[.]maxpark82[.]wiki` on 2026-12-04 and `relay[.]lightsquare[.]website` on 2026-12-06. Each installer was made about 11 to 23 hours after its contract, if the times in the installer files are UTC, which I could not check for all of them.

![timeline of four builds with the contract and installer times and the registration day of each server](images/5c2fcf052b55.png)

*The four builds on a time axis\. Contract times are from the chain\, installer times are from the files and taken as UTC*

It looks like each build gets its own server, page and contract shortly before it is packed, although whoever made the installers could have set their times by hand. I have no registration record for `lookup9[.]garden-commons[.]today`. All four names and `uzbvidt[.]club` still answered with an address on 2026-12-11.

A contract on a public blockchain also shows who made it. This is the page of the contract from the route 3 build in Blockscout, a public viewer for blockchains, with the creator marked.

![blockchain explorer page of a polygon contract with the creator address marked in red](images/4b43c9acb8b8.png)

*The contract of the route 3 build in Blockscout on 2026\-12\-24\. The marked creator is the wallet 0x8b…d494\, shortened by the site*

One wallet made all four contracts, `0x8bAddf058D11005360900a0542484eE446F2d494`. It is already listed in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/), where it made the contract of another stealer build.

The wallet suggests that the stealer in both cases comes from one source. Different people may still run the repositories, because a stealer that is rented out would use one wallet for many customers. I don't attribute this case to anybody.

### Reach

I found no figure for how many people downloaded or ran one of these installers. The closest one is the public view counter of the `telegra.ph` page on route 3, which showed 3,520 views since September 2026 when it was read on 2026-12-07. It counts loads of one page on one route, two repositories in [github-lure-page-hops](../github-lure-page-hops/) lead to the same page, and one person or a researcher can account for several loads.

On 2026-12-17 the 18 listed repositories not known to be gone had between 1 and 68 stars each. Groups of accounts had starred the one with the highest count, `GpuPremierOrder/russlabr`, in bursts, so stars are no measure of reach. GitHub shows page views only to people with write access to a repository.

## Recap

1. The visitor finds a GitHub repository that offers a desktop version of a paid program.
2. A link in the README or in the notes of a release leads off GitHub.
3. It passes through a share link, a `telegra.ph` page, `uzbvidt[.]club` or a Worker address.
4. The download is a large ZIP file with an installer, and the promised program is not in it.
5. The installer brings Node.js and hands the stealer over in memory, or it starts the stealer as a hidden program and shows a false error at the end.
6. The stealer is built to call its server, and it can look up a new one on `telegra.ph` or Polygon.

The ZIP files change often and the servers can be replaced, so look for the behaviour in the next section as well as for the indicators.

## Detection

These rows come from the pages, the installers that were read and one sandbox run of the route 3 installer without a network. Values marked "from the code" were not seen in that run.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 11 | `TargetFilename` | `InstaIler.msi`, with a capital I where the first l should be |
| Sysmon | 1 | `Product`, `Image` | `Node.js` started from a folder under `%LOCALAPPDATA%` during an MSI installation, from the code. The Product value is inferred from the genuine program, because the unpacked file was not looked at. Developers can have Node.js there too |
| Sysmon | 1 | `ParentImage`, `Image` | `Setup.exe` starting `dtaozk.exe` under `\AppData\Local\Temp\` |
| Sysmon | 1 | `ParentImage`, `CommandLine` | `dtaozk.exe` starting `cmd.exe /c powershell.exe -NoProfile -EncodedCommand` |
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `Start-Process -FilePath 'cmd.exe' -ArgumentList '/c'` with `RunAs`, again after each refusal, from the code |
| PowerShell Operational, script block logging on | 4104 | `ScriptBlockText` | `Add-MpPreference` with `-ExclusionPath` or `-ExclusionProcess` and a folder under `%LOCALAPPDATA%`, from the code |
| Defender Operational | 5007 | `New Value` | A new exclusion for a folder under `%LOCALAPPDATA%`, for the programs in it or for the installer's own program, from the code |
| Sysmon, set to record SHA-256 | 1 | `Hashes` | `150ed22367b93eabbd7df46725a22fa13e092b2e3ef9293bf6388fb1d50d7722`, which is `Setup.exe`, or `5bb13b08497a8a6ed51c722d187ab0973cdada447a7e0e7fba761e817ee9d399`, the hidden program it starts, from the code |
| Windows file system | none | SHA-256 | `a1745dc91b5c805694019637ce5bc7d12743a72d407f816384fc15984dcffd6f`, `2fe2fd238845cdd208038ac55bbcd814391595e88bcb255d9b1d7b0d29e69fc8` or `cc03c61df98fd62e62cb3c168a7b5885c729691b2ccad8c035384f1b07de53cd`, the three MSI installers |

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | `QueryName` | `uzbvidt[.]club`, `alpharhymemound[.]github[.]io` or the `workers[.]dev` host listed under Indicators |
| Sysmon | 22 | `QueryName` | A stealer server listed under Indicators, from the code |
| Web proxy that reads encrypted traffic | none | URL | `telegra.ph` with `Ridge-brief-11-18`, `Record-garden-review-grove-11-29`, `Field-willow-coast-memo-12-04` or `Trail-fresh-spring-ledger-12-06`, from the code |
| Web proxy that reads encrypted traffic | none | Request body | A contract address listed under Indicators, in any letter case, from the code |

### Repository artifacts

| Where | What to match |
|---|---|
| README, About and release notes | No command, and a link to `share.google`, `uzbvidt[.]club`, `telegra.ph` or `workers[.]dev` in an offer of a paid desktop program |
| Topics | A tag that ends in `setup-failed-fix` |
| Commit titles | `keepalive update` from an automated job |

## Defense

**If you ran an installer from one of these repositories**

- Assume that the saved passwords, browser sessions, wallets and developer keys on that computer may have been taken, even if the installer ended with an error message.
- From a different device that you trust, change the saved passwords, sign out of every browser session and replace any developer keys that were on the computer.
- Move funds from any wallet that was on that computer to a new wallet set up on a clean device.
- If the installer was called `Setup.exe`, check the Microsoft Defender exclusion list for entries you did not add.

**For defenders**

- Treat a GitHub repository that offers a paid desktop program and sends you to an outside download as a warning sign, even when its README holds no command.
- Block or watch the hosts in the indicator list, and do not rely on ZIP hashes, because the files behind the links change often.
- Look for Defender exclusions that cover files from a downloaded installer, and for Node.js unpacked by an MSI installer on computers where nobody installed it.

## Unknowns

I did not contact any stealer server or run the three Node.js installers. The hidden program of the route 3 installer ran only for a few seconds in Triage. I know what the stealer looks for mainly from the text and the calls inside it, and I never saw it take anything.

I compared only two of the builds with each other. The other two closely match their description, but I did not compare their code. None of the four installers came from routes 4 and 5, and I did not decrypt or run the files from route 5.

## Notes

- Not every listed repository was checked as far as the ones described here, and some were added on resemblance only. One of those is `GpuPremierOrder/russlabr`, which had no link in its README. Its release archive has a Windows installer beside the same kinds of data files as an archive already examined in this case, and that installer was not read or run.
- The pictures of the repository, the `telegra.ph` page and the download page were captured on 2026-12-07.
- The two JavaScript pictures show decoded copies, so the line numbers are those of my copy and not of the original file. The two Ghidra pictures show the memory copy, and its headers were adjusted so that Ghidra can open it. A few dots before names such as `.stdio` come from the decoding.
- The owner addresses in the indicator list may belong to victims, since an account may have been taken over. I did not check that.
- `telegra.ph`, GitLab, GitHub Pages, Cloudflare Workers and Polygon are ordinary services, so block the specific page, host or contract and leave the services open.

## Indicators

You can find all 71 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `scheduler[.]aquacircle[.]work` | domain | stealer command-and-control host |
| `audit0[.]maxpark82[.]wiki` | domain | stealer command-and-control host |
| `lookup9[.]garden-commons[.]today` | domain | stealer command-and-control host |
| `relay[.]lightsquare[.]website` | domain | stealer command-and-control host |
| `uzbvidt[.]club` | domain | lure page download host |
| `square-lab-8f4d[.]giedriusjanonis376[.]workers[.]dev` | domain | lure page download host |
| `frost92[.]b-cdn[.]net` | domain | lure page download host |
| `mine-mods[.]b-cdn[.]net` | domain | lure page download host |
| `shortgala[.]top` | domain | lure page download host |
| `shorturl-team[.]space` | domain | lure page download host |
| `alpharhymemound[.]github[.]io` | domain | fake download page site |
| `hxxps://telegra[.]ph/Record-garden-review-grove-11-29` | URL | dead-drop page |
| `hxxps://telegra[.]ph/Field-willow-coast-memo-12-04` | URL | dead-drop page |
| `hxxps://telegra[.]ph/Ridge-brief-11-18` | URL | dead-drop page |
| `hxxps://telegra[.]ph/Trail-fresh-spring-ledger-12-06` | URL | dead-drop page |
| `0x137f88633b9498BDe2c9f59f8Ce4F8dC1275e391` | contract address | dead-drop smart contract |
| `0x89F8d2B0E64A2A74E811332E39C2D9A371c975A3` | contract address | dead-drop smart contract |
| `0x40f45eAd6aD29074187916266acD2b2BD5Bf1d31` | contract address | dead-drop smart contract |
| `0xe01AcD31dc4191E21a28b31BC08392892F56F703` | contract address | dead-drop smart contract |
| `ehayes-9967/guitar-pro-desktop` | GitHub repository | lure repository |
| `albert5828/keyshot-desktop` | GitHub repository | lure repository |
| `SparkLocustMinaret/serif-affinity-designer-2026` | GitHub repository | lure repository |
| `chaseboyd-17/gptlabs` | GitHub repository | lure repository |
| `terry-holmes71/devlabs` | GitHub repository | lure repository |
| `violetsanchez88/nlslabs` | GitHub repository | lure repository |
| `BlendEgretJudge/PClabs` | GitHub repository | lure repository |
| `SwordsmanMinaret/paragon-hard-disk-manager2026build` | GitHub repository | lure repository |
| `WinnerGeomancer26/revo-uninstaller-LatestPro2026` | GitHub repository | lure repository |
| `fueloutpostcraft/stellar-data-recovery2026build` | GitHub repository | lure repository |
| `GasBeauticianExalt/canva-AI-2026-for-windows` | GitHub repository | lure repository |
| `caroldixon39/davinclabs` | GitHub repository | lure repository |
| `hazelbryant785/umbrellalabs` | GitHub repository | lure repository |
| `payton-ward43/premierlabs` | GitHub repository | lure repository |
| `feelingfirespeed/easeus-data-recovery-wizard-2026Build` | GitHub repository | lure repository |
| `Layergloquay/neverlabs` | GitHub repository | lure repository |
| `DitchProviderSnap/adbelabs` | GitHub repository | lure repository |
| `torushorsepulse/Autodesk-Revit-2027-AI` | GitHub repository | lure repository |
| `WatchmanTunnel/uTorrentLatestFastest` | GitHub repository | lure repository |
| `devilcricketswitch84/davinci-resolve-studio21-ai` | GitHub repository | lure repository |
| `UpperWolfRemain17/Ai-illustrator-2026` | GitHub repository | lure repository |
| `PulverizeWhaleSense/capcut-ai-pc-full-version` | GitHub repository | lure repository |
| `BrookLegislator/adobe-illustrator-full-version` | GitHub repository | lure repository |
| `kylerobertson165/caplabs` | GitHub repository | lure repository |
| `Trianglechahearth/auslogics-boostspeed2026` | GitHub repository | lure repository |
| `PearlMizukage/topaz-video-enhancement-2026` | GitHub repository | lure repository |
| `BreakArcherRuin/jenny-mod-java-edition` | GitHub repository | lure repository |
| `VarnishSailmaker/jenny-mod-minecraft` | GitHub repository | lure repository |
| `FuchsiaLarva/jenny-mod-legacy-archive` | GitHub repository | lure repository |
| `Lacquereutreasure/PClabs` | GitHub repository | lure repository |
| `GpuPremierOrder/russlabr` | GitHub repository | lure repository |
| `clawwhaleannihilate/kmslabs` | GitHub repository | lure repository |
| `Destroyerterbarn/PClabs` | GitHub repository | lure repository |
| `KindStylistString/jenny-mod-official-download` | GitHub repository | lure repository |
| `rapidsshapefill/jenny-mod-forge-hub` | GitHub repository | lure repository |
| `CentralPaladin/acrobat2026Build` | GitHub repository | lure repository |
| `PlanetBuffaloChamber/Adobe-After-Effects-AI-Latest` | GitHub repository | lure repository |
| `brookdoortongs/driverbooster2026-installer` | GitHub repository | lure repository |
| `TabooController/Adobe-Lightroom-ClassicAi2026` | GitHub repository | lure repository |

13 e-mail addresses are listed only in [indicators.csv](indicators.csv), because they may belong to victims.

## Files

| SHA-256 | What it is |
| --- | --- |
| `a1745dc91b5c805694019637ce5bc7d12743a72d407f816384fc15984dcffd6f` | installer |
| `3b724a64392a9684409ce5e2682c51318707823384f56e4f5fa5ed366c73602d` | info-stealer program |
| `2fe2fd238845cdd208038ac55bbcd814391595e88bcb255d9b1d7b0d29e69fc8` | installer |
| `fe12fb5a80e9d678f999c2b207800b617ac6a1296fca8f8b145e4d7f455e561b` | info-stealer program |
| `150ed22367b93eabbd7df46725a22fa13e092b2e3ef9293bf6388fb1d50d7722` | installer |
| `5bb13b08497a8a6ed51c722d187ab0973cdada447a7e0e7fba761e817ee9d399` | info-stealer program |
| `cc03c61df98fd62e62cb3c168a7b5885c729691b2ccad8c035384f1b07de53cd` | installer |
| `f10bc0e287db09c25e61479cd230da7fea36ca61e8f32effce966c13e0fef7aa` | info-stealer program |
