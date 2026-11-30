# Memory Coquí
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An online multiplayer version of the card game **Memory** (Concentration), played in the browser.
Every deck is made of the 17 coquí frogs of Puerto Rico. Players start a match by sharing a
**4-letter room code**.

- 2–4 players per room, with real-time play over WebSockets (Socket.IO)
- 17 pairs (34 cards) every game
- The server holds the deck, so card faces can't be peeked at from the browser
- Reloading the page puts you back in your seat, and disconnected players are skipped
- The host starts the game and can start a rematch from the results screen

## Quick start

Requires **Node.js 18 or newer**.

```bash
npm install
npm start
```

Open <http://localhost:3000>. To try it alone, open a second browser tab. Each tab counts as a
separate player.

| Command | What it does |
|---|---|
| `npm start` | Run the server on port 3000 (or `$PORT`) |
| `npm run dev` | Same, restarting automatically when server files change |
| `npm test` | Run the game-rule tests and a full two-player match over sockets |
| `npm run build:cards` | Rebuild the card images from `public/coqui-images` (see below) |

## How to play

1. Enter your name and click **Create room**. You get a code like `JFGZ` and become the host.
2. Friends enter the code and click **Join**, or open your invite link (`https://your-site/?room=JFGZ`).
   **Copy invite link** in the lobby copies it for you.
3. Once at least 2 players are in, the host clicks **Start game**.
4. On your turn, flip two cards.
   - **Match:** the pair stays face up in your color, you score a point, and you go again.
   - **No match:** the cards flip back and the next player goes.
5. When all 17 pairs are found, the most pairs wins. The host can click **Play again**.

## Playing with friends who aren't on your network

`localhost:3000` only works on your own computer, and your home IP works only on your Wi-Fi.
For friends somewhere else, choose one of these options:

### Option 1: A tunnel (quick, for a play session)

A tunnel gives your local server a public HTTPS address for as long as your computer and the
tunnel are running. WebSockets work through all of these.

**Cloudflare Tunnel** needs no account for a quick tunnel:

```bash
npm start
# in a second terminal:
cloudflared tunnel --url http://localhost:3000
```

It prints a `https://<random-words>.trycloudflare.com` address. Share that, or create a room and
use **Copy invite link**, which copies the public address.

### Option 2: Host it online (always available)

Deploy the repository to any host that runs a long-lived Node.js process with WebSockets, such
as [Render](https://render.com), [Railway](https://railway.app) or [Fly.io](https://fly.io).
The settings are the same everywhere:

| Setting | Value |
|---|---|
| Build command | `npm install` |
| Start command | `npm start` |
| Port | The host's `PORT` variable, which the server reads |
| Instances | **1** (see the note below) |

The built card images (`public/cards/`) and `src/cards.json` are committed, so the host doesn't
need to run `build:cards`.

Things to know:

- **Run exactly one instance.** Rooms live in the server's memory, so two instances wouldn't see
  each other's rooms.
- **Restarts end games in progress.** A redeploy, crash, or a free tier putting the app to sleep
  clears all rooms. Players see "That room has closed" and can create a new one. Some free tiers
  sleep after a period of no traffic, and the first visit afterwards takes a little while to wake
  the app.
- Serverless platforms (e.g. Vercel or Netlify functions) are **not** a good fit, because they
  don't keep a WebSocket server running.

## Configuration

| Environment variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | Port the server listens on |
| `MISMATCH_DELAY_MS` | `1200` | How long a non-matching pair stays face up before flipping back |

## Card images

The original art is in `public/coqui-images/`, one image per frog. The game uses smaller copies
built from it:

```bash
npm run build:cards
```

The script ([scripts/build-cards.js](scripts/build-cards.js)):

1. Crops each image to its rounded card, removing the ragged transparent border
2. Resizes it to a 400px-wide WebP in `public/cards/` (about 18 KB each)
3. Writes `src/cards.json`, the list of card ids and names the server deals from

Card names come from the filenames, for example `Coquí Caoba Frog Flashcard.png` becomes
"Coquí Caoba". If a filename doesn't match the name printed on the card, add it to
`NAME_OVERRIDES` in the script. A game needs at least 17 images.

## Project structure

```
server.js              Express + Socket.IO server: rooms, events, reconnects
src/game.js            Game rules: rooms, turns, matching, scoring (no networking)
src/cards.json         Card list (generated)
public/index.html      Home, lobby and game screens
public/client.js       Browser client: socket events and rendering
public/style.css       Theme and card-flip animation
public/cards/          Card images (generated)
public/coqui-images/   Original card art
scripts/build-cards.js Image build script
test/                  Unit tests and an end-to-end socket test
```

## How it works

- **Room codes** are 4 letters, leaving out lookalikes such as I and O. Codes are case-insensitive.
- **The server decides everything.** It shuffles the deck and checks every flip: it must be your
  turn, the card must be face down, and only two cards can be open. Clients only learn a card's
  face once it's flipped.
- **Identity** is a random player ID stored in the tab's `sessionStorage`. Reloading keeps your
  seat, and a new tab is a new player.
- **Disconnects:** a player who drops is skipped. If it was their turn, play passes on. If the
  host leaves, the next player becomes host. Rooms with nobody connected are removed after
  5 minutes.
