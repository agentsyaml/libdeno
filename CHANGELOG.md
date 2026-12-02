# Changelog

All notable changes to libdeno. Following the [keep a changelog] convention;
breaking changes are highlighted per release with migration notes.

[keep a changelog]: https://keepachangelog.com/en/1.1.0/

## 0.3.10

### Changed

- Deno runtime 2.9.7 → 2.9.8: `deno_runtime` 0.268.0, `deno_core` 0.413.0,
  `deno_resolver` 0.91.0, `deno_graph` 0.111.1, `node_resolver` 0.98.0, and the
  matching `deno_config`, `deno_npm*`, `deno_fs`, and `deno_features` releases.
  TypeScript stays 6.0.3 and V8 stays 15.0.245.2-rusty, so a normal build does
  not rebuild the engine. The public API is unchanged.
- Snapshot identity changed with the runtime, so a bundle published for 0.3.9 or
  earlier cannot be imported into a 0.3.10 build. Re-run
  `scripts/fetch-snapshot.sh` once the 0.3.10 bundles are published.
- [docs/musl.md](docs/musl.md) and
  `patches/deno-musl-0.268.0-0.198.0.patch` target `deno_runtime` 0.268.0 and
  `deno_node` 0.198.0. The patch still carries the same four musl exclusions.

### Fixed

- [docs/native-extensions.md](docs/native-extensions.md) and its compile
  fixture pinned `deno_core` 0.412.0. A fixture copied from an older checkout
  therefore failed to resolve against this crate's 0.413.0 lockfile; both now
  name 0.413.0.

### Security

- Dependency updates clear the advisories that did not depend on the Deno
  version: `rustix` 1.1.6 (RUSTSEC-2026-0486), `url` 2.5.9 (RUSTSEC-2026-0592),
  `quinn-udp` 0.5.16 (RUSTSEC-2026-0538), and `libz-sys` 1.1.33
  (RUSTSEC-2026-0544). `lcms2` and `lcms2-sys` move to 6.3.0 and 4.2.0, leaving
  a yanked release.
- Six advisories reachable only through the pinned Deno crates are recorded
  with dated exceptions instead of being silently ignored: `hickory-proto` and
  `hickory-resolver` 0.25.2, `libsqlite3-sys` 0.38.2, `heapless` 0.8.0, and
  `curve25519-dalek` 4.1.3. The last one affects an AVX-512 backend that only
  nightly builds compile, so the stable builds shipped here do not contain it.
  [SECURITY.md](SECURITY.md) lists the affected paths, what a host is exposed
  to, and the version that lifts each exception.
- `hipstr` 0.6.0 is both unsound (RUSTSEC-2026-0619) and yanked; the Deno stack
  can only select it through `capacity_builder` 0.5.0. The audit wrapper now
  accepts that exact yanked pin and still fails on any other yanked crate.
- Deno 2.9.8 carries upstream fixes of its own: N-API `DataView` bounds
  checking, distrust of the compromised eMudhra certificate authorities, npm
  package link-name validation, op-context lifetime during isolate disposal,
  and a read-permission check for dynamically imported local files at compile
  time.

## 0.3.9

### Changed

- In-process runs refuse `Deno.chdir()` with `NotSupported`. The script's
  `chdir` changed the **host** process's working directory, redirecting the
  host's own relative paths and corrupting concurrent runs.
  `LibdenoOptions.cwd` is a resolution base only, as the docs always said. Use
  `run_in_subprocess` when a script needs its own working directory.
- `--allow-env` no longer covers libdeno's control variables:
  `LIBDENO_HOST_EXE`, `LIBDENO_CHILD_MODE`, `LIBDENO_CHILD_TOKEN`, the
  supervisor trio, `LIBDENO_ANALYSIS_CACHE_ENTRIES`,
  `LIBDENO_MAX_TARBALL_DECOMPRESSED_BYTES`, `DENO_DIR`, `DENO_NO_PACKAGE_JSON`,
  `JSR_URL`, and the npm registry variables. Reading, writing, or deleting one
  is denied even when it is named in the grant. Before, a script could set
  `LIBDENO_HOST_EXE` and pick the binary the next `run_in_subprocess` executed.
- An explicit `LibdenoOptions.cwd` must resolve to a directory; anything else is
  `LibdenoError::Configuration`. It used to fall back to the raw path, so the
  script ran with the host cwd while its permission grants pointed at the
  missing directory.
- `prompt: true` with stderr capture is rejected when the options are validated.
  The prompter requires stderr to be a terminal and capture replaces it with a
  pipe, so every ungranted check failed closed as `NotCapable` and no prompt was
  shown. This covers `capture_stderr: true` and `run_in_subprocess_with_output`,
  which always pipes stderr.
- The subprocess parent validates the options before spawning: permission flags,
  heap cap, deadline, and the prompt/capture pair. A child that rejected its own
  configuration printed to stderr and exited 1, so the parent returned
  `Ok(exit_code: 1)` — indistinguishable from the script exiting 1 on purpose. A
  zero `execution_deadline` is now rejected before the child starts, as
  in-process runs already did.

### Fixed

- `max_heap_bytes` terminates the script instead of aborting the host process.
  V8 calls `FatalProcessOutOfMemory` when the old generation fills, which an
  embedder cannot catch; every isolate, main and Web Worker, now gets a
  near-heap-limit callback that requests termination first, so the run fails
  with a termination error and the process survives.
- `LibdenoRuntime::new` keeps the directory spelling the caller passed.
  Canonicalizing it made the resolver stack, the entry `file:` URL, and literal
  path grants disagree on macOS (`/var/...` vs `/private/var/...`), which broke
  workspace-member resolution and denied scoped read grants for the entry the
  caller named.
- A dynamic import is read-checked against the unresolved path, matching the
  static loader. Canonicalizing first made a symlinked dependency load
  statically and be denied at runtime.
- Script-spawned processes do not outlive the run: `ChildResource::drop` sends
  SIGKILL unless the script called `unref()` or spawned with `detached: true`.
  `docs/api.md` said otherwise. The old test agreed because `ps -o stat=`
  reports `Z` for a killed-but-unreaped process.
- A deadline stops Web Workers with the run (`workers.close()` and wait); the
  docs claimed the opposite.
- The subprocess exit-code claim is now platform-correct: a POSIX wait status
  keeps the low 8 bits (`Deno.exit(300)` reads back as `44`), while a Windows
  process exit code is the full 32-bit value. In-process `RunOutput::exit_code`
  keeps the requested value on both.
- The capture-incomplete error names its usual cause, a detached child holding
  the pipe open, and suggests `stdout: "null"` or a log file.

### Security

- `libz-sys` 1.1.29 → 1.1.31 in both lockfiles, clearing RUSTSEC-2026-0418 (the
  build script leaked environment variables into the build directory).

## 0.3.8

### Added

- Python releases now include a source distribution alongside the five wheels.
- Python: `run_with_output`, `run_source`, `run_source_with_output`, the
  `RunOutput` result type (`exit_code`, `stdout`, `stderr`,
  `capture_truncated`), and the `SourceLang` enum (`JavaScript`,
  `TypeScript`). `Runtime` gains matching `run_with_output`, `run_source`, and
  `run_source_with_output` methods; in-memory sources accept `str`, `bytes`,
  and `bytearray` code, and `lang` also accepts `"javascript"`/`"typescript"`.
- `scripts/fetch-snapshot.sh` downloads a published snapshot bundle for a
  version and target, verifies its `.sha256`, extracts it, and prints the
  shell-escaped `LIBDENO_SNAPSHOT_DIR` export value.
- Add the opt-in `snapshot-import` feature to consume a supplied bundle without
  building Deno/V8 as build-script dependencies; it requires
  `LIBDENO_SNAPSHOT_DIR` when used without the default `snapshot` feature.
- [docs/musl.md](docs/musl.md) and `patches/deno-musl-0.267.0-0.197.0.patch`
  document building and exporting a snapshot bundle for musl targets,
  which the published bundles do not cover because the Deno crates do
  not compile for musl unpatched.
- Snapshot imports now require a wrapper-verified source sidecar based on the
  selected Deno/engine dependency family; residuals are checked again after
  copying, and concurrent exports to one destination are serialized. Directly
  setting `LIBDENO_SNAPSHOT_DIR` is rejected. The main manifest remains v2.
  Published v0.3.7 v1 assets remain rejected and cannot be upgraded in place;
  create a new bundle from a guard-containing source revision and matching Deno
  dependency sources.

### Fixed

- A captured run that fails now reports the bytes it printed before failing
  through `ExecutionFailure::partial_output()` instead of dropping them.
- A zero `execution_deadline` is rejected before resolver setup or V8
  bootstrap, so it cannot start the script it was meant to prevent.
- A dynamic `import()` is checked when it runs: a statically analyzable
  literal no longer gets fetched during the root build, so revoking read after
  startup still denies it.
- npm package sources go through the installed permission broker before
  upstream's unchecked `fs_read`.
- A peer that connects to the supervisor's loopback port but fails
  authentication is dropped, and the handshake keeps waiting for the real
  child within one fixed budget, so any local process can no longer abort a
  supervised run.
- The subprocess handshake drains the child's stdout/stderr before writing the
  request, so a host that prints more than a pipe buffer during startup no
  longer deadlocks.
- Capture readers wait for readability in short slices, so a descendant that
  inherits a pipe write end can no longer pin a reader thread and its budget
  slot forever.
- Async capture restores fd 1/2 on the caller's thread and drains the pipes on
  the blocking pool, so a slow drain no longer stalls the executor and the
  redirect cannot outlive the run.
- Host stdio is flushed before and after fd redirection, so bytes buffered
  before a captured run no longer leak into its output and bytes written during
  it are not lost after the restore.
- Snapshot creation now requires the full target triple to equal the host
  triple; a matching architecture was not enough (macOS -> Linux, glibc ->
  musl).
- `phase-diagnostics` no longer reports macOS RSS: `getrusage` returns the
  process lifetime peak, not the current value, so before/after samples showed
  a flat line. The field is `None` there until a current-RSS source exists.
- Reject repeated snapshot target options and forward Cargo configuration
  overrides consistently to source inspection and builds.
- Bound broker callback regression subprocesses and kill/reap them on timeout.
- Python: a missing entry path now raises the documented `EntryError` (it was
  unreachable before); `permissions`/`args`/`features` must be a list or tuple,
  so a mapping no longer contributes only its keys; `max_heap_bytes=True` is
  rejected as a non-integer instead of being read as 1 byte; invalid
  `max_heap_bytes`/`execution_deadline` are reported as `ConfigurationError`
  before the entry check, so a missing file cannot mask a bad option; and
  filesystem work during preparation runs without the GIL.
- Restrict the `deno_node` argv constructor to non-musl builds and keep the
  patch recipe aligned with the pinned `deno_node` and `deno_runtime` sources.
- Watch imported bundle contents, including residual sources, so same-path
  changes trigger re-import.
- Quote exported snapshot paths so spaces and shell metacharacters survive eval.
- Test snapshot import's missing-bundle error and validate the import path
  without linking Deno/V8; this does not establish musl end-to-end support.
- Test fixtures that serve modules from loopback now bypass an environment
  proxy, so `HTTP_PROXY`/`HTTPS_PROXY` without a loopback `NO_PROXY` no longer
  fails the suite with 502s.
- Update `crypto-bigint` to 0.7.10: 0.7.8 was yanked, and `cargo audit --deny
  warnings` fails on yanked crates.

## 0.3.7

### Added

- Prebuilt snapshot bundles for cross-architecture builds:
  `LIBDENO_SNAPSHOT_EXPORT_DIR` writes a portable bundle after a local snapshot
  build, and `LIBDENO_SNAPSHOT_DIR` reuses one while skipping snapshot creation
  and the architecture guard. A bundle is checked against the target triple,
  V8, deno, TypeScript, and libdeno versions, its recorded sizes and
  fingerprints, and the residual sources its table references. See
  [docs/prebuilt-snapshots.md](docs/prebuilt-snapshots.md).

### Fixed

- Name the missing files when snapshot creation cannot read an extension
  source. `deno_core` reports those reads as a bare `os error 2`, so an
  incompletely copied `[patch.crates-io]` path dependency looked like a
  cross-compilation failure.

### Security

- Update `tokio` to 1.54.1, `crypto-bigint` to 0.7.8, `ctutils` to 0.4.5, and
  `clipboard-win` to 5.4.3 to clear RUSTSEC-2026-0386 and the yanked
  `clipboard-win` release. `crypto-bigint` 0.5 (RUSTSEC-2026-0387) has no fixed
  release on the major version the Deno stack's `elliptic-curve` 0.13 uses, so
  it stays covered by the time-limited audit exception until the stack
  upgrades.

## 0.3.6

### Fixed

- Embed the runtime guard scripts in the binary. Earlier builds registered
  `src/runtime_guards/init.js` by absolute build-tree path and read it when a
  runtime started, so any binary moved off the build machine (including the
  published 0.3.5 wheels) failed with `No such file or directory`. Runtime-only
  extensions are now embedded, and a regression test rejects path-based
  extension sources.
- Stop capped output readers once their collection ends instead of draining a
  descendant's pipe forever; subprocess and in-process capture now release the
  reader budget promptly at caps of zero and above.
- Wake the supervisor control reader on normal child shutdown instead of
  waiting for its 100 ms poll, and retry interrupted socket reads without
  losing partial frames or cancelling a healthy request.
- Skip process-resource sampling unless `phase-diagnostics` is enabled, and
  avoid copying subprocess output on the normal success path.
- Preserve the native OS error code through shared `ExecutionError` clones, so
  `into_parts()` no longer drops `raw_os_error()`.

### Security

- Update `rustls-webpki` to 0.103.16 and `webpki-roots`/`webpki-root-certs`
  to 1.0.10, which reject the distrusted emSign intermediates
  (RUSTSEC-2026-0381, RUSTSEC-2026-0382, RUSTSEC-2026-0383).

## 0.3.5

### Added

- Native Rust extension factories for main and web-worker runtimes. See the
  [native extension guide](docs/native-extensions.md) for `#[op2]` setup,
  per-runtime state, subprocess limitations, and permission requirements.
- Updated the embedded runtime to Deno 2.9.7 (`deno_runtime` 0.267.0,
  `deno_core` 0.412.0).

### Fixed

- Reject cross-architecture snapshot builds before creating snapshot outputs;
  build libdeno natively for the target architecture.
- Cancel in-flight worker module preloads during runtime shutdown and preserve
  dynamic `npm:`/`jsr:` imports from managed npm package referrers without
  bypassing import maps for other referrers.
- Isolate worker thread messaging between runs and harden runtime feature
  guards, permission error classification, HTTP loading, and output cleanup.
- Stabilize supervisor deadline and worker cleanup regression tests across
  macOS and Windows.
- Enforce installed broker decisions for CommonJS source reads, resolver
  metadata, and CJS analysis across main and worker isolates without revoking
  local permission state.
- Enable cross-isolate ArrayBuffer transfer and SharedArrayBuffer sharing, plus
  compiled WebAssembly module cloning, with stores scoped to each run.

### Security and CI

- Update `quinn-proto` to 0.11.19 to address upstream security advisories.
- Added a temporary CI-only exception for three Rustls advisories while the Deno
  stack pins Rustls 0.23.40. It expires on 2026-11-17; see [SECURITY.md](SECURITY.md).
- Reduced CI link-time disk pressure by cleaning crate artifacts between large
  feature test runs and serializing the execution-control feature test.

## 0.3.4

### Corrected contracts and limits

- **Fork IPC startup migration**: hosts using Node `child_process.fork` must
  explicitly call the unsafe `initialize_node_ipc_from_env()` during trusted
  startup, before creating threads. Initialization is one-shot even on error;
  after claiming a valid raw endpoint, later validation failure closes it and
  cannot be retried. Ordinary runs no longer mutate the marker or adopt a live
  environment channel. Third-party fork hosts must migrate; see
  [API](docs/api.md#initialize_node_ipc_from_env).
- **Permission provenance**: only typed Rust denial sources are classified as
  permission errors. JavaScript names, classes, causes, aggregate errors, and
  rendered text are not trusted; a JS denial without typed provenance is a
  `Runtime` or `Core` error depending on its Rust wrapper path (both map to
  `DenoRuntimeError` in Python). Invalid flags retain their permission or
  configuration errors.
- **Output and transport boundaries**: supervisor `TERMINAL` messages do not
  carry stdout/stderr; the parent captures from pipes, and 64/96 KiB are
  retention limits rather than a 1 MiB JSON-expansion workaround. Legacy
  incomplete capture is an `Io`/`TimedOut` failure, distinct from successful
  byte truncation. Windows overlapped cancellation may wait past the deadline
  for safe completion and memory lifetime; this is not hard real-time cleanup.
- **Resource limits**: for an explicit `.tgz` path whose response body starts
  with gzip magic, libdeno checks the body's final four bytes as an `ISIZE`
  hint (the final member's size modulo 2^32);
  `LIBDENO_MAX_TARBALL_DECOMPRESSED_BYTES` sets the hint
  threshold, not a decompressed-output budget. This does not identify the first
  member consumed or account for total extraction; fallback extraction can
  read to end. HTTP body caps, including the `.tgz` cap, apply to reqwest's
  returned transport-decoded bytes, not wire bytes, and upstream may allocate
  during decoding before libdeno checks them.
  V8 heap limits do not cap native memory or process RSS.
- **Resolver and workers**: CJS `NodeAnalysisCache` is resolver-local, while
  the module-graph `ModuleInfoCache` is process-global. Each web worker
  owns its loader, permission-bound fetcher, and module graph while sharing
  resolver/cache state. Normal managed `node_modules` directory creation and
  content changes do not invalidate its resolver path identity/snapshot; a
  change in the root symlink target does. In-memory module URLs use
  the `$deno$__libdeno_virtual_` prefix and a random suffix. npm batch errors
  are root-local, and scheduler wakeups are fixed.
- **Lifecycle scripts**: npm lifecycle execution remains fixed disabled; the
  docs do not promise that the system shell runs by default.
- **Platform validation status**: Windows SDK compilation was blocked by the
  missing Windows SDK headers in this validation environment. This is a
  release-validation limitation, not a statement that Windows functionality is
  unavailable. Windows release approval remains pending a real Windows runner.

## 0.3.3

### Correctness and documented limits

- **Execution and permission boundaries**: tightened bounded child/output/control
  failure handling, preserved host stdio and process cwd, and kept worker module
  reads bound to each worker's live permissions. `LibdenoOptions.cwd` remains a
  resolution base for in-process runs, not a process-wide chdir.
- **Resolver and lockfile correctness**: resolver stability retries are bounded
  and stage-observable in tests; incomplete CJS analyses are not cached, failed
  module graphs retry their failed entries, and node builtin URLs (including
  import-map aliases) normalize to the canonical builtin identity. `deno.lock`
  is read and checked, never written by libdeno.
- **Blob modules**: dynamic Blob modules and Blob-backed workers use the run's
  Blob store; a worker's captured root can finish loading after revocation
  without restoring revoked dependencies or exposing that root to other loaders.
- **Resolver environment invalidation**: `DENO_DIR` and the exact
  `DENO_NO_PACKAGE_JSON=1` setting participate in resolver-input stability.
- **Fork npm-state limitation**: serialized npm state uses deno_process's
  private inherited state-file descriptor/handle, not Node's `NODE_CHANNEL_FD`.
  This release has no trusted child-startup receiver to restore inherited
  snapshots; local package/lockfile resolution is separate. See
  [npm support](docs/npm-support.md#child_processfork).

### Added

- **In-memory source API**: `run_source` / `run_source_with_output` (plus async
  `run_source_async` / `run_source_with_output_async`) execute JS/TS source
  held in memory (`&str`, `String`, `&[u8]`, `Vec<u8>` — anything
  `AsRef<[u8]>`). The source is registered under a unique virtual `file:` URL
  inside `base_dir` and flows through the entire normal pipeline — graph
  build, TypeScript transpile, CJS, JSON, npm/remote imports — exactly like a
  file on disk. Relative imports resolve against `base_dir`; resolver/config
  discovery starts there; `import.meta.url` / `Deno.mainModule` show the
  virtual specifier (unique per call); the memory entry's virtual path lies
  inside `base_dir`, so the same read-permission check applies to it and to its
  child imports — the entry itself is not read from disk, and granting read on
  `base_dir` covers both. The subprocess/`Executor` backends do not
  support in-memory sources. On a reusable `LibdenoRuntime`, the same family
  is available as `runtime::run_with_source` / `run_with_output_source` /
  `run_with_source_async` / `run_with_output_source_async`; semantics match
  the path-based APIs otherwise (tokio re-entry handling, capture-exclusivity
  lease).
- **Optional `npm` Cargo feature**: `deno_npm_installer` and
  `deno_npm_cache` are now optional behind the default-on `npm` feature.
  Building with `--no-default-features --features snapshot` removes the npm
  installer / npm-cache host machinery and the lifecycle-script executor;
  in such a build `npm:` imports fail with a clear "npm support is disabled
  in this build (enable the `npm` feature)" error instead of panicking. The
  same clear error covers a managed project (a `package.json` dependency
  imported by bare specifier) — the resolver rewrites it to an `npm:` URL and
  `resolve_pkg_reqs` rejects it there.
  Honest caveat:
  `deno_resolver`/`node_resolver` depend unconditionally on `deno_npm` and
  `deno_npmrc`, so those crates cannot be removed from the build — disabling
  `npm` removes bare `npm:` specifier install support but leaves
  `node_modules`/BYONM resolution working. It is a dependency/API-surface and
  compile-time reduction, not a meaningful binary-size win (the statically
  linked V8 runtime dominates binary size).

### Changed

- **npm mode selection**: respect an explicitly configured `nodeModulesDir`
  (`manual`, `auto`, or `none`) instead of selecting BYONM merely because a
  `node_modules` directory exists. Unconfigured projects retain libdeno's
  managed `Auto` default.
- **In-memory `base_dir` resolution**: a relative `base_dir` now resolves
  against the same effective cwd the path-based entry points use — `options.cwd`
  when set, otherwise the process cwd, canonicalized the same way — instead of
  unconditionally against the process cwd, so `run_source(code, lang, "app",
  &options)` and `run("app/index.js", &options)` always see the same directory.
  On a reusable `LibdenoRuntime` a relative `base_dir` resolves against the
  runtime's directory (the base a relative entry path resolves against there).
  The resolution base is computed once per run and carried by the entry, so a
  concurrent process-cwd change cannot split `base_dir` from the run's
  `config_start_paths` and permission grants.
- **Collision-resistant virtual entry name**: the in-memory entry is registered
  as `__libdeno_virtual_<16-hex-digits>.<ext>` (random suffix from `getrandom`)
  instead of `__libdeno_virtual_<n>.<ext>` with a process-global counter. The
  `__libdeno_virtual_` prefix is unchanged, and the random suffix keeps the
  per-call uniqueness guarantee. Hosts that recognize the virtual entry should
  match the `__libdeno_virtual_` prefix, not the characters after it — the
  suffix is now 16 hex digits, not a decimal counter.
- **Source entry points validate preconditions before resolving `base_dir`**:
  the async-context, mismatched-`cwd` and capture-flag checks now run before the
  in-memory entry is built, so those errors are no longer masked by a bad
  `base_dir`. Covers `run_source_with_output_async`,
  `LibdenoRuntime::run_with_source_async`,
  `LibdenoRuntime::run_with_output_source_async`, `run_with_source` and
  `run_with_output_source`.
- **`npm:` install support is now behind the default-on `npm` feature**
  (migration note): previously `deno_npm_installer`/`deno_npm_cache` were
  unconditional, so npm install support was always compiled in. Consumers
  building with `default-features = false` must now add `"npm"` to their
  feature list to keep `npm:` install support; without it, `npm:` imports
  fail with a clear error at graph build time.

### Fixed

- Relative filesystem permission grants now fail closed if resolving them
  against a non-UTF-8 working directory cannot produce a valid UTF-8 path.
- Output capture returns a timed-out I/O error rather than reporting success
  with partial bytes when its collection budget expires before EOF.
- Module-graph retries canonicalize redirected specifiers before
  deduplication, preserving successful sibling modules while retrying failures.

### CI

- The npm-disabled CI test cleans this crate's accumulated build artifacts and
  runs with one Cargo build job to reduce disk and concurrent-link pressure;
  this mitigation does not guarantee against resource-related linker failures.

## 0.3.2

### Phase 1 / Phase 2 behavior changes

- **Phase 1 resolver state**: reusable runtimes can be explicitly refreshed,
  and their resolver fingerprint now includes the effective npm registry,
  project `.npmrc`, and the resolver-supported `$HOME/.npmrc`; forked npm
  children read the latest managed resolution rather than an
  initialization-time snapshot. `deno_resolver` 0.88 does not honor
  `NPM_CONFIG_USERCONFIG`.
- **Phase 2 resource boundaries**: child requests, permission-broker lines,
  captured-output readers, subprocess handshake writers, tarball metadata, and
  lifecycle scripts now have bounded failure paths instead of silently growing
  or waiting forever. These bounds are compatibility safeguards, not process
  isolation guarantees.

### Security / Correctness

- **Bounded child requests**: child-mode requests are capped at 1 MiB, and the
  parent validates the serialized request before spawning the child.
- **Failure propagation**: capture-reader and fd failures, negative
  `NODE_CHANNEL_FD` values, and random-suffix RNG failures are surfaced rather
  than silently treated as valid state.
- **Fail-closed permission hooks**: unwinding panics from an in-process
  permission hook are caught at the bridge boundary and return deny. Builds
  using `panic = "abort"`, or panic hooks that abort/exit, cannot be recovered
  by `catch_unwind` and may still terminate the host.
- **Documented boundaries**: heap and execution-deadline controls are
  best-effort; the external broker's upstream `exit(87)` behavior and
  descendant-process limitations are explicit.

### Compatibility / API

- **Python PathLike support**: Python bindings accept `str`, `bytes`, and
  custom `PathLike` values while preserving platform path semantics.
- **Permission and subprocess boundary coverage**: added negative capability,
  symlink-escape, and subprocess-boundary tests.
- **Reusable output documentation**: corrected examples to use the public
  `libdeno::runtime::run_with_output` path.

### Performance

- **Benchmark measurement**: benchmark coverage is available for the relevant
  run paths, but no production performance rewrite was made without evidence.
  Further graph, cache, isolate, and global-cache optimization work remains
  deferred.

### Known limitations

- There is no cross-platform process-tree / Windows Job Object kill-tree
  guarantee and no subprocess wall-time API.
- Captured output is still returned only on success; partial output is not
  carried with an error.
- External broker upstream constructor and communication `exit(87)` paths are
  not catchable as `LibdenoError`.
- The offline Deno/TypeScript version ledger checks local declarations only;
  matching the corresponding upstream Deno tag remains a manual review step.
- Trusted Publishing required reviewers and environment tag/repository
  restrictions are configured outside this repository's workflow YAML.
- Rust/crates.io and Python/PyPI publication is not atomic; a later retry may
  be needed if one publisher succeeds before the other fails.

## 0.3.0

> **Breaking (runtime behavior)**: the process cwd is never switched anymore
> and in-process runs are no longer globally serialized. `LibdenoOptions.cwd`
> is now a resolution base only, and output capture is exclusive — overlapping
> runs are rejected instead of queued. Both changes are intentional
> consequences of allowing ordinary runs to execute in parallel; migration
> notes below.

### Breaking changes (migration guide)

- **The process cwd is never switched.** `CWD_LOCK` and `CwdGuard` are
  removed. `LibdenoOptions.cwd` is now a **resolution base only**: relative
  paths for entry resolution, permission grants, and `node_modules` discovery
  still resolve against it, but the script at runtime observes the host's cwd
  — `Deno.cwd()` / `process.cwd()` and relative filesystem operations inside
  the script resolve against the host process's cwd. Migration: scripts that
  relied on seeing `options.cwd` as their working directory should use
  absolute paths, or run through `run_in_subprocess` (the child's cwd is
  pinned at spawn).
- **Ordinary in-process runs are fully parallel.** Each run owns its thread,
  isolate, and graph and shares nothing mutable; the old process-global
  serialization is gone, so runs no longer queue behind each other.
- **Output capture is exclusive.** Capture is fd-level redirection of the
  process-global stdout/stderr, so a captured run rejects **any** concurrent
  run (captured or not) with `LibdenoError::Configuration` instead of letting
  the capture reader steal its output. Enforced by a lock-free atomic state
  machine (`RunLease` / `RUN_STATE`) with no spurious serialization; `run` /
  `run_with_output` / `run_async` / `run_with_output_async` / `run_with` /
  `runtime::run_with_output` all take the lease. Previously overlapping
  captured runs queued on the mutex. Migration: for captured runs alongside
  parallel execution use `run_in_subprocess_with_output`, which pipes the
  child's own fds back to the parent.
- **`run_in_subprocess` no longer takes a cwd lock** (it existed only to guard
  against concurrent chdir, which no longer exists); the child's cwd is still
  pinned at spawn via `Command::current_dir`. A long-lived child can no longer
  hold a process-global lock that blocks every other run.
- **`run_in_subprocess` forwards `features`, `max_heap_bytes`, and
  `execution_deadline` to the child** (previously silently dropped — the
  child ran on the full default unstable surface with no bounds). Capture
  flags are deliberately not forwarded: the child writes to the inherited
  fds; use `run_in_subprocess_with_output` to pipe them back.
- **`run_with` rejects what it cannot honor** (previously a silent ignore):
  `capture_stdout` / `capture_stderr` are refused with
  `LibdenoError::Configuration` (it returns only the exit code — use
  `runtime::run_with_output`), and a `LibdenoOptions.cwd` that does not match
  the runtime's directory (canonicalize-aware comparison) is refused the same
  way; omit `cwd`, or build the runtime for that directory.

### Added

- **`run_async` / `run_with_output_async`**: async entry points that execute
  the run on the **caller's** tokio runtime — no spawned thread, removing
  the per-run OS-thread cost of `run()`'s tokio re-entry escape. Must be
  called from inside a tokio context; the future is not `Send` and must not
  be interleaved with another `run_async` (a V8 isolate is pinned to its
  creating thread — v8 0.150 `PinnedRef` — so interleaved runs abort the
  process; enforced by a thread-local RAII guard that rejects a second
  `run_async` on one thread with `Configuration`). `execution_deadline`
  needs the caller runtime's time driver (`enable_time`/`enable_all`);
  parallel runs use `run()` or `run_in_subprocess`.
- **`run_in_subprocess_with_output`**: subprocess-mode output capture — the
  child's own stdout/stderr fds are piped back to the parent and read
  concurrently with `wait()`. Per-process capture: runs in parallel with any
  other run (no exclusivity), works on Windows, both streams always returned,
  `max_capture_bytes` caps each stream (excess drained + dropped,
  `capture_truncated` set). All other options forward like
  `run_in_subprocess`.
- **Child-mode env strip**: `maybe_handle_child_mode` removes
  `LIBDENO_CHILD_MODE` / `LIBDENO_CHILD_TOKEN` before running the script, so
  subprocesses the script spawns (git, compilers) inherit a clean environment
  instead of entering child mode with a consumed stdin.
- **deno_resolver `sync` feature** (resolver stack is `Send`-capable, deno
  CLI parity; behavior-equivalent — this is the enabling step for future
  async work, no API change).
- **Concurrency-protocol tests**: parallel ordinary runs overlap in time,
  captured runs reject concurrent runs (`Configuration`), many parallel runs
  all succeed, subprocess option forwarding (features / execution_deadline),
  async entry points on current-thread and multi-thread (`LocalSet`)
  runtimes.

### Known limitations

- **Captured output is lost when a run errors**: `run_with_output` /
  `run_with_output_async` / `run_in_subprocess_with_output` return the
  captured bytes only on success; on an error the partial output is dropped
  (an output-on-error API is not shipped yet).
- **`#[non_exhaustive]` is not applied** to `LibdenoOptions` / `RunOutput`:
  adding fields in future releases stays a source-breaking change for code
  using full struct literals or exhaustive matches.
- **No env-injection option yet**: scripts see the host's environment; there
  is no per-run `env` setting on `LibdenoOptions`.
- **The analysis cache clears entirely on overflow** (default 8192 entries,
  `LIBDENO_ANALYSIS_CACHE_ENTRIES`): a full reset is cheaper and more
  predictable than an LRU on this hot path, and a clear only costs the next
  run one rebuild (deliberate — see `src/analysis_cache.rs`).
- **Disk code cache keys use `DefaultHasher`**, whose output is not stable
  across rustc upgrades: after a toolchain update the on-disk entries are
  simply recompiled (a wasted compile, never a wrong hit — perf-only). Its
  nonblocking OS advisory lock is best-effort; unsupported filesystems skip
  the disk tier.
- **`features` behavior is covered**: tests cover default and custom
  in-process feature sets and subprocess forwarding.

## 0.2.2

> **Breaking (source-compat)**: `LibdenoOptions` gained `max_capture_bytes`
> and `features` fields, `RunOutput` gained `capture_truncated`, and
> `runtime` is now a public module — code constructing these structs with
> full field literals (or matching exhaustively) must be updated. No runtime
> behavior changes for existing option sets.

### Added

- **`LibdenoOptions::max_capture_bytes`**: per-stream cap on captured output
  (stdout and stderr each get the budget). When a stream exceeds it, capture
  stops, the excess is dropped, and `RunOutput::capture_truncated` is set —
  a verbose or hostile script can no longer grow host memory without limit.
- **`LibdenoOptions::features`**: overrides the default unstable-feature set
  (`kv`, `cron`, `ffi`, `webgpu`, `worker-options`) that gates JS namespace
  IDs and feature checks. An embedder running untrusted plugins can shrink
  the surface (e.g. `Some(vec!["ffi".into()])`); ops stay permission-gated
  regardless. `worker-options` is always enabled even when omitted — without
  it `new Worker(...)` with worker options terminates the host process.
- **Capture on the reusable runtime**: `libdeno::runtime::run_with_output()`
  is the `LibdenoRuntime` equivalent of `run_with_output()` — long-lived
  hosts get both resolver-stack reuse and per-run captured output. `run_with`
  itself still returns only the exit code; its capture flags are documented
  as unsupported (previously a silent no-op).

### Fixed

- **Output capture no longer hangs on a *writing* child** (macOS/Windows
  daemonized children): the finish wait is now a total 500 ms budget from
  entry, not a per-block idle timeout — a child that keeps writing (e.g. a
  logging daemon) previously reset the idle timer on every block and stalled
  the caller forever.
- **No fd-reuse corruption on capture teardown**: the original fd is now
  `take()`n on restore, so a stale fd number (reused by the OS for another
  file while a detached child stalled the drain) can never be dup2'd back
  onto the host's stdout/stderr.
- **Restore failure aborts instead of silently wedging**: if the captured
  fd cannot be restored, the host's stdio would be permanently swallowed;
  the process now aborts with a clear message rather than continuing
  corrupted.
- **Reader thread buffer raised to 64 KiB** (was 8 KiB); on hitting
  `max_capture_bytes` the crossing block keeps the bytes that fit and the
  thread keeps draining (discarding) instead of closing the read end — a
  verbose script's later writes keep working instead of failing with EPIPE,
  and the buffer never exceeds the cap.
- **`LibdenoOptions` / `RunOutput` rustdoc synced** (`capture_truncated`,
  byte-cap semantics) and worker-thread panic messages no longer claim to
  come from `run()` specifically.
- `docs/api.md` now documents `capture_stdout`/`capture_stderr`/
  `max_capture_bytes`/`features` and the `LibdenoRuntime`/`run_with`/
  `runtime::run_with_output` family.

### Performance

- **Cross-run module analysis cache**: deno_graph's `ModuleAnalyzer` +
  `ModuleInfoCacher` seams are now backed by a process-global cache keyed by
  (specifier, source hash), so warm runs — on every entry point, `run` or
  `run_with` — skip re-parsing and re-analyzing the transitive graph
  (previously the dominant per-run cost after the resolver stack was made
  reusable). Size-capped; cap configurable via
  `LIBDENO_ANALYSIS_CACHE_ENTRIES` (default 8192; overflow clears the cache).
- **CJS analysis cache wired in**: the in-memory CJS analysis cache (content-
  hash keyed, resolver-local) is enabled on the resolver stack's
  `NodeAnalysisCache` seam. The node resolution / package.json caches stay
  `None` deliberately: upstream's thread-local stores are keyed by path only
  with no invalidation path, so in-process filesystem changes between runs
  (an `npm install`, an edited package.json) would serve stale resolutions.
- **npm tarball ISIZE precheck**: for an explicit `.tgz` URL whose response
  body starts with gzip magic, the final four response bytes are checked as an
  `ISIZE` hint (the final member's size modulo 2^32). The configurable
  `LIBDENO_MAX_TARBALL_DECOMPRESSED_BYTES` value (default 1 GiB) is only this
  hint threshold, not a hard decompression limit; it does not identify the
  first consumed member or total extraction size, and downstream fallback may
  read decompressed output to end. The `.tgz` response-byte cap is also on
  reqwest's transport-decoded body, not wire bytes.
- **Disk-backed V8 code cache**: compiled script bytes now survive process
  restarts — CLI-style hosts (every npm-plugin invocation is a fresh process)
  skip recompilation on cold starts. Located under a dedicated
  `libdeno-v8-code-cache-v1` namespace below `LIBDENO_CODE_CACHE_DIR` or
  `<DENO_DIR>/code_cache`; without either the cache stays in-memory. Keyed by
  (specifier, type, source hash) so stale or
  cross-project entries can never be served; V8 validates code-cache data
  itself, and all disk I/O is best-effort (a read-only cache dir never fails
  a run). A nonblocking OS advisory lock serializes cooperating processes.
  Bounded disk maintenance is repeatable and evicts oldest entries first
  without touching files outside that namespace.

### Tests

- ISIZE guard unit tests (reject inflated trailer, pass small trailer, ignore
  non-tarball paths and non-gzip bytes).
- Cross-run analysis-cache invalidation test: a source change must drop the
  cached dependency list (v1 imports a dep, v2 drops it with the dep removed,
  v3 adds a new dep — all three runs must behave correctly).
- Windows-only test asserting capture is rejected with a `Configuration`
  error (runs on the Windows CI leg).
- CI job verifying the pinned `DENO_VERSION` / `TS_VERSION` constants exist
  upstream (deno tag + typescript npm version).

## 0.2.1

### Added

- **Output capture**: `run_with_output()` returns a `RunOutput` (`exit_code` +
  captured `stdout`/`stderr` bytes) when `LibdenoOptions::capture_stdout` /
  `capture_stderr` are set. The capture is fd-level and process-global for the
  duration of the run — other host threads printing during the run land in the
  captured buffer too (runs are serialized internally).
- **Tokio re-entry is handled automatically**: `run()` / `run_with()` /
  `run_with_output()` no longer error when called from inside a tokio runtime;
  they execute on a fresh thread instead. Async hosts (tokio/axum) previously
  had to build a `std::thread::spawn` + `join` escape themselves.
- **`LibdenoError::Configuration`** variant for host/configuration-level
  problems (e.g. an empty permission list without `allow_all_permissions`).
  The error message now spells out the v0.2.0 semantic change: an empty list
  no longer grants everything.

## 0.2.0

### Breaking changes (migration guide)

- **Empty permission list semantics inverted** (0.1.4 → 0.2.0): in 0.1.x an
  empty `LibdenoOptions.permissions` list granted *everything* (fail-open);
  since 0.2.0 it is a construction error unless `allow_all_permissions` is set
  (fail-closed). Migration: set `allow_all_permissions: true` for the old
  behavior, pass explicit `--allow-*` flags, or set `prompt: true` for
  interactive prompting.
- **`LibdenoError::Js` removed**: JS exceptions now surface as
  `LibdenoError::Runtime` / `LibdenoError::Core`.
- **`LibdenoError::Timeout` payload changed** from `Duration` to `String` (the
  human-readable reason: deadline exceeded, or subprocess handshake timeout).
- **Static file imports are permission-gated**: a static `import "./x.js"` now
  goes through the same read-permission check as dynamic access, honoring the
  `--allow-read` scope and the permission broker/hook. Previously such imports
  were served unconditionally.
- **`--allow-import` is accepted again** (it was rejected in 0.1.4): remote
  (`https:`/`jsr:`) module loading is gated by it, matching the deno CLI. There
  is no `--allow-net` fallback for module loading.
- **Web workers use their own permission container**: module loading inside
  `new Worker()` is gated by the worker's grants, not the main run's. The
  `worker-options` unstable feature is enabled.

### Added

- Fail-closed permission model with `prompt` mode (mirrors `deno run`).
- Permission broker / hook (`install_permission_hook`,
  `run_in_subprocess` child mode) with token authentication, deadline, and
  stdin-EOF semantics.
- Native addon (`require(".node")`) support verified end-to-end; `--allow-ffi`
  gates addon loading, matching `deno run`.
- Subprocess parent-side write deadline: a host that never services child mode
  yields `LibdenoError::Timeout` instead of hanging.
- 90+ tests including broker E2E, hook install semantics, child-mode auth,
  and install-once/mutual-exclusion coverage.
