# Samples — detail, and metadata across samples

Covers:

- `GET /samples/<id>` — single-sample detail (full metadata bag, inlined raw filesets)
- `GET /samples/<id>/executions` — executions a sample appears in
- `GET /samples/<id>/data` — **every** data file related to the sample
- `GET /samples/search?full_metadata=true` — metadata values collected across
  many samples

Related:

- Finding, filtering and counting samples — by owner, type, organism, project,
  name or metadata — is `GET /v2/samples`, described by `GET /v2/reference/samples`
  (see "Finding out about the API" in `SKILL.md`). Its rows carry each sample's
  `id`, which every endpoint below takes.
- Metadata attributes, controlled-vocabulary options, sample types, and
  editing a sample -> `GET /v2/reference/samples`
- Uploading samples / multiplexed reads / annotation templates ->
  `endpoints/samples-upload.md`

## Visibility rules across the family — they disagree

The two visibility rules across the sample resource family **differ**:

- `/v2/samples`, `/samples/search` and `/samples/<id>`: anonymous callers reach
  iff `sample.private == False` **OR** `sample.project.private == False`.
  A private sample inside a public project IS reachable.
- `/samples/<id>/executions` and `/samples/<id>/data`: anonymous callers
  reach iff `sample.private == False`. A private sample inside a public
  project — listed by `/v2/samples` — returns **404** here.

With authentication, both rules broaden: detail and sub-resource calls
return any sample / executions / data the caller has access to via
ownership, project access, or sharing. The disagreement between the two
rules persists — it's about how anonymous visibility is computed — but
authenticated callers usually see both layers populated.

Flag this if the user is surprised when the detail endpoint returns a
record but the sub-resource 404s.

## Sample metadata — where to read it

1. **`/v2/samples` rows carry no metadata.** They filter on it, but never show
   it. To count the samples holding a value, filter `/v2/samples` (Shape A in
   `SKILL.md`).
2. **For the values themselves across *many* samples, use
   `/samples/search?full_metadata=true`** (below). It is the only way to read
   metadata in bulk — what you want for "how many distinct values of X", "which
   values does X take", or learning a free-text attribute's values before
   filtering on one. Fetching `/samples/<id>` once per sample instead is 100x the
   calls and will time out on a real dataset.
3. **For metadata on *one* named sample, prefer `GET /samples/<id>`.** The detail
   endpoint returns the full metadata bag with richer per-attribute fields
   (`attribute_description`, `is_list`, `url_pattern`).

Whichever view you use, keep `.metadata` in your `jq` projection.

## `GET /samples/search` — metadata values across samples

Use it only to collect metadata values across samples, with
`full_metadata=true`; find and count samples with `/v2/samples`. With a valid
token, or none, it lists the same samples `/v2/samples` does; an expired or
invalid token is read here as no token, where `/v2/samples` refuses it with a
`401`.

- **Auth:** none required. Authenticated callers receive a broader
  result set automatically (no URL change).
- **Query params** — the ones value collection needs:

| Name            | Type | Default    | Behaviour |
|-----------------|------|------------|-----------|
| `page`          | int  | `1`        | Paginator page. Non-integer → HTTP 400 naming the field. |
| `count`         | int  | `10`       | Page size. Max 100; >100 → HTTP 400 (not silently clamped). |
| `full_metadata` | str  | (none)     | When set to `1`, `true`, or `yes`, each item's `metadata` includes every attribute the sample has, in the detail endpoint's shape. **Without it `metadata` holds only the few attributes flagged for tables, often none**, and you will count zero. |
| `sample_types`  | str  | (none)     | Comma-separated sample-type **identifiers** — note the plural, unlike `/v2/samples`' `sample_type`. |
| `organism`      | str  | (none)     | Organism `id` for exact match. |

- **Silent no-op on unknown params.** Unlike `/v2/samples`, this endpoint
  ignores a param it does not recognise and returns the unfiltered set. Use
  only the params above, spelled as they are.
- **Response envelope:** `{"count": int, "page": int, "samples": [...]}`.
  Envelope `count` is the **total matching samples across all pages**,
  not the page size.
- **Per-item fields:**
  - `id` (str — stringified pk)
  - `name` (str)
  - `created` (**int — Unix timestamp**, same shape as the detail endpoint)
  - `can_delete` (bool — `false` for unauthenticated callers)
  - `organism` — `{"id": str, "name": str}` or `null`
  - `sample_type` — `{"identifier": str, "name": str}` or `null`
  - `metadata` — object keyed by attribute identifier; values are
    `{attribute_name, value, annotation}`. Every attribute the sample has with
    `full_metadata=true`; otherwise only the few flagged for tables.
  - `project_name` (str|null)
  - `owner_name` (str|null — owner's display name, falling back to
    group owner)
  - `is_paired` (bool — `true` if any of the sample's filesets contains
    more than one read file)

## `GET /samples/<id>`

Single-sample detail. Use this when the user asks about a specific
sample by id (or by name → `/v2/samples?name=` to discover the id, then this
endpoint to read the full record). Unlike a `/v2/samples` row, it carries the
**full** metadata bag.

- **Auth:** public, no auth required.
- **Visibility rule:** see "Visibility rules across the family" above —
  same loose rule as `/v2/samples`, **looser** than the
  `/executions` and `/data` sub-resources.
- **Query params:** **none**.
- **Response shape:** a **single object** (no envelope, no array).
- **Top-level fields:**
  - `id` (str — stringified pk)
  - `created` (**int — Unix timestamp**, NOT ISO-8601). Same shape as
    `/samples/search`'s `created` field; `/v2/samples` gives ISO 8601.
  - `name` (str)
  - `private` (bool — `false` if a public parent project forces it
    public, otherwise the sample's own flag)
  - `can_edit` (bool — **always `false`** for anonymous callers; ignore)
  - `pubmed` (str — PubMed id, may be `""`)
  - `sample_type` (**str** — the sample type's `name`, or `""`).
    Plain string here; on `/v2/samples` the same field is the type's
    `identifier`, and on `/samples/search` the object `{identifier, name}`.
    **Discrepancy.**
  - `metadata` — object keyed by attribute identifier. **This is the
    full metadata bag — every attribute the sample has, not just
    `in_table=True`.** Each value is a richer shape than the list
    endpoint's:
    ```
    {
      "attribute_name": str,
      "attribute_description": str,
      "is_list": bool,
      "url_pattern": str,
      "value": str | null,
      "annotation": str | null
    }
    ```
    Use this endpoint when the user asks about one sample's metadata.
  - `organism` — `{id: str, name: str}` or `null`
  - `filesets` — array of `{id, created, data: [{id, filename, size}]}`,
    where each fileset's `data` is filtered to `is_removed=False`,
    `is_ready=True`. **This is the raw input files only** — the
    sample's own filesets, not pipeline-produced outputs. To list
    every file related to the sample (raw inputs *plus* pipeline
    outputs), use `/samples/<id>/data`. See the "raw input files vs
    sample-related data" trap above. Each `data.id` here is consumable
    by the `data` and `downloads` endpoints directly.
  - `owner` — `{username, name, image}` or `null`
  - `group_owner` — `{slug, name}` or `null`
  - `project` — `{id, name}` or `null`
- **Cross-link to the list view.** `/v2/samples` finds samples by
  filter; this endpoint reads the full record for one. The two together
  cover discovery + drill-down.

## `GET /samples/<id>/executions`

- **Auth:** public, but **stricter than `/v2/samples`** — see
  "Visibility rules" above.
- **Query params:**

| Name     | Type | Default | Behaviour |
|----------|------|---------|-----------|
| `page`   | int  | `1`     | Paginator page. Non-integer → HTTP 400 naming the field. |
| `count`  | int  | `10`    | Page size. Max 100; >100 → HTTP 400. |
| `filter` | str  | (none)  | Single case-insensitive substring; spans multiple fields. |

- **Filter scope:** substring matched against any of `identifier`,
  `pipeline_version.pipeline.name`, `pipeline_version.name`, `fileset.name`,
  `fileset.organism.name`, `sample.name`, `owner.name`, `group_owner.name`.
  **Status shortcut footgun:** a filter that is part of the word `completed`
  also matches every OK run, part of `canceled` every canceled run, and part
  of `error` every run that is neither — including runs still in progress.
  So `c`, `err` or `complete` match far more than their text. To find runs by
  status, read each item's `status` instead of filtering on the word.
- **Sort:** fixed at `-created`.
- **Response envelope:** `{"count": int, "page": int, "executions": [...]}`.
  `count` is the total matching executions across all pages.
- **Per-item fields:**
  - `id` (str — stringified pk)
  - `identifier` (str)
  - `pipeline_name` (str)
  - `pipeline_version` (str)
  - `created`, `started`, `finished` (ISO-8601 strings; `started`/`finished`
    may be `null` until set)
  - `status` (str — e.g. `"OK"`, `"CANCELED"`; the full enum is not
    documented here)
  - `sample_name` (str|null)
  - `fileset` — `{id, name, organism: {id, name}|null}` or `null`
  - `retries` — `{id, identifier}` or `null` (the execution this is a retry OF)
  - `retried_by` — `{id, identifier}` or `null` (the execution that retried this)
  - `owner_name` (str)
  - `can_delete` (bool — **always `false`** for anonymous callers; ignore)
- **Fields NOT exposed here** (without auth): `command`, logs, cost,
  parameters, process executions, `nextflow_id`, `output_data`. Public
  callers see the table-row summary only. For an execution's command, logs
  or outputs, follow its `id` to `GET /executions/<id>` (see
  `endpoints/executions.md`).

## `GET /samples/<id>/data`

Returns **every** Data row associated with the sample — raw input
files **plus** every pipeline-produced output traced back to it. This
is the union described in "raw input files vs sample-related data"
above. Prefer this over `/samples/<id>` for any "list / show / count
the files for sample X" question that isn't explicitly scoped to raw
inputs.

- **Auth:** public; same strict rule as `/executions` — anonymous callers
  need `sample.private == False`. Private sample inside a public project → 404.
- **Query params:** identical table to `/executions` (`page`, `count`, `filter`).
- **Filter scope:** substring matched against any of `filename`,
  `upstream_process_execution.process_name`,
  `upstream_process_execution.execution.pipeline_version.pipeline.name`,
  `upstream_process_execution.execution.sample.name`,
  `upstream_process_execution.sample.name`, `fileset.sample.name`,
  `owner.name`, `group_owner.name`.
- **Sort:** fixed at `-created`.
- **Response envelope:** `{"count": int, "page": int, "data": [...]}`. Note
  the array key is `data`, not `samples`/`executions`.
- **Per-item fields:**
  - `id` (str — **this is the Data id consumed by the `data` and
    `downloads` endpoints**)
  - `filename` (str — base name; this exact value is the URL segment for
    direct download)
  - `size` (int — bytes)
  - `absolute_path` (str — Flow-internal server-side path; do not surface
    this to the user, it is not a useful identifier outside Flow)
  - `created` (ISO-8601 string)
  - `pipeline_name` (str|null — pipeline that produced the data, if any)
  - `process_execution_name` (str|null)
  - `sample_name` (str|null)
  - `owner_name` (str)
  - `can_delete` (bool — **always `false`** for anonymous callers; ignore)
- **Chaining.** Each `id` from this endpoint can be passed straight to:
  - `GET /v2/data/<id>` for the full data record (see `GET /v2/reference/data`),
  - `GET /v2/data/<id>/contents` for its text (see `GET /v2/reference/data`),
  - `GET /downloads/<id>/<filename>` for the file bytes (see `endpoints/downloads.md`).

## Raw input files vs sample-related data — the trap

A sample has TWO different "data" projections in the API and they are
NOT the same set:

- **Inlined `filesets` on `/samples/<id>`** is just the sample's own
  filesets — i.e. the raw input files that *make up* the sample (the
  uploaded FASTQs / BAMs / whatever). It does **not** include anything
  produced by running a pipeline on the sample.
- **`/samples/<id>/data`** is the union of:
  1. files produced by a pipeline run on this sample
  2. files produced by a pipeline step whose inputs all came from this
     sample, even when that step ran inside a run over several samples
  3. the sample's own raw input files (the same as its inlined `filesets`)

  So `/samples/<id>/data` = raw inputs **plus** every pipeline-output
  file traced back to the sample. For a sample that has been run
  through several pipelines this can be hundreds of files; the inlined
  filesets only show the small handful of raw inputs.

**How to choose:**

- "What raw files / FASTQs / inputs does sample X have?" → use
  `/samples/<id>` and read `filesets[].data`.
- "What files are *in* / *associated with* / *related to* sample X?",
  "list all the data for sample X", or any unqualified "files for
  sample X" → use `/samples/<id>/data`. The unqualified question
  almost always means the union, not just the raw inputs.
- If unsure, prefer `/samples/<id>/data` — it's the superset, and its
  per-row `pipeline_name` lets the user see at a glance which files
  are raw inputs (`pipeline_name == null`) and which came from a
  pipeline.

For samples that have never been processed, the two views converge to
the same set, which is why this trap is invisible until you hit a
real, processed sample.

