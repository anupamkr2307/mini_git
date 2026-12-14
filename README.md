# MiniGit

**A local version control system in Go with a React dashboard embedded in the executable.**

MiniGit lets you track a folder, stage exactly what goes into a commit, and merge work from separate branches. The CLI and dashboard use the same repository engine, so you can stage a change in Terminal and commit it in the browser.

[Quick start](#quick-start) · [Engineering highlights](#engineering-highlights) · [Technical documentation](PROJECT_DOCUMENTATION.md) · [Automated checks](.github/workflows/ci.yml)

![MiniGit dashboard with staged, modified, and untracked files, three branches, and a commit timeline](docs/dashboard.png)

## Engineering highlights

| Feature | Implementation |
| --- | --- |
| Content-addressed snapshots | File contents are stored as blobs by hash. Commits store path-to-blob mappings and parent IDs, so identical file contents can be reused across paths and revisions. |
| Three-way merge | MiniGit walks the commit graph to identify fast-forwards and find a merge base. Diverged branches are compared against that base. Competing changes to the same path enter a conflict state. |
| Checkout protection | The engine checks for staged changes, modified files, and untracked collisions. It verifies incoming blobs before writing and retains backups for rollback on filesystem errors. |
| Shared CLI and dashboard | Cobra commands and Go HTTP handlers call the same engine and coordinate through a repository lock. The UI build embeds the Vite bundle with `go:embed` and serves it on loopback. |

## Quick start

### Build

Use **Go 1.26.11+** and **Node.js 24+**. These macOS examples assume the checkout is at `~/Desktop/minigit`. If yours is elsewhere, use its path. For a fresh checkout, run `git clone https://github.com/adocxwork/minigit.git ~/Desktop/minigit` first.

```sh
cd ~/Desktop/minigit
(cd web && npm ci && npm run build)
go build -tags ui -o mgit .
```

For a CLI-only build, run `go build -o mgit .` from the source checkout. Node.js is only needed to build the dashboard.

### Track a folder and open the dashboard

In Terminal, change into the **folder you want to track**. Run `init` once for that folder.

```sh
cd "/path/to/your/folder"
~/Desktop/minigit/mgit init
~/Desktop/minigit/mgit add .
~/Desktop/minigit/mgit commit -m "First commit"
~/Desktop/minigit/mgit ui
```

Open [the dashboard at 127.0.0.1:8080](http://127.0.0.1:8080). It runs locally against the repository you opened. Press **Ctrl+C** to return to the Terminal prompt. Use `~/Desktop/minigit/mgit status` to inspect changes before staging and replace `.` with a path to stage only that file or subfolder.

After the first commit, use the dashboard or Terminal to create and switch to a branch.

```sh
~/Desktop/minigit/mgit branch experiment
~/Desktop/minigit/mgit checkout experiment
```

## Verification and scope

```sh
go test ./...
go vet ./...
(cd web && npm run lint && npm run build)
go test -tags ui ./...
```

Run these from the source checkout after installing the frontend dependencies. The [CI workflow](.github/workflows/ci.yml) tests and builds on Linux and Windows. Regression tests cover tracked deletions, untracked checkout collisions, merge conflicts, rollback, and HTTP request validation.

MiniGit uses a local `.mgit/` format for regular files. Merges work at file level, so separate edits in the same file can still conflict. Each commit stores a full path map, and status scans the working tree. The [technical documentation](PROJECT_DOCUMENTATION.md) explains those trade-offs and includes the repository layout, merge rules, and API examples.
