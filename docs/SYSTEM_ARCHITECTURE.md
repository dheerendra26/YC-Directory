# System Architecture

## 1. Architectural style

YC Directory is a Next.js App Router application using server-rendered pages and React components. Sanity provides content persistence and querying. NextAuth handles GitHub OAuth. The application does not expose a separate Express, NestJS, or other standalone backend in the inspected source.

## 2. High-level component view

```text
Browser
  |
  | HTTPS / Next.js navigation and form submission
  v
Next.js application (App Router)
  |
  +-- Public pages
  |     +-- Startup directory and search
  |     +-- Startup detail
  |     +-- Author profile
  |     +-- Startup submission page
  |
  +-- Authentication
  |     +-- NextAuth GitHub provider
  |     +-- JWT and session callbacks
  |
  +-- Server-side application logic
  |     +-- createPitch Server Action
  |     +-- Zod validation (form validation also runs in client)
  |     +-- View-count update
  |
  +-- Sanity integration
  |     +-- Read client / GROQ queries
  |     +-- Write client / mutations
  |     +-- Sanity Live
  |     +-- Sanity Studio at /studio
  |
  +-- Sentry integration
        +-- Client, server, and edge instrumentation
```

External systems:
- **GitHub OAuth:** authenticates users and supplies profile information.
- **Sanity:** stores author, startup, and playlist documents.
- **Sentry:** receives application error and performance telemetry when configured.
- **Vercel:** deployment platform named in the repository README.

## 3. Request and data flows

### 3.1 Directory page

Route: `/`

1. `app/(root)/page.tsx` awaits `searchParams`.
2. It reads the optional `query` value.
3. It passes `{ search: query || null }` to `sanityFetch`.
4. `STARTUPS_QUERY` selects startup documents and projects the author reference into a compact author object.
5. `StartupCard` renders the returned documents.

The GROQ query orders results by `_createdAt` descending.

### 3.2 Startup detail page

Route: `/startup/[id]`

1. The route resolves the `id` parameter.
2. It fetches the startup with `STARTUP_BY_ID_QUERY`.
3. It fetches the `editor-picks-new` playlist with `PLAYLIST_BY_SLUG_QUERY`.
4. If the startup does not exist, the route calls `notFound()`.
5. It renders the startup fields and converts the Markdown pitch to HTML with `markdown-it`.
6. It renders Editor Picks when the playlist contains referenced startups.
7. It renders `View` inside a Suspense boundary.

### 3.3 GitHub authentication

Route: `/api/auth/[...nextauth]`

`auth.ts` configures NextAuth with the GitHub provider.

- The sign-in callback looks up the author using the numeric GitHub profile ID.
- If the author does not exist, it creates a Sanity `author` document.
- The JWT callback looks up that author and stores the Sanity document `_id` as `token.id`.
- The session callback copies `token.id` to `session.id`.

The create page uses `auth()` and redirects unauthenticated visitors to `/`.

### 3.4 Startup creation

Route: `/startup/create`

1. The server page calls `auth()`.
2. If there is no session, it redirects to `/`.
3. `StartupForm` collects the title, description, category, image URL, and Markdown pitch.
4. The form calls `formSchema.parseAsync()` before invoking the server action.
5. `createPitch` independently checks the session.
6. The action slugifies the title and creates a Sanity startup document, linking it to `session.id`.
7. The form redirects to the new startup detail route after success.

The server action returns an action state with `INITIAL`, `SUCCESS`, or `ERROR` status.

### 3.5 View tracking

`components/View.tsx` fetches the current `views` value and schedules a Sanity patch using Next.js `after()`. The patch sets `views` to the previously fetched value plus one.

This is a read-then-write increment. Under concurrent requests, two requests can read the same old value and overwrite one another. Treat the displayed count as approximate unless the implementation is changed to use an atomic increment supported by the data platform.

## 4. Sanity integration

The repository defines three document types:

- `startup`: startup details, author reference, image URL, Markdown pitch, and views.
- `author`: GitHub identity and profile fields.
- `playlist`: title, slug, and an array of startup references.

`sanity/lib/client.ts` creates the read client. `sanity/lib/write-client.ts` creates a server-only client and throws when the write token is absent. `sanity/lib/live.ts` exports `sanityFetch` and `SanityLive` using `defineLive`.

The Studio is configured with the same schemas and is mounted at `/studio`.

## 5. Key modules

| Module | Role |
|---|---|
| `auth.ts` | OAuth provider, author provisioning, JWT/session callbacks |
| `lib/actions.ts` | Authenticated startup creation |
| `lib/validation.ts` | Zod validation rules |
| `sanity/lib/queries.ts` | GROQ query definitions |
| `sanity/lib/client.ts` | Sanity read client |
| `sanity/lib/write-client.ts` | Server-only Sanity write client |
| `sanity/lib/live.ts` | Live query integration |
| `sanity/schemaTypes` | Content model definitions |
| `sanity.config.ts` | Studio configuration |
| `next.config.ts` | Next.js and Sentry plugin configuration |

## 6. Architectural constraints and verified gaps

- There is no separate backend service in the inspected source.
- Startup creation is implemented; a corresponding edit or delete action was not identified.
- The inspected code does not implement a voting mutation, despite voting language in the README and home-page copy.
- The Sanity write token is required by the write client and must remain server-side.
- Search behavior depends on the GROQ expression in `STARTUPS_QUERY`; review its operator grouping before changing search semantics.
- Markdown is converted to HTML and inserted into the page. Any future changes to accepted Markdown content should include an explicit HTML-sanitization decision.

## 7. Adding a feature

For a new content-backed feature:
1. Define or extend the relevant schema in `sanity/schemaTypes`.
2. Register the schema in `sanity/schemaTypes/index.ts`.
3. Add a GROQ query in `sanity/lib/queries.ts`.
4. Add server-side mutation logic in a Server Action or another server-only module if writes are required.
5. Add validation for user-supplied input.
6. Build the route or component that consumes the data.
7. Regenerate Sanity types with the repository's `typegen` script when schemas or queries change.
