# Kyro

A black, minimal Ottaplay cloud gaming launcher for a Linux VPS.

Kyro shows the Ottaplay game list, makes a new Ottaplay account for each launch, and opens the game stream in the browser.
It runs a 20 minute timer for each session and cleans up the session when you exit or when time runs out.
Tor is used only for account signup, so each new account gets a fresh exit IP.
The game stream and game API calls stay direct and never use Tor.

## Files

- `launcher.html` — the launcher page
- `launcher.css` — the black minimal page styles
- `launcher.js` — the browser logic: game list, launch flow, WebRTC stream, input and quality control
- `server.js` — the Node.js server: static files, account signup, game sessions and WebRTC signaling relay
- `package.json` — dependencies and start command
- `torrc` — Tor settings for the local SOCKS proxy and cookie-authenticated control port
- `setup-tor.sh` — installs Tor and adds the settings from `torrc` to `/etc/tor/torrc`
- `README.md` — this guide

## Requirements

- A Linux VPS with Ubuntu 22.04 or newer, or Debian 12 or newer
- Node.js 18 or newer and npm
- Tor with a local SOCKS proxy on `127.0.0.1:9050` and control port on `127.0.0.1:9051`
- `curl`
- Chromium for Playwright, or an existing Chromium/Chrome binary
- A temporary mail API on `127.0.0.1:4400` (`malq` or a compatible service)
- Outbound HTTPS access to `www.ottaplay.com`, the Ottaplay game servers and the Tor network

The temporary mail API must provide these two endpoints:

- `GET /api/v1/session` — returns JSON with `address`, `token` and `provider`
- `GET /api/v1/inbox/:token` — returns JSON with `mail`, an array of messages that contain `subject` and `body`

If your mail API runs somewhere else, set `OTTA_MAIL_HOST`.

## 1. Put the folder on the VPS

Copy the `kyro` folder to your server:

```bash
scp -r kyro root@YOUR_SERVER_IP:/opt/
ssh root@YOUR_SERVER_IP
cd /opt/kyro
```

## 2. Install Node.js 18 or newer

On Ubuntu or Debian:

```bash
apt update
apt install -y curl ca-certificates
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs
node -v
```

`node -v` must show `v18` or newer.

## 3. Install the Node dependencies

```bash
cd /opt/kyro
npm install
```

Install Chromium for Playwright:

```bash
npx playwright-core install chromium
```

If Chromium cannot start because system libraries are missing, install them:

```bash
npx playwright-core install-deps chromium
```

If you already have a Chromium or Chrome binary, you can use it instead of the Playwright browser.
Set `OTTA_CHROME` to its path when you start Kyro, for example:

```bash
OTTA_CHROME=/usr/bin/chromium node server.js
```

You can find the browser that Playwright installed with:

```bash
find /root/.cache/ms-playwright -name chrome -o -name headless_shell | head -1
```

## 4. Install and start Tor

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
cd /opt/kyro
bash setup-tor.sh
```

The script installs Tor and `curl` if needed, adds the settings to `/etc/tor/torrc`, restarts the Tor service and prints the current Tor exit IP.
The last line must contain `"IsTor":true`.

To rotate exits, Kyro talks to the Tor control port on `127.0.0.1:9051` and reads the cookie file at `/var/lib/tor/otta_control_auth_cookie`.
Keep the Node process able to read that cookie. Running Kyro as root works.
If you run Kyro as another user, add that user to the `debian-tor` group and restart Tor.

Test the proxy manually:

```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
```

## 5. Start the temporary mail API

Kyro creates a temporary email address for every new Ottaplay account.
Start your `malq` service, or another temporary mail API that matches the two endpoints above, on `127.0.0.1:4400`.

Check that it answers:

```bash
curl http://127.0.0.1:4400/api/v1/session
```

If it runs on a different port or host, set `OTTA_MAIL_HOST`, for example:

```bash
OTTA_MAIL_HOST=http://127.0.0.1:4500
```

## 6. Start Kyro

```bash
cd /opt/kyro
node server.js
```

If the browser is not in the Playwright cache, start it with `OTTA_CHROME=/path/to/chrome node server.js`.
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

## 7. Keep Kyro running

### Option A: systemd (recommended)

Create the service file:

```bash
tee /etc/systemd/system/kyro.service > /dev/null <<'EOF'
[Unit]
Description=Kyro cloud gaming launcher
After=network.target tor@default.service

[Service]
WorkingDirectory=/opt/kyro
ExecStart=/usr/bin/node /opt/kyro/server.js
Environment=OTTA_HOST=127.0.0.1
Environment=OTTA_PORT=3012
Environment=OTTA_MAIL_HOST=http://127.0.0.1:4400
Environment=OTTA_QUALITY=7
Restart=always
RestartSec=2
User=root

[Install]
WantedBy=multi-user.target
EOF
```

Start the service:

```bash
systemctl daemon-reload
systemctl enable --now kyro
systemctl status kyro
```

Logs:

```bash
journalctl -u kyro -f
```

Restart after changes:

```bash
systemctl restart kyro
```

If Kyro needs a specific Chromium binary, add `Environment=OTTA_CHROME=/path/to/chrome` to the `[Service]` section.
If the folder is not in `/opt/kyro`, change `WorkingDirectory` and `ExecStart`.

### Option B: PM2

```bash
npm install -g pm2
cd /opt/kyro
pm2 start server.js --name kyro
pm2 save
pm2 startup
```

Run the command that `pm2 startup` prints.
If Kyro needs a specific Chromium binary, start it with `OTTA_CHROME=/path/to/chrome pm2 start server.js --name kyro` instead.

Logs:

```bash
pm2 logs kyro
```

Restart after changes:

```bash
pm2 restart kyro --update-env
```

## 8. Optional: HTTPS with Caddy

Point a domain name to your VPS IP address and install Caddy:

```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
apt update
apt install -y caddy
```

Edit `/etc/caddy/Caddyfile` so it contains:

```caddyfile
launcher.example.com {
    handle /otta/v1/signal/* {
        reverse_proxy 127.0.0.1:3012 {
            flush_interval -1
            transport http {
                versions 1.1
            }
        }
    }
    handle /otta/* {
        reverse_proxy 127.0.0.1:3012 {
            flush_interval -1
        }
    }
    handle /kyro/* {
        reverse_proxy 127.0.0.1:3012 {
            flush_interval -1
        }
    }
    handle / {
        redir /kyro/launcher.html 302
    }
}
```

Replace `launcher.example.com` with your domain, then reload Caddy:

```bash
systemctl reload caddy
```

Open `https://launcher.example.com/kyro/launcher.html`.
Caddy gets a free HTTPS certificate for your domain automatically.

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

Kyro also accepts the same variables with a `KYRO_` prefix instead of `OTTA_` for port, host, mail host and Chrome path.

## Notes

- Stream quality defaults to Standard (`7`). Speed (`6`) uses less bandwidth. High, Very-High and Top are refused by Ottaplay for new accounts with the message `No privilege to use high quality graphics`.
- The stream uses WebRTC directly between the browser and the Ottaplay game server. Never route it through Tor.
- Tor is used for account signup only. Kyro rotates the Tor exit before each signup and skips exits or mail domains that Ottaplay rate-limits or rejects.
- The 20 minute timer starts when the stream opens. The game session closes when the timer ends, when you press Exit, or when the browser leaves the page.
- `games-cache.json` is created in this folder to cache the game list and game keys. The Node process needs write access to the folder.
- The server relays the browser WebSocket to the Ottaplay signaling server at `/otta/v1/signal/:id`. Your reverse proxy must forward WebSocket upgrades for `/otta/v1/signal/*`.
- The old `/launcher2.html` path redirects to `/kyro/launcher.html`.

## Troubleshooting

- `The Tor exit is not available right now`: check Tor: `systemctl status tor@default`, `cat /etc/tor/torrc`, and test `curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip`.
- `Tor control error` or `Tor control timed out`: check that `ControlPort 127.0.0.1:9051`, `CookieAuthentication 1` and the `CookieAuthFile` line are in `/etc/tor/torrc`, and that the Node process can read the cookie file.
- `Temporary mail service is not responding`: check that your mail API is running on `127.0.0.1:4400` and that `curl http://127.0.0.1:4400/api/v1/session` returns an address and token.
- `Could not find the Ottaplay game key for this game`: press refresh or reload the page, and make sure the server can reach `https://www.ottaplay.com`.
- Chromium does not start: run `npx playwright-core install chromium` or set `OTTA_CHROME` to a working Chromium binary.
- `EADDRINUSE`: change `OTTA_PORT`, or find the process on the port with `ss -ltnp | grep 3012`.
- The page shows old content: hard refresh the browser with `Ctrl+Shift+R`.
- The stream is blocky in fast games: keep the quality selector on Standard. New accounts cannot use the higher levels.
- High or Top is refused: that is an Ottaplay account limit. Pick Standard or Speed.

## Update Kyro

Copy the new files into `/opt/kyro`, then restart:

```bash
cd /opt/kyro
npm install
systemctl restart kyro
```

With PM2, use `pm2 restart kyro --update-env` instead.
