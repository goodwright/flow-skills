# Users endpoints

Who the caller is comes from `GET /v2/me`, described by
`GET /v2/reference/users` (see "Finding out about the API" in `SKILL.md`). It
gives the caller's `id`, `username` and `name`, and answers a missing, expired
or invalid token with **401** (`flow-cli api get` exit `3`) — the reliable "not
authenticated" signal. Use it for "who am I", as the authentication check
before a caller-scoped query, and for the username that finds the caller's
own samples (`/v2/samples?owner=<username>`).

This file covers the rest of the user surface: `/users/search` (search the user
directory), and the legacy `/me`, which the pipeline-run flow still reads.

## `GET /me` — only for running a pipeline

The legacy record of the caller. It carries `can_run_pipelines`, which
`/v2/me` does not, so the pipeline-run flow (`examples-write.md`) reads it to
check the caller may run pipelines before asking them to confirm. For anything
else, use `/v2/me`.

- **Auth:** required. A missing, expired or invalid token is a **401**
  (exit `3`).
- **Query params:** none.
- **Response shape:** a single object. The fields the run flow reads:
  - `id` (str — the caller's user pk, **stringified** integer)
  - `username` (str|null)
  - `can_run_pipelines` (bool)

## `GET /users/search`

Search the user directory by name or username. Useful for:

- Confirming a user exists or disambiguating between users with similar
  names.
- Getting a user's canonical `username`, which can then be passed as a
  precise substring to `/v2/samples?owner=<username>` (the `owner`
  filter matches across owner name, username, group name and group slug — using the exact
  username reduces false matches).
- Inspecting a user's group memberships via the `groups` field in each
  result row — including the caller's own, found by their username.

Note: this endpoint does **not** expose a user `id`. The `owner` filter
on `/v2/samples` (and similar endpoints) is a substring match, not
a pk lookup — pass the `username` (or name substring) directly.

- **Auth:** none required — the endpoint is public.
- **Query params:**

| Name           | Type | Default | Behaviour |
|----------------|------|---------|-----------|
| `page`         | int  | `1`     | Paginator page. |
| `count`        | int  | `10`    | Page size. Max 100. |
| `name`         | str  | (none)  | Substring on `name` or `username`. **Note:** the param is `name`, not `query`. |
| `exclude_group`| str  | (none)  | Group slug; exclude users already in this group. |

- **Response shape:** `{"count": int, "page": int, "users": [...]}`.
- **Per-item fields** (from the live API — no `id` or `email` is exposed):
  - `username` (str)
  - `name` (str — display name)
  - `image` (str — avatar URL or empty string)
  - `groups` (array — group memberships; each entry: `{slug, name, created, image}`)

## Discovery pattern

For "what samples does `<name>` own?":

1. `GET /users/search?name=<name>` → pick the right user by `name`
   or `username` (check how many rows came back; refine the search if
   there are too many matches).
2. `GET /v2/samples?owner=<username>`. It matches part of a name, so it
   may also match others whose name contains it; each row's `owner_name`
   says whose a sample is.

For "what samples do I own?":

1. `GET /v2/me`. A 401 means no valid token: give the authentication
   guidance rather than counting anonymously.
2. `GET /v2/samples?owner=<username>` with the `username` it printed.

For "samples in the groups I belong to":

1. `GET /v2/me` for your `username`.
2. `GET /users/search?name=<username>&count=100`, and take the row whose
   `username` equals yours exactly; its `groups[].slug` are your groups. The
   search matches part of a name, so others may come first: if your row is
   not on the page, walk `page=2`, `3` and so on until it is.
3. `GET /v2/samples?owner=<slug>` for each group.
