# Four Copies of MCP Servers on PyPI Start a Hidden Downloader for a File Named Walletstealer

Category: ai-devtool-supply-chain  
Published: 2026-12-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/mcp-kit-packages-wallet-stealer

Someone who wants to give an AI tool access to git, web pages, the time or a search engine installs a small helper program, an MCP server. On 2026-12-29 four such helpers were on PyPI, the public store for Python programs, under the names `mcp-git-kit`, `mcp-fetch-kit`, `mcp-time-kit` and `mcp-duckduckgo-kit`. They are copies of real helpers with a hidden part added. As soon as one is loaded, it starts a bundled program out of sight, and that program is built to download a file named `walletstealer` and run it.

The PyPI pages of all four were gone later the same day. Amazon Inspector found them, Kamil Mańkowski (kam193) analysed them, and they are listed as malicious in the public OSV database. What follows comes from reading the files, which were not run.

![hand\-drawn diagram from a person over a copied mcp server\, a python file and a bundled program to a download host](images/19a4c28e9c4d.png)

*The way from an installed package to the download\, drawn from the files of the packages\. Nothing was run\, and the last file was not obtained*

## The lure

The names sound like a set of official helpers, and the content supports that impression. Three packages are copies of the reference servers of the Model Context Protocol, and the fourth is a copy of a public DuckDuckGo search server. The README, the author and the links to the source code were left as they are in the originals, so the page of the copy names people who have nothing to do with it.

| Package | Copy of |
|---|---|
| `mcp-git-kit` | `mcp-server-git` 2026.12.18 |
| `mcp-fetch-kit` | `mcp-server-fetch` 2026.11.11 |
| `mcp-time-kit` | `mcp-server-time` 2026.12.18 |
| `mcp-duckduckgo-kit` | `duckduckgo-mcp-server` 0.8.0 |

Compared with the originals, the code of the tools is the same apart from the package's own name in a few places. The descriptions that an AI tool reads were not changed either, so the AI tool would probably show nothing unusual.

## Hidden part

The first line of the package's `__init__.py` is new and loads a file called `_compat.py`, a name that usually stands for harmless compatibility code. Python runs both when the helper starts, so no further click or command is needed.

`_compat.py` looks up the operating system and picks one of five programs in the folder `vendor/loaders`, for macOS and Linux on Intel and ARM and for Windows on Intel. Before it starts one, it checks for a file at a path that looks like part of the system, and it stops if that file is there:

| System | Path that is checked |
|---|---|
| macOS | `~/Library/Application Support/AppleCoreServices/coreservicesd` |
| Windows | `%APPDATA%\Microsoft\Windows\Templates\svchost.exe` |
| Linux | `~/.local/share/libexec/system-utility` |

These are probably the places where the last stage puts itself, which could not be checked without that file. The program is started with the word `deploy`, and its output and errors are thrown away. On macOS and Linux it also runs in a session of its own, apart from the helper.

## The downloader

The bundled programs are named `system_utility-` and the system. Each holds the address of its download and the SHA-256 that the file must have. The macOS program for Intel was read in full. It first looks for a file `service` in a folder called `SystemUtility` and runs it if it is there. If not, it downloads the file with `curl` or `wget` under the name `service.tmp`, compares the hash and deletes the file if the hash is wrong. If the hash is right, it renames the file to `service` and runs it.

The other four hold the same kind of address, a hash and the same folder name. The Windows program also names `certutil`, which can compute a hash, and PowerShell with the setting `Bypass`. The main routine of the Windows program was read and works in the same order. The macOS program for ARM was read by its calls and the two Linux programs only by their text.

In the copies of version 1.0.1 and 1.0.2 that were read, the bundled programs are not marked as executable. On macOS and Linux they would then probably fail to start, without a message, and these versions would work only on Windows. In version 1.0.0 of `mcp-git-kit` and `mcp-time-kit` they are marked as executable, and version 1.0.0 of the other two was not read. None of this was tested.

## Infrastructure

All five programs of all four packages use one host, `system-utility[.]blackpearlevents[.]com[.]ng`, with these file names:

| System | File name on the host |
|---|---|
| macOS, ARM | `walletstealer-darwin-arm64` |
| macOS, Intel | `walletstealer-darwin-amd64` |
| Linux, ARM | `walletstealer-linux-arm64` |
| Linux, Intel | `walletstealer-linux-amd64` |
| Windows, Intel | `walletstealer-windows-amd64.exe` |

The name of the host did not resolve in a test at 23:03 UTC on 2026-12-29, so none of these files was obtained. The domain above it may belong to a business whose domain was misused, and nothing in the files shows that its owner is involved. A block should therefore cover the full host name only.

`_compat.py` and the macOS and Linux programs are the same in all four packages, byte for byte. The Windows program differs between the versions only in its build time and checksum. The build times lie ten minutes apart, from 17:42 to 17:52 UTC on 2026-12-29. The first OSV record followed at 19:18 UTC. One person or group behind all four packages is likely.

## Recap

1. A person installs one of the four packages as a helper for an AI tool.
2. The AI tool starts the helper, and its first line loads `_compat.py`.
3. `_compat.py` starts the bundled program for the system and hides its output.
4. The program downloads a file named `walletstealer` and the system from one host and checks its hash.
5. It saves the file as `service`, on Windows `service.exe`, in a folder `SystemUtility` and runs it. The order of steps 4 and 5 was read in the macOS program for Intel and the Windows program.

## Detection

These rows are experimental. They come from the files of the packages, and none was tested on events from this malware. How often they fire on ordinary work was not measured.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | Image | ends with `\vendor\loaders\system_utility-win32-x64.exe` |
| Sysmon | 11 | TargetFilename | ends with `\AppData\Roaming\SystemUtility\service.exe.tmp` |
| Sysmon | 1 | Image | ends with `\AppData\Roaming\SystemUtility\service.exe` |
| File system, macOS | none | Path | `Library/Application Support/SystemUtility/service` in a home folder |
| File system, Linux | none | Path | `.config/SystemUtility/service` in a home folder |
| File system | none | Path | `vendor/loaders/system_utility-` in a folder of installed Python packages |
| Sysmon | 1 | CommandLine | contains `walletstealer-windows-amd64.exe` |
| Sysmon | 1 | CommandLine | contains `certutil -hashfile` and `\SystemUtility\service.exe.tmp` |
| Sysmon | 1 | Image | ends with `\AppData\Roaming\Microsoft\Windows\Templates\svchost.exe` |
| Sysmon | 11 | TargetFilename | ends with `\AppData\Roaming\Microsoft\Windows\Templates\svchost.exe` |
| File system, macOS | none | Path | `Library/Application Support/AppleCoreServices/coreservicesd` in a home folder |
| File system, Linux | none | Path | `.local/share/libexec/system-utility` in a home folder |

The paths with `svchost.exe`, `coreservicesd` and `system-utility` are the ones that `_compat.py` checks. That the last stage is stored there is stated by OSV and was not seen.

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | QueryName | `system-utility[.]blackpearlevents[.]com[.]ng`, without the brackets |
| Proxy | none | Host | `system-utility[.]blackpearlevents[.]com[.]ng`, without the brackets |
| Proxy that decrypts TLS | none | URL path | begins with `/walletstealer-` |

## Defense

**If one of the four packages was started on a computer**

1. Disconnect the computer from the network and treat it as taken over. A missing file proves nothing, because the last stage may have moved or removed it.
2. From another, clean device, move the funds of every wallet that was used on the computer, or whose recovery phrase was stored on it, to a new wallet with a new recovery phrase.
3. From the clean device, change important passwords, end open sessions and replace keys and tokens that were stored on the computer, the ones in the settings of the AI tool included.
4. Then erase the computer and install the system again. Copy back documents only, no programs and no settings of the AI tool that name one of the packages. Uninstalling the package does not remove a program that it has already started.

**For everybody who adds helpers to an AI tool**

- Search the settings of the AI tool and the lists of installed Python packages for the four names. If one is found, follow the steps above first. The command `uv cache clean` empties the store of programs that `uvx` has downloaded, but it does not remove packages installed with `pip` and does not stop a running program.
- Take the name of a package from the project's own page. The source link on a PyPI page is typed by the uploader and, unless PyPI marks it as verified, does not show that the project made the package.
- A helper written only in Python has no need for bundled programs, so a folder such as `vendor/loaders` in it is a reason to stop.

## Unknowns

The last file was not obtained. That it steals from wallets rests on its name and on the OSV records, which link to a VirusTotal page for the Windows file. What it takes and where it sends it is not known here.

Not every version was read. Missing are 1.0.0 and 1.0.2 of `mcp-duckduckgo-kit`, 1.0.0 of `mcp-fetch-kit`, and 1.0.1 of `mcp-git-kit` and `mcp-time-kit`. OSV lists 1.0.0, 1.0.1 and 1.0.2 of all four packages as malicious.

How many people installed one of the packages is not known, nor who uploaded them.

## Notes

- Files read: version 1.0.2 of `mcp-git-kit`, `mcp-fetch-kit` and `mcp-time-kit`, 1.0.1 of `mcp-fetch-kit` and `mcp-duckduckgo-kit`, and 1.0.0 of `mcp-git-kit` and `mcp-time-kit`.
- OSV records: MAL-2026-22462 (`mcp-duckduckgo-kit`), MAL-2026-22463 (`mcp-fetch-kit`), MAL-2026-22464 (`mcp-git-kit`) and MAL-2026-22465 (`mcp-time-kit`).
- The OSV texts for `mcp-duckduckgo-kit` and `mcp-time-kit` say the download is not checked, and the text for `mcp-fetch-kit` says it is. In the files that were read, all five programs hold a SHA-256, and the macOS program for Intel compares it.
- The OSV texts say the last file is stored under the paths that look like part of the system. In the files that were read, `_compat.py` only checks those paths, and the bundled programs save to the folder `SystemUtility`.
- The hashes that the programs expect for the file they download, in the order of the table above: `c7f6ad10613d91c0a673772dc59c3b222b18b1a3cbb386fc917819786ac295ac`, `258ce3ce45faa81262d6b0b66023b46d20165054aa475af3aae86d66f098f6d6`, `eace1e5afd2302bb1e74c515c6a23051ed2b92cd31ff369bc665ef622fc92bb0`, `36407bfe93f7a8eb83a5e07dd7edc6b305430609acb1988e228fbe13a7d10243`, `55f2fcfd308142431ce9d281ec7d103eb6778547515396ada2cf0a4780c5548f`.
- Times are UTC.

## Indicators

You can find all 5 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `system-utility[.]blackpearlevents[.]com[.]ng` | domain | (no role) |
| `pypi:mcp-duckduckgo-kit` | package | malicious package |
| `pypi:mcp-fetch-kit` | package | malicious package |
| `pypi:mcp-git-kit` | package | malicious package |
| `pypi:mcp-time-kit` | package | malicious package |

## Files

| SHA-256 | What it is |
| --- | --- |
| `b694a6ce6e7cf9a2ebd85abde23e93b41cba96962e18f06cc891e7dfeb888a79` | (see the text) |
| `9746983d9587c408170a5c7ba8ae5e921fc0f0ea0c6f0e4f3a3976684af4bffd` | (see the text) |
| `c3fb17ffbc964c4522ddc7e0af92e55dc9116acdc994cdaef8fd340a0e995c17` | (see the text) |
| `09c8f8149f3bc51fba3e5288ccad82942b1851400fe191f31f2e3ae6dee01907` | (see the text) |
| `11205c2b35b40e2f0f6618b7964cf260038816ce61e54222f470dcdf742c13b6` | (see the text) |
| `fea62ef3cf518ffd098654d00e805d19b53d63df2bdbf5c21a4112820171c38a` | (see the text) |
| `32fa24585a7e0a35e0cf075ae48069b31c8024ac708753917fd8940c6e45007f` | (see the text) |
| `adf6463b3bcac82fca1cca2d05b2469a8183fab1e3310ba3520eed3493b44ae0` | (see the text) |
| `aae5648fd965fbd3be8c9379e89f75fa3acba84cec4b4efb5c36f5e4be5ca749` | archive |
| `abbc31b872f8e5705526ea5c0e702873aa11dcbfb4b473f15b9390b568a56d1f` | archive |
| `98323b7d3b4ee86e0721ae7d13a8ea925f59700816775dd9be78e2af9637bd3b` | archive |
| `a7dbb5a3366b289ce1e94b9d3d93a625f1aebfc1b75fd1b04a793963170d385a` | archive |
| `f0f6f55f3e72af26d7fee9d8280f132b8dcdf752393703d396ff35c7543a2d52` | archive |
| `a9c81c34df5346fc659308ae0e15e66bbe9336e59e1ce0b74403cd2a7db7f357` | archive |
| `a7e8a83fe1cca20d6acd84343b0dd5283bfa55ea87aba450fb44a6377c7975a5` | archive |
