# Self-hosting Clip Panda

Clip Panda is designed to run as two processes: the Next.js web app and a
long-running worker. Both connect to the same Postgres database and S3-compatible
object storage.

## Cost model

Clip Panda itself is free and MIT licensed. A $0 local setup is possible if you
run Postgres, object storage, and the AI model on your own machine, but the v1
repository currently ships with a Google Gemini adapter. Using Gemini or hosted
infrastructure can create provider charges. Those charges are outside Clip
Panda and are controlled by your provider accounts.

## Prerequisites

- Node.js 20 or newer
- pnpm 9 or newer
- PostgreSQL 14 or newer
- An S3-compatible bucket and access key
- `yt-dlp` on the worker PATH for YouTube URLs
- A Google OAuth application for sign-in
- A Gemini API key for the current AI adapter

For a local-only deployment, use a local Postgres instance and an S3-compatible
service such as MinIO. Local model support is planned; until then, the Gemini
adapter is required for transcription and moment selection.

## Install

```bash
pnpm install
Copy-Item apps/web/.env.local.example apps/web/.env.local
```

Create a Google OAuth web application with this redirect URI:

```text
http://localhost:3000/api/auth/callback/google
```

Copy the client ID and secret into `apps/web/.env.local`.

## Configure the environment

The web app and worker use the same variables. Start from
`apps/web/.env.local.example` and fill in:

| Variable | Purpose |
| --- | --- |
| `AUTH_SECRET` | Auth.js session encryption secret |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth sign-in |
| `DATABASE_URL` | Postgres connection string |
| `GEMINI_API_KEY` | v1 transcription and highlight provider |
| `S3_ENDPOINT` | S3-compatible endpoint; omit for AWS S3 |
| `S3_REGION` | Bucket region, or `auto` for compatible providers |
| `S3_BUCKET` | Media and slide bucket name |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | Storage credentials |

Use a generated secret for `AUTH_SECRET`:

```bash
npx auth secret
```

## Database

Run the Drizzle migration against the database in `DATABASE_URL`:

```bash
pnpm --filter @clip-panda/db drizzle-kit migrate
```

If your shell does not expose the package command, run the migration from the
package directory:

```bash
Set-Location packages/db
$env:DATABASE_URL = "postgresql://..."
pnpm drizzle-kit migrate
```

## Run the app

Terminal 1:

```bash
pnpm dev:web
```

Terminal 2:

```bash
pnpm dev:worker
```

Visit `http://localhost:3000`, sign in, import an episode, choose Highlights or
Storyboard, and wait for the worker to render the gallery.

## Production shape

Deploy the web app and worker independently. The web app handles authentication,
imports, gallery reads, and export requests. The worker polls Postgres for
pending episodes, carousels, and slides. Give both processes access to the same
database and bucket, but keep their credentials scoped to the minimum required.

The worker needs enough CPU, memory, and temporary disk for video downloads and
frame extraction. Do not run the worker in a short-lived serverless function.

## Media and legal notes

Only import media you have permission to process. YouTube downloads may be
restricted by YouTube's terms or the rights holder's instructions. The project
does not grant rights to third-party content.

## Known limitations

- Google OAuth is the only bundled sign-in provider.
- Gemini is the only bundled AI provider.
- Local inference and a no-cloud mode are not implemented yet.
- Uploads, transcripts, and renders are retained in your configured services;
  define your own retention and deletion policy.
