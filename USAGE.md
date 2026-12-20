# pxd usage

> **Status: M5 (agent path + interactive TUI).** `pxd version`, `pxd config show`,
> `pxd config path`, `pxd login`, `pxd logout`, `pxd whoami`, `pxd doctor`,
> `pxd ls`, `pxd search`, `pxd tree`, `pxd stat`, `pxd mkdir`, `pxd upload`, `pxd sync`,
> `pxd download`, `pxd mv`, `pxd rename`, `pxd rm`, `pxd trash ls|restore|empty`, `pxd url`,
> `pxd link create`, `pxd ui` and `pxd update` are
> available.
> **This file must be updated as each new command lands.**

`pxd` is the command-line client for Personax Drive. It is built for scripts,
agents and CI: no prompts, stable JSON, documented exit codes.

> **Agents and automation must use subcommands.** Bare `pxd` on a TTY opens an
> interactive full-screen UI (`pxd ui`); never invoke it from a script, agent or
> CI job. Always spell the subcommand (`pxd ls`, `pxd upload`, …), and use
> `--json` for a stable machine-readable contract. Off a terminal, bare `pxd`
> still prints help and `pxd ui` exits `2`.

## Install pxd (agents & CI)

Pin the version so a pipeline is reproducible, and install into a directory on
`PATH` without `sudo`:

```sh
curl -fsSL https://pxd.cotc.dev/install.sh | PXD_VERSION=v0.6.0 sh

# or from GitHub directly (same script; the domain is only a redirect):
curl -fsSL https://raw.githubusercontent.com/novaladip/pxd/main/install.sh \
  | PXD_VERSION=v0.6.0 PXD_INSTALL_DIR="$HOME/.local/bin" sh
```

The installer verifies the archive's SHA-256 against `checksums.txt` and aborts
on a mismatch; it is quote-safe for a Docker `RUN` step. `PXD_QUIET=1` silences
progress. Windows agents use `PXD_VERSION=v0.6.0` with
`irm https://pxd.cotc.dev/install.ps1 | iex`.

Keep an installed CLI current with `pxd update` (`--check` reports without
downloading). Interactive runs show a one-line "new version
available" notice on stderr at most once a day; set `PXD_NO_UPDATE_CHECK=1` in
agents and CI to turn it off entirely.


## Recipe: upload a build artifact and share it (CI)

Create a personal access token once in Drive web (**Account → Personal access
tokens → Create token**), copy the `pxdpat_…` value it shows once, and store it
as the CI secret `PXD_TOKEN`.

A PAT is long-lived and does not rotate, so it is safe for ephemeral and
parallel runners. `PXD_USERNAME`/`PXD_PASSWORD` still work but log in on every
run and are not recommended for agents.

```sh
export PXD_TOKEN="$PXD_CI_TOKEN"

pxd upload build/app-release.apk "/example/$PROJECT/" \
  --parents --name "app-$VERSION.apk" --on-conflict=overwrite --json
pxd link create "/example/$PROJECT/app-$VERSION.apk" --expires 7d --json
```

```json
{"ok":true,"node_id":"…","path":"/example/myapp/app-1.4.0.apk","name":"app-1.4.0.apk","size":48213344,"mime_type":"application/vnd.android.package-archive","skipped":false,"replaced":"…"}
{"ok":true,"id":"…","url":"https://personax-drive.cotc.dev/s/…","expires_at":"2026-11-16T10:00:00Z","has_password":false}
```

`--parents` creates `/example/$PROJECT` when it does not exist yet, and
`--on-conflict=overwrite` replaces a previous build of the same version. Add
`--if-changed` to make a retried pipeline a no-op when Drive already holds the
same contents: the upload is skipped when the file's Content digest on Drive
equals the SHA-256 of the local file (see [--if-changed](#--if-changed)).

## Recipe: Sync a folder to Drive

`pxd sync` is a one-way copy of a local folder into a Drive folder that
transfers only the files whose contents differ, judged by Content digest and
never by size. Print the Sync plan first, then carry it out:

```sh
pxd sync ./work "/3D Model/Latest" --dry-run --json   # the Sync plan; changes nothing on Drive
pxd sync ./work "/3D Model/Latest" --json             # transfer, then prove each file Verified
```

Both print one JSON object of the same shape (see [sync](#sync)):

1. **Read the Sync plan.** `files` has one entry per path with its `outcome`:
   `created` and `updated` will be uploaded, `skipped` already has the same
   Content digest, `ignored` and `remote_only` are left alone. `totals` has the
   count and bytes per outcome, and `trashed_bytes`: what the updates will send
   to the trash. A dry run exits `0` even when it lists `failed` paths, so check
   `totals.failed.count` (a type clash or an unreadable local file) before the
   real run.
2. **Run it and branch on the exit code.**
   - `0`: every `created` and `updated` file was transferred and is Verified
     (`"verification":"verified"`).
   - `8` (`SYNC_NOT_VERIFIED`): everything was transferred, but at least one
     file is `unverified` or `mismatch`, so the copy on Drive is not proven.
     `details.path` and `details.reason` name the first such file. Run the same
     command again: a `mismatch` file is sent again, and an `unverified` file
     is `skipped` once Drive reports a matching Content digest (while Drive
     still reports none, it is uploaded again). Do not treat `8` as success.
   - any other code: the Sync is incomplete. The files with
     `"outcome":"failed"` were not transferred, and each has a `reason`;
     `error_code`, `message` and `details.path` give the cause. `7` is safe to
     retry by running the same command again; `5` is a type clash that needs a
     decision on one side; `3` needs new credentials.
3. **Retry by rerunning.** `pxd sync` keeps no state between runs: no progress
   file and no cache. The same command builds a new Sync plan and transfers
   only the files still missing or different.

Files that exist only on Drive are reported as `remote_only` and never changed
or removed. An update sends the old file to the trash, where it still counts
towards the storage quota; `pxd sync` never empties the trash
(`pxd trash empty --yes` does).

## Output contract

- **stdout** carries results only.
- **stderr** carries progress, diagnostics and human-readable errors.
- `--json` emits exactly one JSON object per command result/failure on stdout.
- `--plain`, non-TTY stdout, or `NO_COLOR` disables colour and styling. Plain
  output never contains ANSI escape sequences.
- `--quiet` suppresses progress/log lines (not results). `--verbose` adds
  diagnostics on stderr.
- The command tree never waits for interactive input. The only exceptions are
  `pxd login` in a fully interactive terminal and `--password-stdin`, which reads
  one line from stdin without prompting.
- Tokens and passwords are never written to stdout, stderr, logs or error
  messages, including with `--verbose`.

### Success envelope

Success responses always have `"ok": true`:

```json
{"ok":true,"version":"1.2.3","commit":"abc123","date":"2026-11-09T00:00:00Z"}
```

### Failure envelope

Failures with `--json` are written to stdout as:

```json
{"ok":false,"error_code":"NOT_FOUND","message":"node not found","details":{}}
```

`error_code` is the server's code when the failure came from an API call.
CLI-generated codes include `USAGE`, `UNEXPECTED`, `UNKNOWN_PROFILE`,
`NOT_LOGGED_IN`, `PAT_INVALID`, `INTERACTIVE_SESSION_REQUIRED`, `NETWORK`,
`UPLOAD_PART_FAILED`, `UPLOAD_SESSION_UNSUPPORTED`,
`INVALID_PATH`, `PATH_NOT_FOUND`, `NOT_A_FOLDER`, `IS_A_DIRECTORY`,
`AMBIGUOUS_PATH`, `AMBIGUOUS_NAME`, `INVALID_LOCAL_PATH`, `LOCAL_FILE_EXISTS`,
`DOWNLOAD_SIZE_MISMATCH`, `EMPTY_FILE`, `NOT_A_FILE`, `CONFIRMATION_REQUIRED`,
`CANCELLED`, `NODE_MOVE_INTO_SELF`, `NODE_MOVE_INTO_DESCENDANT`, `UNHEALTHY`,
`MANAGED_INSTALL`, `DEV_BUILD`, `CHECKSUM_MISMATCH`, `CHECKSUM_MISSING`,
`UPDATE_FAILED` and `SYNC_NOT_VERIFIED`. `details` is always an object (empty when there is no extra
context). Without `--json`, the message is written to stderr as
`error: <message>`.

`pxd sync` is the one command whose failure object carries more than these four
keys: once its Sync plan is built, a failed run prints the full report (`files`,
`totals`) with `"ok":false` and `error_code`, `message` and `details` added to
it. It is still exactly one object. See [sync](#sync).

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success (including `"skipped": true` under `--on-conflict=skip` / `--if-changed`) |
| 1 | Unexpected error (also the server's code for an unmapped 4xx) |
| 2 | Usage error: unknown command/flag, bad arguments, `INVALID_PATH`, `NOT_A_FOLDER`, `IS_A_DIRECTORY`, `INVALID_LOCAL_PATH`, `EMPTY_FILE`, `CONFIRMATION_REQUIRED` |
| 3 | Authentication: missing, invalid, expired, or revoked credentials |
| 4 | Not found: `PATH_NOT_FOUND`, `NODE_NOT_FOUND`, any HTTP 404 |
| 5 | Conflict: `NODE_NAME_EXISTS`, `UPLOAD_NAME_EXISTS`, `LOCAL_FILE_EXISTS`, any HTTP 409 |
| 6 | Too large: `UPLOAD_TOO_LARGE`, HTTP 413 |
| 7 | Network / server unavailable — safe to retry (429, 5xx, dial/timeout/TLS) |
| 8 | Not Verified: `pxd sync` transferred every file, but at least one is `unverified` or `mismatch` (`SYNC_NOT_VERIFIED`) |

`NODE_MOVE_INTO_SELF` and `NODE_MOVE_INTO_DESCENDANT` exit `2` even though the
server reports them as 409. Unknown commands and unknown flags always exit `2`,
including with `--json`.
HTTP status mapping: 401 and 403 `USER_BANNED` → `3`, 404 → `4`, 409 → `5`,
413 or `UPLOAD_TOO_LARGE` → `6`, 429/5xx and transport errors (dial, timeout,
DNS, TLS) → `7`, other 4xx → `1` with the server's code.

## Paths

- Absolute paths (`/a/b/c`) only. Trailing slashes are ignored and a path is
  canonicalised before use.
- `.` and `..`, interior empty segments (`/a//b`) and segments longer than 255
  bytes are rejected with `INVALID_PATH` (exit 2).
- `id:<uuid>` addresses a node directly and skips path resolution. It is
  accepted everywhere a path is, and `path` in the output is derived from the
  node's breadcrumbs.
- Resolution walks one segment per request: the listing filter is a
  case-insensitive *substring* match, so only an exact, case-sensitive name
  match counts. `/readme.md` does not find `README.md`.
- A missing segment is `PATH_NOT_FOUND` (exit 4) with
  `details.missing_segment`; a file in the middle of a path is `NOT_A_FOLDER`
  (exit 2).
- Lookups are cached for the duration of one command only.

## Commands

```sh
pxd version [--json]
pxd config show [--json]
pxd config path [--json]
pxd login [--username <id>] [--password-stdin] [--with-token] [--json]
pxd logout [--all] [--json]
pxd whoami [--json]
pxd doctor [--json]
pxd ls [path] [-l] [--type file|folder] [--sort name|modified|size|type]
        [--order asc|desc] [-q <text>] [--all]
pxd search <query> [--limit N]
pxd tree [path] [--depth N] [--json]
pxd stat <path>
pxd mkdir [-p] <path>
pxd upload [-p|--parents] [-r|--recursive] [-j N] [--name <name>]
           [--on-conflict fail|skip|rename|overwrite] [--if-changed]
           <local...> <remote-dir>
pxd sync [--dry-run] [-j N] [--verify digest|download|none]
         [--verify-timeout <duration>] <dir> <drive-folder>
pxd download [-r] [-j N] [--on-conflict fail|skip|overwrite|rename]
             <remote...> <local>
pxd mv <src...> <dst>
pxd rename <path> <new-name>
pxd rm [-r] [--permanent] [--yes] <path...>
pxd trash ls [--json]
pxd trash restore <id|name...>
pxd trash empty [--yes]
pxd url <path> [--inline]
pxd link create <path> [--expires 7d|24h|<RFC3339>] [--password-stdin]
pxd ui
pxd update [--version vX.Y.Z] [--check] [--json]
pxd --help
```

`pxd ui` is interactive only: it requires stdin and stdout to be terminals and
exits `2` otherwise. It never produces a TUI result on stdout, and it refuses
`--json`; it is not part of the scriptable contract. Bare `pxd` opens the same UI
only when both ends are TTYs and neither `--json` nor `--plain` is set;
otherwise it prints help.

- `pxd` with no arguments prints help (and opens the TUI when stdin and stdout
  are both terminals and neither `--json` nor `--plain` is set).
- `pxd version` reports version/commit/build date injected with `-ldflags`.
- `pxd config show` prints the resolved profile, drive URL and auth URL plus
  the source of each value (`flag`, `env`, `file`, `default`).
- `pxd config path` prints the config file path. The file need not exist.
- `pxd login` authenticates and stores the session. `pxd login --with-token`
  stores a Drive personal access token instead (see below).
- `pxd logout` revokes the session and deletes local credentials.
- `pxd whoami` shows the user, credential source and token expiry, and verifies
  that Personax Drive accepts the token.

### doctor

```sh
pxd doctor --json
```

```json
{"ok":true,"healthy":true,"checks":[{"name":"config","ok":true,"detail":"profile=default drive_url=https://… (default) auth_url=https://… (default) file=/home/ci/.config/personax/cli.toml (missing)"},{"name":"drive_health","ok":true,"detail":"https://…/health is reachable"},{"name":"auth_health","ok":true,"detail":"https://…/health is reachable"},{"name":"credentials","ok":true,"detail":"source=env user=alice"},{"name":"credentials_valid","ok":true,"detail":"auth /auth/me and drive /api/v1/me accepted the token"},{"name":"credential_store","ok":true,"detail":"file"}]}
```

`pxd doctor` always prints one complete report and never prompts. `"ok"`
mirrors `"healthy"`. The exit code is the most severe failing check: `3` for
credentials, `7` for an unreachable server, `1` otherwise, `0` when all pass.
Because the report *is* the result, the usual error line/envelope is suppressed
so `--json` still emits exactly one object.

### update

```sh
pxd update --check --json
pxd update --json
pxd update --version v1.2.3 --json
```

```json
{"ok":true,"current":"v1.2.0","latest":"v1.3.0","update_available":true}
{"ok":true,"current":"v1.2.0","latest":"v1.3.0","updated":true,"path":"/home/alice/.local/bin/pxd"}
```

- The latest version is resolved **without the GitHub API**: `pxd` requests
  `https://github.com/novaladip/pxd/releases/latest` with redirects disabled and
  reads the `…/tag/vX.Y.Z` from `Location`. No token, no rate limit.
  `PXD_UPDATE_BASE` overrides the base URL (mirrors, tests).
- `--check` never downloads: it only compares versions and exits `0` (even when
  an update is available).
- Otherwise the archive for this OS/architecture and `checksums.txt` are
  fetched, the SHA-256 is verified, and the running binary is replaced
  atomically (a temporary file next to it is renamed over it). A checksum
  mismatch aborts with `CHECKSUM_MISMATCH` (exit `1`) and leaves the old binary
  untouched.
- Packaged yourself with Homebrew (`/Cellar/`) or Scoop (`…/scoop/apps/…`)?
  `pxd` refuses with `MANAGED_INSTALL` (exit `2`) and names the command to run
  (`brew upgrade pxd`, `scoop update pxd`).
- Development builds (`dev`, `…-dirty`, or not `vMAJOR.MINOR.PATCH`) refuse to
  self-update with `DEV_BUILD` (exit `2`) unless `--version` is given; `--check`
  still reports `update_available` when the latest release parses.
- Network failures are exit `7`; a missing release asset is exit `4`.

`pxd` also prints, on **stderr only**, at most once per 24 h:

```
A new pxd version is available: v1.2.0 → v1.3.0. Run `pxd update` (or your package manager).
```

The check runs in the background with a 1 s budget and never delays or fails a
command; it is skipped entirely for `pxd update`, development builds, `--json`,
`--quiet`, `--plain`, non-TTY output and when `PXD_NO_UPDATE_CHECK=1` is set.
The result is cached in `$XDG_CACHE_HOME/personax/update-check.json`
(`~/.cache/personax/` fallback).

### ls

```sh
pxd ls /example/myapp --json
```

```json
{"ok":true,"path":"/example/myapp","items":[{"id":"…","name":"app-1.4.0.apk","type":"file","size":48213344,"content_digest":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","updated_at":"2026-11-09T10:00:00Z","path":"/example/myapp/app-1.4.0.apk"},{"id":"…","name":"builds","type":"folder","size":1024,"content_digest":null,"updated_at":"2026-11-09T09:00:00Z","path":"/example/myapp/builds"}],"total":2}
```

- Every page is fetched (100 per request), so the listing is complete.
- A file path prints that single node as the only item.
- `size` is the file size or a folder's recursive size; it can be `null` when
  the API does not load sizes.
- `content_digest` is the file's Content digest: the SHA-256 of its stored
  bytes as Drive worked it out, 64 hex characters. The key is always present;
  it is `null` for a folder and for a file whose digest Drive has not worked
  out yet. Only `--json` shows it.
- `mime_type` is never emitted: the node API does not expose a content type.
  The MIME type is only known to `pxd upload`, where it is chosen locally.
- Human output: folders get a trailing `/`. `-l` adds size, modified time and
  type. Plain (non-TTY) output is names only, or four tab-separated columns
  (`name`, `size`, `modified`, `type`) with `-l`, and no header.
- `--sort`/`--order`/`--type`/`-q` are passed to the server, which sorts and
  pages consistently. `q` is a case-insensitive substring match.
- `--all` includes entries whose name starts with `.` (hidden by default).
  Temp files created by `--on-conflict=overwrite` start with `.pxd-tmp-`.

### search

```sh
pxd search app --json
pxd search sunset --limit 10
```

```json
{"ok":true,"query":"app","items":[{"id":"…","name":"app-1.4.0.apk","type":"file","size":48213344,"updated_at":"2026-11-09T10:00:00Z","path":"/example/myapp/app-1.4.0.apk"}],"total":1}
```

- Searches the caller's whole drive by name. Matching is a case-insensitive
  substring match; `%` and `_` are literal characters. Leading and trailing
  whitespace is trimmed, and the query must then be 1–200 characters.
- The server ranks exact name matches first, then names that start with the
  query, then any other match; within a rank folders come before files, then the
  most recently updated. Trashed nodes, including a trashed folder's whole
  subtree, are excluded.
- `--limit` is `1..50` (default `20`). Search is a capped quick look, not a
  paginated listing: `total` is the number of hits returned.
- `path` is the full path including the hit itself; it is derived from the
  server's ancestor breadcrumbs. Plain (non-TTY) and human output print one full
  path per line, with a trailing `/` on folders.

### tree

```sh
pxd tree /docs --json
pxd tree /docs --depth 1
```

```json
{"ok":true,"path":"/docs","tree":{"id":"…","name":"docs","type":"folder","size":5,"path":"/docs","children":[{"id":"…","name":"a.txt","type":"file","size":2,"path":"/docs/a.txt"}]}}
```

- Recursive; every page of every folder is fetched. Children are sorted by name.
- `--depth N` limits how many levels below the path are shown. `0` prints only
  the path, `1` its direct children; the default is unlimited.
- Human terminals get box-drawing characters (`├──`, `└──`); plain/non-TTY
  output is indented by two spaces per level with no escape sequences.
- A file path prints the file as a single node with no `children`.

### stat

```sh
pxd stat /example/myapp/app-1.4.0.apk --json
```

```json
{"ok":true,"id":"…","parent_id":"…","name":"app-1.4.0.apk","type":"file","size":48213344,"content_digest":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad","created_at":"2026-11-09T09:59:00Z","updated_at":"2026-11-09T10:00:00Z","path":"/example/myapp/app-1.4.0.apk"}
```

`content_digest` is the file's Content digest (the SHA-256 of its stored bytes
as Drive worked it out). It is always present, and `null` for a folder and for a
file whose digest Drive has not worked out yet; plain output prints
`content_digest: -` then. `last_accessed_at` is present once the node has been
read. The drive root cannot be stat-ed (`INVALID_PATH`).

### mkdir

```sh
pxd mkdir /example/myapp --json
pxd mkdir -p /example/myapp/releases --json
```

```json
{"ok":true,"node_id":"…","path":"/example/myapp","created":true}
```

Without `-p` the parent must exist (`PATH_NOT_FOUND`, exit 4) and an existing
name is a conflict (`NODE_NAME_EXISTS`, exit 5). With `-p` every missing folder
is created and an existing path succeeds with `"created": false`. Losing a race
with another client that created the same folder is not an error: `pxd` re-reads
the folder and continues.

### upload

```sh
pxd upload [-p] [-r] [--name NAME] [--on-conflict MODE] [--if-changed] \
  <local...> <remote-dir>
```

The last argument is the destination folder; with `-p` it is created when
missing, otherwise it must already exist. `--name` requires exactly one local
file (not a directory). Local arguments are validated before any bytes are sent:
a missing, unreadable, empty or non-regular file fails up front.

Single file (`--json`):

```json
{"ok":true,"node_id":"…","path":"/example/myapp/app-1.4.0.apk","name":"app-1.4.0.apk","size":48213344,"mime_type":"application/vnd.android.package-archive","skipped":false,"replaced":"…"}
```

Several files (`--json`), one object per file:

```json
{"ok":true,"files":[{"node_id":"…","path":"/a/one.txt","name":"one.txt","size":3,"mime_type":"text/plain; charset=utf-8","skipped":false}],"uploaded":1,"skipped":0}
```

- `reason` appears when `skipped` is true: `"exists"` (`--on-conflict=skip`) or
  `"unchanged"` (`--if-changed`). It also appears on a file that **was**
  uploaded (`"skipped":false`) when `--if-changed` sent it because Drive has no
  Content digest for the existing file: `"remote digest unavailable"`.
  Otherwise the key is absent.
- `replaced` is the id of the node that `--on-conflict=overwrite` moved to the
  trash.
- `--name` is applied to the single uploaded file; otherwise the remote name is
  the local base name.
- `-r` recreates the directory tree, including empty directories. Without `-r`
  a directory argument is a usage error.
- `-j N` uploads up to N files at once (default 4, maximum 16). Directories are
  created before any file is sent. Results keep command order regardless of
  completion order. The command stops at the first failure, cancels the rest,
  and the failure's `details.completed` lists the files that were handled:
  ```json
  {"ok":false,"error_code":"UPLOAD_NAME_EXISTS","message":"File name already exists","details":{"status":409,"completed":[{"node_id":"…","path":"/a/one.txt","name":"one.txt","size":3,"mime_type":"text/plain; charset=utf-8","skipped":false}]}}
  ```

#### --on-conflict

| Mode | Behaviour |
| --- | --- |
| `fail` (default) | Exit `5` with the server's code (`UPLOAD_NAME_EXISTS` / `NODE_NAME_EXISTS`). Nothing is written. |
| `skip` | Do not upload. Result has `"skipped":true,"reason":"exists"`, exit `0`. |
| `rename` | Upload as `name (1).ext`, `name (2).ext`, … — the first free name. |
| `overwrite` | Upload under `.pxd-tmp-<8 hex>-<name>` in the same folder, trash the existing node, then rename the temporary node to the final name. The old version stays in the **trash** and remains restorable. |

Overwrite is safe by construction: the old file is never deleted before the new
node is fully completed. If the final rename fails, `pxd` restores the old node
and trashes the temporary one, then returns the error — the folder keeps exactly
the state it had. Overwriting a *folder* with a file is refused (`NODE_NAME_EXISTS`,
exit 5).

#### --if-changed

Compares Content digests: the SHA-256 of the local file against the Content
digest Drive reports for the existing file with the target name. Sizes are never
compared, so a file edited in place without changing its byte count is detected
as changed.

- Equal digests: the upload is skipped (`"skipped":true,"reason":"unchanged"`,
  exit 0). `node_id` is the existing node.
- Different digests: the file counts as changed and `--on-conflict` decides
  what happens. The default is `fail` (exit `5`), so pair `--if-changed` with
  `--on-conflict=overwrite` to replace a changed file:

  ```sh
  pxd upload notes.md /example --if-changed --on-conflict=overwrite --json
  ```

  ```json
  {"ok":true,"node_id":"…","path":"/example/notes.md","name":"notes.md","size":3,"mime_type":"text/markdown; charset=utf-8","skipped":false,"replaced":"…"}
  ```

- Drive has not worked out the existing file's Content digest
  (`"content_digest":null` in `pxd stat`): the file counts as changed too, and
  the result of the upload carries `"reason":"remote digest unavailable"`:

  ```json
  {"ok":true,"node_id":"…","path":"/example/notes.md","name":"notes.md","size":15,"mime_type":"text/markdown; charset=utf-8","skipped":false,"reason":"remote digest unavailable","replaced":"…"}
  ```

- No file with that name yet, or the name belongs to a folder: `--if-changed`
  has no effect and the upload proceeds as without it.

**Cost:** when the existing file has a Content digest, the local file is read
once, in full, to work out its SHA-256 before anything is sent. A retried
pipeline therefore reads each file again even when nothing is uploaded. Against
a Drive that reports no Content digests, `--if-changed` never skips.

To bring a whole folder up to date, use [`pxd sync`](#sync).

#### Upload mechanics (for troubleshooting)

1. `POST /api/v1/uploads` creates a session; `UPLOAD_TOO_LARGE` and
   `QUOTA_EXCEEDED` (both exit 6) are reported here, before any bytes are sent.
   The server picks the protocol in `mode`: `single` for smaller files,
   `multipart` at or above its threshold (512 MiB by default).
2. The bytes go straight to storage, never buffered in memory and never with
   a bearer token:
   - `single`: the file is streamed as `multipart/form-data` to the presigned
     URL with a precomputed `Content-Length`. All `upload_fields` go first and
     the file part last, with the declared content type.
   - `multipart`: the file is cut into `part_size` parts, and each part's exact
     byte range is PUT to its own presigned URL, one part after another.
3. `POST /api/v1/uploads/:id/complete` creates the node (with the part list
   for a multipart session). `503 UPLOAD_COMMIT_INDETERMINATE` means the
   outcome is unknown and is retried.

Create-session and complete are retried up to 4 attempts with exponential
backoff and jitter on network errors, 429 (honouring `Retry-After`) and
502/503/504. A failed storage POST is retried with a **new** upload session,
because a presigned POST may be single-use. A failed multipart part is retried
against the same URL, so only that part is sent again; a part that runs out of
attempts ends the upload with `UPLOAD_PART_FAILED` (exit 7), and rerunning the
command starts the file over. Progress goes to stderr: a bar on a
TTY, a plain line at most every 2 s otherwise, nothing with `--json`/`--quiet`.

A pending session reserves the file's size against the storage quota. `pxd`
aborts every session it gives up on (a replaced retry, a failed or cancelled
upload), which releases the reservation at once. `QUOTA_EXCEEDED` carries
`quota_bytes`, `used_bytes`, `reserved_bytes`, `available_bytes` and
`requested_bytes` in `details`; a large `reserved_bytes` means pending uploads,
not stored files, hold the space. `UPLOAD_SESSION_UNSUPPORTED` (exit 1) means
the server answered with an upload protocol this `pxd` does not know: run
`pxd update`.

MIME types are chosen locally: an override table (`.apk` →
`application/vnd.android.package-archive`, `.aab` → `application/octet-stream`),
then `mime.TypeByExtension`, then content sniffing of the first 512 bytes, then
`application/octet-stream`. Zero-byte files cannot be uploaded (`EMPTY_FILE`,
exit 2).

### sync

```sh
pxd sync [--dry-run] [-j N] [--verify digest|download|none] \
  [--verify-timeout <duration>] <dir> <drive-folder>
```

Sync is a one-way copy of a local folder into a Drive folder that transfers only
the files whose contents differ. Contents are compared by Content digest (the
SHA-256 of the local file against the Content digest Drive reports), never by
size. There is no size-only mode and no flag to turn the comparison off.

- Both arguments are folders. A `<dir>` that is a single file is a usage error
  (exit `2`) that points at `pxd upload --if-changed`; a `<dir>` that does not
  exist is `INVALID_LOCAL_PATH` (exit `2`). `<drive-folder>` follows the
  [path rules](#paths), including `id:<uuid>` and `/`; a file there is
  `NOT_A_FOLDER` (exit `2`). The local side is checked before any network use.
- **One-way, local to Drive.** A file that exists only on Drive is reported as
  `remote_only` and never changed or removed. There is no `--delete`.
- `--dry-run` prints the Sync plan and changes nothing on Drive: no folder is
  created and no file is uploaded or downloaded. It does list the Drive folder
  and read the local files that need comparing. It exits `0` even when the Sync
  plan lists `failed` paths.
- Without `--dry-run` the same Sync plan is carried out. The Drive folder and
  the subfolders the transferred files need are created; an empty local folder
  is not created on Drive, and a Sync that transfers nothing creates nothing.
- An update replaces the file the way `--on-conflict=overwrite` does: the old
  file goes to the **trash**, where it stays restorable, and the new one gets a
  new node id. Trashed files still count towards the storage quota, and
  `pxd sync` never empties the trash; `totals.trashed_bytes` says how much the
  updates sent there.
- `-j N` transfers up to N files at once (default 4, maximum 16).
- One file failing does not stop the others. Only refused credentials or an
  interrupt stop a Sync early.
- **No local state.** Nothing is remembered between runs: no progress file and
  no cache of digests. To retry, run the same command again; only the files
  still missing or different are transferred.

#### Outcomes

Every path gets exactly one `outcome`:

| Outcome | Meaning | `reason` |
| --- | --- | --- |
| `created` | Not on Drive yet; uploaded. | — |
| `updated` | On Drive with different contents, or with a Content digest Drive has not worked out yet; uploaded, the old file trashed. | `remote digest unavailable` in the second case |
| `skipped` | Same Content digest; nothing is sent. | — |
| `ignored` | A local path left out of the Sync. It does not fail the Sync. | `matched .pxdignore`, `empty file`, `not a regular file` (symlinks and special files) |
| `remote_only` | Exists only on Drive; never touched. | — |
| `failed` | Not transferred. | see below |

`failed` reasons known from the Sync plan, so a dry run shows them too:

- `file locally, folder on Drive` and `folder locally, file on Drive`: a type
  clash. Drive is left untouched for that path. The second is reported on the
  folder's own path (with `"size":null`), and every local file below it is
  `failed` with `parent folder is a file on Drive`.
- `cannot read local file: <what the system said>`.

A real run adds:

- the message of the error that failed the upload, for example
  `server returned HTTP 503 Service Unavailable`;
- `cannot create folder <path>: <error>` for a file whose Drive folder could
  not be created;
- `not attempted`: the Sync stopped before this file's turn, and Drive is
  unchanged for the path;
- `interrupted`: the file was being transferred when the Sync stopped, and
  Drive keeps what it had.

The outcome of a real run is what was really done: when Drive changed after the
Sync plan was built, a planned `created` can come out `updated`, and the
reverse.

#### .pxdignore

`.pxdignore` uses gitignore syntax (including `!` negation and `dir/` rules)
and is read **only from the root of `<dir>`**. A `.pxdignore` in a subfolder is
a plain file with no rules. The root `.pxdignore` itself is always part of the
Sync, whatever its rules say. A file under an excluded folder is listed as
`ignored`, not dropped from the report.

#### Verification

A real run puts every transferred file (`created` or `updated`) through
verification and records the result in the separate `verification` field. The
outcome stays `created` or `updated`.

| `verification` | Meaning |
| --- | --- |
| `verified` | What Drive holds has the SHA-256 of the file that was sent. |
| `unverified` | That could not be established; `reason` says why. |
| `mismatch` | What Drive holds differs from the file that was sent. |
| `null` | Not put through verification: the file was not transferred, the run is a dry run, or `--verify=none`. |

`--verify` chooses the proof:

| Mode | Behaviour |
| --- | --- |
| `digest` (default) | Wait for Drive to report the Content digest of each new file and compare it with the SHA-256 of the file sent. No file is downloaded. A file with no Content digest in time is `unverified`. |
| `download` | Download each transferred file and compare its SHA-256. Nothing is written to disk and no Content digest from Drive is needed, but every transferred byte is downloaded once. Used only when asked for: never as a fallback when a Content digest does not arrive. |
| `none` | Skip verification. `verification` is `null` and the exit code never becomes `8`. |

`--verify-timeout` (default `2m`, any Go duration such as `30s` or `5m`) bounds
the wait of `--verify=digest` for the **whole Sync**, counted from the last
finished upload, not per file. Only the files still without a Content digest are
asked about again, after 1 s, then twice as long each time up to 5 s. `0` does
not wait: each file is looked at once. It does not apply to
`--verify=download`. A negative value, like an unknown `--verify`, is a usage
error (exit `2`) before any network use.

Reasons for `unverified`:

- `Drive reported no Content digest within 2m0s of the last upload` (the
  duration is the `--verify-timeout`);
- `Drive has not reported a Content digest yet` (`--verify-timeout=0`);
- `cannot read the file's Content digest: <error>`;
- `download failed: <error>` (`--verify=download`);
- `verification interrupted`.

Reasons for `mismatch`:

- `Drive reports Content digest <hex>, the file sent has <hex>`;
- `the downloaded file has SHA-256 <hex>, the file sent has <hex>`
  (`--verify=download`).

#### JSON

`--json` emits exactly one object, with the same shape for a dry run, a real
run that succeeded and a real run that did not:

```sh
pxd sync /home/ci/work /models/latest --dry-run --json
```

```json
{"ok":true,"dry_run":true,"source":"/home/ci/work","destination":"/models/latest","files":[{"path":"gone.md","outcome":"remote_only","size":13,"verification":null,"reason":null},{"path":"new.md","outcome":"created","size":3,"verification":null,"reason":null},{"path":"notes.md","outcome":"updated","size":3,"verification":null,"reason":null},{"path":"pending.md","outcome":"updated","size":4,"verification":null,"reason":"remote digest unavailable"}],"totals":{"created":{"count":1,"bytes":3},"updated":{"count":2,"bytes":7},"skipped":{"count":0,"bytes":0},"ignored":{"count":0,"bytes":0},"remote_only":{"count":1,"bytes":13},"failed":{"count":0,"bytes":0},"trashed_bytes":25}}
```

The real run of the same tree differs only in `dry_run` and in the
`verification` of the transferred files:

```sh
pxd sync /home/ci/work /models/latest --json
```

```json
{"ok":true,"dry_run":false,"source":"/home/ci/work","destination":"/models/latest","files":[{"path":"gone.md","outcome":"remote_only","size":13,"verification":null,"reason":null},{"path":"new.md","outcome":"created","size":3,"verification":"verified","reason":null},{"path":"notes.md","outcome":"updated","size":3,"verification":"verified","reason":null},{"path":"pending.md","outcome":"updated","size":4,"verification":"verified","reason":"remote digest unavailable"}],"totals":{"created":{"count":1,"bytes":3},"updated":{"count":2,"bytes":7},"skipped":{"count":0,"bytes":0},"ignored":{"count":0,"bytes":0},"remote_only":{"count":1,"bytes":13},"failed":{"count":0,"bytes":0},"trashed_bytes":25}}
```

- `source` is the absolute local path; `destination` is the canonical Drive
  path.
- `files` has one entry per path, relative to `<dir>` with `/` separators and
  sorted by path. Every key is always present. An empty `<dir>` gives
  `"files":[]`.
- `size` is the local file's size in bytes; for `remote_only` it is the size
  Drive reports. It is `null` only where there is no file size to give.
- `reason` explains the outcome. For a transferred file whose outcome needs no
  explanation it explains an `unverified` or `mismatch` verification instead;
  otherwise it is `null`. An `updated` file with
  `"reason":"remote digest unavailable"` keeps that reason even when it ends
  `unverified`.
- `totals` has `count` and `bytes` for each of the six outcomes, always all
  six. `trashed_bytes` is the size of the Drive files that updates replace: in
  a dry run what a real run would send to the trash, in a real run what that
  run did send there.

A Sync that is **incomplete** (at least one path `failed` in a real run) has
`"ok":false` and adds the three keys of the failure envelope. Every path keeps
its real outcome, so the files that completed are still listed:

```json
{"ok":false,"dry_run":false,"source":"/home/ci/work","destination":"/models/latest","files":[{"path":"a.txt","outcome":"failed","size":3,"verification":null,"reason":"server returned HTTP 503 Service Unavailable"},{"path":"notes.md","outcome":"updated","size":3,"verification":"verified","reason":null},{"path":"same.md","outcome":"skipped","size":4,"verification":null,"reason":null}],"totals":{"created":{"count":0,"bytes":0},"updated":{"count":1,"bytes":3},"skipped":{"count":1,"bytes":4},"ignored":{"count":0,"bytes":0},"remote_only":{"count":0,"bytes":0},"failed":{"count":1,"bytes":3},"trashed_bytes":3},"error_code":"SERVER_ERROR","message":"Sync incomplete: 1 path failed: a.txt: server returned HTTP 503 Service Unavailable","details":{"failed":1,"path":"a.txt","status":503}}
```

`error_code` and the exit code are those of the cause: the error that stopped
the Sync, or else that of the first `failed` path in path order. `details`
keeps the cause's own details and adds `failed` (how many paths failed) and,
when the cause belongs to one path, `path`. When transferred files are also not
proven, `details` counts them in `unverified` and `mismatch`.

A Sync that transferred everything but is **not proven Verified** has
`"ok":false` with `SYNC_NOT_VERIFIED` (exit `8`). `details` has the `unverified`
and `mismatch` counts and the `path` and `reason` of the first such file in path
order:

```json
{"ok":false,"dry_run":false,"source":"/home/ci/work","destination":"/models/latest","files":[{"path":"a.txt","outcome":"created","size":3,"verification":"unverified","reason":"Drive reported no Content digest within 2m0s of the last upload"},{"path":"gone.md","outcome":"remote_only","size":13,"verification":null,"reason":null},{"path":"notes.md","outcome":"updated","size":3,"verification":"unverified","reason":"remote digest unavailable"}],"totals":{"created":{"count":1,"bytes":3},"updated":{"count":1,"bytes":3},"skipped":{"count":0,"bytes":0},"ignored":{"count":0,"bytes":0},"remote_only":{"count":1,"bytes":13},"failed":{"count":0,"bytes":0},"trashed_bytes":3},"error_code":"SYNC_NOT_VERIFIED","message":"Sync not Verified: 2 files not proven (2 unverified): a.txt: Drive reported no Content digest within 2m0s of the last upload","details":{"mismatch":0,"path":"a.txt","reason":"Drive reported no Content digest within 2m0s of the last upload","unverified":2}}
```

A failure **before the Sync plan exists** (a usage error, a `<drive-folder>`
that is a file, refused credentials, a Drive folder that cannot be listed) is
the ordinary [failure envelope](#failure-envelope), without `files` or `totals`.

#### Exit codes

| Code | Meaning for `pxd sync` |
| --- | --- |
| `0` | A dry run that built its Sync plan, whatever it lists. A real run in which every `created` and `updated` file was transferred and none is `unverified` or `mismatch`. |
| `8` | Everything was transferred, but at least one file is `unverified` or `mismatch` (`SYNC_NOT_VERIFIED`). Run the same command again: a `mismatch` file is sent again, and an `unverified` file is `skipped` once Drive reports a matching Content digest. |
| other | The Sync is incomplete; the code is that of the cause. `5` (`NODE_NAME_EXISTS`) for a type clash, `7` for a network failure, `6` for `UPLOAD_TOO_LARGE` / `QUOTA_EXCEEDED`, `3` for refused credentials, `2` (`INVALID_LOCAL_PATH`) for a local file that cannot be read. |

When a path failed **and** a transferred file is not proven, the exit code is
that of the failed transfer, not `8`; the transferred files still show their
verification.

#### Human and plain output

One line per path, then a title line and the totals, on stdout. A real run that
put files through verification adds the three verification counts:

```
created a.txt (3 B, unverified: Drive reported no Content digest within 2m0s of the last upload)
skipped same.md (4 B)
Sync /home/ci/work -> /models/latest
created 1 (3 B), updated 0 (0 B), skipped 1 (4 B), ignored 0 (0 B), remote_only 0 (0 B), failed 0 (0 B), to trash 0 B, verified 0, unverified 1, mismatch 0
```

A dry run is titled `Sync plan (dry run, nothing changed) <dir> -> <drive-folder>`.
On a failure the same report goes to stdout and `error: <message>` to stderr.
Upload progress goes to stderr, and so does one line saying how long
`--verify=digest` may wait for Content digests; neither is printed with
`--json` or `--quiet`.

#### Limits

- One-way, local to Drive. There is no Drive-to-local Sync and no `--delete`:
  `remote_only` files are never touched.
- Trashed files still count towards the storage quota, and `pxd sync` never
  empties the trash. Repeated updates of large files fill it; empty it yourself
  with `pxd trash empty --yes` when the old versions are no longer needed.
- `.pxdignore` is read only at the root of `<dir>`.
- Empty files and symlinks (and other special files) cannot be transferred:
  they are `ignored` with a reason. Empty local folders are not created.
- Against a Drive that reports no Content digests, every file that already
  exists on Drive is `updated` (`remote digest unavailable`) and uploaded again
  on every run, and under the default `--verify=digest` every transferred file
  ends `unverified`, so the run exits `8`. `--verify=download` can still prove
  the transferred files there, at the cost of downloading them.
- Renames are not detected, two Syncs into the same Drive folder at the same
  time are not guarded against, and an interrupted upload starts that file over
  on the next run.

### download

```sh
pxd download [-r] [-j N] [--on-conflict fail|skip|overwrite|rename] \
  <remote...> <local>
```

The last argument is the local destination:

- an existing directory: every remote lands inside it under its own name;
- a path that does not exist, with exactly one remote **file**: that path is the
  local file;
- with more than one remote, or any folder, a directory is used (created when
  missing) and each remote is placed inside under its name. A folder requires
  `-r`.

Bytes are fetched from the presigned storage URL with a **plain** client (no
bearer token) into `<local>.part`, fsynced and then renamed into place. A `.part`
left by an interrupted run is resumed with `Range` when storage answers `206`; a
`200` answer restarts from zero. A storage `403` means the presigned URL expired
and `pxd` fetches a fresh one exactly once. The final size is verified against
the node; a mismatch fails with `DOWNLOAD_SIZE_MISMATCH` (exit 1) and removes
the usable part.

Single file (`--json`):

```json
{"ok":true,"node_id":"…","path":"/example/app.apk","local_path":"/tmp/app.apk","size":48213344,"skipped":false}
```

Several files (`--json`):

```json
{"ok":true,"files":[{"node_id":"…","path":"/a/one.txt","local_path":"/tmp/one.txt","size":3,"skipped":false}],"downloaded":1,"skipped":0}
```

- `--on-conflict` applies to an existing **local** file:
  `fail` (default) exits `5` with `LOCAL_FILE_EXISTS`; `skip` reports
  `"skipped":true,"reason":"exists"`; `overwrite` replaces it only after the new
  file is complete; `rename` writes `name (1).ext`, `name (2).ext`, ….
- `-r` recreates the remote tree, including empty directories. Directories are
  created before any file is fetched. A folder without `-r` is `IS_A_DIRECTORY`
  (exit 2).
- `-j N` downloads up to N files at once (default 4, maximum 16). Results keep
  command/listing order. The first failure cancels the rest; the failure's
  `details.completed` lists the files already handled.
- Progress: an aggregate bar on a TTY, per-file lines in plain mode, nothing
  with `--json`/`--quiet`.

### mv

```sh
pxd mv /example/old.apk /archive
pxd mv /example/app.apk /archive/app-1.4.0.apk
```

- All sources are resolved before anything moves. The destination must be a
  folder; a file destination is `NOT_A_FOLDER` (exit 2).
- With one source and a destination that does not exist but whose parent folder
  does, `mv` moves **and renames**, like unix `mv`. If the rename fails the move
  is rolled back and the tree keeps its previous state.
- Moving a node into itself or into one of its descendants is exit `2`
  (`NODE_MOVE_INTO_SELF` / `NODE_MOVE_INTO_DESCENDANT`).
- Single (`--json`):

  ```json
  {"ok":true,"node_id":"…","from":"/example/app.apk","path":"/archive/app.apk"}
  ```

- Several sources (`--json`):

  ```json
  {"ok":true,"moves":[{"node_id":"…","from":"/a/x","path":"/b/x"}],"moved":1}
  ```

### rename

```sh
pxd rename /example/app.apk app-1.5.0.apk --json
```

```json
{"ok":true,"node_id":"…","from":"/example/app.apk","path":"/example/app-1.5.0.apk","name":"app-1.5.0.apk"}
```

The new name must be one path segment: no `/`, not `.` or `..`, at most 255
characters. The node stays in the same folder; an existing name there is exit
`5` (`NODE_NAME_EXISTS`).

### rm

```sh
pxd rm /example/old.txt
pxd rm -r /example/old-folder
pxd rm --permanent --yes /example/old.txt
```

Without flags `rm` moves nodes to the **trash**. A folder requires `-r`, like
unix; without it the command exits `2` with `IS_A_DIRECTORY`.

`--permanent` first trashes and then permanently deletes the node, its
descendants and their stored objects. That is irreversible:

- off a terminal it requires `--yes`, otherwise it exits `2` with
  `CONFIRMATION_REQUIRED` **before any network use**;
- on a terminal it asks with a confirm prompt.

Single (`--json`):

```json
{"ok":true,"node_id":"…","path":"/example/old.txt","permanent":false}
```

`--permanent` adds `"deleted_nodes":N,"deleted_objects":N`. Several paths use
`{"ok":true,"nodes":[{"node_id":"…","path":"…"}],"removed":N,"permanent":false}`.

### trash

```sh
pxd trash ls --json
pxd trash restore <id|name...> --json
pxd trash empty --yes --json
```

- `trash ls` lists every trashed node, most recently trashed first. Each item has
  `id`, `name`, `type`, `size`, `updated_at` and `deleted_at`.
- `trash restore` accepts ids and exact names. Names are resolved against the
  trash listing; a name shared by several trashed nodes is `AMBIGUOUS_NAME`
  (exit 2) with the candidate ids in `details.ids`. The server batch is
  all-or-nothing:

  ```json
  {"ok":true,"restored":[{"node_id":"…","name":"old.txt"}],"restored_count":1}
  ```

- `trash empty` permanently removes everything in the trash. It needs `--yes`
  off a terminal (`CONFIRMATION_REQUIRED`, exit 2, before any network use) and
  asks on a terminal.

  ```json
  {"ok":true,"deleted_nodes":2,"deleted_objects":2}
  ```

### url

```sh
pxd url /example/app.apk
pxd url /example/app.apk --inline --json
```

```json
{"ok":true,"url":"https://…/presigned…","expires_at":"2026-11-16T10:00:00Z"}
```

Prints a short-lived presigned download URL for a file (folders are `NOT_A_FILE`,
exit 2). Human/plain stdout is the bare URL so `curl "$(pxd url /file)"` works;
`--inline` signs `Content-Disposition: inline` for previews. The URL expires:
fetch a new one rather than caching it.

### link create

```sh
pxd link create /example/myapp/app-1.4.0.apk --expires 7d --json
printf '%s\n' "$LINK_PASSWORD" | pxd link create /docs --expires 24h --password-stdin --json
```

```json
{"ok":true,"id":"…","url":"https://personax-drive.cotc.dev/s/…","expires_at":"2026-11-16T10:00:00Z","has_password":false}
```

- `--expires` accepts `d`/`w` suffixes (`7d`, `2w`), any Go duration (`24h`,
  `90m`), or a future RFC3339 timestamp. Omit it for a link that never expires
  (`"expires_at":null`).
- `--password-stdin` reads the first line of stdin. There is deliberately **no
  `--password` flag** (it would leak through `ps` and shell history); an empty
  stdin is a usage error.
- **The `url` is shown once and cannot be retrieved again** — store it if you
  need it later.

### Personal access tokens

Personal access tokens are the recommended credential for agents and CI: they
are long-lived, do not rotate, and can be revoked individually. Drive issues
and checks them; `pxd` has no command to manage them.

- Create, list and revoke them in Drive web under **Account → Personal access
  tokens**. The secret (`pxdpat_…`) is shown once and cannot be retrieved
  again. Expiry is 30, 90 or 365 days, or never.
- A token works on Drive files, folders, uploads and share links. It does not
  work for Moments, folder sharing with other people, or admin features; those
  commands answer `403 PAT_NOT_ALLOWED`.
- Signing out everywhere or changing your password does not revoke a token;
  revoke it in Drive web.
- Tokens from Personax Auth (`pxpat_…`) no longer work. `pxd` names them as
  obsolete and exits `3` (`PAT_INVALID`); create a new one in Drive web.
- To keep a token on a machine instead of setting `PXD_TOKEN` each time, store
  it with `pxd login --with-token`. On a terminal it asks for the token; off a
  terminal it reads the first line of stdin:

  ```sh
  printf '%s\n' "$TOKEN" | pxd login --with-token --json
  ```

  `pxd` checks the token against Drive first and stores nothing if Drive
  refuses it (exit `3`, `PAT_INVALID`). It replaces any stored session for the
  profile, like a password login, and later commands use it with `source`
  `pat`. `PXD_TOKEN` and `PXD_USERNAME/PXD_PASSWORD` still take precedence.
- `pxd logout` cannot revoke a PAT. With `PXD_TOKEN` set it points at Drive
  web and exits `2`. With a token stored by `pxd login --with-token` it deletes
  it from this machine and warns that the token still works until revoked in
  Drive web.

## Credential sources

Resolution order, **first match wins**:

1. `PXD_TOKEN` — a Drive personal access token (`pxdpat_…`). Sent as the
   bearer on every Drive request; Personax Auth is never called and nothing is
   written to disk. A 401 is final, not retried. The prefix is
   validated locally, so a malformed value exits `3` (`PAT_INVALID`) without a
   network call; an unknown, revoked or expired token also exits `3` with
   "personal access token is invalid, expired or revoked". This is the
   agent/CI path.
2. `PXD_USERNAME` + `PXD_PASSWORD` — logs in at startup and keeps the token
   pair **in memory only** (nothing is written to disk). The session is logged
   out best-effort when the command exits. Setting only one of the two is a
   usage error (exit `2`). Still supported, but not recommended for CI now that
   PATs exist.
3. A stored session for the active profile + auth URL (from `pxd login`), or a
   personal access token stored with `pxd login --with-token`.
4. Nothing available — exit `3` with `error_code: "NOT_LOGGED_IN"`. `pxd` never
   prompts outside `pxd login` in an interactive terminal.

`PXD_TOKEN`, `PXD_USERNAME` and `PXD_PASSWORD` apply to every command that needs
authentication. With `PXD_TOKEN`, `pxd whoami` reports only the user id (Auth
is not asked) and `access_expires_at` is empty. `pxd logout` with `PXD_TOKEN`
set exits `2` and points at Drive web.

### Storage

Sessions are keyed by **profile name + auth URL**, so pointing a profile at a
different auth server never reuses a token minted elsewhere.

`PXD_CREDENTIALS_STORE` selects the backend:

| Value | Behaviour |
| --- | --- |
| `auto` (default) | Try the OS keyring; fall back to the file store when it is unavailable (e.g. headless Linux without a Secret Service). |
| `keyring` | OS keyring only (service `personax-cli`). |
| `file` | `$XDG_CONFIG_HOME/personax/credentials/<key-hash>.json` (fallback `~/.config/personax/credentials/`). The directory is `0700`, files are `0600`, writes are atomic. |

The backend actually used is reported as `store` by `pxd login` and as `source`
by `pxd whoami`.

Refresh tokens rotate on every use, and presenting an old one revokes the whole
session. `pxd` therefore refreshes with an in-process single-flight lock plus a
cross-process `flock`; after taking the lock it re-reads the store and adopts a
pair another `pxd` process already rotated. A revoked or expired refresh token
deletes the stored record and exits `3` with a message telling you to run
`pxd login` (or set `PXD_TOKEN` for automation).

PATs do not rotate, so `PXD_TOKEN` needs no refresh, store or cross-process
lock.

## Global flags

| Flag | Effect |
| --- | --- |
| `--json` | Machine-readable JSON on stdout. Takes priority over other modes. |
| `--plain` | No colour, spinners or prompts. |
| `--quiet` | Suppress progress and log output. |
| `--verbose` | Verbose diagnostics on stderr. |
| `--profile <name>` | Select a configuration profile. |

## Configuration

Path: `$XDG_CONFIG_HOME/personax/cli.toml`, falling back to
`~/.config/personax/cli.toml`. A missing file is not an error.

With no config file, `pxd` uses production
(`https://personax-drive.cotc.dev`, `https://personax-auth.cotc.dev`). Example
profile for a local stack:

```toml
[profiles.local]
drive_url = "http://localhost:4000"
auth_url  = "http://localhost:4001"
```

Precedence: **flags > environment > config file > built-in defaults**.

Selecting a profile other than `default` that is not defined in the config file
is a usage error: exit code `2` with `error_code: "UNKNOWN_PROFILE"` and
`details.config_path` / `details.profile`. The `default` profile may be absent,
in which case built-in defaults apply.

| Setting | Flag | Environment | Default |
| --- | --- | --- | --- |
| Profile | `--profile` | `PXD_PROFILE` | `default` |
| Drive URL | — | `PXD_DRIVE_URL` | `https://personax-drive.cotc.dev` |
| Auth URL | — | `PXD_AUTH_URL` | `https://personax-auth.cotc.dev` |

## Current limitations

- Personal access tokens are managed only in Drive web; `pxd` just uses them.
- Interactive-TTY confirmations use a simple yes/no prompt; there is no
  `--dry-run` for `rm` or `trash empty`.
- `--if-changed` and `pxd sync` compare Content digests, which Drive works out
  after an upload. Until Drive reports one for a file (`"content_digest":null`),
  that file counts as changed and is uploaded again. `pxd download` does not use
  the Content digest: it checks only the final size (`DOWNLOAD_SIZE_MISMATCH`).
- `pxd sync` is one-way, local to Drive. It has no `--delete`, never empties the
  trash, detects no renames (a renamed file is `created` under the new name and
  `remote_only` under the old one), and does not guard against two Syncs
  running into the same Drive folder at once.
- Uploads and downloads are sequential per file with a bounded worker pool
  (`-j`). Large uploads are multipart, but not resumable: an interrupted upload
  starts over.
- The interactive TUI runs transfers three at a time (the CLI's `-j` default is
  four). Inline image previews need a Kitty-compatible terminal; set
  `PXD_TUI_NO_IMAGES=1` to disable them, `PXD_TUI_ASCII=1` for ASCII glyphs.
- The generated drive API client exists at `internal/driveapi`; `internal/driveapi/ops.go`
  wraps the parts the CLI uses with `internal/apierr` error mapping.
