# Environment Variables

## 1. Source

The repository provides `.env.example` with the following variables:

```dotenv
NEXT_PUBLIC_SANITY_PROJECT_ID=
NEXT_PUBLIC_SANITY_DATASET=
NEXT_PUBLIC_SANITY_API_VERSION=
SANITY_WRITE_TOKEN=
SENTRY_AUTH_TOKEN=
SENTRY_ORG=
SENTRY_PROJECT=
AUTH_SECRET=
AUTH_GITHUB_ID=
AUTH_GITHUB_SECRET=
```

Create `.env.local` for local development. Do not commit real credentials.

## 2. Variable reference

| Variable | Required for | Exposure | Description |
|---|---|---|---|
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | Sanity client | Public | Sanity project identifier |
| `NEXT_PUBLIC_SANITY_DATASET` | Sanity client | Public | Dataset name used by the application |
| `NEXT_PUBLIC_SANITY_API_VERSION` | Sanity client | Public | Sanity API version; code fallback is `2024-10-14` |
| `SANITY_WRITE_TOKEN` | Sanity writes | Server-only | Token used by the write client to create and update documents |
| `SENTRY_AUTH_TOKEN` | Sentry build integration | Secret | Auth token used by Sentry's Next.js build plugin |
| `SENTRY_ORG` | Sentry configuration | Configuration | Organization variable listed in the example file; the inspected `next.config.ts` currently hardcodes the organization |
| `SENTRY_PROJECT` | Sentry configuration | Configuration | Project variable listed in the example file; the inspected `next.config.ts` currently hardcodes the project |
| `AUTH_SECRET` | NextAuth | Secret | Secret used by NextAuth |
| `AUTH_GITHUB_ID` | GitHub OAuth | Secret/configuration | GitHub OAuth application client ID |
| `AUTH_GITHUB_SECRET` | GitHub OAuth | Secret | GitHub OAuth application client secret |

## 3. Which variables are consumed by code

### Sanity

- `sanity/env.ts` reads the project ID and dataset and throws if either is missing.
- `sanity/env.ts` reads the API version and falls back to `2024-10-14`.
- `sanity/env.ts` reads `SANITY_WRITE_TOKEN`.
- `sanity/lib/client.ts` configures the Sanity client with project ID, dataset, API version, and token.
- `sanity/lib/write-client.ts` is server-only and throws `Write token not found.` if no token is configured.

### Authentication

- `auth.ts` passes `AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET` to the GitHub provider.
- `AUTH_SECRET` is listed in `.env.example` for NextAuth configuration.

### Sentry

- `next.config.ts` reads `SENTRY_AUTH_TOKEN`.
- The same file currently specifies the Sentry organization as `yc-directory-6b` and project as `yc-directory` directly in source.
- `SENTRY_ORG` and `SENTRY_PROJECT` are present in `.env.example`, but are not read in the inspected `next.config.ts`.

## 4. Example local configuration

```dotenv
NEXT_PUBLIC_SANITY_PROJECT_ID=your_sanity_project_id
NEXT_PUBLIC_SANITY_DATASET=production
NEXT_PUBLIC_SANITY_API_VERSION=2024-10-14

SANITY_WRITE_TOKEN=your_server_side_sanity_token

AUTH_SECRET=replace_with_a_strong_random_secret
AUTH_GITHUB_ID=your_github_oauth_client_id
AUTH_GITHUB_SECRET=your_github_oauth_client_secret

SENTRY_AUTH_TOKEN=
SENTRY_ORG=
SENTRY_PROJECT=
```

Use actual values from your own Sanity, GitHub, and Sentry projects. The example above is a template, not a working credential set.

## 5. Security handling

- Never commit `.env.local`, OAuth secrets, Sentry auth tokens, or Sanity write tokens.
- Do not prefix server-side secrets with `NEXT_PUBLIC_`.
- `SANITY_WRITE_TOKEN` must remain server-side because it grants content-write capability.
- Use separate credentials and datasets for local, preview, and production environments.
- Rotate any credential that has been accidentally committed or exposed.
- Restrict the Sanity token to the minimum permissions needed by the application.

## 6. Troubleshooting

| Error / symptom | Likely cause | Action |
|---|---|---|
| Missing `NEXT_PUBLIC_SANITY_PROJECT_ID` | Project ID not configured | Add the project ID and restart |
| Missing `NEXT_PUBLIC_SANITY_DATASET` | Dataset not configured | Add the dataset name and restart |
| `Write token not found.` | Missing Sanity write token | Set `SANITY_WRITE_TOKEN` |
| GitHub OAuth fails | Invalid or mismatched OAuth credentials or callback URL | Verify GitHub app settings and environment values |
| Sentry source-map upload fails | Invalid or missing Sentry auth token | Verify `SENTRY_AUTH_TOKEN` and project configuration |

Restart the development server after changing `.env.local`.
