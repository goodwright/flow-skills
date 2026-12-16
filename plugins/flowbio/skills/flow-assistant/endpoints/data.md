# Data endpoints

Covers `POST /upload`: **uploading a generic data file**.

Everything else about data files is in the API's own reference,
`GET /v2/reference/data` (see "Finding out about the API" in `SKILL.md`):
listing, filtering and counting them, one file's details, reading a text
file's contents (`GET /v2/data/<id>/contents`), and the data types this
instance knows (`GET /v2/data-types`). For the file bytes themselves, see
`endpoints/downloads.md`.

## `POST /upload` — upload a generic data file

Uploads a single generic data file (counts table, BAM, archive, …).
**This is not a `curl` call** — it runs through the flowbio CLI on demand.
It runs via `flow-cli` (`SKILL.md` Step 0). Read
`uploading.md` first: it owns token discipline, base-URL
handling, and the JSON / exit-code contract. This section covers only what is specific to the
data-file call.

- **Inputs:**
  - `path` (required) — the local file to upload.
  - `--filename NAME` (optional) — override the name the file is stored under
    on Flow. Defaults to the local file's name. Must contain no spaces.
  - `--data-type TYPE` (optional) — a `DataType` **identifier**. Discover valid
    identifiers via `GET /v2/data-types` and match the user's term to an
    `identifier`. Sent as-is and validated **server-side** — the CLI does not
    pre-check it.
  - `--directory` (optional) — treat `path` as an archive (`.zip`/`.tar`/
    `.tar.gz`) the server unpacks. Only pass this when the file really is an
    archive the user wants unpacked.

- **Local pre-flight (before running the CLI):**
  - Confirm the file exists.
  - Confirm the **stored** filename (the local name, or `--filename` if given)
    has **no spaces** — the server rejects spaces with a `400`. Tell the user to
    rename rather than attempting the upload.
  - If a `data_type` was named, optionally resolve it against `GET /v2/data-types`
    so an obvious typo is caught before the round-trip (the server is still the
    authority).

- **Confirmation:** show the user the file path, the stored `filename` (if
  overridden), and the `data_type` (if any), and upload **only on explicit
  confirmation** (the confirmation gate in `uploading.md`).

- **The call**:
  ```bash
  flow-cli data upload <path> \
    [--filename NAME] [--data-type TYPE] [--directory] \
    --json --no-progress
  ```

- **Success:** exit `0`, stdout `{"id": "<data_id>"}`. Report the `data_id` and
  that the file is uploaded and ready. (The JSON key is `id`, not `data_id`.)

- **Errors:** a non-zero exit code carries the cause and the server message
  arrives on stderr — see the CLI contract in `uploading.md` for the exit-code table and the
  JSON error shape. The data-file-specific causes to recognise:
  - **Bad request / validation** — spaces in the filename
    (`{"filename": ["Spaces in filename"]}`), an invalid `data_type`, or an
    ownership rejection. Report the server field message verbatim.
  - **Auth** — the token is missing or expired; `~/.config/flow/api-token` is
    absent or stale.
  - **Usage** — e.g. the local file was not found.
  Never report success on a non-zero exit.

## Cross-links

- For data on a specific sample, use `/samples/<id>/data`
  (see `endpoints/samples.md`).
- For a single data file's full record, use `GET /v2/data/<id>`, described in
  `GET /v2/reference/data`.
- To discover data-type identifiers, use `GET /v2/data-types`, described in
  `GET /v2/reference/data`.
- For file bytes, see `endpoints/downloads.md`.
