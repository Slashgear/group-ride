# Contributing

Thanks for your interest in contributing to Group Ride!

## Prerequisites

- [Bun](https://bun.sh) >= 1.5
- [Git](https://git-scm.com)
- A code editor with TypeScript support (VS Code, WebStorm, etc.)

## Local setup

```bash
git clone https://github.com/Slashgear/group-ride.git
cd group-ride
bun install
cp .env.example .env   # fill in your values — see https://group-ride.slashgear.dev/docs/configuration/
```

You don't need a real Discord bot to run the tests or work on business logic. A bot token is only required to run the bot itself.

## Running the bot locally

The fastest way to iterate with a real bot token is `bun dev` — it watches `src/` and restarts on every change:

```bash
bun dev
```

Alternatively, use Docker with hot-reload so the environment matches production more closely:

```bash
docker compose -f docker-compose.dev.yml up
```

This builds from the local `Dockerfile` (stage `base`), mounts `src/` as a read-only volume, starts the bot with `bun --watch`, and stores the database in `/tmp` so it resets on each container restart — no cleanup needed.

## Project structure

```
src/
├── domain/
│   ├── ride.ts                  # core types (Ride, CreateRideInput…)
│   └── ports/                   # interfaces the domain depends on
│       ├── messaging.port.ts    # MessagingPort
│       └── ride.repository.ts   # RideRepository
├── services/                    # business logic — no Discord, no SQLite
│   ├── ride.service.ts
│   ├── scheduler.service.ts
│   └── importer/                # Komoot / Strava / Garmin importers
├── adapters/
│   ├── messaging/
│   │   ├── shared/              # date/stats parsing shared by discord and telegram
│   │   ├── discord/             # discord.js bot, commands, handlers
│   │   │   ├── messaging.ts     # DiscordMessaging implements MessagingPort
│   │   │   ├── commands/        # /newride, /rides, /help
│   │   │   └── handlers/        # join, leave, edit, member events
│   │   └── telegram/            # grammY bot, commands, conversations, handlers
│   │       ├── messaging.ts     # TelegramMessaging implements MessagingPort
│   │       ├── conversations/   # multi-step /newride and /edit flows
│   │       └── handlers/        # join, cancel, member events
│   └── database/
│       ├── sqlite/              # SQLite implementation of RideRepository
│       └── postgres/            # PostgreSQL implementation of RideRepository (set DATABASE_URL)
└── index.ts                     # dependency wiring + bot startup

tests/
└── services/                    # unit tests (no bot, no DB)
```

**Key rule:** `services/` must never import from `adapters/`. Business logic depends only on the port interfaces defined in `domain/ports/`.

See [Architecture](https://group-ride.slashgear.dev/docs/architecture/) for diagrams and a full file map.

## Running tests

```bash
bun test
```

The test suite includes:

- **Unit tests** — mock-based, no bot token or database needed
- **Integration tests** — `RideService` wired to a real SQLite `:memory:` DB, migrations applied automatically

All tests run without any external dependency.

## Code style

This project uses Bun's built-in tools: `bun fmt` for formatting (configured in `bunfig.toml`) and [`bun lint`](https://bun.com/docs/lint) for linting (configured in `.oxlintrc.json`).

```bash
bun run fmt          # format all files
bun run fmt:check    # check without modifying (used in CI)
bun run lint:check   # lint src/
bun run lint:fix     # lint + auto-fix
```

Please run `bun run fmt` and `bun run lint:check` before opening a pull request. CI will enforce both.

## Adding a new importer

Importers live in `src/services/importer/`. To add support for a new platform:

1. Create `src/services/importer/yourplatform.ts` and implement:
   ```ts
   export async function importFromYourPlatform(url: string): Promise<Partial<CreateRideInput>>
   ```
2. Register the hostname in `src/services/importer/index.ts`
3. Throw `ExtractionFailedError` if the page is private or data cannot be parsed
4. Add tests in `tests/services/importer/`

## Pull request process

1. Branch off `main` — use a descriptive name (`feat/strava-importer`, `fix/scheduler-close`)
2. Keep PRs focused — one concern per PR
3. Make sure `bun test`, `bun run fmt:check` and `bun run lint:check` all pass
4. Write a clear PR description explaining _why_, not just _what_

## Open questions

Before working on a larger feature, check the [open questions](README.md#open-questions) section in the README — some design decisions are still pending.
