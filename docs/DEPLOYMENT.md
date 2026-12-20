# Deployment Guide

## 1. Deployment target

The repository README identifies Vercel as the deployment platform and links to a live demo:

- Live demo: https://yc-directory-hub.vercel.app
- Source repository: https://github.com/dheerendra26/YC-Directory

This guide describes the standard deployment path for the inspected Next.js application. Verify the current Vercel project settings before changing an existing deployment.

## 2. Before deployment

- Confirm the project builds locally with `npm run build`.
- Confirm the production Sanity project ID and dataset.
- Create a production Sanity write token with only the permissions needed by the app.
- Configure production GitHub OAuth credentials and callback URL.
- Configure Sentry credentials if Sentry release integration is required.
- Ensure `.env.local` and all secret values are excluded from version control.
- Confirm the Editor Picks playlist exists if that section is part of the production content.

## 3. Deploy through Vercel

1. Sign in to Vercel.
2. Import `dheerendra26/YC-Directory` from GitHub.
3. Select the repository's Next.js framework preset if Vercel does not detect it automatically.
4. Use the repository root as the project root.
5. Use the standard npm build command, `npm run build`.
6. Configure the production environment variables listed in `ENVIRONMENT_VARIABLES.md`.
7. Deploy the project.
8. Review the build output and runtime logs.
9. Open the deployed application and verify the checks below.

The package's production start command is `next start`; on Vercel, the platform manages the Next.js runtime and deployment output.

## 4. GitHub OAuth production configuration

In the GitHub OAuth application settings:
- Set the homepage URL to the deployed production domain.
- Set the authorization callback URL to `https://<production-domain>/api/auth/callback/github`.
- Ensure `AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET` match the production OAuth application.

If preview deployments use a different domain, configure a suitable OAuth strategy for previews rather than assuming the production callback will work for every preview URL.

## 5. Sanity production configuration

- Set `NEXT_PUBLIC_SANITY_PROJECT_ID`.
- Set `NEXT_PUBLIC_SANITY_DATASET`.
- Set `NEXT_PUBLIC_SANITY_API_VERSION`.
- Set `SANITY_WRITE_TOKEN` as a server-side secret.
- Confirm the token can create startup and author documents and update view counts.
- Confirm the production dataset contains the required content and Editor Picks playlist.

Do not expose `SANITY_WRITE_TOKEN` through a `NEXT_PUBLIC_` variable.

## 6. Sentry configuration

The project wraps its Next.js configuration with `withSentryConfig` and includes server, client, and edge Sentry configuration files.

Configure the Sentry auth token for build-time source-map upload when required. Verify the organization and project values in `next.config.ts`; the current values are specified in source rather than read from the `SENTRY_ORG` and `SENTRY_PROJECT` variables shown in `.env.example`.

## 7. Post-deployment verification

| Area | Verification |
|---|---|
| Home page | `/` loads startup cards |
| Search | Search by a known title, category, or author |
| Startup detail | Open a known `/startup/[id]` route |
| Author profile | Open a known `/user/[id]` route |
| GitHub sign-in | Complete OAuth and confirm the session is established |
| Startup submission | Submit a valid pitch with an image URL |
| Sanity write | Confirm the startup document appears in the production dataset |
| View tracking | Open a startup page and confirm the view field is updated |
| Editor Picks | Confirm the `editor-picks-new` playlist is populated |
| Studio | Open `/studio` with an authorized Sanity account |
| Monitoring | Confirm Sentry receives a test event if monitoring is enabled |

## 8. Rollback

For a failed release:
1. Review Vercel build and function logs.
2. Identify whether the failure is caused by code, environment configuration, OAuth callback settings, or Sanity permissions.
3. Roll back to the last known-good Vercel deployment if production is affected.
4. Correct the issue in the source repository or environment configuration.
5. Redeploy and repeat the verification checklist.

## 9. Deployment caveats

- The README names Vercel, but this document does not assert that every current Vercel setting has been inspected.
- Sanity content and environment variables are external to the application deployment. Rolling back application code does not roll back Sanity documents.
- Keep production and development Sanity datasets and OAuth applications clearly separated.
