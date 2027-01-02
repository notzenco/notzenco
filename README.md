<a href="https://zenco.cc"><img src="./assets/banner.svg" alt="Zenco · Security &amp; AI Engineer · zenco.cc" width="100%"></a>

I build coding agents, write systems software in Rust and reverse engineer binaries. I founded [Umbral](https://github.com/umbral-au), the studio behind [Umbra](https://github.com/umbra-me), and study computer science and data science in Australia.

### Selected projects

| Project | What I built | Language |
|---|---|---|
| [egress-guard](https://github.com/notzenco/egress-guard) | A library that checks where outbound HTTP requests connect. [How it works](https://zenco.cc/logbook/egress-guard) | Rust |
| [Fathom](https://github.com/notzenco/fathom) | A coverage-guided fuzzer for x86-64 ELF binaries. [Build notes](https://zenco.cc/logbook/fuzzing-without-source) | C |
| [bytewhy](https://github.com/notzenco/binary-reproducibility) | A tool that explains why two builds differ by tracing changed bytes to sections and debug fields in ELF and Mach-O binaries | Rust |
| [log-anomaly](https://github.com/notzenco/log-anomaly) | A study of how three models rank unusual events in host logs. [Results on synthetic data](https://github.com/notzenco/log-anomaly/blob/main/REPORT.md) | Python |
| [mcp-firewall](https://github.com/notzenco/mcp-firewall) | A policy proxy for messages between coding agents and MCP servers | Rust |
| [Axio](https://github.com/umbral-au/axio) | A terminal coding agent with a native macOS workspace that keeps edits and terminal sessions separate for each project. [Project site](https://axio.sh) | Rust |
| [Sotto](https://github.com/notzenco/sotto) | On-device dictation for macOS. [The 300 ms before a keypress](https://zenco.cc/logbook/before-the-keypress) | Swift |

### Merged contributions

| Project | Change | Pull request |
|---|---|---|
| [ureq](https://github.com/algesten/ureq) | Apply response size limits after decoding and accept responses exactly at the limit | [#1231](https://github.com/algesten/ureq/pull/1231) |
| [hyper-util](https://github.com/hyperium/hyper-util) | Return `WriteZero` when a write makes no progress, handle proxy exclusions and validate SOCKS5 field lengths | [#359](https://github.com/hyperium/hyper-util/pull/359) · [#360](https://github.com/hyperium/hyper-util/pull/360) · [#361](https://github.com/hyperium/hyper-util/pull/361) · [#362](https://github.com/hyperium/hyper-util/pull/362) |
| [T3 Code](https://github.com/pingdotgg/t3code) | Remove a Linux startup delay and allow failed MCP disconnects to be retried | [#33068](https://github.com/pingdotgg/t3code/pull/33068) · [#33069](https://github.com/pingdotgg/t3code/pull/33069) |
| [Search](https://github.com/driceroland/Search) | Prevent a crash when Developer Tools displays integers outside the `Int64` range | [#2301](https://github.com/driceroland/Search/pull/2301) · [Landed as `ac2980a`](https://github.com/driceroland/Search/commit/ac2980a6a306ae7b85f1acc750ad5abb1c1d22a9) |
| [openidconnect-rs](https://github.com/ramosbugs/openidconnect-rs) | Handle unexpected signature lengths without a panic | [#263](https://github.com/ramosbugs/openidconnect-rs/pull/263) |

### Security reports

| Project | Issue | Advisory | Fixed in |
|---|---|---|---|
| [adbkit](https://github.com/DeviceFarmer/adbkit) | Access to other devices through the TCP-USB bridge, and a denial of service before login | [GHSA-4vvw-hvmh-hf7j](https://github.com/DeviceFarmer/adbkit/security/advisories/GHSA-4vvw-hvmh-hf7j) · [GHSA-6q92-fgh8-vvmw](https://github.com/DeviceFarmer/adbkit/security/advisories/GHSA-6q92-fgh8-vvmw) | 4.3.1 |
| [davey](https://github.com/Snazzah/davey) | Process crash from malformed VP8 or H.265 frames | [GHSA-jmjf-m293-6gpg](https://github.com/Snazzah/davey/security/advisories/GHSA-jmjf-m293-6gpg) | npm 0.2.3, Rust 0.4.0, Python 0.2.3 |
| [Envoy Gateway](https://github.com/envoyproxy/gateway) | Cross-tenant exposure of TLS private keys and OIDC client secrets via xDS · [Write-up](https://zenco.cc/logbook/envoy-gateway-tenant-isolation) | [GHSA-f4q8-qv6f-hp9j](https://github.com/envoyproxy/gateway/security/advisories/GHSA-f4q8-qv6f-hp9j) | 1.9.5, 1.10.1 |
| [lettre](https://github.com/lettre/lettre) | CR/LF header injection | [GHSA-78ph-rwjq-v9cp](https://github.com/lettre/lettre/security/advisories/GHSA-78ph-rwjq-v9cp) | 0.11.26 |
| [node-forge](https://github.com/digitalbazaar/forge) | RC2 encryption with a fixed key after a key buffer is reused, and a PKCS#7 padding oracle (co-reported) | [GHSA-5gg3-2xj6-mvj6](https://github.com/digitalbazaar/forge/security/advisories/GHSA-5gg3-2xj6-mvj6) · [GHSA-wvxr-g9gj-rrpp](https://github.com/digitalbazaar/forge/security/advisories/GHSA-wvxr-g9gj-rrpp) | 1.7.0 |
| [pgx](https://github.com/jackc/pgx) | Row injection through a length overflow in `CopyFrom` | [GHSA-6h54-xp68-7vc5](https://github.com/jackc/pgx/security/advisories/GHSA-6h54-xp68-7vc5) | 5.14.0 |
| [proxy](https://github.com/TooTallNate/proxy-agents) | HTTP responses sent to the wrong client after a chunked request body | [GHSA-qfr4-m9ff-p25w](https://github.com/TooTallNate/proxy-agents/security/advisories/GHSA-qfr4-m9ff-p25w) | 4.2.1 |
| [reqwest-ssrf-guard](https://github.com/walf443/reqwest-ssrf-guard) | Metadata and IPv6 SSRF bypasses | [GHSA-35wc-4f6q-j88j](https://github.com/walf443/reqwest-ssrf-guard/security/advisories/GHSA-35wc-4f6q-j88j) | 0.3.0 |
| [ureq](https://github.com/algesten/ureq) | Body limit bypass via compression | [#1231](https://github.com/algesten/ureq/pull/1231) | 3.5.2 |
| [verdaccio](https://github.com/verdaccio/verdaccio) | Access to restricted packages through `dist.tarball` | [GHSA-jjr9-mxvg-prvc](https://github.com/verdaccio/verdaccio/security/advisories/GHSA-jjr9-mxvg-prvc) | 6.11.6, 7.2.1 |

### More work

- **Security and research** · [labs](https://github.com/notzenco/labs) · [sentinel](https://github.com/notzenco/sentinel) · [agent-tripwire](https://github.com/notzenco/agent-tripwire) · [agent-behaviour-study](https://github.com/notzenco/agent-behaviour-study) · [phantom](https://github.com/notzenco/phantom) · [cloak](https://github.com/notzenco/cloak) · [metascrub](https://github.com/notzenco/metascrub) · [pass-man](https://github.com/notzenco/pass-man)
- **Developer tools** · [agent-replay](https://github.com/notzenco/agent-replay) · [downpour](https://github.com/notzenco/downpour) · [lodestar](https://github.com/notzenco/lodestar-releases) · [language-benches](https://github.com/notzenco/language-benches) · [dsa](https://github.com/notzenco/dsa)
- **Apps and utilities** · [wordle-solver](https://github.com/notzenco/wordle-solver) · [static-ip-fix-windows](https://github.com/notzenco/static-ip-fix-windows) · [until](https://github.com/notzenco/until) · [awaynote](https://github.com/notzenco/awaynote)

[Read the logbook](https://zenco.cc/logbook) · [The homepage is a binary](https://zenco.cc/logbook/the-homepage-is-a-binary) · [Encrypting the strings in an ELF](https://zenco.cc/logbook/encrypting-strings-in-an-elf)

---

[zenco.cc](https://zenco.cc) · [umbra.me](https://umbra.me) · [X/Twitter](https://x.com/notzenco)
