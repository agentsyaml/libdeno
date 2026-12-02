# Security Policy

## Execution model

libdeno executes the JavaScript and TypeScript supplied by its host inside the
host process. Treat loaded code as trusted: Deno permissions restrict runtime
operations, but do not isolate V8 or protect the host from interpreter memory
corruption. Run untrusted code in a separate process with an OS-level sandbox
and resource policy, such as a container, seccomp, or Apple Seatbelt.

## Dependency updates

CI and crate publication run `cargo audit --deny warnings` against the checked-in
lockfiles; `.cargo/audit.toml` lists upstream advisories that currently lack a
usable fix in the Deno dependency stack. Builds and publication use `--locked`.
Applications should also review and audit their own lockfiles and sandbox code
they do not trust.

## Permissions

Permissions are opt-in. Supply explicit `--allow-*` capabilities; an empty
`LibdenoOptions.permissions` list returns `LibdenoError::Configuration` unless
`prompt` or `allow_all_permissions` is enabled. `-A` / `--allow-all` grants
every capability and should be reserved for trusted code. `prompt: true` asks
for decisions interactively.

`install_permission_broker` and `install_permission_hook` install a
process-global, install-once decision path that becomes the authority for
permission checks. Hooks cannot cross a subprocess boundary; use the broker
when decisions must involve another process. Install before runs or between
runs after workers stop: libdeno rejects installation during a run and rejects
new runs while installation is underway. Direct upstream/runtime broker
installations are outside this coordination and require caller-side
synchronization. See [Permission behavior](docs/permissions.md).

`LibdenoError::is_permission_error()` trusts concrete Rust permission error
types carried by `Runtime` or `Core` errors. JavaScript exception names, class
labels and `cause` fields do not identify permission denials. The Python API
uses this classification when mapping `Runtime` / `Core` errors to
`DenoPermissionError`.

### Path grants follow names, not inodes

`--allow-read` / `--allow-write` check the path a script names. Lexical escapes
are rejected: `..` and absolute paths outside a granted root fail with
`NotCapable`. Links are not resolved, so a grant on a directory also covers any
symbolic link inside it and any hard link to an outside file: the script can
read or overwrite the link target, and writing through a symlinked directory
creates files outside the granted root. Verified against Deno CLI 2.9.8, which
behaves identically; this is Deno's permission model, not a libdeno divergence.
`tests/path_grant_boundaries.rs` pins it.

The same rule governs `--allow-ffi=<path>`: a grant on a directory covers a
symbolic or hard link inside it, so `Deno.dlopen` loads a library that lives
outside the granted root. Measured with `--allow-ffi=<dir>` and a link to
`/opt/homebrew/Cellar/libuv/1.53.0/lib/libuv.1.0.0.dylib`: the direct path was
denied, the link inside the directory opened. Deno CLI 2.9.8 matches.

The consequence for a host: a path grant is only as tight as the filesystem
under that path. Do not grant write access to a directory that untrusted code
can populate with links, and treat a grant on a shared or world-writable
directory as a grant on whatever those links point at. For FFI this matters
more than for reads: loading a library is arbitrary native code in the host
process, so scope `--allow-ffi` to files the script cannot replace.

## Environment is not a capability

`--allow-env` grants the script read and write access to the host process
environment. That surface is larger than it looks: libdeno reads the host
environment to decide *how* a run executes, so any variable it trusts is
effectively a capability the script can grant itself.

libdeno therefore keeps these names off that surface, even under a bare
`--allow-env`:

- `LIBDENO_HOST_EXE` — selects the binary a subprocess run executes.
- `LIBDENO_CHILD_MODE`, `LIBDENO_CHILD_TOKEN`, `LIBDENO_SUPERVISOR_MODE`,
  `LIBDENO_SUPERVISOR_ENDPOINT`, `LIBDENO_SUPERVISOR_TOKEN` — authenticate a
  run request.
- `LIBDENO_ANALYSIS_CACHE_ENTRIES`, `LIBDENO_MAX_TARBALL_DECOMPRESSED_BYTES` —
  process-global resource knobs.
- `DENO_DIR`, `DENO_NO_PACKAGE_JSON`, `JSR_URL`, `NPM_CONFIG_REGISTRY`,
  `NPM_CONFIG_REPLACE_REGISTRY_HOST` (and lowercase aliases) — resolver inputs
  re-read on every run.

The escalation this prevents: a script sets `LIBDENO_HOST_EXE` to a binary it
wrote, and the host's next `run_in_subprocess` executes that binary — arbitrary
code with no `--allow-run`, outside every permission check. `DENO_DIR` and the
registry variables are the same shape one step removed: point them at a
location the script controls and a *later*, more privileged run fetches and
trusts the script's modules.
`-A` / `allow_all_permissions` bypasses the deny list along with every other
permission, so it remains a trusted-code-only setting.

A host that needs one of these values set must set it itself, from trusted
startup code, rather than let the script do it.

The deny list also holds inside a web worker, and `Deno.env.set` there writes
the same process environment the main thread sees. A worker created without an
explicit permission set inherits the run's `--allow-env` and can therefore
rewrite `PATH` or `HOME` for the rest of the process; a worker created with an
explicit set (`deno: { permissions: { read: [...] } }`) loses the capability and
its write is refused. See `tests/worker_env_scope.rs`.

### Residual risk: `HOME` and `PATH`

Two variables cannot go on that list, because scripts legitimately read them
and the upstream permission model cannot deny writes while allowing reads. Both
are still host-process state that a script can rewrite, and both steer later
runs:

- `HOME` selects which `$HOME/.npmrc` the resolver reads. A script that points
  it at a directory it controls changes the registry (and any credentials) a
  later `npm:` resolution uses.
- `PATH` selects which binary an allowed `--allow-run` name resolves to. A
  script that prepends a directory it controls makes a later run's
  `Deno.Command("git")` execute its own `git`, even though the grant was
  `--allow-run=git`.

Both were reproduced against this tree and pinned by `tests/env_cross_run.rs`:
one run rewrites `PATH`, then a later in-process run holding only
`--allow-run=git` executes the script's own `git`. The same test shows a
subprocess run leaves the host environment untouched, which is the mitigation
below in its simplest form. They are documented rather than denied:
blocking them would break ordinary scripts that read `HOME` or `PATH`, which is
most of them. The mitigation is architectural, not per-variable — do not run
untrusted code in the same process as a more privileged run. Give each trust
level its own process, or restart the host between trust domains. A host that
needs a specific value can also set it itself from trusted startup code and
avoid granting `--allow-env` at all.

## Known Upstream-Tracked Advisories

The existing entries are ignored in `.cargo/audit.toml` because only the
upstream Deno stack can fix them. Advisories without a static ignore use
separate, expiring CI exceptions described after the table. Remove exceptions as
fixes flow into the tree.

| Advisory | Crate | Issue | Upstream |
|---|---|---|---|
| RUSTSEC-2026-0118 | hickory-proto 0.25.x | NSEC3 denial-of-service, `patched = []` | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0118) / [GHSA-3v94-mw7p-v465](https://github.com/hickory-dns/hickory-dns/security/advisories/GHSA-3v94-mw7p-v465) |
| RUSTSEC-2026-0119 | hickory-proto 0.25.x | Denial-of-service, fixed `>= 0.26.1` (deno main not moved off 0.25) | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0119) / [GHSA-q2qq-hmj6-3wpp](https://github.com/hickory-dns/hickory-dns/security/advisories/GHSA-q2qq-hmj6-3wpp) |
| RUSTSEC-2023-0071 | rsa 0.9.x | CVE-2023-49092 (Marvin timing attack), `patched = []` — no stable fixed release | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2023-0071) / [RustCrypto/RSA#626](https://github.com/RustCrypto/RSA/issues/626) |
| RUSTSEC-2026-0285 | rustls 0.23.40 | TLS 1.3 handshake messages incorrectly accepted across encryption-level boundaries, fixed `>= 0.23.45` — `deno_tls` 0.247.0 exact-pins `rustls = "=0.23.40"` | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0285) |
| RUSTSEC-2026-0346 | rustls 0.23.40 | Custom session-store `Debug` output can expose TLS secrets, fixed `>= 0.23.46` | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0346) |
| RUSTSEC-2026-0348 | rustls 0.23.40 | Brotli certificate decompression can allocate up to 1 GiB before authentication, fixed `>= 0.23.46` | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0348) |
| RUSTSEC-2026-0349 | rustls 0.23.40 | Unauthenticated ServerHello can downgrade later connections to classical key exchange, fixed `>= 0.23.46` | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0349) |
| RUSTSEC-2026-0387 | crypto-bigint 0.5.5 | Secret-dependent branches in supposedly constant-time arithmetic, fixed `>= 0.7.6` — `elliptic-curve` 0.13 in the Deno stack still depends on crypto-bigint 0.5 | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0387) |
| RUSTSEC-2026-0487 … -0551 | hickory-proto 0.25.2 | SVCB/HTTPS parsing panics, DNS header memory amplification, and DNSSEC validation defects; fixed `>= 0.26.2`, and Deno 2.9.8 still pins 0.25 | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0487) |
| RUSTSEC-2026-0514 | hickory-resolver 0.25.2 | `lookup` returned records that failed DNSSEC validation; fixed `>= 0.26.2` | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0514) |
| RUSTSEC-2026-0459 | libsqlite3-sys 0.38.2 | Bundled SQLite < 3.54.0 can return uninitialized page-cache memory; fixed in 0.39.0, which needs `rusqlite` 0.41 | [CVE-2026-119375](https://nvd.nist.gov/vuln/detail/CVE-2026-119375) |
| RUSTSEC-2026-0574 … -0582 | heapless 0.8.0 | Unsound collection APIs (use-after-free, inconsistent state, broken invariants); fixed `>= 0.9.4` — `faster-hex` in `deno_kv` pins 0.8 | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0574) |
| RUSTSEC-2026-0620 | curve25519-dalek 4.1.3 | AVX-512 backend returns incorrect scalar multiplications; affects `1.1.0–5.0.0`, fixed `>= 5.1.0`, which needs `ed25519-dalek` 3.x — Deno 2.9.8 pins 4.1.3 | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0620) |
| RUSTSEC-2026-0619 | hipstr 0.6.0 | Informational: `Local` (`Rc`) backed strings implement `Send`, allowing data races from safe code; fixed `>= 0.8.1`. `capacity_builder` 0.5.0 pins `hipstr ^0.6` for `deno_ast`, and no 0.6.x fix exists. The release is also yanked | [rustsec.org](https://rustsec.org/advisories/RUSTSEC-2026-0619) |

The CI wrapper (`audit-with-temporary-exceptions.py`) applies time-limited
exceptions, each only while its exact pinned version is in the lockfile:

| Exception | Advisories | Expires (UTC) |
|---|---|---|
| rustls 0.23.40 | RUSTSEC-2026-0346, -0348, -0349 | 2027-01-31 |
| crypto-bigint 0.5.5 | RUSTSEC-2026-0387 | 2027-01-31 |
| zstd 0.13.2, zstd-safe 7.2.4, zstd-sys 2.0.16+zstd.1.5.7 | RUSTSEC-2026-0391, -0395, -0396, -0397, -0398, -0399, -0400, -0401, -0402, -0403, -0404, -0405, -0406, -0410 | 2027-01-31 |
| hickory-proto 0.25.2 | RUSTSEC-2026-0487, -0489, -0490, -0491, -0504, -0505, -0511, -0512, -0530, -0531, -0532, -0549, -0550, -0551 | 2027-01-31 |
| hickory-resolver 0.25.2 | RUSTSEC-2026-0514 | 2027-01-31 |
| libsqlite3-sys 0.38.2 | RUSTSEC-2026-0459 | 2027-01-31 |
| heapless 0.8.0 | RUSTSEC-2026-0574 … -0582 | 2027-01-31 |
| curve25519-dalek 4.1.3 | RUSTSEC-2026-0620 | 2027-01-31 |

On or after an expiry date the wrapper fails the audit instead of ignoring the
advisory; other audit findings remain fatal throughout. These are real risks:
custom session-store logs may expose secrets, Brotli-enabled certificate
processing can be exhausted by a malicious peer, affected connections may lose
post-quantum key exchange, and secret integers used in the affected
crypto-bigint operations may leak through timing. The hickory entries cover
parser panics and DNSSEC validation defects reachable when a script resolves
attacker-influenced names; the libsqlite3-sys entry covers uninitialized memory
returned when a crafted database is opened with a sibling `-wal`; the heapless
entries are unsound collection APIs reached through `faster-hex` inside
`deno_kv`. Remove each exception as soon as an upstream Deno update moves past
the pinned version (rustls >=0.23.46, crypto-bigint >=0.7.6, hickory >=0.26.2,
rusqlite >=0.41, heapless >=0.9.4, curve25519-dalek >=5.1.0 with
`ed25519-dalek` 3.x). The curve25519-dalek backend that carries the bug is only
compiled on nightly with AVX-512 runtime selection, so stable builds — the
toolchain this crate ships — do not contain it.

`hipstr` 0.6.0 is yanked as well as unsound. cargo-audit has no per-crate yank
exception, so the wrapper accepts exactly that pin and fails on any other
yanked crate in the lockfile. The accepted zstd risks include
memory-safety defects in
streaming/seekable APIs and a WebAssembly allocator-shim corruption on allocation
failure; they are not fixed locally. Deno node 0.198.0 pins this chain, and
upstream main still retains it, so the fixes remain unavailable through Deno.
Remove this exception when upstream Deno selects zstd >=0.14.3, zstd-safe
>=8.2.0, and zstd-sys >=2.1.2, or by 2027-01-31.

Informational (no vulnerability): bincode 1.x (RUSTSEC-2025-0141),
rustls-pemfile (RUSTSEC-2025-0134), smartstring (RUSTSEC-2026-0249), paste
(RUSTSEC-2024-0436), chrono 0.4 (RUSTSEC-2026-0543) — all unmaintained;
rand 0.8 (RUSTSEC-2026-0097) — unsound, no fix; hipstr 0.6.0 (RUSTSEC-2026-0619)
— unsound, fixed in 0.8.1. All are deno-stack transitive dependencies; libdeno
cannot replace them.

Separately, **rusty_v8** (the V8 binding) rolls continuously: the exact V8
version shipped in a given libdeno release depends on the
`deno_core`/`deno_runtime` pin.

## Reporting a Vulnerability

Private vulnerability reporting is **not yet enabled** on this repository.
Please report via:

- **GitHub Issues**: <https://github.com/agentsyaml/libdeno/issues> — open an
  issue, prefer including the `security` label and as much detail as possible
  (affected version, repro, impact).

Alternatively, contact the maintainers and ask to enable **Private
vulnerability reporting** (repo → Settings → Code security and analysis →
Private vulnerability reporting); once enabled, the private channel is the
preferred route for anything that could be exploited before disclosure.

## Runtime boundaries

`--allow-*` permissions are checked per operation. A Web Worker created without
explicit `deno.permissions` shares the parent's live permission container, so
parent revocations apply inside it; a Worker created with explicit permission
arguments gets a forked copy that later parent changes do not affect.

The explicit set can narrow the parent's grants, never widen them. Asking for
more than the parent holds fails the run rather than silently clamping:
`read: true` under a parent `--allow-read=<one directory>` produces
`NotCapable: Can't escalate parent thread permissions`, and the worker never
starts. Pass the same descriptor the parent holds (or a narrower one) — a bare
`true` means "everywhere", which the parent did not grant. A worker that omits
`deno.permissions` inherits and is unaffected.

`max_heap_bytes` requests a best-effort V8 old-generation heap limit (minimum
8 MiB) for the main worker and Web Workers. It does not cap total V8/native/host
memory, RSS, CPU, or child-process memory. `execution_deadline` can interrupt
JavaScript at V8 interrupt checks, but not blocking system calls, native code,
subprocess waits, or blocked permission hooks. A run can outlast the deadline;
neither option is an OS resource limit.

In-process stdout/stderr capture redirects process-wide file descriptors and
allows only one run at a time; host threads writing to those descriptors are
captured too. `max_capture_bytes` limits each stream, but `None` leaves
in-process capture unbounded. In-process fd capture is unavailable on Windows.

`run_in_subprocess_with_output` pipes the direct child's streams on all
platforms and can run alongside other calls. Its cap limits retained output,
not child resources or descendants. The execution-control supervisor retains
64 KiB per stream by default and accepts explicit limits up to 96 KiB.

The pipe readers are budgeted process-wide: 64 slots, two per capture, so at
most 32 captures are in flight. A 33rd simultaneous capture fails immediately
with an `Io` error whose kind is `WouldBlock` — it is not queued, and a host
that treats every `Io` as fatal will see backpressure as a failure. The budget
is released as runs finish. A host that needs more concurrency uses
`run_in_subprocess`, which takes no pipe readers.

HTTP module bodies and npm metadata have a 256 MiB cap on bytes returned by
reqwest after transport decoding. Explicit npm `.tgz` responses have a 1 GiB
cap on the returned (still compressed) body. For gzip tarballs, an `ISIZE`
precheck compares the final four bytes—the final member's size modulo 2^32—to
`LIBDENO_MAX_TARBALL_DECOMPRESSED_BYTES` (default 1 GiB). This is only a hint:
it does not bound total decompressed output, including multi-member archives.
Upstream decoding can allocate before body checks. Each HTTP operation has a
300-second wall-clock budget, including retries and body reads; it is separate
from `execution_deadline`. npm lifecycle scripts are disabled by default.

These limits do not provide CPU or RSS isolation. Use an OS-level sandbox and
resource policy for untrusted code.

## Subprocess supervision

`run_in_subprocess` confines `Deno.exit` and runtime termination to the direct
child. It does not kill or contain the full descendant process tree; use an
OS-level supervisor when descendant cleanup matters. On Windows, waiting for
an overlapped write to finish can extend cleanup beyond the requested deadline.

Node `child_process.fork` hosts must call unsafe
`initialize_node_ipc_from_env()` from trusted startup code before creating
threads. The launcher must supply a valid connected `NODE_CHANNEL_FD` and
transfer unique ownership of its handle. Initialization is a one-time attempt,
including failures; after a handle is claimed, later validation failures close
it. Ordinary runs do not claim the environment channel. Never treat an
untrusted environment value as authority to claim an OS handle; see [the API
contract](docs/api.md#initialize_node_ipc_from_env).

Permission brokers and hooks are synchronous, process-global, install-once
decision paths. They override permission flags; a blocked callback stalls
permission checks. Panics that unwind from an in-process hook fail closed as a
denial, but aborting panic behavior can terminate the host. The upstream broker
can also terminate the process on connection failures; these exits cannot be
returned as `LibdenoError`.
