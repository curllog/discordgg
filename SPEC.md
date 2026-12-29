# ClearPath: build specification for an LLM coding agent

Build a Linux desktop GUI that sets up, checks, repairs and removes two things:

1. **Encrypted system DNS** with `dnscrypt-proxy`.
2. **DPI bypass for chosen domains only** (Discord by default) with **`zapret2`**.

"ClearPath" is a working name. Keep it in one constant so it can be changed.

The whole procedure has already been done by hand on a real CachyOS machine, using the older zapret 1. This file records what worked, what went wrong, and how it maps to zapret2.

**How sure each part is**

| Mark | Meaning |
|---|---|
| [PROVEN] | Worked on the real machine |
| [CHECKED] | Checked against the zapret2 v1.0.9 release or source, but not run against a real ISP filter |
| [DESIGN] | A design decision for this app. Not tested yet |

---

## 1. Rules for the agent

1. **Use zapret2 only.** Never install zapret 1. Its flags (`--dpi-desync=...`), config names (`NFQWS_*`) and scripts (`blockcheck.sh`) do not work in zapret2.
2. **Check versions before coding.** Section 3 is a snapshot from 2026-12-29. Use the newest *stable* releases, not alpha versions or a `master` branch.
3. **Read the docs for the version you pin.** If this file and the official docs disagree, follow the docs and write down the difference.
4. **Never leave the user without working DNS.** Every system change needs a snapshot, a test and an automatic rollback.
5. **The GUI never runs as root.** Only a small helper does, with a fixed list of actions.
6. **Do not claim success without a real test.** "Service is active" does not prove that Discord opens.
7. Do not run the system-changing code on the developer's own machine. Use a VM.

---

## 2. Scope

**Target for v1:** CachyOS and Arch Linux, x86_64, systemd, NetworkManager, nftables, IPv4.

**In scope**

- Diagnose why a domain does not open
- Set up, test and undo encrypted DNS
- Install, configure, test, update and remove zapret2
- Find a working strategy for the user's ISP
- Edit the domain list
- Optional rule for Discord voice
- Detect and migrate an existing manual zapret 1 setup

**Out of scope for v1**

- Being a VPN, or hiding the user's IP
- Windows, macOS, OpenWrt, other init systems
- Bypassing for all traffic. The app must always use a domain list
- Ad blocking (possible later with `blocked_names_file`)

**Tell the user in the app:** this is not a VPN, it does not hide their IP, it may stop working if the ISP changes its filter, and they should check the rules where they live.

---

## 3. Tools and versions (snapshot: 2026-12-29)

| Tool | Version seen | Source |
|---|---|---|
| zapret2 | v1.0.9 | https://github.com/bol-van/zapret2/releases |
| dnscrypt-proxy | 2.1.22 is the newest upstream tag | Install the Arch package with `pacman`. It may be slightly older, which is fine |
| Tauri | 2.13.1 (3.0 is alpha, do not use it) | https://v2.tauri.app |
| React | 19.3.1 | npm |
| TypeScript | 7.1.2 | npm |
| Vite | 8.4.6 | npm |
| zbus | 5.19.2 | crates.io |

Check that these work together before pinning them. If the newest TypeScript or Vite breaks a plugin, use the newest version that works.

**zapret2 download**

```text
https://github.com/bol-van/zapret2/releases/download/v1.0.9/zapret2-v1.0.9.tar.gz
SHA-256: 00144e38f19ad1a82e5671310fcf854f0a27a7af3a17e2038b027336eb8caac6
```

This hash was computed from the file downloaded on the snapshot date. The release's own `sha256sum.txt` lists hashes for the individual binaries inside the archive. Verify both. The app ships a pinned version and hash, and refuses anything that does not match.

Use the **release archive**, not `git clone`: only releases contain prebuilt binaries.

---

## 4. Background: two separate blocks

Discord was blocked in two different ways. The app must diagnose and fix them **separately**.

| Layer | What the ISP does | How it looks | Fix |
|---|---|---|---|
| DNS | Returns a fake address | The name resolves to an ISP address | `dnscrypt-proxy` |
| DPI | Reads the site name (SNI) in the TLS ClientHello, then resets the connection | The real IP is reached, then `Connection reset by peer` | `zapret2` |

Fix DNS first. zapret2 cannot help if the name resolves to a fake address.

### What we learned the hard way [PROVEN]

**`dig` can look fine while apps still get fake addresses.**

- `dig` reads `/etc/resolv.conf` directly.
- Normal apps follow the `hosts:` line in `/etc/nsswitch.conf`. On this system it was:

```text
hosts: mymachines resolve [!UNAVAIL=return] files myhostname dns
```

- `resolve` means `systemd-resolved`, and it comes **before** `dns`. While it was running, apps ignored `/etc/resolv.conf`.
- `systemctl disable --now systemd-resolved` was not enough. The service was running again later, and these sockets were still active, so they are the likely cause:

```text
systemd-resolved-varlink.socket
systemd-resolved-monitor.socket
```

- **Masking** the service and the sockets fixed it.

**Therefore: test name resolution with `getaddrinfo` (what `getent ahosts` uses), never with `dig` alone.**

Other facts from the real run:

- Fake answers seen: `195.175.254.2` and `2a01:358:4014:a00::3`. Treat these as examples, not a complete list.
- HTTP/3 (QUIC) to Discord worked with no bypass, so UDP 443 needed no rule.
- The gentlest strategy worked: split the first TLS message at byte 2, with no fake packets.
- The interactive zapret installer kept `NFQWS_ENABLE=0` and the default options even though the user expected otherwise. Always read the config back and check it.
- CachyOS uses the fish shell by default. Never depend on the user's shell.

---

## 5. Architecture [DESIGN]

```text
┌───────────────────────────┐
│ GUI: Tauri 2 + React + TS │  normal user
└─────────────┬─────────────┘
              │ D-Bus system bus, typed methods only
┌─────────────▼─────────────┐
│ clearpath-helper (Rust)   │  root, started on demand, exits when idle
│ polkit check per method   │
└─────────────┬─────────────┘
              │
   dnscrypt-proxy · systemd · NetworkManager · zapret2
```

Suggested workspace:

```text
crates/core/      pure logic: parsers, validation, config rendering, state model
crates/helper/    root D-Bus service, transactions, process runner
src-tauri/        thin bridge between UI and D-Bus
ui/               React app
packaging/        PKGBUILD, polkit policy, D-Bus and systemd files
tests/            fixtures and VM tests
```

### Helper API

```text
GetStatus() -> Status
Diagnose(domain) -> Diagnosis
ApplyDns(options) -> JobId
ConfirmDns(job_id)
RevertDns() -> JobId
InstallZapret2() -> JobId
ScanStrategies(domains, level) -> JobId
ApplyStrategy(strategy_id) -> JobId
SetDomains(domains) -> JobId
SetVoiceRule(enabled) -> JobId
SetBypassEnabled(enabled) -> JobId
MigrateZapret1() -> JobId
Uninstall(options) -> JobId
CancelJob(job_id)
signal JobProgress(job_id, step, percent, message)
signal JobFinished(job_id, result)
```

Only one changing job may run at a time.

### Security requirements

- **There is no "run this command" method.** The helper accepts typed values only.
- Run programs with an argument array and absolute paths. Never build a shell string.
- **`/opt/zapret2/config` is a shell file that root sources.** Unchecked text written there is root code execution. This is the most important risk in the project.
- Build config values from structured data. Reject any strategy containing a newline, quote, backtick, `$`, `;`, `&`, `|`, `\`, `(` or `)`. The only allowed `<...>` text is the literal `<HOSTLIST>`, added by the app itself.
- Allow only known options: `--payload`, `--lua-desync`, `--out-range`, `--in-range`. Allow only function names that exist in the pinned `lua/zapret-antidpi.lua`. Never accept `--lua-init`, file paths or `@file` values from the UI.
- Validate domains: lowercase ASCII after IDNA conversion, valid labels, at least one dot, no wildcards, no URLs, no IPs.
- Require polkit admin authentication for changes. Reading status needs none.
- Write files atomically: temporary file in the same directory, `fsync`, then rename. Keep owner and mode. Do not follow unexpected symlinks.
- Unpack archives safely: reject absolute paths, `..` and links that leave the target.
- Keep the Tauri capability list minimal. No shell plugin and no remote content in the web view.
- Remove public IPs from exported logs. Discord's response headers can include the user's IP in `x-forwarded-for`.

---

## 6. State and rollback [DESIGN]

Store app data outside `/opt/zapret2`, because its installer can delete files there during an update:

```text
/etc/clearpath/           settings and domain list
/var/lib/clearpath/       state.json, snapshots, job logs
```

**Every changing job follows the same steps:**

1. Check requirements.
2. Take a snapshot of everything it will change.
3. Apply one step at a time, recording each one.
4. Test the real result.
5. If a step or test fails, undo in reverse order and test again.
6. Save the new state.

A DNS snapshot must include:

- `/etc/resolv.conf`: whether it is a **symlink or a file**, its target and its content
- Enabled, active and masked state of `systemd-resolved` and all its sockets
- App-managed NetworkManager files
- `dnscrypt-proxy.toml` and the service state

**DNS dead-man switch:** after switching DNS, start a 60-second timer in the helper. If health checks fail, or the GUI does not call `ConfirmDns`, revert automatically. It must still work if the GUI crashes. On helper start, find any unfinished job and roll it back.

---

## 7. Diagnosis

Run in this order and stop at the first clear cause.

| Step | Test | Result means |
|---|---|---|
| 1 | Connect to a known unblocked site | Fails: no internet, do not blame the ISP filter |
| 2 | Resolve the domain with `getaddrinfo` | Gives the addresses that apps really use |
| 3 | Resolve the same name through DoH to a trusted resolver | Gives a comparison answer |
| 4 | Compare the answers | See the note below |
| 5 | HTTPS request with a normal SNI | HTTP answer: works |
| 6 | If the connection resets after ClientHello, connect to the same IP with a neutral SNI | A TLS alert or other server reply means the IP is reachable and the name is being filtered |

**Comparing DNS answers:** CDNs return different valid addresses, so a difference alone does not prove spoofing. Call it spoofed only with more evidence, such as a TLS certificate that does not match the domain, a known block address, or an address owned by the local ISP. Otherwise report "unclear".

Results: `Ok`, `NoInternet`, `DnsSpoofed`, `SniFiltered`, `DnsSpoofedAndSniFiltered`, `IpBlocked`, `Unclear`.

For `IpBlocked`, say plainly that zapret2 cannot fix it and that a VPN or proxy is needed.

Any HTTP status from the real server counts as reachable. Success on the real machine was `HTTP/2 200` from `https://discord.com`.

---

## 8. Encrypted DNS [PROVEN by hand, automate it]

### 8.1 Check for conflicts

```sh
ss -H -lntup 'sport = :53'
```

- `systemd-resolved` on `127.0.0.53` and `127.0.0.54` does **not** conflict with `127.0.0.1:53`.
- Anything else on `127.0.0.1:53` or `0.0.0.0:53` is a conflict. CachyOS can run `blocky` for this. Explain it and ask. Do not stop it silently.
- Warn if a VPN is active or the network uses private DNS names (work or school).

### 8.2 Install and configure

```sh
pacman -S --needed --noconfirm dnscrypt-proxy
```

Never use `pacman -Sy <package>`, because partial upgrades can break Arch. If the package database is too old, ask the user to update the system.

Edit `/etc/dnscrypt-proxy/dnscrypt-proxy.toml` with a format-preserving TOML library such as `toml_edit`. These keys must be at the **top level**, before the first `[section]`:

```toml
listen_addresses = ['127.0.0.1:53']
server_names = ['cloudflare']
```

Keep everything else, especially `[sources.public-resolvers]`, which defines the server names. Let the user choose the servers. Explain that a single server has no backup, and that adding a second one lets both see some queries.

Validate:

```sh
dnscrypt-proxy -config /etc/dnscrypt-proxy/dnscrypt-proxy.toml -check
```

Success is exit code 0 and `Configuration successfully checked`. Warnings about a missing `/var/cache/dnscrypt-proxy` are normal before the first service start.

### 8.3 Start and test before switching

```sh
systemctl enable dnscrypt-proxy.service
systemctl restart dnscrypt-proxy.service
```

Send a DNS query straight to `127.0.0.1:53`. Retry for up to 30 seconds, because the first start downloads a server list. **Do not continue until this works.** The system DNS is still untouched here.

Use the `.service`, not the `.socket`. Socket mode needs an empty `listen_addresses`.

### 8.4 Switch the system

1. Write `/etc/NetworkManager/conf.d/zz-clearpath-dns.conf`:

   ```ini
   [main]
   dns=none
   systemd-resolved=false
   ```

2. Find all `systemd-resolved*.socket` units that exist. Do not hard-code the names, because systemd versions differ.
3. Mask and stop the sockets and the service together:

   ```sh
   systemctl mask --now systemd-resolved-varlink.socket systemd-resolved-monitor.socket systemd-resolved.service
   ```

4. Replace `/etc/resolv.conf` with a regular file:

   ```text
   nameserver 127.0.0.1
   ```

5. Restart NetworkManager.

Do not edit `/etc/nsswitch.conf`. With `systemd-resolved` gone, lookups fall through to `dns`.

### 8.5 Verify

All of these must be true:

- `systemd-resolved` is inactive, and still inactive after 10 seconds
- `/etc/resolv.conf` contains only `nameserver 127.0.0.1`
- `getaddrinfo` works for two unrelated domains
- `getaddrinfo("discord.com")` returns no known block address

Then tell the user to restart their browser and Discord. Also mention that a browser's own "Secure DNS" setting can skip the system DNS.

### 8.6 Undo

Order matters: **unmask before enabling.**

1. Remove the app's NetworkManager file.
2. Unmask the `systemd-resolved` units and restore their earlier states.
3. Restore `/etc/resolv.conf` exactly, including a symlink.
4. Restore the earlier `dnscrypt-proxy` config and state.
5. Restart NetworkManager and test DNS.

### 8.7 Known side effects to show

- Wi-Fi login pages (hotel, café) may not open. Offer a **"Pause encrypted DNS"** button.
- VPN-provided DNS may stop working.

---

## 9. zapret2

### 9.1 What changed from zapret 1 [CHECKED]

| | zapret 1 (old, do not use) | zapret2 |
|---|---|---|
| Folder | `/opt/zapret` | `/opt/zapret2` |
| Service | `zapret.service` | `zapret2.service` |
| Program | `nfqws` | `nfqws2` |
| Scanner | `blockcheck.sh` | `blockcheck2.sh` |
| Enable | `NFQWS_ENABLE` | `NFQWS2_ENABLE` |
| Ports | `NFQWS_PORTS_TCP` / `_UDP` | `NFQWS2_PORTS_TCP` / `_UDP` |
| Strategy | `NFQWS_OPT` | `NFQWS2_OPT` |
| Method | `--dpi-desync=multisplit --dpi-desync-split-pos=2` | `--payload=tls_client_hello --lua-desync=multisplit:pos=2` |
| nftables table | - | `inet zapret2` |

zapret2 moved its strategies into Lua functions. `--lua-desync=name:arg=value:arg=value` calls one.

### 9.2 Install without the interactive installer [DESIGN]

`install_easy.sh` asks questions, and its prompts can change. Do not automate it with fake key presses. Do the documented manual steps instead:

1. Download the pinned release and verify its hash.
2. Install what is needed: `nftables`, `curl`, `bind`. Read `install_prereq.sh` and `blockcheck2.sh` in the pinned version for the full list. The scanner also called `hexdump`, which is in `util-linux` on Arch.
3. Unpack to a temporary folder owned by root, then move it to `/opt/zapret2`. Files must be owned by root and not writable by others.
4. Run `/opt/zapret2/install_bin.sh`. It links the right binaries for the CPU.
5. Copy `config.default` to `config` and set the values in 9.3.
6. Write the domain list (9.4).
7. Install `/opt/zapret2/init.d/systemd/zapret2.service` into `/etc/systemd/system/`, then run `systemctl daemon-reload`.
8. Do not enable the service until a strategy has passed.

### 9.3 Config [CHECKED]

Set only these keys and leave the other defaults alone:

```sh
FWTYPE=nftables
DISABLE_IPV6=1
NFQWS2_ENABLE=1
NFQWS2_PORTS_TCP=443
NFQWS2_PORTS_UDP=
NFQWS2_OPT="--filter-tcp=443 --filter-l7=tls <HOSTLIST> --payload=tls_client_hello --lua-desync=multisplit:pos=2"
MODE_FILTER=hostlist
FLOWOFFLOAD=none
```

- **Keep `<HOSTLIST>` exactly as written.** The start scripts replace it with the real list. Do not write `--hostlist=/path`, because that breaks the filter mode.
- `MODE_FILTER` defaults to `none`, which removes the placeholder and applies the bypass to **every** site. It must be `hostlist`.
- In `config.default`, `NFQWS2_OPT` covers several lines. Replace the whole block, up to its closing quote.
- Do not add `--qnum`, `--user` or the standard `--lua-init` files. The scripts add them.
- With `DISABLE_IPV6=1`, IPv6 traffic is not handled. If the user has working IPv6 and the domain has IPv6 addresses, scan IPv6 too and set this to `0`.

After writing, read the file back and compare every key.

### 9.4 Domain list

File: `/opt/zapret2/ipset/zapret-hosts-user.txt`, generated from `/etc/clearpath/`.

```text
discord.com
discord.gg
discordapp.com
discordapp.net
discord.media
```

Subdomains are included automatically. Refuse to start with an empty list.

### 9.5 Strategies

Try these gentle ones first:

| Id | Strategy | Notes |
|---|---|---|
| `split-2` | `--payload=tls_client_hello --lua-desync=multisplit:pos=2` | Default. Same idea as the zapret 1 strategy that worked |
| `disorder-1` | `--payload=tls_client_hello --lua-desync=multidisorder:pos=1` | Same idea as the second strategy that passed |

Both parsed without errors in nfqws2 v1.0.9 [CHECKED]. They have **not** been run against the ISP filter with zapret2, so the app must test them.

Quick test for a candidate:

1. Check the syntax with `nfqws2 --dry-run`.
2. Apply it temporarily and restart the service.
3. Make 3 separate HTTPS requests to each of `discord.com` and `discord.gg`.
4. Check that one unrelated site still works.
5. Keep it only if everything passes. Otherwise restore the previous config.

**`--dry-run` does not check Lua.** In testing, a made-up function name still returned `command line parameters verified` with exit code 0. A wrong option name does fail with exit code 1. So the real connection test is required.

If both fail, offer a full scan.

### 9.6 Full scan with blockcheck2 [CHECKED]

Stop zapret2 first, and ask the user to turn off any VPN.

```sh
BATCH=1 TEST=standard DOMAINS=discord.com IPVS=4 \
ENABLE_HTTP=0 ENABLE_HTTPS_TLS12=1 ENABLE_HTTPS_TLS13=1 ENABLE_HTTP3=1 \
REPEATS=1 SCANLEVEL=quick \
/opt/zapret2/blockcheck2.sh
```

Pass these as environment variables, not as a shell string. `BATCH=1` turns off all questions.

To test the app's own candidates with the same tool, use `TEST=custom` and point `LIST_HTTPS_TLS12` and `LIST_HTTPS_TLS13` to files with one strategy per line. **These lines are run through shell `eval` as root**, so only write strategies that passed the section 5 rules, in a root-owned folder.

Output while running:

```text
- curl_test_https_tls12 ipv4 discord.com : nfqws2 --payload=tls_client_hello --lua-desync=multisplit:pos=2
!!!!! AVAILABLE !!!!!
```

Failures print `UNAVAILABLE` or `UNAVAILABLE code=35`. At the end:

```text
* SUMMARY
curl_test_https_tls12 ipv4 discord.com : nfqws2 --payload=tls_client_hello --lua-desync=multisplit:pos=2
curl_test_http3 ipv4 discord.com : working without bypass
```

The field order is different from zapret 1, which printed `ipv4 discord.com curl_test_...`. The summary example above was built from the source code, so save a real scan as a test fixture and adjust the parser to it. With several domains, `* COMMON` lists strategies that worked for all of them.

Ranking, best first:

1. Works for TLS 1.2 **and** 1.3, and for every tested domain
2. No fake packets (`multisplit`, `multidisorder`)
3. Fewer steps and arguments
4. Avoid fixed TTL values. They depend on the network route

Scan behaviour:

- It can take many minutes. Show live progress, elapsed time and a **Cancel** button.
- To cancel, send SIGINT to the process group, wait, then force-stop. Remove any leftover nftables table named `blockcheck2-<pid>`, but only the one from this scan.
- Always restore the earlier zapret2 state, even after a crash.
- Validate a scan result with the rules in section 5 before saving it.
- A DNS mismatch warning can be a false alarm. On the real machine, plain DNS to `8.8.8.8` returned nothing while encrypted DNS returned an address.

### 9.7 Start and verify

```sh
systemctl enable zapret2.service
systemctl restart zapret2.service
```

Success needs all of these:

- The service is active, and an `nfqws2` process has the expected strategy **and** a `--hostlist=` argument
- The nftables table `inet zapret2` exists
- `https://discord.com` returns an HTTP response, 3 times in a row
- An unrelated site still opens

### 9.8 Discord voice (off by default)

Voice uses UDP directly to IP addresses, so a domain list cannot cover it. If text works but voice stays on "RTC Connecting" or "No Route", offer this rule:

1. Copy `init.d/custom.d.examples.linux/50-discord-media` to `/opt/zapret2/init.d/sysv/custom.d/`.
2. Restart zapret2.
3. Ask the user to try a call. The app cannot test this by itself.

The script matches only Discord's voice discovery packets, on UDP ports 50000-50099 and 19294-19344. Some users report voice on higher ports, up to 65535. The range can be changed with `DISCORD_MEDIA_PORT_RANGE` in the config. If it still fails, `50-stun4all` is a wider option, but it affects other apps, so explain that first.

Voice was **not** tested on the real machine.

### 9.9 Updates

- Check for a new release, but install it only when the user agrees.
- Accept only versions whose hash is in the app's signed manifest or a new app release.
- Keep the old folder until the new version passes the tests. Then regenerate the config from app settings instead of copying the old file.

---

## 10. Migrating from zapret 1

The user's machine already has a manual setup:

```text
/opt/zapret/config
/opt/zapret/ipset/zapret-hosts-user.txt
zapret.service
/etc/NetworkManager/conf.d/zz-dnscrypt.conf
masked systemd-resolved units
/etc/resolv.conf.bak
```

Steps:

1. Detect it and show it as "existing setup found".
2. **Adopt the DNS setup.** If it is healthy, do not redo it. Do not create a second NetworkManager file while `zz-dnscrypt.conf` exists.
3. Import the domain list.
4. Translate only known strategies:

   | zapret 1 | zapret2 |
   |---|---|
   | `--dpi-desync=multisplit --dpi-desync-split-pos=2` | `split-2` |
   | `--dpi-desync=multidisorder --dpi-desync-split-pos=1` | `disorder-1` |

   For anything else, test the default candidates or scan.
5. Stop and disable `zapret.service`. **Never run both versions at the same time.**
6. Install and test zapret2.
7. If it fails, stop zapret2 and start zapret 1 again.
8. If it works, keep `/opt/zapret` until the user agrees to remove it.

The original state of `/etc/resolv.conf` may only exist in `/etc/resolv.conf.bak`. Import it into the first snapshot so undo works.

---

## 11. User interface

Write in simple language and avoid jargon. Put technical details behind a "Details" button.

**Home**

- One clear status: `Discord works`, `DNS problem`, `ISP filter detected`, `Not set up`, or `Checking`
- One main button that fits the status: **Set up**, **Fix**, **Pause** or **Resume**
- Two cards, *Encrypted DNS* and *Site unblocking*, each with its own switch

**Setup wizard**

1. What this does, and what it does not do
2. Check the system and show conflicts
3. Diagnose Discord
4. Show the planned changes. Ask for approval and the admin password
5. Set up DNS and confirm
6. Set up zapret2, then test or scan
7. Show the result, and tell the user to restart Discord and their browser

Skip any step that is not needed. If Discord opens after the DNS step, do not install zapret2.

**Other screens**

- **Domains:** add, remove, test and "Reset to Discord"
- **Strategy:** current one, retest, full scan
- **Logs:** filter, copy and export with private data removed
- **Settings:** DNS servers, voice rule, updates, **Undo everything**

**Quality**

- Works fully with a keyboard and screen readers. Never uses colour alone to show status.
- Follows the system's light or dark theme.
- All text comes from translation files. Ship English first. Make the layout ready for Turkish and right-to-left Persian.
- A tray icon is optional. The services must keep working when the GUI is closed.

### Error messages

| Problem | Say this |
|---|---|
| Port 53 in use | "Another DNS program (name) is running. Turn it off to continue." |
| Fake DNS answer | "Your network is giving a false address for this site." |
| Reset after ClientHello | "Your ISP is blocking this site by name." |
| All strategies fail | "No method worked on your connection. Your earlier settings were restored." |
| IP blocked | "This site's address is blocked. A VPN or proxy is needed." |
| It worked before, now it does not | "Your ISP may have changed its filter. Run a new scan." |

---

## 12. Uninstall

Offer two separate choices: remove site unblocking, and restore original DNS.

**Remove zapret2**

1. Stop and disable `zapret2.service`.
2. Check that no `nfqws2` process and no `inet zapret2` table remain.
3. Remove the unit file and run `systemctl daemon-reload`.
4. Remove `/opt/zapret2` only if this app installed it.

**Restore DNS:** follow section 8.6.

Do not remove `dnscrypt-proxy` or other packages if they were there before. Test the internet connection at the end and show what was restored.

---

## 13. Tests

**Unit tests**

- `blockcheck2` parser: success, failure, no strategy, several domains, cancelled output
- Config rendering, including the multi-line `NFQWS2_OPT` block
- Injection attempts: quotes, `$(...)`, backticks, newlines, `--lua-init=...`, `@/etc/passwd`
- Domain validation, including international names
- TOML edits keep comments and place keys before the first section
- Snapshot and restore of `resolv.conf`, both as a symlink and as a file

**VM tests (Arch and CachyOS)**

- Fresh install, reboot, health check, full undo, reboot, health check
- Kill the helper at **every** step, restart it and check that DNS works
- Close the GUI during the DNS confirmation. It must revert
- `systemd-resolved` does not come back after a reboot
- Migration from the zapret 1 state in section 10, for both success and failure
- Port 53 conflict
- System updates: `dnscrypt-proxy` and `systemd` upgrades

**Filter simulation:** build a small test gateway that resets a TCP connection when one packet both starts with a TLS record header and contains the blocked SNI. This is like a simple filter that cannot join split packets. A plain text match for the domain is **not** suitable, because splitting at byte 2 leaves the domain name whole in the second packet.

Never run tests against the real Discord in CI. Use a local server.

---

## 14. Build order

1. **Read-only app:** status and diagnosis. No system changes.
2. **Helper:** D-Bus, polkit, snapshots, rollback and crash recovery.
3. **DNS:** apply, confirm, pause and undo.
4. **zapret2:** install, config, domain list, two default strategies.
5. **Scan:** live progress, cancel, parser and ranking.
6. **Migration** from zapret 1.
7. **Polish:** voice rule, updates, translations, PKGBUILD.

Finish and test each stage before the next. Do not start stage 3 until rollback works in a VM.

---

## 15. Definition of done

- [ ] A new user on CachyOS can go from blocked to working without a terminal
- [ ] `getaddrinfo` returns real addresses, and `systemd-resolved` stays off after a reboot
- [ ] `https://discord.com` gives an HTTP response after a reboot
- [ ] Only listed domains are handled, proven by the running `nfqws2` arguments
- [ ] Any failure at any step leaves working DNS
- [ ] "Undo everything" restores the original state, including the `resolv.conf` symlink
- [ ] The GUI process never runs as root, and the helper has no general command method
- [ ] All injection tests pass
- [ ] No zapret 1 option or path is used outside the migration code
- [ ] Voice is described as "not automatically tested"

---

## 16. References

- zapret2: https://github.com/bol-van/zapret2
- zapret2 manual (English): https://github.com/bol-van/zapret2/blob/master/docs/manual.en.md
- zapret2 default config: https://github.com/bol-van/zapret2/blob/v1.0.9/config.default
- dnscrypt-proxy: https://github.com/DNSCrypt/dnscrypt-proxy
- dnscrypt-proxy configuration: https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Configuration
- dnscrypt-proxy on Arch: https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-on-Arch-Linux
- Tauri 2: https://v2.tauri.app

The manual link points to `master`, which can describe features newer than v1.0.9. Prefer the `docs/` folder inside the release you pin.