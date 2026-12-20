# Local Development Setup

## 1. Prerequisites

Install the following before setting up the repository:

- Node.js compatible with the Next.js 15 toolchain (Node.js 20 LTS is a suitable baseline).
- npm. The repository declares `npm@10.5.2` in `package.json`.
- A GitHub OAuth application.
- A Sanity project and dataset.
- A Sentry project if error monitoring and release source-map upload are required.

## 2. Clone the repository

```bash
git clone https://github.com/dheerendra26/YC-Directory.git
cd YC-Directory
```

## 3. Install dependencies

```bash
npm install
```

Use the repository's package manager declaration where possible. Check the lockfile and use the corresponding lockfile-based install command if the repository includes a committed lockfile.

## 4. Configure environment variables

Create a local `.env.local` file in the project root and populate the variables listed in `.env.example`.

```bash
cp .env.example .env.local
```

Required for Sanity reads:
- `NEXT_PUBLIC_SANITY_PROJECT_ID`
- `NEXT_PUBLIC_SANITY_DATASET`

The Sanity API version has a code fallback of `2024-10-14`, but setting `NEXT_PUBLIC_SANITY_API_VERSION` explicitly is recommended for predictable configuration.

Required for writes:
- `SANITY_WRITE_TOKEN`

Required for GitHub authentication:
- `AUTH_SECRET`
- `AUTH_GITHUB_ID`
- `AUTH_GITHUB_SECRET`

Sentry configuration:
- `SENTRY_AUTH_TOKEN`
- `SENTRY_ORG`
- `SENTRY_PROJECT`

The current `next.config.ts` contains Sentry organization and project values in its plugin configuration. Confirm those values match the intended Sentry project before deployment.

See `ENVIRONMENT_VARIABLES.md` for details.

## 5. Configure GitHub OAuth

1. Create a GitHub OAuth application in GitHub developer settings.
2. Set the homepage URL to the local application URL, typically `http://localhost:3000`.
3. Set the authorization callback URL to the callback route used by NextAuth for the GitHub provider, typically `http://localhost:3000/api/auth/callback/github`.
4. Copy the client ID to `AUTH_GITHUB_ID`.
5. Copy the client secret to `AUTH_GITHUB_SECRET`.
6. Generate a strong application secret and set it as `AUTH_SECRET`.

Do not commit `.env.local` or expose OAuth credentials in client-side code.

## 6. Configure Sanity

1. Create or select the Sanity project.
2. Create or select a dataset.
3. Set the project ID and dataset name in `.env.local`.
4. Create a Sanity API token with the permissions required by the application to create and update documents.
5. Set the token as `SANITY_WRITE_TOKEN`.
6. Ensure the Sanity project has the schemas represented in `sanity/schemaTypes`.

The Studio is configured at `/studio`. The application fetches the Editor Picks playlist using the slug `editor-picks-new`; create and populate that playlist in Sanity if the Editor Picks section is expected to display content.

## 7. Generate Sanity types

The package scripts define:

```bash
npm run typegen
```

This runs Sanity schema extraction and TypeGen generation. The `predev` lifecycle script runs `typegen` before `npm run dev`.

## 8. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

Because `predev` is configured, the development command first runs the Sanity type-generation script.

## 9. Production build locally

```bash
npm run build
npm run start
```

The production server uses Next.js `next start`, normally on port 3000 unless configured otherwise by the hosting environment.

## 10. Available package scripts

| Script | Command | Purpose |
|---|---|---|
| `dev` | `next dev` | Development server; `predev` runs typegen first |
| `build` | `next build` | Production build |
| `start` | `next start` | Starts the production server |
| `lint` | `next lint` | Runs the configured Next.js lint command |
| `typegen` | Sanity schema extract + typegen | Regenerates Sanity schema/query types |

## 11. Common setup problems

| Symptom | Checks |
|---|---|
| Missing Sanity project/dataset error | Verify `NEXT_PUBLIC_SANITY_PROJECT_ID` and `NEXT_PUBLIC_SANITY_DATASET` |
| `Write token not found` | Set `SANITY_WRITE_TOKEN` and restart the dev server |
| GitHub OAuth callback error | Verify GitHub callback URL and both OAuth credentials |
| Editor Picks section is empty | Verify a playlist with slug `editor-picks-new` exists and references startup documents |
| Type generation fails | Verify Sanity environment variables and project access |
| Image does not load | Verify the URL is HTTPS and the remote image configuration allows its host |
