# Kyro Cloud

Kyro is a cloud gaming API built with Node.js that uses Ottaplay to let users play games directly in their browser.

It includes a simple game launcher, a backend for managing game sessions, and WebRTC for connecting players to remote game servers.

## Features

- Browse and search available games.
- Launch cloud gaming sessions.
- Stream games directly in the browser using WebRTC.
- Keyboard, mouse, and controller support.
- Adjustable streaming quality where supported.
- Automatic session cleanup.
- Game catalog caching.
- Lightweight Node.js backend.
- API endpoints for custom launchers.

## How It Works

Kyro has two main parts: the launcher and the backend.

**The launcher**

This is the frontend that users interact with. It displays the game catalog, lets users choose a game, and handles the connection to the game stream.

**The backend**

The backend runs on your VPS. It communicates with Ottaplay, retrieves game information, manages sessions, and handles WebRTC signaling.

### What happens when someone launches a game?

1. The user opens the Kyro launcher.
2. Kyro loads the available games from the backend.
3. The user selects a game.
4. The backend prepares a game session.
5. Kyro connects to the remote game server.
6. WebRTC establishes the connection between the browser and the game server.
7. The user can start playing directly in their browser.
8. When the session ends, Kyro cleans everything up.

### Does the VPS handle game streaming?

No. The actual game stream is sent directly from the remote game server to the user's browser through WebRTC.

The VPS mainly handles API requests, game information, session management, and signaling. This means it doesn't need to transfer the entire video stream, which helps keep bandwidth usage lower.

## Project Structure

```text
Kyro-Cloud/
└── kyro/
    ├── launcher.html
    ├── launcher.css
    ├── launcher.js
    ├── server.js
    ├── package.json
    ├── torrc
    ├── setup-tor.sh
    └── README.md
```

| File | Description |
|---|---|
| `launcher.html` | Main launcher page |
| `launcher.css` | Launcher styling |
| `launcher.js` | Frontend logic and WebRTC connection |
| `server.js` | API server and session management |
| `package.json` | Node.js dependencies |
| `torrc` | Tor configuration |
| `setup-tor.sh` | Tor setup script |

## Installation

This guide covers installing Kyro on a Linux VPS running Ubuntu 22.04 or newer, or Debian 12 or newer.

### Requirements

- A Linux VPS
- Node.js 18 or newer
- npm
- Git
- An internet connection

You don't need a GPU because the games run on remote cloud gaming servers, not on your VPS.

### 1. Connect to your VPS

Connect to your server using SSH:

```bash
ssh root@YOUR_SERVER_IP
```

### 2. Install Node.js

Update your packages and install Node.js:

```bash
apt update
apt install -y curl ca-certificates git
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs
```

Check that everything installed correctly:

```bash
node -v
npm -v
```

### 3. Download Kyro

Clone the repository:

```bash
cd /opt
git clone https://github.com/algebra2day/Kyro-Cloud.git
```

Enter the Kyro directory:

```bash
cd /opt/Kyro-Cloud/kyro
```

### 4. Install dependencies

Run:

```bash
npm install
```

This installs the packages Kyro needs to run.

### 5. Start the server

Run:

```bash
npm start
```

By default, Kyro runs on:

```text
http://127.0.0.1:3012
```

### 6. Check that it's running

Open another SSH session and run:

```bash
curl http://127.0.0.1:3012/otta/v1/health
```

You should receive a response similar to:

```json
{
  "ok": true,
  "sessions": 0,
  "creating": 0,
  "uptime": 10
}
```

If you get a response, the backend is running.

Keep in mind that this only checks whether the server is online. Working game launches also require a valid, provider-approved authentication and session setup.

## Keeping Kyro Running

You probably don't want Kyro to stop whenever you close your SSH session. PM2 makes it easy to keep the server running in the background.

Install PM2:

```bash
npm install -g pm2
```

Start Kyro:

```bash
cd /opt/Kyro-Cloud/kyro
pm2 start server.js --name kyro
```

Save the process:

```bash
pm2 save
pm2 startup
```

Run the additional command PM2 gives you to enable startup on reboot.

Useful commands:

| Command | Description |
|---|---|
| `pm2 status` | Check if Kyro is running |
| `pm2 logs kyro` | View server logs |
| `pm2 restart kyro` | Restart the server |
| `pm2 stop kyro` | Stop the server |

## Connecting a Domain

You can use a domain with Kyro by putting it behind a reverse proxy such as Caddy or Nginx.

You'll need to:

1. Point your domain to your VPS IP.
2. Configure the reverse proxy to forward requests to `127.0.0.1:3012`.
3. Enable HTTPS.
4. Enable WebSocket support for `/otta/v1/signal/*`.
5. Forward `/otta/*` and `/kyro/*` to the backend.

The launcher and API should use the same public domain.

## Configuration

Kyro supports the following environment variables:

| Variable | Default | Description |
|---|---|---|
| `OTTA_HOST` | `127.0.0.1` | Server listening address |
| `OTTA_PORT` | `3012` | Server port |
| `OTTA_CHROME` | Playwright default | Chromium executable path |
| `OTTA_QUALITY` | `7` | Default streaming quality |

For example, to use port 4000:

```bash
OTTA_PORT=4000 npm start
```

## API Endpoints

All API routes use the `/otta/v1` prefix.

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Check server status |
| `/games` | GET | Get the available games |
| `/createSession` | POST | Prepare a game session |
| `/startGame` | POST | Start a prepared session |
| `/pingSession` | POST | Check an active session |
| `/setQuality` | POST | Change stream quality |
| `/quitSession` | POST | End a session |
| `/signal/:id` | WebSocket | Handle WebRTC signaling |

These endpoints are intended for the Kyro launcher. Add access controls and rate limiting before exposing an instance publicly.

## Current Limits

The current version has the following limits:

- 6 concurrent game sessions.
- 2 simultaneous session-creation jobs.
- 20 minutes per game session.
- Game catalog cache lasting 6 hours.

These are limits set by Kyro itself. Actual availability also depends on Ottaplay.

## Important Notes

- Kyro is built specifically around Ottaplay's services.
- Changes to Ottaplay's API may affect compatibility.
- Streaming quality depends on the provider and the player's internet connection.
- WebRTC sends the actual game stream directly to the browser.
- Game launches require a valid, provider-approved authentication and session setup.

## Disclaimer

Kyro is an independent project and is not affiliated with or officially supported by Ottaplay.

You are responsible for how you deploy and use this software.
