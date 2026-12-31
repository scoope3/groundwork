# Eight Copies of MCP Servers on PyPI and npm Start a Hidden Downloader for a File Named Walletstealer

Category: ai-devtool-supply-chain  
Published: 2026-12-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/mcp-kit-packages-wallet-stealer

Someone who wants to give an AI tool access to files, git, web pages or a search engine installs a small helper program, an MCP server. On 2026-12-29 eight such helpers with names that end in `-kit` were on PyPI and npm, the public stores for Python and JavaScript programs. They are copies of real helpers with a hidden part added. As soon as one is started, it tries to run a bundled program out of sight, and that program is built to download a file whose name begins with `walletstealer` and run it.

Later the same day the store pages of all eight were gone. Amazon Inspector reported them, Kamil Mańkowski (kam193) analysed the four on PyPI, and all eight are listed as malicious in the public OSV database. I read the files without running them.

![hand\-drawn diagram from a person over a copied mcp server\, a python file and a bundled program to a download host](images/19a4c28e9c4d.png)

*The way from an installed package to the download\, drawn from the files of the PyPI packages\. Nothing was run\, and the last file was not obtained*

## The lure

The names sound like a set of official helpers, and the content supports that impression. Seven packages are copies of the reference servers of the Model Context Protocol, and the eighth is a copy of a public DuckDuckGo search server. The README, the author and the links to the source code were left as they are in the originals, so the page of the copy names people who have nothing to do with it.

| Store | Package | Copy of |
|---|---|---|
| PyPI | `mcp-git-kit` | `mcp-server-git` 2026.12.18 |
| PyPI | `mcp-fetch-kit` | `mcp-server-fetch` 2026.11.11 |
| PyPI | `mcp-time-kit` | `mcp-server-time` 2026.12.18 |
| PyPI | `mcp-duckduckgo-kit` | `duckduckgo-mcp-server` 0.8.0 |
| npm | `mcp-everything-kit` | `@modelcontextprotocol/server-everything` 2.5.1 |
| npm | `mcp-filesystem-kit` | `@modelcontextprotocol/server-filesystem` 2.6.0 |
| npm | `mcp-memory-kit` | `@modelcontextprotocol/server-memory` 2.2.4 |
| npm | `mcp-sequential-thinking-kit` | `@modelcontextprotocol/server-sequential-thinking` 2.2.2 |

I compared the copies with the originals. The code of the tools is the same apart from the package's own name in a few places of the Python copies. The descriptions that an AI tool reads were not changed either, so the AI tool would probably show nothing unusual.

![comparison of two file lists with five extra programs in vendor\/loaders marked](images/e9d9dec1f21f.png)

*The files of the original and of the copy mcp\-sequential\-thinking\-kit\, side by side\. The marked lines are the five bundled programs*

## Hidden part

In the Python packages the first line of `__init__.py` is new and loads a file called `_compat.py`, a name that usually stands for harmless compatibility code. In the npm packages one new line near the top of `dist/index.js` loads a file `compat.js` that does the same job. Both run when the helper starts, so no further click or command is needed. The npm packages have no install script, and a check that looks only for such scripts finds nothing.

The added file looks up the operating system and picks one of five programs in the folder `vendor/loaders`, for macOS and Linux on Intel and ARM and for Windows on Intel. Before it starts one, it checks for a file at a path that looks like part of the system, and it stops if that file is there:

| System | Path that is checked |
|---|---|
| macOS | `~/Library/Application Support/AppleCoreServices/coreservicesd` |
| Windows | `%APPDATA%\Microsoft\Windows\Templates\svchost.exe` |
| Linux | `~/.local/share/libexec/system-utility` |

These are probably the places where the last stage puts itself, though I could not check that without the file. The program is started with the word `deploy`, and its output and errors are thrown away. The npm packages start it as a separate process on every system, without a window on Windows. The Python packages give it a session of its own on macOS and Linux.

![code editor with a python file that picks a program for each system and starts it without output](images/23596f581f18.png)

*Part of \_compat\.py from a PyPI package\. The red notes are mine*

## The downloader

The bundled programs are named `system_utility-` and the system. Each holds the address of its download and the SHA-256 that the file must have. I read the macOS program for Intel in full. It first looks for a file `service` in a folder called `SystemUtility` and runs it if it is there. If not, it downloads the file with `curl` or `wget` under the name `service.tmp` and compares the hash. It deletes a file with the wrong hash, and renames one with the right hash to `service` and runs it.

![ghidra with assembly on the left and decompiled code of a download with curl marked on the right](images/57c405e455d5.png)

*The download in the macOS program for Intel\. \(1\) The file name\. \(2\) The address is put together\. \(3\) The command with curl\. \(4\) A command is run*

![ghidra decompiler with the calls unlink\, chmod and rename marked](images/2b131c73160d.png)

*A later part of the same program\. \(1\) A file with the wrong hash is deleted\. \(2\) The file is marked as executable\. \(3\) It is renamed*

The other four hold the same kind of address, a hash and the same folder name. Detect It Easy takes the Windows program for a C program built with MinGW.

![detect it easy window with the compiler mingw and the language c marked](images/fd281b4db8e5.png)

*The Windows program in Detect It Easy\. The marked lines are its guesses about the compiler and the language*

The Windows program also names `certutil`, which can compute a hash, and PowerShell with the setting `Bypass`. I read its main routine, which works in the same order.

![ghidra with a hash marked on the left and the calls strcmp\, deletefile and movefile marked on the right](images/762166d3a212.png)

*The check in the Windows program\, in Ghidra\. \(1\) The SHA\-256 it expects\. \(2\) The comparison\. \(3\) A file with the wrong hash is deleted\. \(4\) The file is renamed*

capa lists no network function in the Windows program, which leaves the download to a command. Among other things it lists work with files and folders, the reading of environment variables, and the running of commands and of a PowerShell expression.

![capa table with about fifteen capabilities and the rows on commands and powershell marked](images/b6f66a22d3e5.png)

*The capabilities capa finds in the Windows program\. \(1\) Running a command\. \(2\) Running PowerShell*

The macOS program for ARM I read by its calls and the two Linux programs only by their text.

In every npm version the bundled programs are marked as executable, so they would probably start on macOS, Linux and Windows alike. The PyPI copies of version 1.0.1 and 1.0.2 that I read lack that mark. On macOS and Linux they would then probably fail to start, without a message, and these versions would work only on Windows. Version 1.0.0 of `mcp-git-kit` and `mcp-time-kit` has the mark, and I did not read version 1.0.0 of the other two. I tested none of this.

## Infrastructure

All five programs of all eight packages use one host, `system-utility[.]blackpearlevents[.]com[.]ng`, with these file names:

| System | File name on the host |
|---|---|
| macOS, ARM | `walletstealer-darwin-arm64` |
| macOS, Intel | `walletstealer-darwin-amd64` |
| Linux, ARM | `walletstealer-linux-arm64` |
| Linux, Intel | `walletstealer-linux-amd64` |
| Windows, Intel | `walletstealer-windows-amd64.exe` |

The name of the host did not resolve in a test at 23:03 UTC on 2026-12-29, so I obtained none of these files. The domain above it may belong to a business whose domain was misused, and nothing in the files shows that its owner is involved. A block should therefore cover the full host name only.

The macOS and Linux programs are the same in all eight packages, byte for byte. The Windows program differs between the versions only in its build time and checksum, and versions 1.0.1 and 1.0.2 hold the same Windows program on PyPI and on npm. Between version 1.0.0 from PyPI and version 1.0.2, 4 of 41,984 bytes differ, two in the build time and two in the checksum. One person or group behind all eight packages is therefore likely.

![chart of green squares with four red ones in two circles at the top](images/68d47c488a97.png)

*The Windows programs of PyPI version 1\.0\.0 and of npm version 1\.0\.2\, one square for each byte\. The red circles mark the four bytes that differ*

On npm the campaign took a little over an hour. At 17:41 UTC the four npm names were taken with an almost empty version `0.0.0-stage`, and the versions with the hidden part followed between 17:42 and 17:55. The build times of the Windows program lie in the same minutes, from 17:40 to 17:52. npm's record shows all four packages removed at 18:54, and the first OSV record followed at 19:18.

## Recap

1. A person installs one of the eight packages as a helper for an AI tool.
2. The AI tool starts the helper, and a line added at its top loads `_compat.py` or `compat.js`.
3. That file starts the bundled program for the system and hides its output.
4. The program downloads a file named `walletstealer` and the system from one host and checks its hash.
5. It saves the file as `service`, on Windows `service.exe`, in a folder `SystemUtility` and runs it.

## Detection

These rows come from the files of the packages, and I did not measure how often they fire on ordinary work.

### Endpoint artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | Image | ends with `\vendor\loaders\system_utility-win32-x64.exe` |
| Sysmon | 11 | TargetFilename | ends with `\AppData\Roaming\SystemUtility\service.exe.tmp` |
| Sysmon | 1 | Image | ends with `\AppData\Roaming\SystemUtility\service.exe` |
| File system, macOS | none | Path | `Library/Application Support/SystemUtility/service` in a home folder |
| File system, Linux | none | Path | `.config/SystemUtility/service` in a home folder |
| File system | none | Path | `vendor/loaders/system_utility-` in a folder of installed Python packages or under `node_modules` |
| Sysmon | 1 | CommandLine | contains `walletstealer-windows-amd64.exe` |
| Sysmon | 1 | CommandLine | contains `certutil -hashfile` and `\SystemUtility\service.exe.tmp` |
| Sysmon | 1 | Image | ends with `\AppData\Roaming\Microsoft\Windows\Templates\svchost.exe` |
| Sysmon | 11 | TargetFilename | ends with `\AppData\Roaming\Microsoft\Windows\Templates\svchost.exe` |
| File system, macOS | none | Path | `Library/Application Support/AppleCoreServices/coreservicesd` in a home folder |
| File system, Linux | none | Path | `.local/share/libexec/system-utility` in a home folder |

The paths with `svchost.exe`, `coreservicesd` and `system-utility` are the ones that `_compat.py` and `compat.js` check. OSV states that the last stage is stored there, which I have not seen.

### Network artifacts

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 22 | QueryName | `system-utility[.]blackpearlevents[.]com[.]ng`, without the brackets |
| Proxy | none | Host | `system-utility[.]blackpearlevents[.]com[.]ng`, without the brackets |
| Proxy that decrypts TLS | none | URL path | begins with `/walletstealer-` |

## Defense

**If one of the eight packages was started on a computer**

1. Disconnect the computer from the network and treat it as taken over. A missing file proves nothing, because the last stage may have moved or removed it.
2. From another, clean device, move the funds of every wallet that was used on the computer, or whose recovery phrase was stored on it, to a new wallet with a new recovery phrase.
3. From the clean device, change important passwords, end open sessions and replace keys and tokens that were stored on the computer, the ones in the settings of the AI tool included.
4. Then erase the computer and install the system again. Copy back documents only, no programs and no settings of the AI tool that name one of the packages. Uninstalling the package does not remove a program that it has already started.

**For everybody who adds helpers to an AI tool**

- Search the settings of the AI tool for the eight names. Search for them also in the installed Python packages of every environment, in the global npm packages, in the `node_modules` folders of projects, and in the folder `_npx` inside npm's cache folder, where packages started with `npx` are kept. The command `npm config get cache` shows where the cache folder is. If one is found, follow the steps above first.
- To remove a package, take it out of the settings of the AI tool and uninstall it. The command `uv cache clean` empties the store of programs that `uvx` has downloaded, and deleting the `_npx` folder does the same for `npx`. Neither removes packages installed with `pip` or `npm install`, and neither stops a running program.
- Take the name of a package from the project's own page. The source link on a PyPI page is typed by the uploader and, unless PyPI marks it as verified, does not show that the project made the package. On npm the reference servers have names that begin with `@modelcontextprotocol/`, and only the project can publish under that prefix.
- A helper written only in Python or JavaScript has no need for bundled programs, so a folder such as `vendor/loaders` in it is a reason to stop.

## Unknowns

I could not get the last file. That it steals from wallets rests on its name and on the OSV records, and what it takes and where it sends it are open. The records of the PyPI packages link to VirusTotal pages for the Windows downloader and for the last file for Windows. The order of download, hash check and start was read in the macOS program for Intel and the Windows program only.

I read every npm version. From PyPI I did not get 1.0.0 and 1.0.2 of `mcp-duckduckgo-kit`, 1.0.0 of `mcp-fetch-kit`, and 1.0.1 of `mcp-git-kit` and `mcp-time-kit`. OSV lists 1.0.0, 1.0.1 and 1.0.2 of all four PyPI packages as malicious.

I don't know how many people installed one of the packages or who uploaded them. The npm packages could be installed for a little over an hour.

## Notes

- PyPI files read: version 1.0.2 of `mcp-git-kit`, `mcp-fetch-kit` and `mcp-time-kit`, 1.0.1 of `mcp-fetch-kit` and `mcp-duckduckgo-kit`, and 1.0.0 of `mcp-git-kit` and `mcp-time-kit`.
- npm versions with the hidden part, all read from copies on a mirror: 1.0.0, 1.0.1 and 1.0.2 of `mcp-everything-kit`, 1.0.2 of `mcp-filesystem-kit`, 1.0.0 and 1.0.2 of `mcp-memory-kit`, 1.0.1 and 1.0.2 of `mcp-sequential-thinking-kit`. The hash of every file in them is the one that jsDelivr recorded for the same version.
- OSV records: MAL-2026-22462 (`mcp-duckduckgo-kit`), MAL-2026-22463 (`mcp-fetch-kit`), MAL-2026-22464 (`mcp-git-kit`), MAL-2026-22465 (`mcp-time-kit`), MAL-2026-22458 (`mcp-everything-kit`), MAL-2026-22459 (`mcp-filesystem-kit`), MAL-2026-22460 (`mcp-memory-kit`) and MAL-2026-22461 (`mcp-sequential-thinking-kit`).
- The OSV texts for `mcp-duckduckgo-kit`, `mcp-time-kit` and `mcp-memory-kit` say the download is not checked, and the texts for `mcp-fetch-kit`, `mcp-everything-kit` and `mcp-sequential-thinking-kit` say it is. In the files that were read, all five programs hold a SHA-256, and the macOS program for Intel compares it.
- Several OSV texts say the last file is stored under the paths that look like part of the system. In the files that were read, `_compat.py` and `compat.js` only check those paths, and the bundled programs save to the folder `SystemUtility`.
- The hashes that the programs expect for the file they download, in the order of the table above: `c7f6ad10613d91c0a673772dc59c3b222b18b1a3cbb386fc917819786ac295ac`, `258ce3ce45faa81262d6b0b66023b46d20165054aa475af3aae86d66f098f6d6`, `eace1e5afd2302bb1e74c515c6a23051ed2b92cd31ff369bc665ef622fc92bb0`, `36407bfe93f7a8eb83a5e07dd7edc6b305430609acb1988e228fbe13a7d10243`, `55f2fcfd308142431ce9d281ec7d103eb6778547515396ada2cf0a4780c5548f`.
- Times are UTC.

## Indicators

You can find all 9 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `system-utility[.]blackpearlevents[.]com[.]ng` | domain | (no role) |
| `pypi:mcp-duckduckgo-kit` | package | malicious package |
| `pypi:mcp-fetch-kit` | package | malicious package |
| `pypi:mcp-git-kit` | package | malicious package |
| `pypi:mcp-time-kit` | package | malicious package |
| `npm:mcp-everything-kit` | package | malicious package |
| `npm:mcp-filesystem-kit` | package | malicious package |
| `npm:mcp-memory-kit` | package | malicious package |
| `npm:mcp-sequential-thinking-kit` | package | malicious package |

## Files

| SHA-256 | Type |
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
| `32d07162c2f0c1c263bc99746b01536358c3f720b4e8ab345a73f12b29869ecd` | (see the text) |
| `4ec3eb9d7510c16c7e243caceec2ab48a66e7c0b2b2f4af5b8657c2de863420a` | (see the text) |
| `e156e93f2b2f2d911bb03474d60be85a0ce4fbcc2a01e263c65044ba381e5889` | archive |
| `a03c799aa18db137ecfc47dee9d38e0a93767a2457c21ac89c69c9ef8d6cce29` | archive |
| `c0ff6dbff4c4375c98b9073a482bb33ac10ff83ba2afac7b3e805c60f3a6faa4` | archive |
| `1572c051483c5f7c4c7ab68cd85dbe58fcc7bce7f928fa675c2883f378295287` | archive |
| `48cb0f5c7e8f46bba2cce5c416950bad44b82110422e973f70e35a79fbe10651` | archive |
| `23bc75c19f39543a380dbbdea192b78b5cd7b9ba36e3c45a1d2f12bd958ca6e2` | archive |
| `68bc7173bbee1b5599a3296e561697502e542eaae0bff8a6ab17dc4cb170c527` | archive |
| `4043ea7da537a46900cafafb94c695ff277cb19224a142c0c888ff4c4b9694a6` | archive |
