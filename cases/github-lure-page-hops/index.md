# GitHub lure repos that send the reader through a web page to the download

Category: infrastructure-setup-patterns  
Published: 2026-11-29  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/github-lure-page-hops

## Summary

Someone looking for a free copy of paid software finds a GitHub repository that appears to offer it. The README has no command to paste. It links to a web page instead, and the download sits one or two steps further on. A scanner that reads only the README finds nothing to flag in these repositories.

## The two routes seen so far

- **A GitHub Pages site.** Nine of the repositories link to a `github.io` page on the same account. That page sets one of the hosts in this case as its download address: `activation-gateway[.]com` or `activation-gateway[.]cc`. The `linked_to` column names, for each of them, the host its page led to when it was looked at. Both domains were young when they were recorded, and the registration details are listed with each host.
- **A share link.** Two of the repositories link to a `share.google` short link. It leads to a `telegra.ph` page, which links to a ZIP file of about 100 MB hosted on GitLab. The file was downloaded in an isolated virtual machine and was never opened. Its file listing shows one Windows program, two text files and one other large file. What the program does has not been tested.

`activation-suite[.]xyz` and `unlock-tool[.]cc` were found earlier, on 2026-11-26, as the download address of such pages. Two of those pages were looked at again on 2026-11-28 and 2026-11-29. By then one pointed at `activation-gateway[.]com` and the other at `activation-gateway[.]cc`.

## Relation to the README-command lures

These repositories were found through the accounts that star the lures in [windows-defender-cc-lure-repos](../windows-defender-cc-lure-repos/). This case does not claim one operator runs both. It is listed separately because the route to the download is different, and so is the way a defender finds it.

## How these were found

Each repository was looked at in an isolated virtual machine: a screenshot and the page text of the repository, then of each page it links to. Nothing from these repositories was installed or run. Nobody is attributed.

## Evidence

| Evidence type | Scope | False-positive rate | On |
| --- | --- | --- | --- |
| lure_page_host | operator | 0% | `activation-suite.xyz` |
| lure_page_host | operator | 0% | `unlock-tool.cc` |
| lure_page_host | operator | 0% | `activation-gateway.com` |
| lure_page_host | operator | 0% | `activation-gateway.cc` |
| lure_repo | operator | 0% | `https://github.com/talk2niko/balena-etcher-usb-flash-install-guide` |
| lure_repo | operator | 0% | `https://github.com/vittocaseres2000-dotcom/adobe-air-desktop-runtime` |
| lure_repo | operator | 0% | `https://github.com/FalihPrada/claude-code-gateway` |
| lure_repo | operator | 0% | `https://github.com/trioalchey/ozone-mastering-suite` |
| lure_repo | operator | 0% | `https://github.com/Isha800zaima/phantom-blade-zero-trainer` |
| lure_repo | operator | 0% | `https://github.com/IrishXi14/mobile-unlock-toolkit` |
| lure_repo | operator | 0% | `https://github.com/colinbrooks69/launchbox-desktop` |
| lure_repo | operator | 0% | `https://github.com/benjaminbryant-89/shadps4-desktop` |
| lure_repo | operator | 0% | `https://github.com/lucianolimascp-source/discord-quest-helper` |
| lure_repo | operator | 0% | `https://github.com/HarishPrajapat6260/phantom-blade-zero-runtime-toolkit` |
| lure_repo | operator | 0% | `https://github.com/jacopolaptop-cmyk/pia-vpn-security-suite` |
| lure_repo | operator | 0% | `https://github.com/Dikoks/acrobat-pro-master-pdf-2026` |
| lure_repo | operator | 0% | `https://github.com/wildcatnews4/acronis-standalone-setup` |
| lure_repo | operator | 0% | `https://github.com/gkumar12345678901234567-design/phantom-blade-zero-gameplay-enhancer` |

## Indicators

| Type | Indicator | Evidence |
| --- | --- | --- |
| domain | `activation-suite.xyz` | lure_page_host |
| domain | `unlock-tool.cc` | lure_page_host |
| domain | `activation-gateway.com` | lure_page_host |
| domain | `activation-gateway.cc` | lure_page_host |
| url | `https://github.com/talk2niko/balena-etcher-usb-flash-install-guide` | lure_repo |
| url | `https://github.com/vittocaseres2000-dotcom/adobe-air-desktop-runtime` | lure_repo |
| url | `https://github.com/FalihPrada/claude-code-gateway` | lure_repo |
| url | `https://github.com/trioalchey/ozone-mastering-suite` | lure_repo |
| url | `https://github.com/Isha800zaima/phantom-blade-zero-trainer` | lure_repo |
| url | `https://github.com/IrishXi14/mobile-unlock-toolkit` | lure_repo |
| url | `https://github.com/colinbrooks69/launchbox-desktop` | lure_repo |
| url | `https://github.com/benjaminbryant-89/shadps4-desktop` | lure_repo |
| url | `https://github.com/lucianolimascp-source/discord-quest-helper` | lure_repo |
| url | `https://github.com/HarishPrajapat6260/phantom-blade-zero-runtime-toolkit` | lure_repo |
| url | `https://github.com/jacopolaptop-cmyk/pia-vpn-security-suite` | lure_repo |
| url | `https://github.com/Dikoks/acrobat-pro-master-pdf-2026` | lure_repo |
| url | `https://github.com/wildcatnews4/acronis-standalone-setup` | lure_repo |
| url | `https://github.com/gkumar12345678901234567-design/phantom-blade-zero-gameplay-enhancer` | lure_repo |
