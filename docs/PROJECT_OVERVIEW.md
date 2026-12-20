# YC Directory — Project Overview

## 1. Purpose

YC Directory is a startup discovery and pitching application. It allows visitors to browse startup submissions, search the directory, open individual startup pages, and view author profiles. Authenticated users can submit a startup pitch using GitHub OAuth. Sanity is used as the content platform and data store.

The repository README describes the product as a platform for founders, makers, and startup enthusiasts to publish and discover startup stories.

## 2. Implemented capabilities

- **Startup directory:** The home page loads startup documents and renders them as cards.
- **Search:** The home page reads a `query` search parameter and passes it to a GROQ query that searches title, category, and author name.
- **Startup detail:** A startup page displays its title, description, category, image, author information, Markdown pitch, view count, and Editor Picks.
- **GitHub authentication:** NextAuth uses the GitHub provider. A Sanity `author` document is created on first successful sign-in when no author with that GitHub ID exists.
- **Startup submission:** Signed-in users can open `/startup/create` and submit a pitch. The form validates its fields before calling a server action that writes a `startup` document to Sanity.
- **Author profile:** `/user/[id]` displays author information and startup submissions associated with that author.
- **Editor Picks:** The startup detail page loads the playlist whose slug is `editor-picks-new` and displays its referenced startups when present.
- **View tracking:** The detail page renders a view component that schedules a Sanity update to increment the startup's view count.
- **Sanity Studio:** The Studio is configured at `/studio` with the author, startup, and playlist schemas.
- **Monitoring:** Sentry is integrated through the Next.js configuration and server, client, and edge configuration files.

## 3. Technology stack

| Area | Technology |
|---|---|
| Framework | Next.js 15.0.7 (App Router) |
| UI | React 18.3.1 |
| Language | TypeScript |
| Styling | Tailwind CSS 3, Tailwind Typography, styled-components |
| Authentication | NextAuth 5 beta, GitHub OAuth |
| Content platform | Sanity v3 |
| Query language | GROQ |
| Form validation | Zod |
| Markdown editor | `@uiw/react-md-editor` |
| Markdown rendering | `markdown-it` |
| Error monitoring | Sentry for Next.js |
| Deployment described by README | Vercel |

## 4. Main user journeys

### Browse and search
1. A visitor opens the home page.
2. The server reads the optional `query` parameter.
3. `sanityFetch` runs `STARTUPS_QUERY`.
4. Startup cards are rendered, or an empty-state message is shown.

### Sign in
1. The user starts GitHub sign-in through NextAuth.
2. GitHub returns the OAuth profile.
3. The sign-in callback looks up an author document using the GitHub profile ID.
4. If no author exists, the callback creates one in Sanity.
5. The JWT callback stores the Sanity author document ID in the token.
6. The session callback exposes that ID as `session.id`.

### Submit a startup
1. An unauthenticated visitor requesting `/startup/create` is redirected to `/`.
2. A signed-in user fills out the startup form.
3. Client-side Zod validation checks title, description, category, image URL, and pitch.
4. The `createPitch` server action checks the session and creates a Sanity `startup` document.
5. On success, the browser navigates to `/startup/[new-document-id]`.

## 5. Important implementation boundaries

- Sanity is the primary content store. The inspected implementation does not use a relational database or MongoDB.
- Startup creation is implemented through a Next.js Server Action, not a conventional application REST endpoint.
- The only inspected API route is the NextAuth catch-all route at `/api/auth/[...nextauth]`.
- The repository README mentions editing, publishing, and voting. Those workflows were not found in the inspected application implementation and should not be treated as verified capabilities.
- The Sanity schema includes a `playlist` document type. The inspected application uses it for Editor Picks.

## 6. Repository areas

| Path | Responsibility |
|---|---|
| `app/(root)` | Public directory, startup detail, create, and author profile routes |
| `app/api/auth/[...nextauth]` | NextAuth route handlers |
| `components` | UI components, startup form, cards, view counter, and shared layout |
| `lib/actions.ts` | Startup creation server action |
| `lib/validation.ts` | Zod form validation |
| `auth.ts` | GitHub OAuth and session callbacks |
| `sanity/schemaTypes` | Sanity document schemas |
| `sanity/lib` | Sanity client, write client, GROQ queries, and live fetching |
| `sanity.config.ts` | Sanity Studio configuration |
| `next.config.ts` | Next.js and Sentry configuration |

## 7. Source of truth

This document reflects the repository files inspected for this documentation pass. When implementation and README descriptions differ, the implementation should be treated as the source of truth. Re-check the repository before relying on this document after significant code changes.
