[English](#) · [Русский](./README.ru.md)
# Mihomo on Windows - Runbook

Running the Mihomo proxy core on Windows as a background service. Apps connect to a local SOCKS5/HTTP proxy on `127.0.0.1:7890`. System traffic and games go direct - no proxy overhead.

---

## What You Get

- SOCKS5/HTTP proxy on `127.0.0.1:7890`
- Load balancing across nodes with automatic failover
- Flexible per-service routing (route specific apps or domains differently)
- Web dashboard (Zashboard) at `http://127.0.0.1:9090/ui`
- System and games go direct - unaffected by proxy

---

## Requirements

- Windows 10/11 x64
- Administrator rights (only needed for service installation)

---

## Installation

### 1. Create the directory

```
C:\mihomo\
```

### 2. Download Mihomo

```
https://github.com/MetaCubeX/mihomo/releases/latest
```

Download `mihomo-windows-amd64-vX.X.X.zip`, extract `mihomo.exe` into `C:\mihomo\`.

### 3. Add the config

Copy `config.yaml` from this repository into `C:\mihomo\`. Open it and configure your nodes - two options:

**Option A - Subscription URL (recommended)**

Paste your subscription link:

```yaml
proxy-providers:
  my-subscription:
    url: "https://..."   # ← your subscription URL
```

Nodes are downloaded and updated automatically.

**Option B - Manual VLESS node**

Uncomment the relevant template in `proxies:` and fill in the fields. Two transport types supported:

*xhttp + Reality* - modern transport, disguises traffic as HTTP/2:

```yaml
proxies:
  - name: "My Node"
    type: vless
    server: ""              # ← server IP or domain
    port: 443
    uuid: ""                # ← UUID
    encryption: "none"
    network: xhttp
    tls: true
    alpn: [h2]
    servername: ""          # ← SNI (cover domain)
    client-fingerprint: chrome
    reality-opts:
      public-key: ""        # ← Reality public key
      short-id: ""          # ← short ID (can be empty)
    xhttp-opts:
      path: "/path"         # ← path (configured on server)
      host: ""
      mode: packet-up
```

*tcp + Reality* - simpler, widely supported:

```yaml
proxies:
  - name: "My Node"
    type: vless
    server: ""              # ← server IP or domain
    port: 443
    uuid: ""                # ← UUID
    encryption: "none"
    network: tcp
    tls: true
    servername: ""          # ← SNI (cover domain)
    client-fingerprint: chrome
    reality-opts:
      public-key: ""        # ← Reality public key
      short-id: ""          # ← short ID (can be empty)
```

After adding manual nodes, add their names to the `Proxy` and `Auto` groups in `proxy-groups`.

### 4. First run (verify)

Open PowerShell in `C:\mihomo\`:

```powershell
.\mihomo.exe -d .
```

Wait 5–10 seconds, then open: `http://127.0.0.1:9090/ui`

Verify nodes are visible and the Auto group is pinging.

### 5. Install as a Windows service (autostart)

**WinSW** runs any `.exe` as a Windows service.

1. Download `WinSW-x64.exe`: `https://github.com/winsw/winsw/releases/latest`
2. Place in `C:\mihomo\`, rename to `mihomo-svc.exe`
3. Create `mihomo-svc.xml`:

```xml
<service>
  <id>mihomo</id>
  <name>Mihomo Proxy</name>
  <description>Mihomo local proxy</description>
  <executable>C:\mihomo\mihomo.exe</executable>
  <arguments>-d C:\mihomo</arguments>
  <workingdirectory>C:\mihomo</workingdirectory>
  <startmode>Automatic</startmode>
  <log mode="none"/>
</service>
```

4. Open PowerShell **as Administrator**:

```powershell
cd C:\mihomo
.\mihomo-svc.exe install
.\mihomo-svc.exe start
```

```powershell
.\mihomo-svc.exe status    # check
.\mihomo-svc.exe stop      # stop
.\mihomo-svc.exe uninstall # remove
```

---

## Configuring Apps

### Telegram

Settings → Privacy and Security → Connection type → Use proxy:

- Type: `SOCKS5`
- Server: `127.0.0.1`
- Port: `7890`

### Browser - FoxyProxy

FoxyProxy routes specific URLs through the proxy while keeping everything else direct.

1. Install **FoxyProxy** from the browser extension store
2. Open FoxyProxy → Proxies → Add:
   - Type: `SOCKS5`
   - Hostname: `127.0.0.1`
   - Port: `7890`
3. Go to **Patterns** → add URL patterns for sites to proxy
4. Set mode to **By Patterns**

For simple global routing - set mode to **Proxy All**.

> Add exclude patterns for `127.0.0.*` and `localhost` to avoid routing local traffic through the proxy.

### Browser - Proxy SwitchyOmega (alternative)

Install → create a profile, type `SOCKS5`, host `127.0.0.1`, port `7890`.

### Discord - discord-voice-proxy

Discord ignores system proxy settings for voice traffic. [discord-voice-proxy](https://github.com/runetfreedom/discord-voice-proxy) forces all Discord traffic - including voice - through SOCKS5 via DLL injection.

**Installation:**

1. Go to [releases](https://github.com/runetfreedom/discord-voice-proxy/releases/latest), download `DWrite.dll` and `force-proxy.dll`
2. Open `%LocalAppData%\Discord` in Explorer
3. Find the `app-X.X.XXXX` folder with the latest version, place both DLL files there
4. Create `proxy.txt` in the same folder:

```
SOCKS5_PROXY_ADDRESS=127.0.0.1
SOCKS5_PROXY_PORT=7890
```

With authentication:

```
SOCKS5_PROXY_ADDRESS=127.0.0.1
SOCKS5_PROXY_PORT=7890
SOCKS5_PROXY_LOGIN=login
SOCKS5_PROXY_PASSWORD=password
```

5. Restart Discord

> **After each Discord update:** a new `app-X.X.XXXX` folder is created. Copy the DLL files and `proxy.txt` into the new folder and restart Discord.

### curl / any CLI tool

```bash
curl -x socks5://127.0.0.1:7890 https://ifconfig.me
```

---

## Dashboard

```
http://127.0.0.1:9090/ui
```

- Switch nodes manually
- View ping and node status
- **Connections tab** - see every active connection in real time: destination, matched rule, proxy group, process name. Essential for debugging routing - if something is going through the proxy unexpectedly, you'll see it here and know which rule to fix
- **Reload config** - after editing `config.yaml` (adding a rule-set, changing a rule), click the reload button in the dashboard. No service restart needed - Mihomo applies the new config on the fly

---

## Rules

### How rules work

Rules are evaluated top to bottom. The first match wins. Each rule maps traffic to a proxy group or `DIRECT`.

```yaml
- RULE-SET,youtube@domain,YouTube    # YouTube traffic → YouTube group
- RULE-SET,github@domain,GitHub      # GitHub traffic → GitHub group
- RULE-SET,refilter@domain,Proxy     # known blocked domains → Proxy
- MATCH,Proxy                        # everything else → Proxy
```

Use the **Connections tab** in Zashboard to see which rule is matching each connection. This is the fastest way to debug unexpected routing.

### Where to find rule-set names

The main source is **MetaCubeX/meta-rules-dat**:

```
https://github.com/MetaCubeX/meta-rules-dat
```

The README lists all available names. Once you know the name, the URL pattern is:

```
https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/<name>.mrs
```

Common names: `youtube`, `telegram`, `discord`, `github`, `google`, `spotify`, `reddit`, `twitch`, `netflix`, `openai`, `apple`, `microsoft`.

For IP-based rule-sets (services where domain matching alone isn't enough):

```
https://github.com/zxc-rv/zkeenip-rulesets
```

For curated lists of commonly restricted services:

```
https://github.com/legiz-ru/mihomo-rule-sets
```

### Add a single domain or IP inline

```yaml
rules:
  - DOMAIN,example.com,Proxy
  - DOMAIN-SUFFIX,example.com,Proxy      # domain + all subdomains
  - DOMAIN-KEYWORD,example,Proxy         # any domain containing this word
  - IP-CIDR,1.2.3.0/24,DIRECT,no-resolve
```

### Add a ready-made rule-set (HTTP)

1. Add to `rule-providers`:

```yaml
rule-providers:
  netflix@domain:
    type: http
    format: mrs
    behavior: domain
    interval: 86400
    url: "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/netflix.mrs"
```

2. Add a proxy group and reference in `rules`:

```yaml
proxy-groups:
  - name: "Netflix"
    type: select
    proxies:
      - Auto
      - DIRECT

rules:
  - RULE-SET,netflix@domain,Netflix
```

After adding - reload config in Zashboard, no restart needed.

### Create your own local domain list

Instead of listing domains one by one inline in `rules`, put them in a separate file. Two formats supported:

**Variant A - `domain` behavior (simple list)**

File `C:\mihomo\rules\my-domains.yaml`:

```yaml
payload:
  - example.com
  - another-site.com
  - subdomain.example.org
```

The file is just a list of domains. Where they go (Proxy/DIRECT) is defined in `rules`, not in the file itself - all domains in the list go to the same group.

```yaml
rule-providers:
  my-domains@domain:
    type: file
    format: yaml
    behavior: domain
    path: ./rules/my-domains.yaml

rules:
  - RULE-SET,my-domains@domain,Proxy   # all domains in the file → Proxy
```

**Variant B - `classical` behavior (full rules per line)**

File `C:\mihomo\rules\my-domains.yaml`:

```yaml
payload:
  - DOMAIN,example.com,Proxy
  - DOMAIN-SUFFIX,another-site.com,Proxy      # domain + all subdomains
  - DOMAIN-KEYWORD,keyword,DIRECT             # different action per entry
  - IP-CIDR,1.2.3.0/24,DIRECT
```

Each line is a complete rule with its own action - you can mix DOMAIN, DOMAIN-SUFFIX, DOMAIN-KEYWORD, and IP-CIDR in one file. A group is still required in `rules`.

```yaml
rule-providers:
  my-domains@classical:
    type: file
    format: text
    behavior: classical
    path: ./rules/my-domains.yaml

rules:
  - RULE-SET,my-domains@classical,Proxy   # group is still required
```

**Which to use:** `domain` is simpler when all entries go to the same group. `classical` is more flexible - different actions per entry, mix of domains and IPs in one file.

### OR rules - domain + IP matching

Some services need both domain and IP matching (Telegram, Google, Meta):

```yaml
- OR,((RULE-SET,telegram@domain),(RULE-SET,telegram@ipcidr,no-resolve)),Telegram
```

`no-resolve` prevents a redundant DNS lookup for connections already matched by IP.

---

## Option: TUN Mode

> TUN intercepts all traffic at the network interface level. The main use case: apps that don't support proxy settings, or games hosted on infrastructure with poor routing in your region (AWS, for example) - you can force a specific `.exe` through the proxy without any app-side configuration.

> **When TUN is active, you don't need browser extensions (FoxyProxy, SwitchyOmega) or discord-voice-proxy.** All traffic is captured at the OS level before it reaches any app - routing is handled entirely by Mihomo rules based on destination domain, IP, or process name. Configure what goes where in the `rules` section and you're done.

### Additional download

Download `wintun.dll` from `https://www.wintun.net/` (Download → `amd64`), place next to `mihomo.exe`.

### Config changes

**1. Enable TUN:**

```yaml
tun:
  enable: true
  stack: mixed
  dns-hijack:
    - any:53
  auto-route: true
  auto-detect-interface: true
```

**2. Enable DNS:**

```yaml
dns:
  enable: true
  nameserver:
    - 1.1.1.1
    - 8.8.8.8
```

**3. Add PROCESS-NAME rules at the very top of `rules`** (before any RULE-SET):

```yaml
rules:
  # Games on AWS or other poorly-routed infrastructure → force through proxy
  - PROCESS-NAME,game-on-aws.exe,Proxy

  # Competitive games on well-routed servers → always direct, avoid any proxy latency
  - PROCESS-NAME,cs2.exe,DIRECT
  - PROCESS-NAME,dota2.exe,DIRECT

  # ... rest of rules unchanged ...
  - MATCH,DIRECT    # ← change from MATCH,Proxy when using TUN
```

**Why DIRECT for some games:** even with TUN active, routing game traffic through a proxy adds latency. For games on servers with good direct routing, `DIRECT` gives lower and more stable ping than going through the proxy. Use Zashboard → Connections to check where game traffic is going and adjust accordingly.

> Find process names: Task Manager → Details tab → Name column. Or check Zashboard → Connections.

---

## Option: Ad Blocking

Add to `rule-providers`:

```yaml
  reject@domain:
    type: http
    format: mrs
    behavior: domain
    interval: 86400
    url: "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ads-all.mrs"
```

Add as the **first line** in `rules`:

```yaml
  - RULE-SET,reject@domain,REJECT
```

---

## Maintenance

### Update Mihomo core

```powershell
cd C:\mihomo
.\mihomo-svc.exe stop
# replace mihomo.exe with the new version
.\mihomo-svc.exe start
```

### Update Zashboard UI

Zashboard → Settings → Update UI. Or manually:

```powershell
cd C:\mihomo
.\mihomo-svc.exe stop
Remove-Item -Recurse -Force .\ui\
.\mihomo-svc.exe start
```

### Reload config without restart

After any change to `config.yaml` - use the **reload config** button in Zashboard. Mihomo applies the new config immediately without restarting the service or losing active connections.

A full service restart is only needed when changing core settings like ports or TUN mode:

```powershell
cd C:\mihomo
.\mihomo-svc.exe restart
```

### Force update subscriptions / rule-sets

Zashboard → Providers → update button next to the provider.

---

## Directory Structure

```
C:\mihomo\
  mihomo.exe
  mihomo-svc.exe       # WinSW wrapper
  mihomo-svc.xml       # WinSW config
  config.yaml
  wintun.dll           # TUN mode only
  rules\
    my-domains.yaml    # local rule-sets (optional)
  providers\
    subscription.yaml  # downloaded automatically
  ui\                  # downloaded automatically on first run
```

---

## How It Works Under the Hood

### Proxy mode vs TUN mode

```
Proxy mode:   app → 127.0.0.1:7890 (explicit) → rule match → proxy/direct
TUN mode:     app → wintun interface (transparent) → rule match → proxy/direct
```

Proxy mode only affects apps that explicitly support SOCKS5/HTTP. TUN mode intercepts everything at the OS network stack level - no app-side configuration needed.

### Rule evaluation order

```
PROCESS-NAME   ← highest priority (TUN only - must come first)
RULE-SET       ← domain and IP matching
MATCH          ← catches everything else (always last)
```

PROCESS-NAME rules must appear before RULE-SET rules. If a RULE-SET matches first, the PROCESS-NAME rule below it is never reached.

### DNS in TUN mode

Without DNS enabled, Mihomo sees only destination IPs. `DOMAIN` and `DOMAIN-SUFFIX` rules can't match IPs. With `dns-hijack: any:53`, Mihomo intercepts all DNS queries and resolves them itself - domain-based routing works correctly.

### Rule-set formats

| Format | Content | Matched against |
|---|---|---|
| `domain` | Domain names | Request hostname |
| `ipcidr` | IP ranges | Resolved destination IP |
| `classical` | Mixed (domains, IPs, ports) | Depends on rule type |

`.mrs` is a binary format - faster to load than plain text. For local files, use `.yaml` with a `payload:` list.

---

## Common Issues

**Zashboard doesn't open** - check `.\mihomo-svc.exe status`.

**Nodes not connecting** - verify `server`, `uuid`, `public-key` fields in `config.yaml`.

**TUN not working** - `wintun.dll` must be in `C:\mihomo\` and the service must run as Administrator.

**Rule not matching as expected** - PROCESS-NAME rules must come before RULE-SET rules. Open Zashboard → Connections to see which rule matched each connection in real time.

**Game ping is higher than without proxy** - add the game's `.exe` to `DIRECT` in PROCESS-NAME rules. Use Zashboard → Connections to confirm it's going direct.

**Discord voice still not proxied** - verify DLL files are in the correct `app-X.X.XXXX` folder. After a Discord update the folder changes - copy files to the new one.

**FoxyProxy routing local traffic through proxy** - add exclude patterns for `127.0.0.*` and `localhost`.