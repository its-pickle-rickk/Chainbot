# chainbot: a Go exploit bot with its configuration published on Ethereum

*[@its_pickle_rickk](https://infosec.exchange/@its_pickle_rickk) · Phoenix A honeypot project · captured 2026-12-24 and 2026-12-27 · published 2026-12-28 · revision 5 (2026-12-28), see [CHANGELOG.md](CHANGELOG.md)*

chainbot is a Linux program written in Go. One file is the bot, the control server, the operator's web panel and the operator's command-line tool. My honeypots captured two builds three days apart, from two servers. The first has 28 exploit modules, for 23 products. The second has 301. Each polls its own smart contract on Ethereum for a signed configuration. When I read the two contracts, on 27 and 28 December 2026, both were publishing one.

Evidence labels: *(sensor)* what my honeypots recorded; *(static)* function names and text read from the files without running them (Go keeps function names in its own table even when a file is stripped); *(chain)* read from the public Ethereum chain; *(scan)* Shodan and GreyNoise records; *(public)* public records. Most of this report is *(static)*. A function name shows what the author wrote code for. It does not show that the code works, and neither file was run.

## TL;DR

- **Two builds in three days.** The file captured on 24 December has 28 exploit modules and names 32 CVE identifiers. The file captured on 27 December has 301 and names 269. Every module and identifier in the first is in the second. *(static)*
- **One file, four roles:** bot, control server, web panel titled "chainbot panel", and a command-line tool that deploys the contract and publishes to it. *(static)*
- **The configuration is on a public blockchain.** Each file polls a contract the code calls `C2Registry` through eight public Ethereum gateways, and its polling function checks the signature on a configuration against an owner address. *(static)*
- **Both contracts are live.** The one named in the first file was created on 24 December 2026 and the one in the second on 25 December. When I read them on 27 and 28 December, each was publishing a configuration with one control URL, 306 exploit entries, 120 address ranges and 171 ports to scan. *(chain)*
- **The control server moved.** The first server stopped delivering to my honeypots on 25 December. On 27 December exploit requests named a second server, and both contracts listed the second server and not the first. If only its owner can change the second contract, the second server was in its configuration by 25 December, two days before my honeypots first saw it (section 4). I did not observe how machines already running the bot learned the new address. *(sensor, chain)*
- **The identifiers are recent.** 263 of the second file's 269 identifiers have a published CVE record. 155 are from 2026, and the newest record was published on 23 December 2026, four days before I captured the file. *(static, public)*
- **Taking control servers from a blockchain is not new.** It has been reported since 2019, and with smart contracts since 2024 (section 8). *(public)*
- **Others reported it before I did.** By 25 December 2026 two researchers had posted about chainbot on X: [@suyog41](https://x.com/suyog41) with its name, two file hashes and the first server's address, and [@CtrlAlt8080](https://x.com/CtrlAlt8080) with a trace of the money that funded its wallet. My web searches missed both, and this report said until revision 5 that I had found no public report. Section 8. *(public)*

## 1. How it reached me *(sensor)*

Exploit requests arrived on ordinary web ports on 24 and 25 December 2026. Each carried a shell command that downloads a short script from the first control server. My honeypots' fetcher retrieved those scripts, and the bot from `/api/bin` on the same server. On 27 December requests of the same kind named a second server, and the fetcher retrieved a larger script and a larger bot from it.

The requests used these exploits:

| Exploit in the request | Module in the 24 Dec file | Module in the 27 Dec file |
|---|---|---|
| Apache HTTP Server path traversal (CVE-2021-41773 pattern) | yes | yes |
| Drupal form API (CVE-2018-7600 pattern) | yes | yes |
| PHPUnit `eval-stdin.php` | yes | yes |
| Apache Struts2 OGNL | yes | yes |
| Shellshock on `/cgi-bin/` | yes | yes |
| Mitel MiCollab | yes | yes |
| F5 BIG-IP iControl REST and TMUI | no | yes |
| A Vite development-server path | no | yes |
| React Server Components | no | yes |
| An Ivanti authentication bypass | not matched | not matched |

Three of the exploits that delivered the first file on 24 and 25 December have no module in it and do have one in the second. So something other than the first file's 28 modules was sending requests on those days. Both files have Ivanti modules; I did not match the Ivanti request to one.

The requests came from addresses in cloud providers, universities, government networks and consumer ISPs on several continents. I treat those machines as compromised and do not list them. The first control server also sent exploit requests of its own.

## 2. The two files *(static)*

| | Captured 24 Dec 2026 | Captured 27 Dec 2026 |
|---|---|---|
| Type | ELF 64-bit, x86-64, static, stripped | ELF 64-bit, x86-64, static, stripped |
| Size | 9,920,672 bytes | 15,159,444 bytes |
| Go version | 1.27.5 | 1.24.4 |
| Go build ID | present | none |
| Exploit modules | 28 | 301 |
| CVE identifiers named | 32 | 269 |
| Ethereum gateways listed | 8 | the same 8 |
| Ethereum addresses in the file | 2 | 2, both different |
| Bootstrap control URL in the file | first server | second server |
| SHA-256 | `e1edba44ae5e6c8e0bdd2d35ec0c48fe2d0c100b182610e319408fd69b968c41` | `3b95b2836b9004578156b0a957b354986283b0f4f2ce839b90e3f8e60d62afd5` |

The second file is the larger and the later: it names CVE records published up to 23 December, where the first stops at 18 December. It was built with an older Go release than the first.

Both have the Go module path `chainbot/internal/` and run in four ways:

- **Bot.** Functions named for a beacon loop, a command loop, a report loop, self-update, and picking scan targets from a pool of address ranges.
- **Control server.** HTTP handlers under `/api/`: `bin`, `drop`, `cmd`, `hit`, `probe`, `report`, `stats`, `health`, `rpc`, `v`, and operator routes under `/api/op/`. Text names an HMAC secret for this API.
- **Web panel.** Routes under `/api/panel/` for login, statistics, command history, configuration and sending commands. The page title is `chainbot panel`. Shodan's crawl of port 80 on the first server recorded that title on 25 December 2026. *(scan)*
- **Command-line tool.** Subcommands named for generating a key, deploying the contract and publishing to it.

The server generates a download script per request, each with its own tag, and serves the bot at `/api/bin`. The handler behind that path reads a bot file from the server's storage and sends it with its SHA-256 in a response header. In the second file the handler picks the file by processor architecture. The server does not hand out its own running program: in both files the only code that looks up the running file's path is on the bot side, where the bot installs and updates itself. So the build a server runs need not be the build it hands out.

The script captured on 27 December starts the bot with a tag, the server's own URL and a role *(sensor)*:

```
"$E" init -tag "$T" -c2 "$B" -role "$R"
```

In that script the role is `worker`. The usage text in both files lists no role option, but the script template in both passes one, and the panel has a role selector with the values `worker` and `primary`. Both files contain the string `scanner disabled on this host (role=primary)`. The first server sent exploit requests itself (section 1), so either it was not running as `primary` or the requests came from other software on it. I did not determine which.

## 3. The registry in the code *(static)*

This section is true of both files. Which function uses each string was traced in the first file.

| What | Evidence in the files |
|---|---|
| Contract name | `C2Registry`; the tool has a step described as "Deploy C2Registry bytecode" |
| How it is read | Ethereum JSON-RPC `eth_call`, through a watcher with functions named `Loop`, `pollOnce` and `ensureInitial` |
| Where it is read from | Eight public gateways (list in section 7) |
| What a published entry holds | Log text: `chain: config v%d accepted (%d exploits, %d c2, %d cidrs)` |
| Signature check | In the bot's polling function: `chain config v%d signature mismatch (recovered 0x%s want %s)` |
| Version check | In the bot's polling function: `chain config v%d has payload version %d` |
| Version numbering | In the publish tool: `config version (must increase)` |
| Signing | secp256k1 ECDSA, Ethereum legacy transactions, Keccak-256 |

The operator publishes a signed, numbered configuration to the contract. The bot's polling function, `pollOnce`, compares the address recovered from the signature with the one it expects and logs a mismatch. It is the publish tool that requires each version number to be higher than the last; I did not establish that the bot refuses an older one. A published configuration can change the control URLs, the exploits in use and the address ranges to scan.

A bot does not scan until it has one:

```
chain: no on-chain config yet; beaconing with version 0, scanner waits for config
```

The bot's own subcommands take no contract or owner address:

```
chainbot install [--tag T --c2 URL]    install binary + persistence and start
chainbot init [--tag T --c2 URL]       alias of install (used by drop script)
chainbot run [--state DIR]             run bot (scanner + chain config poller)
```

Each file holds two Ethereum addresses in a block of built-in values, next to its bootstrap control URL. The two files' pairs are different.

The files call their fixed server address the "bootstrap C2 URL". I did not determine how a bot chooses between that address and the URLs it gets from the contract.

## 4. The registry on the chain *(chain)*

I read the state of each file's two addresses from the public Ethereum chain, through a public gateway: the second file's pair on 27 December 2026 and the first file's on 28 December. The reads change nothing on the chain.

In each pair, one address holds contract code, and its `owner()` function returns the other. The two contracts hold identical code. The two owners are different accounts.

| | Contract in the 24 Dec file | Contract in the 27 Dec file |
|---|---|---|
| Created | 24 December 2026 | 25 December 2026 |
| Transactions sent by its owner | 36 | 3 |
| Owner's last transaction | 26 December 2026 | 25 December 2026 |
| Version returned by `latest()` | 34 | 2 |

`latest()` is the function the bot calls. It returned a compressed configuration from each contract. What the configurations contained is the operator's own text:

| Field | Contract in the 24 Dec file | Contract in the 27 Dec file |
|---|---|---|
| Control URLs | one: the second server | one: the second server |
| Mirrors | one: the second server | one: the second server |
| The first server | not listed | not listed |
| Ethereum gateways | the eight in the files | the eight in the files |
| Scanning | on, 120 address ranges and 171 ports | on, 120 address ranges and 171 ports |
| Spreading | on | on |
| Exploits | 306 entries | the same 306 |
| Update | bot version 34, one file hash, for x86-64 Linux | bot version 38, file hashes for eight Linux architectures |

The configuration version and the advertised bot version are separate fields; in the first contract both happen to be 34. No update hash in either configuration matches a file I hold, so the operator is advertising builds I have not captured.

The 306 exploit entries are the 301 modules of the second file, the generic template, and four modules that file does not have: `dask`, `dolphinscheduler`, `dotcms` and `rocketmq`. The configurations describe a newer build than either file. Each configuration carries an "updated" time written by the operator. In each it is less than a minute before the owner's last transaction.

So on 28 December the contract named in the first file listed the second server, and its owner had last sent a transaction on 26 December. Creating the contract and publishing 34 versions would account for 35 of its owner's 36 transactions. I did not decode the transactions, and I did not observe a bot acting on either configuration.

The second contract's configuration also names the second server, and its owner has sent no transaction since 25 December. If only the owner can change what the contract holds, the second server was in a published configuration two days before my honeypots first saw it.

The first server last delivered to my honeypots on 25 December and the second first delivered on 27 December.

The four addresses are listed in section 7.

## 5. The exploit modules *(static, public)*

| | 24 Dec file | 27 Dec file |
|---|---|---|
| Exploit modules, for a named product or service | 28 | 301 |
| All functions named `exploit.run…`, which adds a generic template and, in the second file, one more function not named for a product | 29 | 303 |
| CVE identifiers named | 32 | 269 |
| with a published CVE record | 32 | 263 |
| numbered 2026 | 19 | 155 |
| numbered 2026, with a published record | 19 | 151 |
| Newest record published | 18 Dec 2026 | 23 Dec 2026 |

The full lists are in [modules.md](modules.md) and [cves.md](cves.md). Publication dates are from the public CVE record, checked on 26 and 27 December 2026. Six identifiers in the second file have no record there: CVE-2021-31781, CVE-2025-27844, CVE-2026-59497, CVE-2026-124032, CVE-2026-130028 and CVE-2026-140871.

The second file's module names cover web frameworks and content systems, databases, CI/CD and container tooling, hosting control panels, network devices and cameras, and software for running AI models. Among the last group: Ollama, Open WebUI, ComfyUI, LiteLLM, MLflow, Gradio, vLLM, Triton, TorchServe, Dify, Flowise and RAGFlow.

Records the second file names that were published in the nine days before I captured it:

| Identifier | Product per the CVE record | Record published |
|---|---|---|
| CVE-2026-158987 | goshs | 23 Dec 2026 |
| CVE-2026-156462 | Apache APISIX Ingress Controller | 23 Dec 2026 |
| CVE-2026-157914 | Lucee | 22 Dec 2026 |
| CVE-2026-157431 | Linux | 22 Dec 2026 |
| CVE-2026-147198 | Apache CouchDB | 22 Dec 2026 |
| CVE-2026-142621 | Grafana | 22 Dec 2026 |
| CVE-2026-156569 | Webmin | 21 Dec 2026 |
| CVE-2026-155290 | a Moodle plugin, local_cleanurls | 18 Dec 2026 |
| CVE-2026-155121 | Mitel MiCollab | 18 Dec 2026 |
| CVE-2026-155111 | Mitel MiCollab | 18 Dec 2026 |
| CVE-2026-146888 | Mitel MiCollab | 18 Dec 2026 |

The three Mitel identifiers are also the newest in the first file.

In the first file, many modules carry a result string such as `no marker` or `not vulnerable`, so they test a target before going further. Others carry strings for a later stage, such as `command executed` or `web shell %s via %s`. I did not run any module and did not read the scripts embedded for some of them.

## 6. What else the second file has *(static)*

These are in the 27 December file and not in the 24 December one.

- **A Model Context Protocol client.** The file contains an MCP `initialize` request that gives its client name as `chainbot`, with protocol version `2025-06-18`, and result strings such as `host %s: /mcp initialized (%s) but tools/call gave no result`. The Shopware module uses it; that module's log text carries the advisory identifier `GHSA-6882-8p72-5f2w`.
- **AI service endpoints and a panel route for AI keys.** The file contains `https://api.openai.com/v1/models` and `https://openrouter.ai/api/v1/key`, and the panel has a route `/api/panel/aikeys/clearall`. I did not determine what fills that list.
- **Panel routes named for loot and secrets:** `/api/panel/loot` and `/api/panel/secrets/tree`. The file also contains the names `aws_credentials`, `git_credentials`, `authorized_keys` and `wallet_keystore`.

## 7. Indicators

**Control servers** *(sensor, static, scan, chain)*

The first file holds the first server's address as its bootstrap control URL (`http://`, port 80). The second file holds the second server's there, and still contains the first server's address in a script fragment. The first server served the scripts and the first bot, Shodan recorded the panel's title on it, and it sent exploit requests to my honeypots. It stopped delivering to my honeypots on 25 December 2026. That is not the same as going offline: GreyNoise recorded it as active on 26 December. The second server served the script and bot captured on 27 December and is the one both contracts listed. It sent no exploit requests to my honeypots, and GreyNoise last recorded it as active on 27 December. I do not know whether the operator rents these servers or broke into them.

First server: `138.124.79[.]202`, announced by AS209207. Second server: `85.193.68[.]145`, announced by AS55286.

**Files** *(sensor)*

| Captured | SHA-256 |
|---|---|
| 24 Dec 2026 | `e1edba44ae5e6c8e0bdd2d35ec0c48fe2d0c100b182610e319408fd69b968c41` |
| 27 Dec 2026 | `3b95b2836b9004578156b0a957b354986283b0f4f2ce839b90e3f8e60d62afd5` |

**Ethereum addresses** *(static, chain)*

| File | Contract | Owner |
|---|---|---|
| 24 Dec 2026 | `0xc739509824a846bae030d7edee4e2032abf8e599` | `0xc20447c0ad8f60c3026d9d16391bc46fc4afe86c` |
| 27 Dec 2026 | `0xad993f02f257b6392ead2d409860e25854c54aa4` | `0xed08b6d4b89172d1cf0eb428dd7a7cf90d1b839c` |

**Network** *(static, sensor)*

- HTTP GET `/api/bin`, on 27 December also as `/api/bin?arch=x86_64`, and script paths of the form `/d/cb` followed by ten hexadecimal characters. The handler's code sets an `X-SHA256` header on the response (from the code; not observed).
- A page titled `chainbot panel`.
- An MCP `initialize` request whose `clientInfo` name is `chainbot`.
- A server process making Ethereum JSON-RPC `eth_call` requests to public gateways. Both files list `eth.merkle.io`, `1rpc.io/eth`, `cloudflare-eth.com`, `eth.drpc.org`, `eth.llamarpc.com`, `eth.meowrpc.com`, `rpc.ankr.com/eth` and `ethereum-rpc.publicnode.com`. These are legitimate services; the signal is a web or application server that has no reason to call them.

**Host** *(static)*

| | Running as root | Not root |
|---|---|---|
| Service | `/etc/systemd/system/cbd.service` | a `systemctl --user` unit |
| Scheduled start | `/etc/cron.d/cbd` | a crontab `@reboot` line, shown below |

The crontab line used when not root:

```
@reboot <path> run --state <dir> >/dev/null 2>&1 || true
```

Other paths: `/usr/local/lib/chainbot/cbd` (the installed binary), `/var/lib/chainbot` (state, with `state.json`, `bootstrap.json` and `config.json.gz`), and `/opt/chainbot/`. All of these are in both files. The bot looks up its own public address at `https://api.ipify.org`.

**YARA** *(static)*

The rule matches both captured files. It did not fire on 131 other Linux malware samples, five of them Go programs of similar size, or on four benign Go programs (Docker's client, compose plugin, proxy and containerd shim). Revision 2 of the rule adds strings that do not depend on the name "chainbot" and raises the size limit.

```yara
rule chainbot_go_multicall
{
    meta:
        description = "Chainbot — Go multicall binary with Ethereum-based C2 registry"
        author = "its-pickle-rickk"
        date = "2026-12-28"
        revision = "2"

    strings:
        $mod1 = "chainbot/internal/c2" ascii
        $mod2 = "chainbot/internal/bot" ascii
        $mod3 = "chainbot/internal/chain" ascii
        $mod4 = "chainbot/internal/exploit" ascii

        $panel1 = "<h1>chainbot C2</h1>" ascii
        $panel2 = "<title>chainbot panel</title>" ascii
        $cli1 = "chainbot install" ascii
        $cli2 = "chainbot init" ascii

        $ni1 = "C2Registry contract address" ascii
        $ni2 = "chain: config v%d accepted (%d exploits, %d c2, %d cidrs)" ascii
        $ni3 = "chain: no on-chain config yet; beaconing with version 0, scanner waits for config" ascii
        $ni4 = "Deploy C2Registry bytecode" ascii
        $ni5 = "signature does not match owner" ascii

    condition:
        uint32(0) == 0x464c457f and
        filesize > 5MB and filesize < 60MB and
        (
            (2 of ($mod*)) or
            (1 of ($panel*)) or
            (2 of ($ni*)) or
            (1 of ($ni*) and 1 of ($mod*)) or
            (1 of ($cli*) and 1 of ($mod*))
        )
}
```

## 8. Earlier work on blockchain-resolved control *(public)*

| Year | Report | Mechanism |
|---|---|---|
| 2019 | Trend Micro, [Glupteba](https://www.trendmicro.com/en_us/research/19/i/glupteba-campaign-hits-network-routers-and-updates-cc-servers-with-data-from-bitcoin-transactions.html) | Control domain read from Bitcoin transaction data |
| 2021 | Akamai, [Bitcoins, Blockchains, and Botnets](https://www.akamai.com/blog/security/bitcoins--blockchains--and-botnets) | Backup control address encoded in a Bitcoin wallet's transactions |
| 2021 | Google TAG, [Disrupting the Glupteba operation](https://blog.google/threat-analysis-group/disrupting-glupteba-operation/) | Backup control domain from Bitcoin transactions |
| 2023 | Guardio Labs, [EtherHiding](https://guard.io/labs/etherhiding-hiding-web2-malicious-code-in-web3-smart-contracts) | Malicious script stored in a BNB Smart Chain contract |
| 2024 | XLab, [Smargaft](https://blog.xlab.qianxin.com/smargaft_abusing_binance-smart-contracts_en/) | A botnet reading its control address list from a BNB Smart Chain contract through public gateways |
| 2025 | Google Threat Intelligence, [DPRK Adopts EtherHiding](https://cloud.google.com/blog/topics/threat-intelligence/dprk-adopts-etherhiding) | Payloads in contracts on Ethereum and BNB Smart Chain |
| 2026 | Qrator Research Lab, [Exploring Aeternum C2](https://qrator.net/blog/details/Exploring-Aeternum-C2/) (February), and Unit 42, [Aeternum](https://unit42.paloaltonetworks.com/aeternum-blockchain-c2-analysis/) (August) | Commands or a control domain from a Polygon contract read through public gateways; updates restricted to an admin |

### Earlier reports of chainbot itself

Two public posts about this malware predate this report. I learned of them on 28 December 2026, after publishing, and read both that day. The links go to the authors' profiles; X shows posts only to a signed-in reader.

**[@suyog41](https://x.com/suyog41) (Yogesh Londhe), posted by 25 December 2026.**

- The post uses the same family name, "Chainbot", and gives the first server's address as its control server.
- It gives two MD5 values: `431230a422d053b701fb60cb2e5f7e3c`, labelled "downloader", and `601feb359b69f14505f20bc397f7d376`.
- Its image is a sample-sharing service's list headed "Communicating Files (143)" for that address, with shell scripts scanned on 24 and 25 December.
- Neither MD5 is the MD5 of a file I hold. I compared them with both bot files and one download script. So the post describes samples I do not have.

**[@CtrlAlt8080](https://x.com/CtrlAlt8080), a thread posted by 25 December 2026.** Every statement in this list is that author's; I have not verified any of it and did not look at the wallets.

- The thread opens: "We followed $10 in a new Linux worm's wallet and landed in a year of EtherRAT cases."
- It describes the malware in these words: "chainbot steals keys and takes orders from an Ethereum contract."
- The author says the $10 pays the wallet's transaction fees, and that it came from a wallet "that emptied 112 others on Dec 12 and 13, 102 of them with EtherRAT-type contracts."
- The author says 26 of that group's contracts were already in reports by 15 publishers, and that without the one wallet those cases "fall into at least 6 separate groups."
- The thread's first image shows that wallet paying chainbot's wallet on 24 December.

Both posts contain things this report does not: other samples, the sample-sharing listing and the funding trace. What this report adds is the reading of the two files and of the two registries.

### How chainbot relates to the earlier mechanism

chainbot follows Smargaft's pattern, a bot reading a contract through public gateways, and Aeternum's restriction of updates to an admin. What it adds to that pattern is the content of the entry: a whole versioned configuration, with exploits, scan ranges and a bot update alongside the control URLs.

## 9. Method and limits

- My honeypots' automated fetcher downloaded the download scripts and the bot from the first control server on 24 and 25 December 2026, and from the second on 27 December. Nothing else of mine contacted either: no panel login and no bot connection. The panel title is from a third party's crawl.
- On 27 and 28 December 2026 I read the state of four addresses on the public Ethereum chain through a public gateway: account code, transaction count, balance, each contract's `latest()` and `owner()` functions, and the block times of some of the owners' transactions. Nothing was written, and no transaction was decoded.
- Neither file was run. Sections 2, 3, 5 and 6 are function names and text, plus a disassembly of the function that builds the first file's default configuration, cross-references from strings to the functions that use them in the first file, and a trace of the download handler and of every call that looks up the running file's path in both files.
- One architecture.
- Exact counts, times and per-request script tags are omitted.
- My searches for earlier reports failed. Web searches on 26 December 2026 (the family name, the first file's hash, the first server's address, the contract name) and on 28 December (the second file's hash, the second server's address, the four chain addresses) returned nothing, and revisions 1 to 4 concluded from that that there was no public report. There were two, on X (section 8). A web search covers indexed pages and does not see posts there; I did not search X or any sample-sharing service. There may be other reports I have not found.
