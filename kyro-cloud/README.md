# Kyro

A black, minimal Ottaplay cloud gaming launcher for a Linux VPS.

Kyro shows the Ottaplay game list, makes a new Ottaplay account for each launch, and opens the game stream in the browser.
It runs a 20 minute timer for each session and cleans up the session when you exit or when time runs out.
Tor is used only for account signup, so each new account gets a fresh exit IP.
A small temporary mail API (`malq`) supplies the email address and the verification code for each signup.
The game stream and game API calls stay direct and never use Tor.

## Files

- `launcher.html` — the launcher page
- `launcher.css` — the black minimal page styles
- `launcher.js` — the browser logic: game list, launch flow, WebRTC stream, input and quality control
- `server.js` — the Node.js server: static files, account signup, game sessions and WebRTC signaling relay
- `package.json` — dependencies and start command
- `install.sh` — one-command installer for Ubuntu and Debian
- `torrc` — Tor settings for the local SOCKS proxy and cookie-authenticated control port
- `setup-tor.sh` — installs Tor and adds the settings from `torrc` to `/etc/tor/torrc`
- `setup-mail.sh` — installs Bun, downloads `malq`, applies `malq.patch` and starts `kyro-mail.service`
- `malq.patch` — fixes Kyro needs in `malq`: inbox lookup, 30 minute sessions, provider timeout, localhost binding and Chrome version fallback
- `Caddyfile` — reverse proxy template for HTTPS and WebSockets
- `.gitignore` — keeps local installs and caches out of git
- `README.md` — this guide

`setup-mail.sh` creates a `malq/` folder inside `kyro/`. The installer creates it, and git ignores it. Do not upload `malq/`, `node_modules/`, `games-cache.json` or `package-lock.json` to GitHub.

## Requirements

- A Linux VPS with Ubuntu 22.04 or newer, or Debian 12 or newer
- Root access over SSH
- A domain name pointed at the VPS IP if you want public HTTPS access
- Internet access from the VPS to GitHub, npm, Ottaplay and the Tor network
- No GPU is needed, because the games run on Ottaplay servers

`install.sh` installs all required software: Node.js 20, npm packages, Chromium with system libraries, Tor, Bun, `malq` and Caddy.
The temporary mail API runs on `127.0.0.1:4400` and needs no credentials.
It uses `malq` by VillainsRule: https://github.com/VillainsRule/malq.

## Quick install

Run this as root on a fresh Ubuntu or Debian VPS. Replace the domain with your own domain.

```bash
git clone https://github.com/algebra2day/Kyro-Cloud.git /opt/Kyro-Cloud
cd /opt/Kyro-Cloud/kyro
KYRO_DOMAIN=launcher.example.com bash install.sh
```

Point the DNS A record for the domain to the VPS IP before you run the command.
Caddy then gets an HTTPS certificate for the domain.

When the script finishes, open:

```text
https://launcher.example.com/kyro/launcher.html
```

`install.sh` does these steps:

- Installs Node.js 20 if Node is missing or older than 18
- Installs npm dependencies
- Installs Playwright Chromium and its system libraries
- Runs `setup-tor.sh`
- Runs `setup-mail.sh` and starts `kyro-mail.service`
- Creates and starts `kyro.service` on `127.0.0.1:3012`
- Installs Caddy when `KYRO_DOMAIN` is set, writes `Caddyfile` with your domain and reloads Caddy
- Checks the Kyro health endpoint

If Caddy already exists and has its own config, `install.sh` does not overwrite it. It prints the site block to add instead.

### Quick install without a domain

```bash
cd /opt/Kyro-Cloud/kyro
bash install.sh
```

This installs and starts everything on localhost. The health check is `http://127.0.0.1:3012/otta/v1/health` and the launcher is `http://127.0.0.1:3012/kyro/launcher.html`.
Clients on other computers need a reverse proxy such as Caddy. See the HTTPS section below.

## Manual install

Use these steps when you want to run each part yourself.

### 1. Put the folder on the VPS

```bash
git clone https://github.com/algebra2day/Kyro-Cloud.git /opt/Kyro-Cloud
ssh root@YOUR_SERVER_IP
cd /opt/Kyro-Cloud/kyro
```

### 2. Install Node.js 18 or newer

```bash
apt update
apt install -y curl ca-certificates git
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs
node -v
```

`node -v` must show `v18` or newer.

### 3. Install the Node dependencies and Chromium

```bash
cd /opt/Kyro-Cloud/kyro
npm install
npx playwright-core install chromium
npx playwright-core install-deps chromium
```

`npm install` only installs the library. The second command downloads the browser and the third command installs the system libraries it needs.
If you already have a Chromium or Chrome binary, you can use it instead of the Playwright browser.
Set `OTTA_CHROME` to its path when you start Kyro:

```bash
OTTA_CHROME=/usr/bin/chromium node server.js
```

### 4. Install and start Tor

The `torrc` file in this folder contains the exact Tor settings Kyro needs:

```text
SocksPort 127.0.0.1:9050
ControlPort 127.0.0.1:9051
CookieAuthentication 1
CookieAuthFile /var/lib/tor/otta_control_auth_cookie
CookieAuthFileGroupReadable 1
```

Run the setup script as root:

```bash
cd /opt/Kyro-Cloud/kyro
bash setup-tor.sh
```

The script installs Tor and `curl` if needed, adds the settings to `/etc/tor/torrc`, restarts the Tor service and prints the current Tor exit IP.
The last line must contain `"IsTor":true`.

Test the proxy manually:

```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
```

### 5. Install the temporary mail API

```bash
cd /opt/Kyro-Cloud/kyro
bash setup-mail.sh
```

The script does these steps:

- Installs Bun into `/root/.bun` if Bun is missing
- Clones `malq` into `kyro/malq` at commit `20f36cbd30678fdf93d9812a3c447eb776e56faa`
- Applies `malq.patch`
- Runs `bun install` in the `malq` folder
- Creates `/etc/systemd/system/kyro-mail.service` and starts it on `127.0.0.1:4400`

The script waits until `http://127.0.0.1:4400` answers.
Test it after it starts:

```bash
curl http://127.0.0.1:4400/api/v1/session
```

The answer is JSON with `address`, `token` and `provider`.
The mail API has two endpoints used by Kyro:

- `GET /api/v1/session` — returns `address`, `token` and `provider`
- `GET /api/v1/inbox/:token` — returns `address` and `mail`, an array of messages with `subject` and `body`

If a provider blocks your VPS country, you can add a proxy to `malq/.env`:

```text
PROXY=https://user:pass@proxy-host:10000
```

Then restart the mail service:

```bash
systemctl restart kyro-mail
journalctl -u kyro-mail -f
```

### 6. Start Kyro

```bash
cd /opt/Kyro-Cloud/kyro
node server.js
```

Default address: `http://127.0.0.1:3012`.

Test the server:

```bash
curl http://127.0.0.1:3012/otta/v1/health
```

Expected answer: `{"ok":true,"sessions":0,"creating":0,"uptime":...}`.

For a quick test without a reverse proxy, listen on all interfaces:

```bash
OTTA_HOST=0.0.0.0 node server.js
```

Then open `http://YOUR_SERVER_IP:3012/kyro/launcher.html` and allow the port in the firewall:

```bash
ufw allow 3012/tcp
```

When you use a reverse proxy, keep `OTTA_HOST=127.0.0.1` so only the proxy can reach the Node server.

## Keep Kyro running

`install.sh` creates two systemd services for you: `kyro.service` and `kyro-mail.service`.
Use these commands if you installed the parts manually or started Kyro by hand.

### Option A: systemd

`setup-mail.sh` already creates and starts `/etc/systemd/system/kyro-mail.service`.
Create the Kyro service:

```bash
tee /etc/systemd/system/kyro.service > /dev/null <<'EOF'
[Unit]
Description=Kyro cloud gaming launcher
After=network.target tor@default.service kyro-mail.service
Wants=kyro-mail.service

[Service]
Type=simple
WorkingDirectory=/opt/Kyro-Cloud/kyro
Environment=HOME=/root
Environment=OTTA_HOST=127.0.0.1
Environment=OTTA_PORT=3012
Environment=OTTA_MAIL_HOST=http://127.0.0.1:4400
Environment=OTTA_QUALITY=7
ExecStart=/usr/bin/node /opt/Kyro-Cloud/kyro/server.js
Restart=always
RestartSec=3
User=root

[Install]
WantedBy=multi-user.target
EOF
```

Start both services:

```bash
systemctl daemon-reload
systemctl enable --now kyro-mail.service
systemctl enable --now kyro.service
systemctl status kyro kyro-mail
```

Logs:

```bash
journalctl -u kyro -f
journalctl -u kyro-mail -f
```

Restart after changes:

```bash
systemctl restart kyro
systemctl restart kyro-mail
```

If Chromium is in a different place on your server, add `Environment=OTTA_CHROME=/path/to/chrome` to the `[Service]` section of `kyro.service`.
If the folder is not in `/opt/Kyro-Cloud/kyro`, change `WorkingDirectory` and `ExecStart`.

### Option B: PM2

```bash
npm install -g pm2
cd /opt/Kyro-Cloud/kyro
pm2 start server.js --name kyro
pm2 save
pm2 startup
```

Run the command that `pm2 startup` prints.
For the mail API, keep `kyro-mail.service` from `setup-mail.sh` running, or start the same Bun command from `setup-mail.sh` under PM2.
Logs:

```bash
pm2 logs kyro
```

Restart after changes:

```bash
pm2 restart kyro --update-env
```

## HTTPS with Caddy

Caddy serves HTTPS and forwards every path to Kyro on `127.0.0.1:3012`.
This covers the launcher files under `/kyro/*`, the API under `/otta/*` and the WebRTC signaling WebSocket at `/otta/v1/signal/*`.
The included `Caddyfile` looks like this:

```caddyfile
launcher.example.com {
    reverse_proxy 127.0.0.1:3012 {
        flush_interval -1
    }
}
```

On a fresh server, `KYRO_DOMAIN=your.domain bash install.sh` installs Caddy and writes this config for you.

To set it up by hand, install Caddy:

```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl gnupg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor --yes -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' > /etc/apt/sources.list.d/caddy-stable.list
apt update
apt install -y caddy
```

Point your domain to the VPS IP, then copy and edit the `Caddyfile`:

```bash
cd /opt/Kyro-Cloud/kyro
cp Caddyfile /etc/caddy/Caddyfile
sed -i 's/launcher.example.com/YOUR_DOMAIN/' /etc/caddy/Caddyfile
caddy validate --config /etc/caddy/Caddyfile
systemctl reload caddy
```

Open `https://YOUR_DOMAIN/kyro/launcher.html`.
Caddy gets a free HTTPS certificate for your domain automatically.
If Caddy is already serving other sites, add the site block above to your existing `/etc/caddy/Caddyfile` instead of replacing the whole file.

## Games and game keys

Kyro does not store a fixed game list or game keys in the repository.
The server loads the games from Ottaplay at runtime and looks up the key for a game the first time someone launches it.
It saves the result in `games-cache.json` in the same folder as `server.js`.
The cache is created on first run. Do not commit it to git.
If a game is missing a key, restart the service and check that the VPS can reach `https://www.ottaplay.com`.

## Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `OTTA_PORT` | `3012` | Port of the Node server |
| `OTTA_HOST` | `127.0.0.1` | Listen address |
| `OTTA_MAIL_HOST` | `http://127.0.0.1:4400` | Temporary mail API |
| `OTTA_CHROME` | Playwright Chromium | Path to the Chromium or Chrome binary |
| `OTTA_QUALITY` | `7` | Default stream quality: `6` Speed, `7` Standard, `8` High, `9` Very-High, `10` Top |
| `OTTA_TOR_SOCKS` | `socks5://127.0.0.1:9050` | Tor SOCKS proxy for signup |
| `OTTA_TOR_SOCKS_CURL` | `127.0.0.1:9050` | Tor SOCKS proxy for `curl` exit checks |
| `OTTA_TOR_CONTROL_PORT` | `9051` | Tor control port |
| `OTTA_TOR_COOKIE` | `/var/lib/tor/otta_control_auth_cookie` | Tor control cookie file |
| `KYRO_DOMAIN` | empty | Domain used by `install.sh` for Caddy and HTTPS |

Kyro also accepts the same variables with a `KYRO_` prefix instead of `OTTA_` for port, host, mail host and Chrome path.
To change settings for the systemd service, edit `/etc/systemd/system/kyro.service`, run `systemctl daemon-reload` and run `systemctl restart kyro`.

## Notes

- Stream quality defaults to Standard (`7`). Speed (`6`) uses less bandwidth. High, Very-High and Top are refused by Ottaplay for new accounts with the message `No privilege to use high quality graphics`.
- The stream uses WebRTC directly between the browser and the Ottaplay game server. Never route it through Tor.
- Tor is used for account signup only. Kyro rotates the Tor exit before each signup and skips exits or mail domains that Ottaplay rate-limits or rejects.
- The 20 minute timer starts when the stream opens. The game session closes when the timer ends, when you press Exit, or when the browser leaves the page.
- The launcher does not show the account email in the game screen.
- `games-cache.json` is created in this folder to cache the game list and game keys. The Node process needs write access to the folder.
- The server relays the browser WebSocket to the Ottaplay signaling server at `/otta/v1/signal/:id`. Your reverse proxy must forward WebSocket upgrades for `/otta/v1/signal/*`. The included `Caddyfile` forwards all paths, so this works without extra rules.
- The old `/launcher2.html` path redirects to `/kyro/launcher.html`.
- The main wait after `Connecting to the game...` is Ottaplay starting its game server. The launcher connects as soon as that server is ready.

## Update Kyro

```bash
cd /opt/Kyro-Cloud
git pull
cd kyro
KYRO_DOMAIN=your.domain bash install.sh
```

Re-running `install.sh` installs changed npm packages, refreshes Tor and mail setup and restarts both services.
If you installed manually, run `npm install` and restart `kyro` and `kyro-mail` instead.

## Troubleshooting

- `The Tor exit is not available right now`: check Tor with `systemctl status tor@default`, `cat /etc/tor/torrc`, and `curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip`.
- `Tor control error` or `Tor control timed out`: check that the settings from `torrc` are in `/etc/tor/torrc`, and that the Node process can read `/var/lib/tor/otta_control_auth_cookie`.
- `Temporary mail service is unavailable`: check the mail service with `systemctl status kyro-mail` and `journalctl -u kyro-mail -n 100 --no-pager`. Then test `curl http://127.0.0.1:4400/api/v1/session`. The first start can take about 30 seconds while `malq` loads provider domains.
- `The temporary mail API did not start` during setup: check `journalctl -u kyro-mail -n 100 --no-pager`. The upstream `malq` repository may have changed, or the VPS cannot reach GitHub. You can also add `PROXY=...` to `malq/.env` and restart `kyro-mail`.
- `Could not check out malq commit`: the upstream `malq` repository no longer has the pinned commit. Update the commit and patch in `setup-mail.sh` and `malq.patch`.
- `Could not find the Ottaplay game key for this game`: press refresh or reload the page, and make sure the server can reach `https://www.ottaplay.com`.
- Chromium does not start: run `npx playwright-core install chromium` and `npx playwright-core install-deps chromium`, or set `OTTA_CHROME` to a working Chromium binary.
- `EADDRINUSE`: change `OTTA_PORT`, or find the process on the port with `ss -ltnp | grep 3012`.
- The page shows old content: hard refresh the browser with `Ctrl+Shift+R`.
- The stream is blocky in fast games: keep the quality selector on Standard. New accounts cannot use the higher levels.
- High or Top is refused: that is an Ottaplay account limit. Pick Standard or Speed.
- HTTPS does not work: check that the domain points to the VPS IP, run `caddy validate --config /etc/caddy/Caddyfile`, and check `journalctl -u caddy -n 100 --no-pager`.
- Check Kyro logs: `journalctl -u kyro -n 100 --no-pager` or `pm2 logs kyro`.
