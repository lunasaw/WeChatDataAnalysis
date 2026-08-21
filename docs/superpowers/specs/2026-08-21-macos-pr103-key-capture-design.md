# macOS PR #103 Key Capture and Local Export Build Design

Date: 2026-08-21

## Context

The current installed WCDA 2.1.0 cannot automatically obtain the database key
for WeChat 4.1.13 build 269578. The UI calls `/api/get_keys`, which routes to the
packaged private macOS helper. Pull request #103, at commit
`62e95312a3e19fd222f56c8f608c7c2227385db3`, adds a recoverable LLDB-based
capture implementation, but does not connect it to an API or the UI.

The pull request also binds a prepared capture transaction to the PID that was
created during preparation. On the target machine, fully exiting WeChat causes
the main process to restart with a new PID. The saved PID therefore becomes
stale before capture can begin.

The user wants a local arm64 WCDA build that:

- is maintained in a public fork;
- replaces `/Applications/WeChatDataAnalysis.app` rather than installing next
  to it;
- exposes the recoverable LLDB workflow in the UI;
- safely handles the WeChat PID change;
- restores `/Applications/WeChat.app` to Tencent's official signature after
  every terminal path; and
- can decrypt and export the user's chat data normally.

The current official WeChat installation has already been restored and passes
`codesign --verify --deep --strict`. Its Team ID is `5A4RE8SF68`. Verified
original application backups already exist for WeChat 4.1.12 build 269365 and
WeChat 4.1.13 build 269578.

## Goal and Acceptance Boundary

The required end-to-end result is:

1. acquire the database key for the selected WeChat account;
2. restore and verify the Tencent-signed WeChat application;
3. decrypt the selected account's databases;
4. export representative chat data to HTML/ZIP; and
5. open and inspect the export successfully.

Existing native-core, image, voice, realtime, and export-integrity components
remain packaged and must not regress in ways that block this export path. This
change does not add unrelated features or redesign unrelated screens.

## Non-Goals

- Replacing or reverse-engineering WCDA's producer-signed native components.
- Publishing a notarized Developer ID release under the upstream identity.
- Supporting arbitrary WeChat installation paths for temporary in-place
  signing. The target remains `/Applications/WeChat.app`.
- Capturing keys from more than one WeChat main process at the same time.
- Persisting LLDB register values, captured passphrases, or database keys in
  transaction state or ordinary logs.
- Deleting existing recovery backups after a successful run.

## Repository and Branch

The implementation branch is `codex/pr103-macos-capture` in the public fork
`lunasaw/WeChatDataAnalysis`. Its base is the exact PR #103 head commit
`62e95312a3e19fd222f56c8f608c7c2227385db3`.

The branch will retain the pull request's four new macOS modules:

- `macos_db_key_capture.py`
- `macos_clone_capture.py`
- `macos_inplace_capture.py`
- `macos_db_key_discovery.py`

The implementation will wire the in-place capture path into a bounded service,
API, and UI. The clone-capture path remains an internal implementation detail
and is not exposed as a second user-facing mode for this build.

## Architecture

### Capture service

A new macOS capture service owns the transaction lifecycle. It wraps PR #103's
low-level preparation, preflight, capture, validation, and restoration
functions. Routers and UI code must not call those functions directly.

The service has one active transaction per WCDA backend process. Attempts to
start a second transaction return a conflict response containing the active
transaction's safe status. A process-level lock and a filesystem lock prevent
two WCDA processes from modifying WeChat concurrently.

The service exposes operations for:

- reading status;
- preparing and preflighting a transaction;
- starting the asynchronous wait/rebind/capture worker;
- cancelling and restoring;
- recovering a stale transaction; and
- consuming a successfully validated result through the existing key store.

The service is macOS-only. Existing Windows key acquisition paths are unchanged.

### Persistent state

The transaction state is a versioned JSON document written under WCDA's
existing macOS data/recovery root. Its directory mode is `0700`; the state file
mode is `0600`. Updates use a same-directory temporary file, `fsync`, and atomic
replacement.

The state contains only recovery and coordination metadata:

- schema version and transaction ID;
- current stage and timestamps;
- canonical WeChat bundle and executable paths;
- WeChat version and build;
- original signature identity and backup reference;
- prepared signature fingerprint or comparable invariant;
- initial and rebound PID metadata;
- selected probe database path fingerprint;
- breakpoint counts and preflight PID; and
- restoration and verification results.

The state must never contain a passphrase, database key, LLDB register dump, or
raw database page.

### State machine

The normal state progression is:

```text
idle
  -> backup_verified
  -> resigned
  -> launched
  -> preflight_passed
  -> waiting_restart
  -> rebound
  -> capturing
  -> restoring
  -> completed
```

Terminal recovery states are:

- `cancelled_restored`: the user cancelled and official WeChat was verified;
- `failed_restored`: capture failed and official WeChat was verified; and
- `recovery_required`: automatic restoration could not be verified.

No new transaction may start while the persisted state indicates a modified
WeChat application or `recovery_required`.

### API contract

The backend adds a dedicated router with these operations:

- `GET /api/macos-key-capture/status`
- `POST /api/macos-key-capture/prepare`
- `POST /api/macos-key-capture/capture`
- `POST /api/macos-key-capture/cancel`
- `POST /api/macos-key-capture/recover`

`prepare` accepts the canonical WeChat installation path and the selected
account's encrypted probe database path. It creates/verifies the backup,
temporarily signs and launches WeChat, and performs the first breakpoint
preflight. It returns only after reaching `preflight_passed` or a restored
failure state.

`capture` starts a background worker and returns promptly with the transaction
ID and `waiting_restart`. The UI polls `status`; a browser disconnect therefore
does not abandon a modified WeChat bundle. `cancel` sets a cancellation event
and blocks until restoration finishes or returns `recovery_required`.

Every response uses stable machine-readable error codes plus localized user
guidance. Responses never include a key until it has passed database validation
and official WeChat restoration has also passed.

The legacy `/api/get_keys` route remains available for the existing private
helper and for Windows. The macOS UI selects the new capture API when the
capability endpoint reports the local LLDB workflow as available.

## Safe PID Rebinding

The saved preparation PID is an observation, not the permanent identity of a
transaction. When capture begins, the worker watches for the prepared process
to exit and for one replacement WeChat main process to appear.

A replacement process is eligible only if all of these checks pass:

1. its canonical bundle and executable paths are inside
   `/Applications/WeChat.app`;
2. its bundle identifier matches the prepared application;
3. it belongs to the current console user and backend user;
4. its start time is later than the transaction's preparation time;
5. the installed application still has the exact expected temporary signing
   state and required debugging entitlements;
6. the verified recovery record still references the same WeChat version,
   build, target, and original backup; and
7. exactly one eligible main process exists.

If no candidate appears before the timeout, if multiple candidates appear, or
if any invariant changes, capture fails closed and restoration begins.

After rebinding, breakpoint discovery runs again against the new PID. Addresses
from the old process are never reused because ASLR can change them. The new
preflight record atomically replaces the old PID and breakpoint metadata before
the capture attach is allowed.

The UI tells the user to reopen WeChat and wait for WCDA to display “已连接，
现在登录” before submitting WeChat credentials. This avoids losing the PBKDF
call while breakpoint discovery is still running.

## UI Design

The existing decrypt page keeps the “自动获取密钥” entry point. On macOS, it
opens a focused capture wizard instead of issuing one long `/api/get_keys`
request.

### Step 1: Environment check

The wizard displays:

- WeChat version and build;
- selected account and probe database;
- official signature status;
- existing verified backup status;
- WCDA architecture;
- LLDB and developer-tool availability; and
- whether stale recovery state exists.

The primary action remains disabled until a readable encrypted probe database
for the selected account is available. This prevents validating a captured key
against the wrong account.

### Step 2: Explicit confirmation

The wizard explains that WCDA will temporarily close and sign
`/Applications/WeChat.app`, will not modify the chat-data directory, and will
restore the verified Tencent application at the end. No mutation occurs before
confirmation.

### Step 3: Prepare

The UI shows individual progress for backup verification, temporary signing,
launch, and breakpoint preflight. macOS may show an administrator authorization
dialog if application replacement or signing requires it.

### Step 4: Restart and rebind

Before instructing the user, the UI starts the capture worker. It then asks the
user to fully exit WeChat and reopen it. Status changes through:

- waiting for the original process to exit;
- waiting for the replacement process;
- replacement process verified;
- rediscovering breakpoints; and
- connected, now log in.

The user never enters or selects a PID.

### Step 5: Capture, restore, and validate

After login triggers the target derivation call, the UI shows capture,
restoration, signature verification, and database validation as separate
stages. Success is displayed only if both the database validation and official
WeChat verification succeed. The validated key is then placed into the existing
decrypt form and persisted through the existing key-store path.

### Cancellation and recovery UI

Once WeChat has been modified, closing the dialog is treated as “cancel and
restore,” not as a frontend-only dismissal. A visible action is always available
for “取消并恢复原版微信”.

If WCDA starts with a pending transaction, a blocking recovery banner replaces
the normal start action. It offers “立即恢复原版微信” and “打开日志目录”. New
capture attempts remain disabled until recovery is verified.

Failures identify the exact stage and offer only applicable actions:

- retry environment check;
- retry the current non-mutating step;
- cancel and restore;
- run recovery again; or
- open the log directory.

The old generic “当前微信版本暂不支持” message is reserved for a genuine
capability failure and is not used for recoverable workflow errors.

## Recovery and Safety

### Before mutation

The service requires `/Applications/WeChat.app` and verifies the official
Tencent signature before starting, unless a valid pending transaction already
explains the temporary signature. A non-official application with no trusted
recovery state is never overwritten automatically.

The original backup must match the current version/build and pass the existing
backup verification before temporary signing. Existing verified backups may be
reused; they are not overwritten.

### Restoration sequence

Every success, error, timeout, cancellation, graceful backend shutdown, and
stale-transaction recovery converges on the same idempotent restoration
function:

1. stop all transaction-owned debugger and WeChat processes;
2. revalidate the recorded original backup;
3. restore into a staging location on the Applications volume;
4. verify the staged bundle's signature and expected Tencent Team ID;
5. atomically replace the temporary WeChat bundle;
6. run `codesign --verify --deep --strict`; and
7. record the verified terminal state.

If the first restoration attempt fails for lack of permission, the service may
retry once through the repository's administrator execution mechanism. If
verification still fails, the state becomes `recovery_required`; the backup
and diagnostic metadata remain available and WCDA does not start another
capture.

The two existing verified WeChat backups remain untouched:

- `WeChat-4.1.12-269365-original.zip`
- `WeChat-4.1.13-269578-original.zip`

### WCDA replacement and rollback

The new WCDA bundle is built and tested outside `/Applications`. Immediately
before installation, the current `/Applications/WeChatDataAnalysis.app` is
copied to a timestamped recovery directory and verified as readable.

Installation stages the new app on the Applications volume, verifies it, then
renames it into place. User configuration under Application Support is not
deleted. If launch, backend health, or packaged-component smoke checks fail,
the installer restores the saved WCDA bundle and reports the failed gate.

## Logging and Sensitive Data

Logs may contain transaction IDs, stage changes, safe error codes, WeChat
version/build, old and new PIDs, breakpoint counts, and signature verification
results.

Logs must redact:

- captured passphrases and database keys;
- LLDB register and memory values;
- database page bytes and salts when they could identify the target data;
- full command output that can contain captured values; and
- authorization credentials or environment secrets.

The capture layer logs allowlisted structured fields rather than arbitrary
exception payloads from LLDB. Existing request/key redaction helpers are reused
and extended with regression tests. Real exported chats, databases, and logs
are never committed or uploaded to the fork.

## Native Runtime and Signing

The build uses the repository's pinned `macos-source-public` runtime through
`source-native-core-bootstrap.cjs`. At design time the pin is:

- release `macos-source-runtime-20260809-71122b5b-8e355001`;
- asset `wechatdataanalysis-macos-source-runtime-arm64-v1.tar.gz`;
- asset SHA-256
  `6b3f55102cee5e3a3337ae45e4d51f4b7445df3a55258a314b7f727d0e582484`;
  and
- expiry `1790059708`.

The bootstrap must validate the archive allowlist, pinned hashes, manifests,
architectures, signatures, and active build window. A verified cache hit is
allowed after the first successful download. An expired or mismatched runtime
blocks the build rather than falling back silently.

Producer-signed database-key helper, native client, broker, and integrity
binaries remain byte-for-byte unchanged during packaging. The source-public
runtime uses `same-user-direct-parent` host verification, so a protected
upstream signing identity is not required for this local source build.

The WCDA application is built with the repository's ordinary local macOS
profile and receives an ad-hoc hardened-runtime seal. The complete bundle must
pass `codesign --verify --deep --strict`. This is intentionally not presented as
an upstream notarized release.

Temporary signing of WeChat is scoped to an active recovery transaction and is
separate from signing the WCDA application itself.

## Testing Strategy

### Unit tests

Backend tests cover:

- every allowed and rejected state transition;
- one-active-transaction locking;
- eligible PID replacement and successful rebind;
- unchanged PID, missing PID, wrong user, wrong path, wrong signature, old
  start time, and multiple-candidate rejection;
- forced breakpoint rediscovery after PID change;
- stale preflight rejection;
- cancellation in each mutating stage;
- idempotent restoration;
- crash/startup recovery;
- backup and Team ID verification failure;
- key validation before persistence; and
- log redaction.

Router tests cover response codes, stable error payloads, asynchronous capture,
polling, cancellation, conflict handling, and macOS capability reporting.

Frontend tests cover wizard gating, status mapping, resume/recovery behavior,
close-as-cancel behavior, disabled duplicate starts, safe error text, and
successful key insertion into the existing decrypt form.

The original PR #103 test suite remains passing, including its macOS capture,
clone capture, discovery, and release-audit tests.

### Build and package tests

The arm64 build must pass:

- Python test suites related to macOS capture, key handling, decryption, native
  runtime, and export;
- frontend tests for the decrypt page and export flow;
- desktop Node tests for source runtime, packaging, and signing;
- `verify:mac:native`;
- packaged application smoke tests;
- architecture checks for the backend and native payloads; and
- strict recursive code-signature verification.

### Real-machine acceptance

On the target Mac, the final acceptance run uses WeChat 4.1.13 build 269578:

1. confirm official WeChat and the target account/database;
2. run the wizard and observe an actual PID replacement;
3. rebind, capture, and validate the key;
4. confirm `/Applications/WeChat.app` passes strict signature verification and
   Team ID `5A4RE8SF68` after capture;
5. decrypt the selected account;
6. export a representative conversation to HTML/ZIP;
7. open the export and inspect message count/range, text, and available media;
   and
8. confirm no pending recovery state remains.

The real acceptance run is local only. It does not publish personal data or
diagnostic artifacts.

## Delivery

The completed delivery includes:

- the public fork URL and implementation branch;
- implementation and design commit IDs;
- a local arm64 DMG/ZIP and unpacked application path;
- the installed `/Applications/WeChatDataAnalysis.app`;
- the timestamped previous-WCDA backup path;
- automated test and package-verification results; and
- the outcome of the end-to-end export acceptance run.

The build is complete only when the installed app can perform the required
export path and both WeChat and WCDA have verified recovery/rollback points.
