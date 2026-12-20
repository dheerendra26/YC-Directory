# API and Server Operations

## 1. Overview

The inspected repository does not expose a conventional REST API for startup, author, or playlist resources. Data reads use Sanity GROQ queries from server-rendered pages and components. Startup creation uses a Next.js Server Action. Authentication is exposed through NextAuth's route handlers.

## 2. Application routes

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/` | Startup directory and search | Public |
| GET | `/startup/[id]` | Startup detail by Sanity document ID | Public |
| GET | `/startup/create` | Startup submission form | Authenticated |
| GET | `/user/[id]` | Author profile and their startups | Public |
| GET / POST | `/api/auth/[...nextauth]` | NextAuth handlers | Public auth protocol |
| GET | `/studio/[[...tool]]` | Sanity Studio | Studio access is governed by Sanity configuration and account permissions |

The exact Studio route is mounted through the Sanity Studio page route; the configuration sets its base path to `/studio`.

## 3. Authentication endpoint

### `/api/auth/[...nextauth]`

The route exports the `GET` and `POST` handlers from `auth.ts`.

Provider:
- GitHub OAuth

Environment variables:
- `AUTH_SECRET`
- `AUTH_GITHUB_ID`
- `AUTH_GITHUB_SECRET`

On successful sign-in:
1. The callback reads the GitHub profile ID, login, name, email, image, and bio.
2. It searches Sanity for an author with the same GitHub ID.
3. If none exists, it creates an author document.
4. The JWT callback stores the Sanity author document ID in `token.id`.
5. The session callback exposes the value as `session.id`.

## 4. Startup creation Server Action

### `createPitch(state, form, pitch)`

Source: `lib/actions.ts`

This is a Server Action, not a public REST endpoint.

**Inputs**
- `state`: current action state.
- `form`: `FormData` containing `title`, `description`, `category`, and `link`.
- `pitch`: Markdown pitch text.

**Authentication**
- Calls `auth()`.
- Returns an error state with `Not signed in` when no session is available.

**Processing**
1. Extracts the form fields, excluding the separate `pitch` field.
2. Generates a lowercase, strict slug from the title using `slugify`.
3. Creates a Sanity `startup` document.
4. Sets the author reference to `session.id`.

**Success response shape**

```ts
{
  status: "SUCCESS",
  error: "",
  _id: string
}
```

The result also passes through `parseServerActionResponse`.

**Error response shape**

```ts
{
  status: "ERROR",
  error: string
}
```

The action returns `Failed to create startup` when the Sanity write throws. The action state type also permits `INITIAL`.

## 5. Validation contract

Source: `lib/validation.ts`

The client form calls `formSchema.parseAsync()` before calling `createPitch`.

| Field | Validation |
|---|---|
| `title` | String, 3–100 characters |
| `description` | String, 20–500 characters |
| `category` | String, 3–20 characters |
| `link` | Valid URL; performs a `HEAD` request and accepts a response whose content type begins with `image/` |
| `pitch` | String, minimum 10 characters |

Validation errors are mapped to field-level messages in `StartupForm`.

**Implementation note:** The inspected `createPitch` server action checks authentication but does not call `formSchema` itself. The current form performs Zod validation in the client component. If the action is callable from another client path, repeat validation on the server before writing to Sanity.

## 6. Data queries

Source: `sanity/lib/queries.ts`

| Query | Parameters | Returns |
|---|---|---|
| `STARTUPS_QUERY` | `search` | Startup list with selected author fields |
| `STARTUP_BY_ID_QUERY` | `id` | One startup and author details |
| `STARTUP_VIEWS_QUERY` | `id` | Startup ID and views |
| `AUTHOR_BY_GITHUB_ID_QUERY` | `id` | Author matching GitHub ID |
| `AUTHOR_BY_ID_QUERY` | `id` | Author matching Sanity document ID |
| `STARTUPS_BY_AUTHOR_QUERY` | `id` | Startup list for an author |
| `PLAYLIST_BY_SLUG_QUERY` | `slug` | Playlist with expanded startup references |

These are GROQ queries executed through the Sanity client. They are not HTTP endpoints exposed by this application.

## 7. View tracking operation

`components/View.tsx`:
1. Reads the current startup view count using `STARTUP_VIEWS_QUERY`.
2. Schedules a patch with Next.js `after()`.
3. Sets the `views` field to `totalViews + 1`.

The current implementation uses read-then-set behavior rather than an atomic increment. Concurrent requests can cause lost updates.

## 8. Error and not-found behavior

- A missing startup document causes `/startup/[id]` to call `notFound()`.
- A missing author document causes `/user/[id]` to call `notFound()`.
- Startup creation returns structured `SUCCESS` or `ERROR` action state.
- Client-side form validation displays field errors and toast notifications.
