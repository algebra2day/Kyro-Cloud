# Kyro Cloud

Kyro Cloud is a cloud gaming launcher made with Node.js. It lets you browse games and launch cloud gaming sessions straight from your browser.

I made this project to make cloud gaming easier to use without needing to install a bunch of stuff on your computer.

## Features

- Browse and search games
- Launch cloud gaming sessions
- Stream games through WebRTC
- Control games from your browser
- Change streaming quality
- Automatically clean up old sessions
- Game list caching so it loads faster
- REST API for managing sessions
- Works on a Linux VPS

## How it works

Kyro Cloud uses a Node.js server to handle the API and manage game sessions. The launcher is just HTML, CSS and JavaScript.

The server handles things like starting games, managing sessions and WebRTC signaling. The actual game stream can go directly between the game server and your browser, which helps reduce bandwidth usage on the VPS.

## Project structure

```text
Kyro-Cloud/
├── README.md
└── kyro-cloud/
    ├── launcher.html
    ├── launcher.css
    ├── launcher.js
    ├── server.js
    ├── package.json
    ├── install.sh
    ├── setup-tor.sh
    ├── setup-mail.sh
    ├── torrc
    ├── malq.patch
    └── Caddyfile
```

## Requirements

- Ubuntu 22.04+ or Debian 12+
- Node.js 18 or newer
- A Linux VPS
- Internet connection
- A domain (optional)

You don't need a GPU since the games run remotely.

## Installation

First connect to your VPS:

```bash
ssh root@YOUR_SERVER_IP
```

Install Git and clone the repo:

```bash
apt update
apt install -y git curl ca-certificates

git clone https://github.com/algebra2day/Kyro-Cloud.git /opt/Kyro-Cloud

cd /opt/Kyro-Cloud/kyro-cloud
```

Install Node.js:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs
```

Install the dependencies:

```bash
npm install
npx playwright-core install chromium
npx playwright-core install-deps chromium
```

Start the server:

```bash
npm start
```

The server runs on:

```text
http://127.0.0.1:3012
```

The launcher is available at:

```text
/kyro/launcher.html
```

## Keeping it running

If you want the server to stay running after closing SSH, you can use PM2:

```bash
npm install -g pm2
pm2 start server.js --name kyro-cloud
pm2 save
pm2 startup
```

## Using a domain

The repo includes a Caddyfile example for setting up a domain with HTTPS.

You can use Caddy to reverse proxy requests to the Kyro Cloud server running on port `3012`.

## API Endpoints

| Endpoint | Description |
|---|---|
| `/otta/v1/health` | Check if the server is running |
| `/otta/v1/games` | Get the game list |
| `/otta/v1/createSession` | Create a session |
| `/otta/v1/startGame` | Start a game |
| `/otta/v1/pingSession` | Keep a session alive |
| `/otta/v1/setQuality` | Change stream quality |
| `/otta/v1/quitSession` | End a session |
| `/signal/:id` | WebRTC signaling |

## Configuration

Some settings can be changed using environment variables:

| Variable | What it does |
|---|---|
| `OTTA_HOST` | Server host |
| `OTTA_PORT` | Server port |
| `OTTA_MAIL_HOST` | Mail service address |
| `OTTA_CHROME` | Chromium executable path |
| `OTTA_QUALITY` | Default stream quality |



