# Bug-Hunting Tools for Beginners (Ubuntu / Linux)

Install these tools in the order shown. Each section explains what the tool is,
why you need it, the exact terminal commands to install and launch it, and any
browser extension required.

---

## 1. Burp Suite Community Edition

### What it is and why you need it
Burp Suite is the industry-standard **intercepting HTTP proxy**. It sits between
your browser and the web server, letting you inspect, pause, modify, and replay
every HTTP/S request your browser sends. This is the single most important tool
for manual web security testing.

### Install on Ubuntu

```bash
# Download the installer
wget "https://portswigger.net/burp/releases/download?product=community&type=Linux" \
     -O burpsuite_community.sh

# Make executable and run
chmod +x burpsuite_community.sh
./burpsuite_community.sh
```

> **Tip**: Accept all defaults. Burp installs to `~/BurpSuiteCommunity/`.

Alternatively, install via `snap` (easier):

```bash
sudo snap install burpsuite
```

### Launch and configure for web testing

```bash
# Start Burp Suite
~/BurpSuiteCommunity/BurpSuiteCommunity   # manual install
# or
burpsuite                                  # snap install
```

1. Click **Temporary project** → **Next** → **Use Burp defaults** → **Start Burp**.
2. Go to **Proxy** → **Proxy settings** (gear icon) → confirm the listener is
   `127.0.0.1:8080`. Leave everything else at defaults.
3. Open **Proxy** → **Intercept** tab and click **Intercept is on** once to
   **turn it OFF** at first (so you can browse normally and let Burp just log traffic).
4. Browse your Zoho account — every request appears in **Proxy** → **HTTP history**.

### Browser extension

| Browser | Extension name to search |
|---|---|
| Chrome / Brave | **FoxyProxy Standard** |
| Firefox | **FoxyProxy Standard** |

**FoxyProxy setup (Brave/Chrome)**:
1. Install *FoxyProxy Standard* from the Chrome Web Store.
2. Click the FoxyProxy icon → **Options** → **Add New Proxy**.
3. Host: `127.0.0.1`, Port: `8080`, check **HTTP proxy**, save.
4. Set FoxyProxy mode to **Use proxy for all URLs**.

**Install Burp's CA certificate (required for HTTPS)**:
1. With FoxyProxy pointing at `127.0.0.1:8080`, browse to `http://burpsuite` or `http://burp`.
2. Click **CA Certificate** and download `cacert.der`.
3. In Brave: Settings → Privacy → **Manage certificates** → **Authorities** →
   **Import** → select `cacert.der` → check *Trust this certificate for identifying websites*.
4. In Firefox: Settings → Privacy → **View Certificates** → **Authorities** →
   **Import** → select `cacert.der` → check *Trust this CA to identify websites*.

---

## 2. OWASP ZAP (Zed Attack Proxy)

### What it is and why you need it
ZAP is a free, open-source security scanner maintained by OWASP. It is an
alternative to Burp Suite. Its **Active Scan** can automatically find common
vulnerabilities. Use ZAP's automated spider + scan for a first pass, then use
Burp for deeper manual testing.

### Install on Ubuntu

```bash
sudo snap install zaproxy --classic
```

Or download the installer directly:

```bash
wget "https://github.com/zaproxy/zaproxy/releases/latest/download/ZAP_Linux_Package.tar.gz" \
     -O zap.tar.gz
tar -xvzf zap.tar.gz
cd ZAP_*
./zap.sh
```

### Launch and set up for web testing

```bash
zaproxy   # snap install
# or
./zap.sh  # manual install
```

1. Select **Standard** mode when prompted.
2. Go to **Tools** → **Options** → **Local Proxies** — note the proxy address
   (default `localhost:8080`). Change to `8081` if Burp is already using `8080`.
3. Open the **Quick Start** tab, type your Zoho target URL, and click **Automated Scan**
   to run a spider + active scan on pages you own.

### Browser extension

Use the same **FoxyProxy Standard** extension as for Burp Suite. Create a second
proxy entry for `127.0.0.1:8081` and switch between them as needed.

---

## 3. Firefox Developer Tools / Brave DevTools

### What it is and why you need it
Built into every modern browser. DevTools lets you inspect the DOM, view/edit
cookies and local storage, watch network traffic, and run JavaScript — all
without any additional install. Essential for quick checks before spinning up Burp.

### Install

Already built in — no installation needed.

### Launch

- **Brave / Chrome**: Press `F12` or `Ctrl+Shift+I`
- **Firefox**: Press `F12` or `Ctrl+Shift+I`

### Key tabs to know

| Tab | What it shows |
|---|---|
| **Network** | Every HTTP request and response, including headers, cookies, and body |
| **Application** | Cookies, localStorage, sessionStorage, IndexedDB |
| **Console** | JavaScript errors and the ability to run custom JS |
| **Elements / Inspector** | Live HTML/DOM — look for hidden fields, comments, inline data |

### Browser extension

| Extension | Purpose |
|---|---|
| **Cookie-Editor** (Chrome/Brave/Firefox) | Read, edit, export, and import cookies easily |
| **Wappalyzer** (Chrome/Brave/Firefox) | Detect which frameworks, CMS, and libraries a site uses |

---

## 4. curl

### What it is and why you need it
`curl` is a command-line tool that sends raw HTTP requests. It is perfect for
replaying requests you found in Burp, testing API endpoints, and scripting
repetitive checks.

### Install on Ubuntu

```bash
sudo apt update && sudo apt install -y curl
```

### Basic usage examples

```bash
# Simple GET request with cookies
curl -v -b "cookie_name=value" "https://accounts.zoho.com/some/endpoint"

# POST request with a JSON body
curl -v -X POST \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <token>" \
     -d '{"key":"value"}' \
     "https://api.zoho.com/endpoint"

# Follow redirects and save response
curl -L -o response.html "https://crm.zoho.com/page"
```

---

## 5. Nmap (optional — network-level recon)

### What it is and why you need it
Nmap is a network scanner. Use it to discover open ports and services on a
Zoho-owned host. Only run Nmap against assets explicitly listed in scope.

### Install on Ubuntu

```bash
sudo apt update && sudo apt install -y nmap
```

### Basic usage

```bash
# Service version scan on a single host (non-aggressive)
nmap -sV --open zoho.com

# Scan specific ports
nmap -p 80,443,8080,8443 zoho.com
```

> **Important**: Do not run aggressive or DDoS-class scans (`-T5`, `--script vuln`, etc.)
> against Zoho's live systems. Aggressive scanning is against the programme rules and
> may cause disruptions.

---

## Tool Quick-Reference

| Tool | Primary use | Default proxy port |
|---|---|---|
| Burp Suite Community | Intercept, modify, replay HTTP requests | 8080 |
| OWASP ZAP | Automated spider + active scan | 8080 (change to 8081) |
| Brave/Firefox DevTools | Quick cookie/header/DOM inspection | n/a |
| curl | CLI request replay and API testing | n/a |
| Nmap | Network port/service discovery | n/a |
