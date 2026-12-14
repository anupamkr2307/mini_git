# MiniGit technical documentation

MiniGit is a local version control system for regular files. It records staged snapshots of a working directory in a `.mgit/` store and supports history, branches, checkout, merge, and reset. A Cobra CLI and a React dashboard expose the same Go engine. For build instructions and a first commit using your own folder, see the [quick start](README.md#quick-start).

## Architecture

```mermaid
flowchart LR
    Terminal["Terminal"] --> CLI["Cobra commands"]
    Browser["React dashboard"] --> HTTP["Go HTTP server and JSON API"]
    CLI --> Core["Repository engine"]
    HTTP --> Core
    Core --> Work["Working tree"]
    Core --> Metadata[".mgit metadata and objects"]
```

| Component | Responsibility |
| --- | --- |
| [Entry point](main.go) and [CLI](cmd/root.go) | Register commands, resolve the repository, hold its lock for the duration of each repository operation, and report failures to stderr. |
| [Repository discovery](pkg/core/repo.go) and [references](pkg/core/branch.go) | Initialize and locate `.mgit/`, validate paths and ref names, read or advance HEAD, and coordinate access. |
| [Staging](pkg/core/staging.go), [index](pkg/core/index.go), and [objects](pkg/core/object.go) | Capture file contents, calculate status, validate and serialize snapshots, and read commit objects and blobs. |
| [Commands](pkg/core/commands.go), [worktree transitions](pkg/core/worktree.go), and [merge engine](pkg/core/merge.go) | Interpret targets, walk commit history, reconcile snapshots, and restore files and metadata. |
| [HTTP server](pkg/api/server.go) and [UI-enabled entry point](ui.go) | Serve the embedded frontend and API on loopback for one repository per server process. |
| [React dashboard](web/src/App.tsx) and [typed API client](web/src/api.ts) | Display repository state, collect user actions, refresh after mutations, and poll for updates made through the CLI. |

All persisted state lives in the local filesystem. The working tree is the user’s ordinary directory, and the on-disk metadata is the shared source of state for the CLI and dashboard. Repository commands search upward for the nearest `.mgit/`. The `init` command creates metadata in the current directory. A running UI server keeps the repository root it resolved at startup.

## Repository format

```text
.mgit/
├── HEAD                  Symbolic branch reference or detached commit ID
├── index                 JSON object with a map of paths to staged blob IDs
├── objects/              Raw blobs and JSON commits, both addressed by ID
├── refs/
│   └── heads/
│       └── main          Text file with the branch tip’s commit ID
└── MERGE_HEAD             Incoming commit and unresolved paths during a merge
```

The initial `HEAD` contains `ref: refs/heads/main`. The `main` ref file appears when the first commit is written. A missing index is treated as empty. Repository operations can also create an `operation.lock/` directory and temporary files under `.mgit/`.

### Blobs and commits

A blob holds the exact bytes of a file. Staging streams those bytes into a temporary object and computes the SHA-1 object ID and a SHA-256 digest in the same pass. If an object with that ID already exists, MiniGit compares SHA-256 digests before reusing it. This lets different paths and revisions share a blob when their contents match. Restoration checks the blob’s SHA-1 checksum while copying it to a temporary file.

A commit stores its message, timestamp, zero or more parent IDs, and the complete map of repository-relative file paths to blob IDs. Its ID is the SHA-1 hash of the indented JSON representation with an empty `id` field. MiniGit then writes the JSON with the computed ID filled in. Reading a commit recalculates the checksum and validates the path map and parent IDs. The object format retains SHA-1 IDs for compatibility with earlier MiniGit repositories. They serve as local identifiers and checksums.

### Index and references

The index is a complete proposed snapshot, represented as `{"entries": {...}}`. Staging a deletion removes that path from the index. A ref is a plain-text pointer to a commit, so creating a branch copies a commit ID. A symbolic HEAD selects the ref to update on commit. A detached HEAD stores the commit ID directly and advances independently when a commit is made there. Branch names must be single path components, such as `experiment` or `feature-export`.

## Staging, status, and commits

`add <path>` first resolves the selected path relative to the calling directory. The HTTP endpoint accepts a batch of paths relative to the repository root. A directory is walked recursively, and the resulting blobs replace the selected portion of the index. Missing tracked files in that portion are removed from the index. The updated index is written after the batch has been processed. If a later path fails, blobs already written can remain as unreferenced objects.

`status` compares three views of the same repository to show which changes have been recorded or staged.

| Comparison | Reported state |
| --- | --- |
| HEAD snapshot against index | Staged additions, updates, and deletions |
| Index against working tree | Unstaged changes, including missing tracked files |
| Regular working-tree files absent from the index | Untracked paths |
| Paths recorded in `MERGE_HEAD` | Unresolved merge conflicts |

For example, edit a committed file from `A` to `B`, stage it, then edit it to `C`. A commit captures `B` from the index, while `C` remains an unstaged change. A normal commit requires a nonblank message and a changed index. The first commit has no parents, and subsequent normal commits have the current HEAD as their parent. Deleting and staging the last tracked file can produce a valid empty snapshot. The object is stored before the active ref or detached HEAD moves to it.

The CLI and dashboard display **first-parent history**, starting from the current revision. A merge still records both parents in its commit object. A branch name or full commit ID can be used as a checkout or reset target. The CLI prints short IDs for some operations, and `log` displays the full IDs.

## Checkout, reset, and file recovery

Checkout resolves the target, checks for an unresolved merge and staged or modified paths, then restores the target snapshot. A branch target switches the symbolic HEAD. A commit ID places HEAD in detached mode. Untracked files outside the paths being replaced remain in the working tree.

Checkout, merge, and hard reset use the same worktree updater. It validates the destination snapshot, identifies replacements and deletions, checks destinations and parent paths for collisions, and copies incoming blobs into temporary files with checksum verification. It then moves affected files under `.mgit/worktree-…/original/`, handles file-to-directory and directory-to-file transitions, and installs the verified files. The index is updated before the final ref or merge-state update.

If an operation fails after moving files, MiniGit attempts to restore the working tree. If the final metadata step fails, it also attempts to restore the prior index. A failed worktree rollback reports the location of any surviving backups. Metadata writes use temporary files and rename. The multi-file update relies on rollback for ordinary errors, so an interruption or power loss may require manual recovery.

| Reset mode | HEAD or active ref | Index | Working tree |
| --- | --- | --- | --- |
| `--soft` | Moves to target | Preserved | Preserved |
| `--mixed` (default) | Moves to target | Replaced with target snapshot | Preserved |
| `--hard` | Moves to target | Replaced with target snapshot | Restores target files and removes obsolete tracked or staged paths |

A hard reset can discard uncommitted work in tracked or staged paths. It preserves unrelated untracked files and refuses untracked collisions. During a merge, hard reset is the supported way to abandon the merge. Resetting to the pre-merge HEAD restores its tracked snapshot and clears the merge state.

## Three-way merge

MiniGit walks all parent links reachable from each branch tip. When the incoming tip is already reachable from HEAD, the branch is up to date. When HEAD is an ancestor of the incoming tip, the engine fast-forwards by restoring the incoming snapshot and advancing the current pointer. In both cases the existing commit graph is sufficient.

For diverged histories, MiniGit intersects the reachable sets and removes common commits that have a common child. The remaining candidate must be a single best merge base. The engine reports an error when there is no common ancestor or when multiple best bases remain.

The engine compares the blob IDs for each path in the union of the base and tip snapshots. A missing path participates as an absent value.

| Relationship | Result |
| --- | --- |
| Both tips agree | Keep the common value |
| Only the incoming tip differs from the base | Take the incoming value |
| Only HEAD differs from the base | Keep the HEAD value |
| Both tips differ from the base and from each other | Mark the path as conflicted |

If a chosen value is absent, the path is deleted from the merged snapshot. A clean divergent merge writes a commit whose first parent is the previous HEAD and whose second parent is the incoming tip.

During a conflict, the index includes changes that could be merged automatically. For a conflicted path, it preserves the HEAD version when one exists. The working tree contains text conflict markers for UTF-8 files without NUL bytes. For binary conflicts, it keeps the HEAD version when available and otherwise keeps the incoming file. `MERGE_HEAD` records the incoming commit and unresolved paths. For text conflicts it also records the generated marker blob ID, so staging an unchanged marker file is rejected.

Resolve each path in the working tree, then stage the replacement or deletion. Commit becomes available after the unresolved list is empty, and the resulting commit includes both parents. Checkout and further merges are blocked while this merge is in progress.

## Local server and dashboard

`go build -tags ui -o mgit .` includes the entry point that embeds `web/dist/`. Vite produces the bundle from the React and TypeScript source. At runtime, the Go executable serves the assets and JSON API on IPv4 loopback, defaulting to `127.0.0.1:8080`. Use `ui --port <port>` for another port. A CLI-only build omits the embedded bundle.

The dashboard gets working-tree status, branches, and first-parent history through `GET /api/overview`. It polls every three seconds when idle, refreshes after actions, and uses request IDs to keep stale responses from replacing newer state. It filters history by message or ID prefix in the browser. Both successful operations and errors trigger a refresh, which lets the dashboard display the new conflict state after a merge returns an error.

### Coordination and request handling

CLI repository commands and HTTP API handlers acquire an exclusive directory lock at `.mgit/operation.lock`. The server also serializes API requests with a mutex. An existing lock causes the competing operation to return a repository-busy error. The server holds the repository lock while assembling an overview, which makes its status, branch list, and history consistent with one another across MiniGit operations. External editor writes are outside that lock.

The server checks the request host and, when supplied, the browser origin and fetch-site headers. Mutating endpoints require JSON bodies limited to 1 MiB and reject unknown fields or extra JSON values. Filesystem access is rooted in the repository, with path and object-ID validation. Tracking is limited to regular files, and path access rejects symlink components. If a process is interrupted and leaves a stale lock, close the MiniGit processes and inspect any worktree backup directory before removing the stale lock directory.

### API reference

Read endpoints return JSON. Successful mutations return HTTP 200 with an empty body. Errors return text. An operation rejected by the engine, including a conflicted merge or busy repository, returns HTTP 409. Invalid JSON, oversized bodies, and incorrect content types return 400, 413, and 415, respectively.

| Method and path | Request or response |
| --- | --- |
| `GET /api/overview` | `name`, `status`, `branchList`, and `log` in one response |
| `GET /api/status` | `staged`, `modified`, `untracked`, `currentBranch`, `headCommit`, `merging`, and `conflicts` |
| `GET /api/branch` | A `branches` array and the `current` branch name |
| `GET /api/log` | First-parent entries containing `id`, `message`, `timestamp`, and `parents` |
| `POST /api/add` | `{"paths":["notes.md"]}` |
| `POST /api/commit` | `{"message":"Update notes"}` |
| `POST /api/branch` | `{"name":"experiment"}` |
| `POST /api/checkout` | `{"target":"experiment"}` |
| `POST /api/merge` | `{"targetBranch":"experiment"}` |
| `POST /api/reset` | `{"mode":"mixed","target":"main"}`. The mode must be `soft`, `mixed`, or `hard`. |

With `mgit ui` running on the default port, the following commands inspect the repository and stage an existing file relative to its root.

```sh
curl http://127.0.0.1:8080/api/overview
curl --fail-with-body http://127.0.0.1:8080/api/add \
  -H 'Content-Type: application/json' \
  -d '{"paths":["notes.md"]}'
```

## Development, verification, and limits

For frontend development, start an embedded-UI build of MiniGit on port 8080. In `web/`, run `npm ci` and `npm run dev`. Vite proxies `/api` to the local Go server. See the [frontend README](web/README.md) and [CI workflow](.github/workflows/ci.yml) for the development and verification commands.

[Core tests](pkg/core/core_test.go) cover staged deletions, branch and reset behavior, fast-forwards, conflicts, collision checks, and rollback when metadata writes fail. [API tests](pkg/api/server_test.go) cover repository-relative staging, dashboard and API routing, and request validation. CI runs CLI and UI build checks on Linux and Windows, and runs the Go race detector on Linux.

- **Storage and status.** Blobs are deduplicated, but each commit records a complete path map. Status walks the working tree and hashes indexed regular files, and history loads the first-parent chain without pagination. These costs grow with the tracked files and history.
- **Merge granularity.** Merging compares whole-file blob IDs. Separate line edits in the same file can conflict, and the engine rejects incompatible file/directory layouts and histories with multiple best merge bases.
- **File and repository scope.** MiniGit records file paths and contents in its own local format. Remote synchronization, Git-format interoperability, rename detection, permission tracking, and user-defined ignore rules are outside its scope. Directory scans skip `.git` and `.mgit`; the source repository’s `.gitignore` applies to Git operations on this project.
