# Clip Panda

Clip Panda turns a podcast episode into a shareable carousel of captioned stills.
Import video or audio, find the moments worth repeating, choose a caption style,
review the gallery, and export the set as a ZIP.

The project is free and open source under the [MIT License](LICENSE). There are
no subscriptions, paid tiers, usage quotas, or hosted-service lock-ins in the
codebase.

> Important: the software is free to use and self-host. A full deployment may
> still incur costs from the AI, database, object-storage, or hosting providers
> you choose. Clip Panda does not charge for those third-party services.

## What is included

- Next.js web app for import, mode selection, gallery review, and ZIP export
- Worker for media fetching, transcription, frame sampling, and slide rendering
- Highlights and storyboard workflows
- Four caption presets plus custom caption styles
- Postgres schema and S3-compatible object storage adapter
- Unit and integration tests across the shared packages

## Quick start

Requirements: Node.js 20+, pnpm 9+, PostgreSQL, an S3-compatible bucket, and
`yt-dlp` on the worker PATH for YouTube imports. `ffmpeg` is provided through
`ffmpeg-static` for frame extraction.

```bash
pnpm install
Copy-Item apps/web/.env.local.example apps/web/.env.local
pnpm typecheck
pnpm test
pnpm dev:web
```

Run the worker in a second terminal:

```bash
pnpm dev:worker
```

Open `http://localhost:3000`.

For the complete environment checklist, database setup, storage setup, and
deployment notes, read [docs/SELF_HOSTING.md](docs/SELF_HOSTING.md).

## Project layout

```text
apps/web       Next.js UI and API routes
apps/worker    Long-running media processing worker
packages/db    Drizzle schema and Postgres client
packages/gemini AI provider adapter used by v1
packages/render SVG/sharp slide renderer
packages/shared Shared schemas and types
packages/storage S3-compatible object storage adapter
docs           Product, self-hosting, and marketing documentation
```

## Privacy and ownership

Self-hosting keeps your database, uploaded media, transcripts, and rendered
slides in infrastructure you control. The default v1 AI adapter sends media or
transcript data to Google Gemini when you configure `GEMINI_API_KEY`; review
Google's terms and your own data-retention requirements before using sensitive
content.

The current authentication adapter uses Google OAuth. Provider abstraction and
local model support are tracked in the roadmap.

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md), then read the relevant package
README or design notes under `docs/`. Small fixes, documentation improvements,
tests, and provider adapters are welcome.

## License

Clip Panda is MIT licensed. See [LICENSE](LICENSE).
