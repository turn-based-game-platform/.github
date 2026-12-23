<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/turn-based-game-platform/.github/raw/main/profile/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/turn-based-game-platform/.github/raw/main/profile/banner-light.png">
  <img alt="Turn-Based Game Platform — real-time turn-based board games on .NET microservices" src="https://github.com/turn-based-game-platform/.github/raw/main/profile/banner-dark.png">
</picture>

Online turn-based board games. One engineer built the whole platform behind them, from requirements to releases, the
way a full team would.

### Where it stands

| | Release | What it brings |
|---|---|---|
| Shipped | 0.4.6 | Kept safe: the latest .NET security fixes, lighter images, a quieter server |
| **Now** | **0.5.0** | **The web app begins: its welcome page in the browser** |
| Next | | Accounts in the web app, then chat, then the first games in the browser |

The backend works, is tested and runs on its server from signed releases, not open to players yet; the web app they will
use is being built. The code is open — every repository but the web app's, which is yet to open. Every release, shipped
and planned: [**the roadmap**](https://github.com/turn-based-game-platform/.github/blob/main/profile/ROADMAP.md).

### The games

- **Today:** tic-tac-toe, battleship and reversi. The server owns every rule, and each player sees the board through
  their own eyes, pushed to them in real time.
- **Next:** the web app — signing in, player-to-player chat, then tic-tac-toe and reversi played in the browser; later
  battleship and a catalog, group chats, lobbies, an admin panel and player progression.

### Try it

- **Run the whole platform** on your machine, from its released images — Docker alone, no SDK, no token:

  ```
  git clone https://github.com/turn-based-game-platform/tbgp-deploy.git
  cd tbgp-deploy
  docker compose up -d --wait
  ```

  What answers where, and the local owner's sign-in: [run it locally](https://github.com/turn-based-game-platform/tbgp-deploy#run-it-locally).
- **Develop on it:** [`tbgp-platform-host`](https://github.com/turn-based-game-platform/tbgp-platform-host) runs every
  service from its source on .NET Aspire, with the end-to-end tests beside it.
- **Build a service:** the .NET SDK its `global.json` names, Docker for the tests, and a GitHub token with
  `read:packages` — GitHub Packages asks for one even for public packages:
  [build a service from source](https://github.com/turn-based-game-platform/tbgp-deploy#build-a-service-from-source).

### The services

| Repository | What it does |
|---|---|
| [`tbgp-identity-service`](https://github.com/turn-based-game-platform/tbgp-identity-service) | Sign-in and accounts: the OpenID Connect server, player profiles, avatars and bans |
| [`tbgp-game-service`](https://github.com/turn-based-game-platform/tbgp-game-service) | Server-authoritative game sessions, one pluggable processor per game |
| [`tbgp-chat-service`](https://github.com/turn-based-game-platform/tbgp-chat-service) | Conversations and messages between players, and the invitations to a game |
| [`tbgp-notification-service`](https://github.com/turn-based-game-platform/tbgp-notification-service) | Real-time push over SignalR: every player gets their own view of each game |
| [`tbgp-user-bff`](https://github.com/turn-based-game-platform/tbgp-user-bff) | The player app's backend-for-frontend: the session, the tokens, one origin |
| [`tbgp-admin-bff`](https://github.com/turn-based-game-platform/tbgp-admin-bff) | The admin app's backend-for-frontend: admin-only routes and the systems overview |
| [`tbgp-contracts`](https://github.com/turn-based-game-platform/tbgp-contracts) | The integration events the services share, published as a NuGet package |
| [`tbgp-platform-host`](https://github.com/turn-based-game-platform/tbgp-platform-host) | The whole platform on one machine for development, and its end-to-end tests |
| [`tbgp-deploy`](https://github.com/turn-based-game-platform/tbgp-deploy) | The platform release: one Compose stack, pinned images and the bill of materials |

Every service stands on the platform's shared libraries — error contract, persistence, messaging, caching, storage,
security and a test kit, each proven once: [**platform-shared**](https://github.com/platform-shared).

### How it fits together

The apps reach the services through one edge proxy and two backends-for-frontend, which keep the session in Redis; the
services never call each other — each keeps its own database and talks to the others only through events.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/turn-based-game-platform/.github/raw/main/profile/diagram-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/turn-based-game-platform/.github/raw/main/profile/diagram-light.svg">
  <img alt="The browser apps reach an nginx edge proxy and two backends-for-frontend, which keep their sessions in Redis and call Identity, Chat and Game over HTTP and the Notification hub over SignalR; Identity, Chat and Game keep a cache in the same Redis and every service its own PostgreSQL database; the services talk only through RabbitMQ events, which Notification pushes to the players and which end an account's sessions in both backends-for-frontend when its access is taken away; Identity sends emails through an email provider; every process sends its logs, traces and metrics to Seq" src="https://github.com/turn-based-game-platform/.github/raw/main/profile/diagram-light.svg" width="960">
</picture>

Every process, store and link in detail:
[**the container diagram**](https://github.com/turn-based-game-platform/tbgp-deploy#how-it-fits-together).

### How it is built

- **Written before it is coded** — requirements, platform conventions, a specification and design notes come first;
  every decision and every defect found is recorded with its cause, a sweep for its kind and the test that holds it.
- **One standard in every repository** — .NET 10 and C# 14, Clean Architecture, domain-driven design and CQRS; shared
  libraries and one set of build checks: analyzers as errors, architecture tests, banned APIs, secret scanning, a
  vulnerability audit; one pipeline for every service, each action it calls pinned by its commit.
- **Server-authoritative, in real time** — RabbitMQ events through a transactional outbox, SignalR pushing each player
  their own view; the server is the only judge of a move. Sign-in by an OpenID Connect server of our own (OpenIddict,
  passkeys).
- **Tested for real** — databases and brokers in containers (Testcontainers), end-to-end scenarios through the edge, a
  scenario catalog held to the API both ways.
- **Delivery without hands** — images pinned by digest, a release checked end to end on every pull request, a signed
  tag the server deploys, checks and rolls back by itself; logs, traces and metrics in one place. .NET Aspire for local
  development.
- **Run like a team's** — every change through a pull request and its checks, protected branches and tags, code
  scanning, a release train with honest changelogs and a page per version, a definition of done the tooling enforces.
- **AI agents, governed** — written with AI coding agents under these rules, gates and reviews; the architecture and
  every decision stay with the author.
