# PER. — Online Okey

**English** · [Türkçe](README.tr.md)

**Four players. One table.** Multiplayer Classic Okey and 101 Okey, played in the browser with nothing to install.

### [▶ Play now — okey.thread-dev.workers.dev](https://okey.thread-dev.workers.dev/)

![PER. home page](images/lobby.png)

## Highlights

- **Two games:** Classic Okey and 101 Okey. For 101, the host picks fixed or progressive openings, individual or team play, the number of hands, the house rules and in-hand penalties when creating the table.
- **Real-time multiplayer:** Invite friends with a link. Tables can be public, private or password-protected.
- **Smart bots:** Fill empty seats with bots of different levels and playing styles. Bots see only their own rack and what is public on the table.
- **Fair and secure:** Every rule is checked on the server. Each player receives only their own tiles, and out-of-turn or stale moves are rejected.
- **45-second turn clock:** When time runs out, the server plays the turn, so no table is left waiting.
- **Resilient connections:** A player who drops can rejoin where they left off. The table state is saved after every move.
- **A realistic rack:** Drag, flick and flip tiles. Works with touch screens and the keyboard.
- **Turkish and English** interface.

## Screenshots

| Classic Okey | 101 Okey |
|---|---|
| ![Classic Okey table](images/classic-table.png) | ![101 Okey table](images/okey101-table.png) |

| Waiting room | Phone |
|---|---|
| ![Waiting room with bots](images/waiting-room.png) | <img src="images/mobile-table.png" alt="Playing on a phone" width="300"> |

The screenshots show the Turkish interface. English can be selected in the game.

## Built with

| Layer | Technology |
|---|---|
| Interface | React 19, TypeScript, Vite, Tailwind CSS, Zustand |
| Server | Cloudflare Workers, Durable Objects (SQLite), WebSocket Hibernation |
| Validation | Type-safe message protocol with Zod |
| Testing | Vitest unit tests, four-browser Playwright scenarios |

## Source code

This project is **closed source**. The code is kept in a private repository and is not part of this page. For collaboration or access requests, contact me through my GitHub profile.

© 2026 PER. Okey. All rights reserved.
