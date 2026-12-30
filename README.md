# memfs-kit

[![CI](https://github.com/soulteary/memfs-kit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/soulteary/memfs-kit/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/soulteary/memfs-kit.svg)](https://pkg.go.dev/github.com/soulteary/memfs-kit)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Go Test Coverage](./.github/coverage.svg)](./.github/go-test-report.md)
[![Go Report Card](./.github/goreportcard.svg)](./.github/goreportcard-report.md)

[中文文档](README_CN.md)

A lightweight in-memory filesystem for Go, built around `io/fs`.

Create a file tree at runtime and pass it to consumers of `fs.FS`, including
templates and `http.FileServer(http.FS(root))`. The filesystem owns its data,
supports concurrent operations, and returns independent, seekable file
snapshots. There are no dependencies outside the Go standard library.

## v1.1.4

This patch updates the CI report tools. Go 1.27.5 is required, as in v1.1.3.
See the [v1.1.4 release notes](.github/releases/v1.1.4.md).

## v1.1.2

This patch raises the required Go version to 1.27.4. The API and behavior are
unchanged from v1.1.1. See the [v1.1.2 release notes](.github/releases/v1.1.2.md).

## v1.1.1

This patch reduces small-read and directory-entry metadata overhead:

- `File.Read` keeps the same per-handle synchronization with less work per call.
- Entries without a regular-file hook return their existing immutable metadata
  snapshot from `Info`, avoiding another allocation on each call.

In a local six-pair comparison against v1.1.0, reading a 4 KiB file in 64 B
chunks took **16.7% less time**. Listing 1,000 entries and calling every `Info`
took **26.9% less time** and allocated **44.3% fewer bytes**. Hook listing
performance was approximately unchanged. These are workload-specific
microbenchmarks, not application-throughput guarantees.

Existing API, snapshot ownership, hook behavior, and concurrency guarantees
remain unchanged. See the [v1.1.1 release notes](.github/releases/v1.1.1.md) and
[performance notes](docs/PERFORMANCE.md#v111-small-reads-and-entry-metadata)
for conditions and remaining costs. The earlier optional-interface and allocation
improvements are recorded in the [v1.1.0 release notes](.github/releases/v1.1.0.md).

## Requirements and installation

Go **1.27.4 or newer**.

```sh
go get github.com/soulteary/memfs-kit@v1.1.4
```

The module is `github.com/soulteary/memfs-kit`; the Go package name is `memfs`.

## Quick start

```go
package main

import (
    "fmt"
    "io/fs"
    "log"

    memfs "github.com/soulteary/memfs-kit"
)

func main() {
    root := memfs.New()
    if err := root.MkdirAll("assets", 0755); err != nil {
        log.Fatal(err)
    }
    if err := root.WriteFile("assets/hello.txt", []byte("hello"), 0644); err != nil {
        log.Fatal(err)
    }

    assets, err := fs.Sub(root, "assets")
    if err != nil {
        log.Fatal(err)
    }
    data, err := fs.ReadFile(assets, "hello.txt")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(string(data))
}
```

## API

| API | Purpose |
| --- | --- |
| `New(opts ...Option) *FS` | Create an empty filesystem; use this constructor instead of a zero-value `FS` |
| `(*FS).MkdirAll(path, perm)` | Create a directory and any missing parents |
| `(*FS).WriteFile(path, data, perm)` | Create or replace a file; its parent directory must already exist |
| `(*FS).Open(path)` | Open a read-only file or directory snapshot |
| `(*FS).Stat(path)` | Read metadata with the same hook behavior as `Open` |
| `(*FS).ReadDir(path)` | Return a sorted, independent directory-entry snapshot |
| `(*FS).Sub(dir)` | Return an `fs.FS` view of an existing subtree |
| `WithOpenHook(fn)` | Customize regular or virtual file content and metadata |

`*FS` implements `fs.FS`, `fs.StatFS`, `fs.ReadDirFS`, and `fs.SubFS`. Use standard
helpers such as `fs.ReadFile`, `fs.ReadDir`, `fs.Stat`, `fs.WalkDir`, and `fs.Glob` with it.
`fs.Stat` and `fs.ReadDir` automatically dispatch to these optional methods.
Regular file handles implement `fs.File`, `io.Seeker`, and `io.ReaderAt`.
Directory handles implement `fs.ReadDirFile`.

## Behavior and boundaries

- **Paths:** use slash-separated, relative `io/fs` paths. `.` is the root;
  empty names, absolute paths, `..` components, and repeated slashes are
  rejected. Paths have the same syntax on Windows, macOS, and Linux.
- **Errors:** filesystem operations report `*fs.PathError` values. Use
  `errors.Is` to check errors such as `fs.ErrNotExist` and `fs.ErrInvalid`.
- **Data ownership:** `WriteFile` copies its input before publishing the
  file. Changes to the caller's byte slice after the call returns do not
  change stored data.
- **Open snapshots:** replacing a file does not change an already open
  handle's content or metadata. Each open has its own cursor; seeking past
  the end is allowed, and reading there returns EOF.
- **Closing handles:** `Close` releases the handle's references to captured
  file contents or directory entries. Other open handles and the filesystem
  retain their own references. Further handle operations return `fs.ErrClosed`.
- **Directories:** an open directory contains a sorted snapshot of its
  entries. Repeated `ReadDir(n)` calls advance correctly, including EOF
  behavior for positive `n`. Changes made after the open appear on a new
  open, not in the existing snapshot. Entries without a regular-file hook use
  metadata captured at directory open; `Info` returns that immutable snapshot
  directly. Returned metadata remains usable after the directory closes.
- **Subtrees:** `Sub` shares the underlying tree. Later writes through the
  original filesystem are visible to later opens in the subtree. Its root
  is named `.` and it retains the original open hook.
- **Concurrency:** filesystem methods and individual handle methods are
  synchronized. Sharing a handle also shares its cursor; use separate opens
  when each goroutine needs independent sequential reading. Callers must
  synchronize any shared mutable state used by their own hooks.
- **Permissions:** mode bits are metadata, not access control. Replacing an
  existing file preserves its mode; the supplied mode applies to a new file.
  There is no operating-system umask or permission enforcement.
- **Scope:** writes use `WriteFile` and `MkdirAll`. There is no `OpenFile`,
  remove, rename, symlink, disk persistence, or operating-system mount API.

## Open hooks

`WithOpenHook` installs a callback with this signature:

```go
func(path string, existingContent []byte, origErr error) ([]byte, error)
```

The callback runs for `Open` and `FS.Stat` on regular files and missing paths.
For a missing path, `existingContent` is `nil` and `origErr` matches
`fs.ErrNotExist`. Returning
bytes and a `nil` error supplies content for the operation, with metadata
describing that content; returning `existingContent, origErr` preserves normal
behavior.

For a regular file in a directory listing, its `DirEntry.Info()` also runs the
hook on first use. It uses the file snapshot captured when the directory was
opened and caches the resulting metadata or error for that entry, including
across concurrent calls. If the hook panics, later calls on that entry re-panic
with the same value without running the hook again. This keeps
the reported size and modification time consistent with transformed content,
including when a stable hook is consumed by archive writers. Opening a
directory, reading its entries, and calling `Name`, `Type`, or `IsDir` do not
run hooks.

Directories, invalid paths, and paths that traverse through a regular file
do not invoke the callback. The callback runs outside tree and handle
locks, so it may call filesystem methods. Input bytes are copied, and content
snapshots stay isolated from input or output bytes retained by the callback;
the callback cannot mutate stored file data by changing its input slice.
Different entries, opens, and `FS.Stat` calls may invoke the hook concurrently.
Do not recursively call the same entry's `Info()` from its hook:
that entry waits for its first metadata calculation to complete. Likewise,
recursively calling `Open` or `FS.Stat` on the same path requires a stopping rule.

Content returned by a hook is not written back to the tree. A synthesized
file uses mode `0444`, does not appear in directory listings, and cannot
create a virtual directory for `Sub`.

If a hook changes an existing file's content, the returned handle's `ModTime`
is zero (unknown). This prevents `http.FileServer` from using the stored
file's stale modification time to return an incorrect `304 Not Modified`.
Returning unchanged content preserves the original metadata. Synthesized
files also have an unknown modification time.

For a regular-file entry with a hook, the first `Info()` call observes the
hook's state at that call; later calls reuse its cached result. Each `Open` or
`FS.Stat` on a regular or missing path invokes the hook again. On an open file handle, `File.Stat` returns the
captured metadata without invoking the hook. Consumers that compare metadata
with a separate open, such as archive writers, need a hook whose output remains
stable across those operations.

An unresolved regular-file entry with a hook retains its captured content until
its first `Info()` calculation completes or the entry is discarded. Closing the
directory releases the handle's references, but entries already returned to the
caller remain usable, including their deferred `Info()` calls. The stored data
and metadata are captured at directory open; the hook's external state is not.

Hook paths are relative to the filesystem originally created by `New`.
For example, `fs.Sub(root, "assets")` followed by `Open("hello.txt")` passes
`assets/hello.txt` to the hook. Nested subtrees preserve the accumulated
prefix. A hook should use these full paths when matching its rules.

## Migration and upstream

Change the import path from `github.com/soulteary/memfs` to
`github.com/soulteary/memfs-kit`; the package name remains `memfs` and existing
`memfs.New()` calls still work.

`New` now accepts variadic options. Code assigning it to an exact
`func() *memfs.FS` variable must use a wrapper such as
`func() *memfs.FS { return memfs.New() }`.

Wrappers that embed `*memfs.FS` and override `Open` should also override or hide
`Stat` and `ReadDir`; see [optional-interface dispatch](docs/PERFORMANCE.md#wrappers-and-optional-interfaces).

This project starts from [soulteary/memfs](https://github.com/soulteary/memfs)
and incorporates reviewed ideas from
[psanford/memfs](https://github.com/psanford/memfs). The migration fixes locking,
directory enumeration, file ownership, and standard-library compatibility
issues instead of copying upstream unchanged. See the
[upstream review](docs/UPSTREAM_REVIEW.md) for the compared revisions and
per-commit decisions.

Compared with [vfs-kit](https://github.com/soulteary/vfs-kit), which already
provides a memory backend alongside disk, archive, and mount abstractions,
`memfs-kit` focuses on an in-memory implementation of standard `io/fs`
interfaces. Choose `vfs-kit` when you need its common read-write VFS interface
across multiple backends.

## Development

```sh
gofmt -w .
go vet ./...
go test ./...
go test -race -coverprofile=coverage.out ./...
go test -run='^$' -fuzz='^FuzzPathValidation$' -fuzztime=15s -parallel=2 -timeout=2m .
go test -run='^$' -bench=. -benchmem -benchtime=200ms -count=6 -cpu=1 .
```

See [performance notes](docs/PERFORMANCE.md) for the optimization scope,
reproducible comparisons, and optional-interface behavior when wrapping an FS.

CI checks formatting, module consistency, and `go vet`; runs tests on Linux,
macOS, and Windows; and runs race detection, coverage reporting, and a short
fuzzing pass on Linux. [Go Test Report](https://github.com/soulteary/go-test-report-action)
generates the test and coverage reports, and
[Go Report Card](https://github.com/soulteary/goreportcard-action) generates the
code quality report. GitHub Actions are pinned to verified commit SHAs and
updated by Dependabot.

Successful CI runs for pushes to `main`, or manual runs selected on `main`,
refresh the reports and badges. A separate publishing job writes only the five
report files, after every required job succeeds and only while the tested source
still matches the default branch's HEAD. Pull requests generate report artifacts
without writing to the repository. See the [Go report policy](.github/GO-REPORTS.md)
for triggers, artifacts, and publishing rules.

For version tags and GitHub Releases, see the [release process](.github/RELEASING.md).

## License

The project uses [Apache License 2.0](LICENSE). Code inherited from `memfs`
retains its [BSD-3-Clause license](LICENSES/memfs-BSD-3-Clause.txt), original
copyright notice, conditions, and disclaimer. See
[third-party source notices](THIRD_PARTY_NOTICES.md) for attribution and the
exact source revisions. Keep those notices with redistributions.
