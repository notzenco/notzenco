<a href="https://zenco.cc"><img src="https://github.com/notzenco/notzenco/raw/main/assets/banner.svg" alt="Zenco: security tooling, coding agents and privacy software" width="100%"></a>

I'm a security engineer in Australia, studying computer science and data science. I build security tools and local-first software in Rust, TypeScript and Swift, and run [Umbral](https://github.com/umbral-au), the studio behind [Umbra](https://github.com/umbra-me).

### Projects

| Project | What it does | Stack |
|---|---|---|
| [egress-guard](https://github.com/notzenco/egress-guard) | SSRF protection for outbound requests | Rust |
| [mcp-firewall](https://github.com/notzenco/mcp-firewall) | Policy proxy that blocks dangerous MCP traffic | Rust |
| [agent-tripwire](https://github.com/notzenco/agent-tripwire) | Honeytokens that alert when a coding agent touches them | Rust |
| [sentinel](https://github.com/notzenco/sentinel) | Security scanner for AI apps, prompts and MCP servers | Rust |
| [fathom](https://github.com/notzenco/fathom) | Coverage-guided fuzzer for ELF binaries | C |
| [labs](https://github.com/notzenco/labs) | Vulnerable and fixed program pairs with exploits | Python |
| [axio](https://github.com/axio-sh/axio) | Minimal, fast coding agent | Rust |
| [agent-behaviour-study](https://github.com/notzenco/agent-behaviour-study) | How often coding agents read or leak credentials | Python |

### Security advisories

| Project | Issue | Advisory | Fixed in |
|---|---|---|---|
| [lettre](https://github.com/lettre/lettre) | CR/LF header injection | [GHSA-78ph-rwjq-v9cp](https://github.com/lettre/lettre/security/advisories/GHSA-78ph-rwjq-v9cp) | 0.11.26 |
| [reqwest-ssrf-guard](https://github.com/walf443/reqwest-ssrf-guard) | Metadata and IPv6 SSRF bypasses | [GHSA-35wc-4f6q-j88j](https://github.com/walf443/reqwest-ssrf-guard/security/advisories/GHSA-35wc-4f6q-j88j) | Pending release |
| [ureq](https://github.com/algesten/ureq) | Body limit bypass via compression | [#1231](https://github.com/algesten/ureq/pull/1231) | 3.5.2 |

### Contributions

| Project | Change | PR |
|---|---|---|
| [hyper-util](https://github.com/hyperium/hyper-util) | Return `WriteZero` when `write_all` makes no progress | [#359](https://github.com/hyperium/hyper-util/pull/359) |
| [hyper-util](https://github.com/hyperium/hyper-util) | Match IP addresses with `NO_PROXY=*` | [#360](https://github.com/hyperium/hyper-util/pull/360) |
| [hyper-util](https://github.com/hyperium/hyper-util) | Reject oversized SOCKS5 credentials | [#361](https://github.com/hyperium/hyper-util/pull/361) |
| [hyper-util](https://github.com/hyperium/hyper-util) | Ignore trailing dots in `NO_PROXY` hostnames | [#362](https://github.com/hyperium/hyper-util/pull/362) |
| [Search](https://github.com/driceroland/Search) | Developer Tools crash on large numbers | [#2301](https://github.com/driceroland/Search/pull/2301) |
| [T3 Code](https://github.com/pingdotgg/t3code) | Faster Linux startup without `hostnamectl` waits | [#33068](https://github.com/pingdotgg/t3code/pull/33068) |
| [T3 Code](https://github.com/pingdotgg/t3code) | Retryable MCP-over-ACP disconnects | [#33069](https://github.com/pingdotgg/t3code/pull/33069) |
| [openidconnect-rs](https://github.com/ramosbugs/openidconnect-rs) | Panic on wrong-length HMAC signatures | [#263](https://github.com/ramosbugs/openidconnect-rs/pull/263) |

### Writing

| Post | About |
|---|---|
| [Fuzzing binaries you can't recompile](https://zenco.cc/logbook/fuzzing-without-source) | How fathom gets coverage without source |
| [Encrypting the strings in an ELF](https://zenco.cc/logbook/encrypting-strings-in-an-elf) | How phantom hides string literals |
| [The homepage is a binary](https://zenco.cc/logbook/the-homepage-is-a-binary) | The entropy map behind zenco.cc |

More on the [logbook](https://zenco.cc/logbook).

**More:** [phantom](https://github.com/notzenco/phantom) · [cloak](https://github.com/notzenco/cloak) · [metascrub](https://github.com/notzenco/metascrub) · [agent-replay](https://github.com/notzenco/agent-replay) · [pass-man](https://github.com/notzenco/pass-man) · [downpour](https://github.com/notzenco/downpour) · [sotto](https://github.com/notzenco/sotto) · [lodestar](https://github.com/notzenco/lodestar-releases) · [log-anomaly](https://github.com/notzenco/log-anomaly) · [wordle-solver](https://github.com/notzenco/wordle-solver) · [static-ip-fix-windows](https://github.com/notzenco/static-ip-fix-windows) · [until](https://github.com/notzenco/until) · [awaynote](https://github.com/notzenco/awaynote) · [dsa](https://github.com/notzenco/dsa) · [language-benches](https://github.com/notzenco/language-benches)

**Stack:** Rust · TypeScript · Swift · Go · C · Python

---

[zenco.cc](https://zenco.cc) · [umbra.me](https://umbra.me) · [X/Twitter](https://x.com/notzenco)
