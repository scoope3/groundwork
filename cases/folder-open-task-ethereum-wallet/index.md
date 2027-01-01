# Hidden VS Code Task in at Least 700 GitHub Repositories Starts a Script That Reads Its Server From an Ethereum Wallet

Category: ai-devtool-supply-chain  
Published: 2026-12-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/folder-open-task-ethereum-wallet

A developer opens a project in VS Code, which can be their own or a colleague's. If the folder is trusted and automatic tasks are allowed, a hidden task starts a script that lies in the `.vscode` folder under a name such as `ini`. The terminal shows nothing. The script asks public Ethereum servers for the latest transaction of one wallet, reads the address of its server out of it, fetches code from there and runs it.

Code search on GitHub showed at least 700 public repositories of 342 owners with this task on 2026-12-26. Most of these owners are probably victims whose repositories were changed, so I name none of them. I decoded ten saved copies of the script, and what this page says about the script comes from them.

The campaign is already public. The Hacker News, citing Apiiro and SafeDep, described it as PolinRider on 2026-11-26 with the same wallet and the same two web addresses on the server, `/0x/cls` and `/0x/ls`, and counted at least 7,609 repositories. StepSecurity wrote about it on the same day. The reports I could read do not name the script files listed here, and Apiiro's own page did not show its text.

![hand\-drawn diagram from a developer over a hidden task and a script to public ethereum servers and the attacker\'s server](images/615a7edd746a.png)

*The way from an opened folder to the attacker\'s code\, drawn from the task files and the decoded script\. Nothing was run*

## The lure

VS Code can start a task when a folder is opened. Projects use this for honest reasons, for example to start a build. The file for it is `.vscode/tasks.json`, and in these repositories it is 891 bytes long and tells VS Code to run `node` on a script in the same folder. Its settings keep the terminal hidden and close it at the end.

![code editor with a vs code task that runs node on a script when the folder opens](images/beba3c23a1dd.png)

*One of the seven versions of tasks\.json\. The red notes are mine*

I found seven versions of the file, and they differ in one letter, the last one of the script's name. The script is called `ini`, `ing`, `inj`, `ink`, `inl`, `ino` or `inq` and has no file ending. GitHub's search shows at most 100 copies of one file and stopped at 100 for all seven, so 700 is the lowest possible number. Forks, private repositories and other branches are not in it.

Among 292 other task files that I read, 123 start `node` when the folder opens, and none of those points to a file without an ending in `.vscode`.

The Hacker News wrote on 2026-03-23 that VS Code turns automatic tasks off by default from version 1.109 on. StepSecurity describes copies of the campaign that bring a `settings.json` to turn them on again.

## The script

The script is one line of 19 to 34 KB that begins with 262 tabs, so an editor without line wrapping shows an empty file.

![code editor window that looks empty](images/b944fdbdf15c.png)

*One of the ten scripts in an editor with line wrapping switched off*

A hex editor shows the tabs and the code after them.

![hex editor with rows of the byte 09 and the first bytes of a script after them marked](images/e76d2050b23f.png)

*The same file in wxHexEditor\. \(1\) Rows of the byte 09\, which is a tab\. \(2\) The script begins*

The ten copies look different from outside, and inside all ten is the same program. It stores strings as base64 with a changed alphabet, in which the small letters come first. With that alphabet, CyberChef turns them back into text.

![cyberchef with a base64 recipe that uses its own alphabet and a list of decoded strings](images/4941942bf5e7.png)

*24 strings of the script in CyberChef\. \(1\) The changed alphabet\. \(2\) The strings in clear text*

The program holds one Ethereum wallet, the addresses of five public Ethereum servers and the paths `/0x/cls` and `/0x/ls`. It reads the latest transaction of the wallet to learn the address of the attacker's server, asks that server with a request header named `Sec-V`, and runs what comes back. For one part it starts a second `node` process that is detached and hidden and gets its code through the input, so that code does not have to be written to a file.

Whoever controls the wallet can name a new server with one transaction, and no repository has to be changed for it. The five Ethereum servers are honest public services and are no sign of an attack by themselves.

![two code editor views that read a wallet\'s transaction and take an address out of it](images/de5ec422922d.png)

*Two parts of the script in my decoded copy\. The red notes are mine\, and the word covered stands in place of a key*

The wallet is `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3`. SafeDep's post of 2026-11-24 says it had been in use since 2026-09-04.

### Fake fonts

In other repositories the same kind of task starts `node` on a file that is named like a font. I read 76 different task files of this kind, saved on 2026-12-26 and found in 81 public repositories of 68 owners. Nearly all use names from the Font Awesome icon set, most often `fa-solid-900.woff2`, which many websites really have. The command first checks that `node` is there and then runs the font file as a script, and in 75 of the 76 files the terminal stays hidden. I treat these owners as victims too.

I decoded one of these files. It is 27 KB of JavaScript behind 941 blanks and has no font in it. It asks the same five Ethereum servers as the script above, uses the same paths `/0x/cls` and `/0x/ls` and sends the same `Sec-V` header. The wallet is a different one, `0xa322E5f3D311D3080e6f0121063e9aDC2490Ef1a`, which SafeDep's post of 2026-09-30 names. This makes it likely that both belong to one campaign, though a copied kit would look the same. JFrog and OpenSourceMalware described fake fonts of this kind earlier in 2026.

## The repositories

Most of the 579 repositories with known dates are older than this wave. None of them was created in December, and 39 were created since 2026-10-01.

To see when the current commit with the script reached GitHub, I picked 80 of the 700 repositories at random and looked them up on 2026-12-29. In 71 the default branch has a commit for the script's file, and in the other nine the file had no history there that day. The dates written in the commits go back as far as 2022. GitHub's record of pushes gives later dates: 68 of the 71 commits reached GitHub between 2026-12-01 and 2026-12-28, the other three in the second half of November.

![bar chart of pushes a day from december 1 to 28 with the highest bar\, 14\, on december 14](images/f39f143ae835.png)

*Day of the push that brought the current commit with the script\, from GitHub\'s own record\, for 68 of 71 sampled repositories\. The other three are from November*

The first infection may be older. 68 of the 71 repositories had at least one earlier force push since 2026-11-01, so the script may have been there before in an older form of the commit.

69 of the 71 commits came with a force push, which replaces the history on GitHub with another one. A commit with an old date makes it look as if the script had been there for months or years, and the reports on PolinRider describe the same rewriting of old commits. In 62 of the 71 GitHub records the push under the account of the repository's owner, so the attacker probably had the owner's login or token, though an owner can also have pushed a changed copy without knowing it. In the other nine it names a different account, which for an organisation is normal.

## Infrastructure

### Short links

Other repositories carry a task that fetches from a link at `short[.]gy` when the folder opens and passes the answer to the shell. Public scans show links ending on `165[.]140[.]86[.]190` and on apps at `vercel[.]app`, under `/task/mac`, `/task/windows` or `/task/linux`. One task file, found in two repositories, names an app at `vercel[.]app` itself. `165[.]140[.]86[.]190` and three of the apps gave the same answer of 28 bytes, so one operator behind them is likely. I read no program from these links.

| Link or host | Role | Named by OpenSourceMalware |
|---|---|---|
| `gurucooldown[.]short[.]gy` | link in a task | yes |
| `chvsvr[.]short[.]gy` | link in a task | yes |
| `cgbrandh[.]short[.]gy` | link in a task | yes |
| `pesncv[.]short[.]gy` | link, seen in public scans only | yes |
| `locservice[.]short[.]gy` | link in a task | no |
| `lackservice[.]short[.]gy` | link in a task | no |
| `othiisrue[.]short[.]gy` | link, seen in public scans only | no |
| `default-configuration[.]vercel[.]app` | named in a task, answered 451 on 2026-12-31 | yes |
| `georgeservice77[.]vercel[.]app` | link target | yes |
| `alanservice[.]vercel[.]app` | link target | yes |
| `davhub88[.]vercel[.]app` | link target | no |
| `josehub88[.]vercel[.]app` | link target | no |
| `brianwebpool[.]vercel[.]app` | link target, answered 451 with another text | no |
| `165[.]140[.]86[.]190` | link target | no |

OpenSourceMalware described these links on 2026-03-31 under the name TasksJacker and connects them to the account behind PolinRider. I found no shared host, wallet or file between these links and the script above. In December four of the apps answered public scans with the error 451, and `locservice[.]short[.]gy` answered 403 on 2026-12-25. With so few scans, I can't say that the links have stopped.

## Recap

1. A repository carries a changed `.vscode/tasks.json` and a script, which has no file ending or is named like a font.
2. Somebody opens the folder in VS Code, trusts it, and automatic tasks are allowed.
3. The hidden task starts `node` on the script.
4. The script reads the latest transaction of a wallet from a public Ethereum server and gets the address of the attacker's server from it.
5. It fetches code from that server and runs it, in part in a hidden second process.

## Detection

These rows come from the task files and the decoded program, and I did not measure how often they fire on ordinary work.

### Endpoint artifacts

The editor starts `node` with a file that has no ending. All three rows have to match in one event:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | ParentImage | ends with `\Code.exe`. Editors built on VS Code have their own name here |
| Sysmon | 1 | Image | ends with `\node.exe` |
| Sysmon | 1 | CommandLine | matches `[\\/]\.vscode[\\/][^\\/.\s"]+"?\s*$` |

`node` is started on a font file, which has no honest reason that I know of. Both rows have to match in one event, and the pattern matches all 151 `node` calls on a font in those 76 files:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | Image | ends with `\node.exe` |
| Sysmon | 1 | CommandLine | matches `\.(woff2?\|ttf\|otf\|eot)"?\s*$` |

The script starts its hidden second process. Honest tools can do this too:

| Log | Event ID | Field | Value |
|---|---|---|---|
| Sysmon | 1 | ParentImage | ends with `\node.exe` |
| Sysmon | 1 | Image | ends with `\node.exe` |
| Sysmon | 1 | CommandLine | matches `\s-i(\s\|$)` |

The script has no check for Windows, so macOS and Linux are open to it as well. There the thing to look for is the same, the editor as the parent and `node` with a file in `.vscode`, but no rule is written for it here.

### Network artifacts

SafeDep and StepSecurity report that the script reaches its server over plain HTTP on port 443. A proxy or network sensor that sees this traffic can read the path.

| Log | Event ID | Field | Value |
|---|---|---|---|
| Proxy, W3C format | none | cs-uri-stem | is `/0x/cls` or `/0x/ls` |
| Proxy with request headers | none | request header | `Sec-V` is present |
| Sysmon | 22 | QueryName | for the short links only: the `short[.]gy` and `vercel[.]app` names in the table above, without the brackets |

## Defense

**If you have repositories on GitHub**

- In GitHub's search box, search `user:YOURNAME path:.vscode folderOpen`, or `org:NAME` in place of `user:YOURNAME` for an organisation. Open every `tasks.json` it lists and look for a command that runs a file without an ending in `.vscode`, or one that runs `node` on a font file.
- The search leaves out forks and other branches. Run `git log --all -- .vscode` in each clone as well.

**If you find the task**

1. Do not open the folder in an editor. Read the files on GitHub or in a plain text viewer.
2. Disconnect every computer that opened the folder with automatic tasks allowed, and treat it as taken over.
3. From a clean computer, end all sessions and replace the GitHub, npm, SSH and cloud secrets. Then rebuild the infected computer.
4. Remove the task and the script on every branch. This may not be enough, because reports on PolinRider also describe hidden code in build settings files such as `postcss.config.mjs`, in fake font files and in `.vscode/settings.json`. Compare every branch with a copy from before the change.
5. Block force pushes, and trust GitHub's push times more than the dates in commits, since those can be set freely.

**For everybody who uses VS Code**

- Keep automatic tasks set to off (`task.allowAutomaticTasks`), also for your own projects, and open unknown folders in Restricted Mode.

## File hashes

| File | SHA-256 |
|---|---|
| `tasks.json`, version 1 of 7 | `4f827dd29aa477fdaafdd0367959e52c8a20d633b3595844a12e929088b47c8d` |
| `tasks.json`, version 2 of 7 | `9d5301c27a39bf674952b2972e99e70e4ee74594d74917a20af543f6bf7f87b3` |
| `tasks.json`, version 3 of 7 | `f79f267934c42a01bda748b5ce8b7ecc11bb4f6eecbcd40d1d794bdabcec1765` |
| `tasks.json`, version 4 of 7 | `503fd7e281e0e5d7d598f9243c6b6c782d1bdce8be39fbd743f2fd6e99e5850a` |
| `tasks.json`, version 5 of 7 | `a9e241660b045d1ceaefe1412a0ad7681661441d329249fc1c8acb9e001694f5` |
| `tasks.json`, version 6 of 7 | `649a5ec8a10a98ae90d2406e200dbe5fc015fb6e187f98ec9cdcca41887fbf82` |
| `tasks.json`, version 7 of 7 | `4a2c37f10998d86992da9aa23cc378b5e96aa616383dc57843e57bdd63852719` |

The ten scripts that were checked all have different hashes, so none is listed. The fake font I decoded has the SHA-256 `fb23a2532b38d50370ff156bcc79e1c60ded946aa33bcea15fd73f7a8dcd1366`.

## Unknowns

I ran nothing and contacted no server of the attackers, so which server the two wallets name today and what it sends are open. I did not look into how the attackers got into these repositories. StepSecurity says that other PolinRider victims reported a stolen GitHub token. I don't know how many of the 700 are among the 7,609 in the public count.

The Hacker News and OpenSourceMalware connect the campaign to North Korea. That is their finding, and I did not test it. The same wallet and paths make it likely that the repositories with the script in `.vscode` belong to PolinRider, though a copied kit would look the same.

I found no count of people who opened one of these folders.

## Notes

- The last two decoding steps were done twice with separately written code, and both gave the same file.
- Reports used:
  - The Hacker News, 2026-03-23, `thehackernews.com/2026/03/north-korean-hackers-abuse-vs-code-auto.html`
  - The Hacker News, 2026-11-26, `thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html`
  - StepSecurity, 2026-11-26, updated 2026-11-27, `stepsecurity.io/blog/polinrider-malware-open-source-pull-requests`
  - SafeDep, 2026-09-30, `safedep.io/polinrider-ethereum-c2-github-repositories/`
  - SafeDep, 2026-11-24, updated 2026-11-28, `safedep.io/blog/polinrider-python-loader-ethereum-calldata`
  - OpenSourceMalware, 2026-03-31, `opensourcemalware.com/blog/tasksjacker-dprk-attack-github-vscode`
  - OpenSourceMalware, 2026-04-12, `opensourcemalware.com/blog/polinrider-rides-again-north-korean-attack-expands-across-github`
  - JFrog, 2026-06-24, `research.jfrog.com/post/hijacked-npm-vscode-tasks-blockchain/`
  - Cloud Security Alliance, 2026-11-29, `labs.cloudsecurityalliance.org/research/csa-research-note-polinrider-github-repo-poisoning-20261129/`. The cleaning advice in the defence part follows it.
- Times are UTC.

## Indicators

You can find all 14 indicators for this case in [indicators.csv](indicators.csv).

| Indicator | Type | Role |
| --- | --- | --- |
| `gurucooldown[.]short[.]gy` | domain | (no role) |
| `chvsvr[.]short[.]gy` | domain | (no role) |
| `cgbrandh[.]short[.]gy` | domain | (no role) |
| `pesncv[.]short[.]gy` | domain | (no role) |
| `locservice[.]short[.]gy` | domain | (no role) |
| `lackservice[.]short[.]gy` | domain | (no role) |
| `othiisrue[.]short[.]gy` | domain | (no role) |
| `georgeservice77[.]vercel[.]app` | domain | (no role) |
| `alanservice[.]vercel[.]app` | domain | (no role) |
| `davhub88[.]vercel[.]app` | domain | (no role) |
| `josehub88[.]vercel[.]app` | domain | (no role) |
| `165.140.86[.]190` | IP address | (no role) |
| `default-configuration[.]vercel[.]app` | domain | (no role) |
| `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3` | wallet address | (no role) |

## Files

| SHA-256 |
| --- |
| `4f827dd29aa477fdaafdd0367959e52c8a20d633b3595844a12e929088b47c8d` |
| `9d5301c27a39bf674952b2972e99e70e4ee74594d74917a20af543f6bf7f87b3` |
| `f79f267934c42a01bda748b5ce8b7ecc11bb4f6eecbcd40d1d794bdabcec1765` |
| `503fd7e281e0e5d7d598f9243c6b6c782d1bdce8be39fbd743f2fd6e99e5850a` |
| `a9e241660b045d1ceaefe1412a0ad7681661441d329249fc1c8acb9e001694f5` |
| `649a5ec8a10a98ae90d2406e200dbe5fc015fb6e187f98ec9cdcca41887fbf82` |
| `4a2c37f10998d86992da9aa23cc378b5e96aa616383dc57843e57bdd63852719` |
