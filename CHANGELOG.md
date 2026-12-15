# Changelog

All notable changes to the `flowbio` plugin are documented here. Versions
follow [Semantic Versioning](https://semver.org/).

The canonical version is `plugins/flowbio/.claude-plugin/plugin.json#version`.
Bump it on every release.

## [0.26.0] — 2026-12-16

- **Samples are found and counted with `/v2/samples`.** Filters on owner,
  sample type, organism, project, name and any metadata attribute are learned
  from `/v2/reference/samples`. A metadata value now matches whole, ignoring
  case, so "CLIP" no longer counts iCLIP samples. An unknown attribute, type or
  organism is refused rather than silently ignored.
- **"Who am I" uses `/v2/me`.** "My samples" filters `/v2/samples` by your
  username, and a missing or expired token is a clear `401` instead of an
  anonymous count. Running a pipeline still reads `/me` for
  `can_run_pipelines`, and collecting metadata values across samples still
  uses `/samples/search?full_metadata=true`.
- Needs goodwright/flow-api's `GET /v2/samples` and `GET /v2/me`.

## [0.25.0] — 2026-12-16

- **Pipelines, data types and file contents come from Flow's v2 API.** The
  skill finds a pipeline and its versions in one call, and learns how from
  the API's own pipelines reference. It reads data types and a text file's
  contents through v2 as well, where the reference describes them.
- **Claude can find an organism's reference genomes**, such as GRCh38, when
  you name one for a pipeline run. It can't list a genome's files yet, so it
  asks you for any genome file a run requires instead of guessing it.

## [0.24.0] — 2026-11-18

- **CLIP barcodes are curated per replicate.** The curation skill reads each
  CLIP sample's 5' barcode from its GEO records and the paper's CLIP
  Methods. Where the paper lists several barcodes, it matches each replicate
  to its own from the core in that replicate's supplementary filenames, and
  never gives replicates one pattern by guess. A barcode inferred from lengths
  alone, or from the eCLIP protocol's randomer, is flagged for you to
  confirm.

## [0.23.0] — 2026-11-18

- **CLIP studies are curated by the rules CLIP curators use.** For a CLIP
  sample's purification target, antibody, cell line and experimental method,
  the curation skill now follows written guidance:
  - control targets such as size-matched inputs, IgG and no-crosslink controls;
  - tag annotations such as `cV5`, given only to the samples pulled down with
    the anti-tag antibody;
  - the antibody taken from the sentence naming the assay, in one format;
  - the cell line taken from the paper rather than GEO's loose descriptions;
  - the method read from the protocol, not GEO's library strategy.

## [0.22.0] — 2026-11-18

- **Claude can bring a published study's samples onto Flow.** Give it a
  paper, a GEO or ArrayExpress series, a BioProject or a list of accessions.
  The new `public-sample-curation` skill finds the study, checks its data is
  released, and proposes the metadata for every attribute Flow records for
  that sample type. Each value shows where it came from, a quote and a link,
  or is marked as inferred, with the reasoning, or is left empty when nothing
  supports it. Nothing is imported until you approve the proposal.
- **The skill reads GEO, E-utilities, ENA, ArrayExpress and Europe PMC**
  through `fetch`, which reads one URL on those sites' hosts and nothing
  else. It pre-approves
  `fetch`, `grep`, `zcat`, `head` and `jq`, and writing a `.tsv` proposal in
  your working directory, for the turn it loads.

## [0.21.0] — 2026-11-17

- **Claude can import public samples by accession.** Ask it to import an SRA,
  ENA or DDBJ run or experiment into one of your private projects. It says
  what it will import and waits for your yes, then follows the import to the
  end, checks the samples it created, and tells you how it ended.
- **Organisms come from Flow's v2 API**, which Flow documents itself, rather
  than from a page kept in the skill. The skill can no longer list an
  organism's genome reference files, which only the old organisms endpoint
  returned.

## [0.20.0] — 2026-10-29

- **Breaking: the skill only talks to Flow at app.flow.bio.** `flow-cli` now
  refuses a `FLOW_API_URL` that names any other host, so Claude can no longer
  be pointed at another Flow instance. A Flow running on your own machine
  (`http://localhost`) is still accepted, for local development. If you had
  `FLOW_API_URL` set, unset it.
- **Flow's API reference no longer steers how the skill works.** The skill
  still trusts it for paths, parameters and fields, but which operations it
  may perform, what it confirms first and how it handles your token come only
  from the skill itself.
- **The skill describes itself more narrowly**, so it no longer tells Claude to
  prefer it over web pages and documentation.
- **The README links Flow's privacy policy and a support address**,
  support@flow.bio.

## [0.19.2] — 2026-10-29

- **Marketplaces show the plugin as "Flow.bio"**, not "Flow", which is also the
  name of other directory listings. Its id stays `flowbio`, so nothing to
  reinstall.

## [0.19.1] — 2026-10-29

- **Installs of the old `flow-ai` plugin move to `flowbio`.** Run
  `/plugin marketplace update flow-skills`: Claude Code moves your `flow-ai`
  settings to `flowbio` and drops the old install. Then run
  `/plugin install flowbio@flow-skills` once. If `/plugin` still lists
  `flow-ai@flow-skills`, uninstall it. The plugin itself is unchanged.

## [0.19.0] — 2026-10-29

- **The plugin installs in Claude Cowork and claude.ai.** They refuse a plugin
  with a top-level `bin/` directory, so the plugin no longer puts `flow-cli` on
  your `PATH`; the skill runs its launcher by its full path instead.
- **The skill pre-approves its own reads.** In Claude Code, `flow-cli api get`
  and `jq` run without prompting on the turn the skill loads; later messages
  prompt. A `Bash(flow-cli api get *)` allowlist entry no longer matches
  anything, so you can remove it.

## [0.18.1] — 2026-10-28

- **The skill no longer suggests the `FLOW_API_TOKEN` environment variable.**
  It tells you to save your API key to `~/.config/flow/api-token`, the one
  place it documents.

## [0.18.0] — 2026-10-28

- **The plugin is now `flowbio` and its skill `flow-assistant`**, so the
  command is `/flowbio:flow-assistant`, and marketplaces show the plugin as
  "Flow". **Reinstall:** run `/plugin marketplace update flow-skills`, then
  `/plugin uninstall flow-ai@flow-skills` and
  `/plugin install flowbio@flow-skills`. For a skill installed without the
  plugin, replace the `~/.claude/skills/flow-ai` link with
  `~/.claude/skills/flow-assistant`, pointing at
  `plugins/flowbio/skills/flow-assistant`. The `flow-cli` command and the
  `Bash(flow-cli api get *)` allowlist entry stay the same.

## [0.17.0] — 2026-10-28

- **The `clip-analysis` skill is no longer part of the plugin.** It is not yet
  ready to publish, so it moved to `unpublished/clip-analysis` in this
  repository. Installs and updates no longer include it.

## [0.16.0] — 2026-10-23

- **The skill installs `flowbio` itself in Claude Science.** Claude Science's
  sandbox has no `uv` or `pipx`, so `flow-cli` printed its install message and
  the skill stopped. When the agent has a tool of its own for installing
  packages into an environment, such as Claude Science's `manage_packages`, the
  skill now installs the exact `flowbio` version the message names with it and
  runs every call in that environment. Elsewhere it still stops and shows the
  message.

- **`flow-cli` only runs an installed `flowbio` at the pinned version.** Any
  other version, or one that doesn't run, gets the install message naming what
  it found, so an older install no longer runs unpinned after a release bumps
  the pin.

## [0.15.0] — 2026-10-23

- **SKILL.md is under 500 lines**, the length Anthropic recommends for a
  skill's main file. What each failed status means and what to do now lives
  in `errors.md`, which SKILL.md points to when a call fails; it keeps the rules
  that apply to every error. The discovery command and the token rules are
  each stated once.

- **Every Flow call goes through `flow-cli`**, a launcher the plugin puts on
  `PATH`. It runs `flowbio` at the version pinned in
  `skills/flow-ai/scripts/flow-cli`, the only place the skill names it, through
  `uvx`, else `pipx`, else an installed `flowbio`. A skill installed without the
  plugin runs `scripts/flow-cli` from its own directory. **Allowlist entries
  change:** replace the `uvx --from flowbio==…` and `pipx run --spec …` entries
  with `Bash(flow-cli api get *)`; `Bash(jq *)` stays. The skill needs macOS,
  Linux or WSL.

- **`--param` values with a space are quoted**: SKILL.md now says to write
  `--param "name=Liver Atlas"`. Unquoted, the shell splits the value and the
  CLI exits `2` with `unrecognized arguments`.

- **Multiplexed upload validation errors are described as they arrive**: one
  entry per sheet row mapping column headers to messages (`{}` for a clean
  row), or a single string for a problem with the whole sheet. The skill
  described `{"row": …, "message": …}` objects, which the CLI never sends.

- **The examples follow SKILL.md's command rules**: the name and metadata
  searches in `examples.md` quote the value, so one with a space no longer
  breaks the command, and the run link in `endpoints/pipelines.md` no longer
  sets shell variables, which SKILL.md tells the agent not to use.

- **File downloads no longer send a `flow-ai/<version>` User-Agent.** It was
  the last place the skill named its own version, so every release had to bump
  it by hand. Downloads now carry curl's default User-Agent; every other call
  identifies itself as `flowbio-python/<version>`.

## [0.14.1] — 2026-10-21

- **Shared flowbio pin bumped `0.14.0` → `0.14.1`**. `0.14.0` has no
  `flowbio api post` or `api patch`, so creating a project or editing a sample
  failed under it. `0.14.1` adds both, raises on a `422`, exits `5` for a
  `validation_error`, and honours proxy environment variables.

## [0.14.0] — 2026-10-19

- **The skill can create projects and edit samples and their metadata.**
  `POST /v2/projects` creates a project, private unless the user asks for it
  to be public; `PATCH /v2/projects/<id>` changes its name or description;
  `PATCH /v2/samples/<id>` changes a sample's name, type, organism, PubMed id
  and metadata values and annotations. Each write goes through
  `flowbio api post|patch --body -`, is described by its `/v2/reference` topic,
  and needs the user's explicit confirmation first. A new "Changing records"
  section in `SKILL.md` says how.
- **Visibility, ownership and a sample's project stay out of reach.** The skill
  refuses them, and Flow refuses them too with a `refused_field` error whose
  `detail` the skill relays verbatim. Deletion, sharing and admin work stay
  refused as before.
- **Metadata discovery reads the v2 API.** Sample types, metadata attributes
  and an attribute's options come from `/v2/sample-types`,
  `/v2/metadata-attributes` and `/v2/metadata-attributes/<identifier>/options`,
  documented by `/v2/reference/samples`, which also states which attributes a
  type requires. `endpoints/samples-metadata.md` is removed; the upload
  recipes discover through the same reads, asking only for the chosen sample
  type's attributes with `sample_type`. The runner check in step 0 reads
  `/v2/sample-types` too, so the skill no longer calls `/samples/types`.
- **`/v2/…` reads the reference documents are in scope without a per-endpoint
  entry**; writes still need an explicit entry in `safety.md`.
- New evals `024`-`030`: edit a sample's metadata, create a project (private
  and public), refuse a sample move, a deletion, making a project public, and
  protecting a file.

## [0.13.0] — 2026-10-16

- **`/v2/…` errors are read as Problem Details.** Flow now answers every
  `/v2/…` error with an RFC 9457 problem. The errors section tells the agent
  to branch on the problem's `code`, look a code up in the Errors section of
  `/v2/reference`, fix the `parameter` or `pointer` each `errors` entry names,
  and quote `instance` when reporting a server fault. A `422` for an invalid
  `/v2/…` parameter or body is now in the errors table.
- **Shared flowbio pin bumped `0.12.0` → `0.14.0`**. Under `0.12.0` a failed
  `/v2/…` read reported the whole problem object as its message and exited `1`
  for invalid input; `0.14.0` reports the problem's `detail`, passes the body
  through under `problem`, and exits `5` for a `validation_error`.
- **The errors table matches what Flow returns now.** A non-integer `page` or
  `count`, or an ISO date where a Unix timestamp is required, is a `400` naming
  the field, not a `500`, in the errors table and the endpoint docs alike. The
  exceptions are an ISO date on `/projects/search` and a non-integer `position`
  on `/data/<id>/contents`, which are still a `500`. Any other `5xx` is a
  server fault, reported with its `instance`. A `404` is told to the user as "does not exist or you may not see
  it", since Flow reports the two alike.
- New eval `023-v2-problem-not-found`.

## [0.12.1] — 2026-10-13

- **A refused download is no longer mistaken for a finished one.** The
  download recipe now passes `--fail-with-body`. Without it, curl wrote an
  error response into the output file and exited `0`, so a refused download
  looked like a successful one with the error text saved under the file's
  name.
- **Files whose content was deleted are named as such.** Flow answers `410` with
  `Data <id> (<filename>) was deleted on <date>` when a download or preview
  asks for a file whose content the retention policy deleted. The endpoint
  docs, the errors table and the download example now describe it, and tell
  the agent to report it without retrying. Execution detail marks such files
  with `file_deleted_at`, and a pipeline run naming one is refused with the
  same message.
- New eval `022-download-deleted-file`.

## [0.12.0] — 2026-10-12

- **Data files are learned from the API's own reference.** For listing,
  filtering and counting data files, and reading one, the skill now reads
  `GET /v2/reference/data` and calls `GET /v2/data` and `GET /v2/data/<id>`,
  instead of the hand-written `GET /data/search` and `GET /data/<id>` docs,
  which are removed. The reference states deletion state (`file_deleted_at`,
  `deletion_scheduled_for`), and the list leaves deleted files out by default,
  so "how much data do I own" no longer counts files that can't be downloaded.
  `endpoints/data.md` keeps only contents previews, data types and uploads.
- The reference also documents writes, such as `PATCH /v2/data/<id>`.
  `safety.md` now says that a write documented there stays out of scope.
- **Shared flowbio pin bumped `0.9.0` → `0.12.0`**. Errors from `/v2/…`
  endpoints now arrive as a readable `message` with per-field `errors`
  instead of the raw envelope. Nothing the skill calls changed shape.

## [0.10.0] — 2026-07-15
- Make skill work better with smaller models.

## [0.10.0] — 2026-07-15

- **Reads now go through the `flowbio` CLI's read-only `api get` command**
  (`flowbio api get <PATH> --param k=v --json`) instead of `curl`. The CLI
  resolves the token from `~/.config/flow/api-token` itself (or reads
  anonymously), so read commands carry no embedded secret and share a stable,
  allowlistable prefix. The discovery reads inside the pipeline-run flow moved
  too.
- **Removed the opt-in `PreToolUse` read-approve hook** (`hooks/`) and the
  `FLOW_AI_AUTO_APPROVE_READS` switch. It existed only to auto-approve the
  curl reads, which embedded `$(< …)` and so couldn't be allowlisted normally.
  `flowbio api get` is allowlistable by standard Claude Code permissions, so
  the hook is no longer needed. The README now documents the recommended
  `permissions.allow` entries.
- **Shared flowbio pin bumped `0.7.0` → `0.9.0`** — the first release carrying
  `api get` alongside the upload commands, so one pin covers reads and uploads.
- Added **authentication guidance**: on an auth failure, or when the user's
  request implies they expect to be authenticated, the skill explains how to
  create and save an API key rather than silently proceeding anonymously.
- Read **error handling** now parses the CLI's `--json` envelope, trusting the
  server's `status_code` and readable `message` over the coarse process exit
  code.
- **Breaking:** reads now require a runner (`uv`/`pipx`/`flowbio`) just like
  uploads — there is no `curl` fallback. On a machine with none, reads stop
  with the install message. Pipeline runs and file downloads still use `curl`
  (`api get` is GET-only and returns text, unsuitable for binary downloads).
- Corrected the `/me` **auth model** across the skill (SKILL §8, `examples.md`,
  `endpoints/users.md`/`samples.md`, evals): the live API returns **401** for a
  missing/invalid token on `/me` (not the previously-documented "HTTP 200 with
  a record of nulls"). Search endpoints still silently treat a bad token as
  anonymous and return a misleading `owned=true` count, which is why an
  `owned=true` query is still gated on a successful `/me`.
- Documented that the `permissions.allow` allowlist must also include
  `Bash(jq:*)`: reads pipe through `jq`, and Claude Code auto-approves a piped
  command only when every segment is allowlisted (and offers no one-click "don't
  ask again" for multi-segment commands).

## [0.8.0] — 2026-07-02

- Added an **opt-in `PreToolUse` hook** (`hooks/flow-read-approve.sh`, wired via
  `hooks/hooks.json`) that auto-approves the read-only Flow API `curl` calls the
  skill makes, so users stop getting a permission prompt on every read. It is
  strictly **read-only**: pipeline runs (`-X POST`), uploads (which go through
  the `flowbio` CLI), compound/loop-wrapped commands, and any non-flow.bio host
  keep prompting exactly as before.
- The hook is **off by default** and makes no decision unless the user sets
  `FLOW_AI_AUTO_APPROVE_READS=1`. Rationale: a plugin auto-approving its own tool
  calls is a permission bypass, so consent is gated on an explicit opt-in rather
  than granted silently on install. Claude Code snapshots hooks at session
  start, so the opt-in takes effect only after a restart or `/reload-plugins`.
  Documented under "Reducing permission prompts" in the README.
- Matching is version-agnostic (keys off the `flow-ai/` User-Agent prefix, not a
  pinned version), so it survives release bumps with no edits.

## [0.7.1] — 2026-07-01

- Trimmed the `SKILL.md` frontmatter `description` from 1121 to 988 characters
  so it fits under the 1024-character limit the plugin installer enforces.
  Trigger coverage is unchanged — only redundant phrasing was removed.
- Added a lean CI check (`scripts/validate_skills.py`, run by
  `.github/workflows/validate-skills.yml`) that fails the build if any skill's
  `description` exceeds 1024 characters, guarding against a repeat of the
  install error.

## [0.7.0] — 2026-06-19

- Added **metadata value discovery**: the skill can now list the controlled
  value set for a metadata attribute via `GET /samples/metadata/<identifier>/options`.
  This closes the gap the docs previously flagged — `GET /samples/metadata`
  lists attribute *identifiers*, and this endpoint lists the legal *values* for
  an attribute whose `has_options` is `true`. The intended flow is
  discover-then-filter: confirm the attribute (`/samples/metadata`) → read its
  options (`/samples/metadata/<identifier>/options`) → filter
  `/samples/search?<identifier>=<value>` with an exact option value, avoiding
  the under-match risk of substring-guessing a value.
- **Behaviours documented** in `endpoints/samples.md`: public read (auth only
  broadens the set with the caller's own un-validated terms); the `validated`
  and `value` (substring) query params; the response envelope
  `{count, total_count, options}` where `count` is the post-filter total and
  `total_count` the pre-filter total; the **hard cap of 100 options with no
  pagination** (detect truncation by comparing `count` to the array length and
  narrow with `?value=`); and 404 on an unknown identifier. Creating, merging,
  editing, and deleting options are admin operations and remain out of scope.
- Updated the stale "no value discovery yet" notes in `endpoints/samples.md` to
  point at the new endpoint for `has_options=true` attributes, while keeping the
  free-text (`has_options=false`) sample-records workaround.
- Added eval 016 covering the discover-then-filter value-discovery flow.

## [0.6.0] — 2026-06-10

- Added **running pipelines** (FLOW-613): the skill can now kick off a pipeline
  execution and, on request, poll it to completion. This is the skill's first
  `curl`-based mutation (uploads use the flowbio CLI; running is a plain JSON
  `POST`). The run flow chains `GET /pipelines` → `GET /pipelines/<id>`
  (versions) → `GET /pipelines/versions/<id>` (run schema) →
  `POST /pipelines/versions/<id>/run`, then `GET /executions/<id>` for polling.
  Documented in `endpoints/pipelines.md` ("Running a pipeline", with the full
  schema→body mapping for every param type — string/number/boolean/hidden/data/csv,
  modes, and `from_fileset`/`from_execution` autofill) and `examples.md`
  (Examples 22–23).
- Added the read endpoints needed to run: `GET /pipelines/<id>` (a pipeline's
  versions) and `GET /pipelines/versions/<id>` (a version's run schema and
  available Nextflow versions), documented in `endpoints/pipelines.md`.
- Added `GET /executions/<id>` — single-execution detail used to poll a run
  (status, `?log=<offset>` tailing, `include`/`exclude`), documented in
  `endpoints/executions.md`.
- **Defaults:** when the user doesn't specify, the skill picks the most-recent
  pipeline version (`versions[0]`) and the first of the descending-sorted
  Nextflow versions (`nextflow_versions[0]`). Running **always requires the token** and is gated
  behind explicit confirmation; the run returns the execution id plus a link to
  the run in the UI (the web URL derived from the base URL by stripping `/api`).
  By default it does **not** poll.
- Cancelling executions remains out of scope.
- **Backend prerequisite:** the run endpoint must be reachable by `ai-agent`
  tokens (`@protected(scopes=[AI_AGENT_SCOPE])` on `run_pipeline` plus the
  AI-scope golden-file entry in `flow-api`) — the analogue of the FLOW-610
  upload change.
- Added evals 012–015 covering the run happy path, opt-in polling, the
  missing-required-param refusal, and the no-run-capability (403) path.

## [0.5.0] — 2026-06-09

- Added **multiplexed upload** (UC-4): multiplexed reads (single- or paired-end)
  plus a completed annotation sheet via the on-demand `flowbio` CLI
  (`flowbio samples upload-multiplexed`). The library validates and uploads the
  annotation **before** the reads, so an invalid sheet never wastes a reads
  upload. Warnings are auto-accepted by default and returned for display;
  `--reject-warnings` makes them fatal. Documented in `endpoints/samples.md`
  (`POST /upload/multiplexed`) and `examples.md` (Example 20).
- Added the **annotation-template helper** (UC-5): download the server-generated
  `.xlsx` annotation sheet for a sample type (`flowbio samples annotation-template`,
  defaulting to `generic`) to bootstrap a multiplexed upload. It is a read, so it
  needs no confirmation gate. Documented in `endpoints/samples.md`
  (`GET /annotation/<sample_type>`) and `examples.md` (Example 21).
- Recorded that the multiplexed and template commands return JSON shapes
  distinct from the single-file `{"id": …}` contract
  (`{"data_ids", "annotation_id", "warnings"}` and `{"output", "sample_type"}`),
  and that annotation validation errors surface per-row in the error JSON.
- Bumped the pinned library to **`flowbio==0.7.0`** (the release that ships the
  `samples upload-multiplexed` and `samples annotation-template` commands)
  across all upload docs, examples, and evals.
- Two new evaluations: `010-upload-multiplexed-with-warnings.json` and
  `011-download-annotation-template.json`.
- Bumped the User-Agent / canonical version to `flow-ai/0.5.0`.

## [0.4.0] — 2026-06-09

- Added **demultiplexed sample upload** (single-end and paired-end) via the
  on-demand `flowbio` CLI (`flowbio samples upload`), pinned to `flowbio==0.6.0`.
  Reuses the runner preflight, token discipline, confirmation gate, and
  exit-code contract introduced for data-file upload.
- Pre-flight discovery + validation before upload: resolves the sample type
  (`/samples/types`), checks the metadata attributes required for that type
  (`/samples/metadata`), and resolves organism (`/organisms`) and project
  (`/projects/search`) names to ids. Missing required metadata is caught before
  any upload.
- Documented the call in `endpoints/samples.md` (`POST /upload/sample`) and
  added an end-to-end recipe (`examples.md` Example 19).
- Two new evaluations: `008-upload-paired-end-sample.json` and
  `009-upload-sample-missing-required-metadata.json`.
- Bumped the User-Agent / canonical version to `flow-ai/0.4.0`.

## [0.3.0] — 2026-06-09

- Added **generic data-file upload** (`POST /upload`) via the on-demand
  `flowbio` CLI (`flowbio data upload`), pinned to `flowbio==0.6.0`. Introduced
  the cross-cutting upload machinery in `SKILL.md` §4: the `uv`/`uvx` → `pipx`
  → existing-`flowbio` runner preflight with a no-runner install message, token
  discipline (the CLI reads `~/.config/flow/api-token`; the token never enters
  the transcript), the confirmation gate for mutations, and the JSON /
  exit-code contract.
- Moved data uploads from the forbidden list into a scoped allowed surface;
  everything else stays read-only / forbidden.
- Two new evaluations: `006-upload-data-file.json` and
  `007-upload-no-runner.json`.
- Bumped the User-Agent / canonical version to `flow-ai/0.3.0`.

## [0.2.0] — 2026-05-22

Initial public release.

- Read-only access to the Flow REST API at `https://app.flow.bio/api`.
- Covered resources: pipelines, samples, projects, organisms, users,
  executions, data files, and direct single-file downloads.
- Optional authentication via `~/.config/flow/api-token`.
- Five rubric-graded evaluations under `skills/flow-ai/evals/`.
