# macOS PR #103 Key Capture and Export Build Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build, install, and verify an arm64 WCDA fork that safely captures the database key from WeChat 4.1.13 build 269578 after a PID restart, restores official WeChat, and exports chat data successfully.

**Architecture:** Keep PR #103's low-level in-place LLDB and restoration code behind a single macOS capture service. Add explicit process identity and PID-rebind validation, expose an asynchronous FastAPI contract, drive it from a focused Vue wizard, and package the existing pinned `macos-source-public` runtime without changing producer-signed binaries.

**Tech Stack:** Python 3.11+, FastAPI, Pydantic, psutil, pytest, Vue 3/Nuxt 4, Vitest, Electron 40, Node.js 22, electron-builder, PyInstaller, macOS codesign/LLDB.

## Global Constraints

- Work only on `lunasaw/WeChatDataAnalysis` branch `codex/pr103-macos-capture`, based on PR #103 commit `62e95312a3e19fd222f56c8f608c7c2227385db3`.
- Target Apple Silicon (`arm64`) and the repository's macOS minimum system version `15.0`.
- Target `/Applications/WeChat.app`, bundle ID `com.tencent.xinWeChat`, WeChat 4.1.13 build 269578, and official Tencent Team ID `5A4RE8SF68`.
- Preserve and verify the existing original-WeChat backups; never overwrite or delete them.
- Preserve producer signatures and bytes for `wda_xkey_helper`, `libwechatdb_client.dylib`, `wechatdb_broker`, and `libwce_integrity.dylib`.
- Use pinned source runtime release `macos-source-runtime-20260809-71122b5b-8e355001`, asset SHA-256 `6b3f55102cee5e3a3337ae45e4d51f4b7445df3a55258a314b7f727d0e582484`, before expiry `1790059708`.
- Never put a passphrase, database key, LLDB register value, database page, or personal export data in transaction state, ordinary logs, commits, or GitHub artifacts.
- Do not expose the clone-capture implementation as a second user-facing mode.
- Do not change Windows key acquisition behavior.
- Do not replace `/Applications/WeChatDataAnalysis.app` until the unpacked app passes tests, native-runtime checks, package smoke tests, release audit, and strict recursive signature verification.
- Before network access, try direct access once; on failure retry with uppercase and lowercase proxy variables for `127.0.0.1:7890`.

---

## File Map

**New backend files**

- `src/wechat_decrypt_tool/macos_key_capture_service.py`: one-active-transaction orchestration, state-to-UI status mapping, background capture worker, cancellation, startup recovery, and safe result retention.
- `src/wechat_decrypt_tool/routers/macos_key_capture.py`: Pydantic request models and the five HTTP endpoints.

**New frontend file**

- `frontend/components/MacosKeyCaptureWizard.vue`: environment, confirmation, restart/rebind, capture, restoration, and recovery UI.

**New packaging file**

- `desktop/scripts/macos-source-runtime-build.cjs`: resolves and validates the pinned public source runtime once, then exposes exact native-core, XKey, and integrity build inputs.

**Primary modified files**

- `src/wechat_decrypt_tool/key_service.py`: shared encrypted probe-database resolver.
- `src/wechat_decrypt_tool/macos_db_key_capture.py`: trustworthy process identity enumeration.
- `src/wechat_decrypt_tool/macos_clone_capture.py`: LLDB monitor-ready sentinel and callback without exposing captured values.
- `src/wechat_decrypt_tool/macos_inplace_capture.py`: versioned transaction metadata, explicit PID rebind, and renewed preflight.
- `src/wechat_decrypt_tool/platform_support.py`: LLDB capture capability fields.
- `src/wechat_decrypt_tool/api.py`: router registration and startup/shutdown recovery hooks.
- `src/wechat_decrypt_tool/request_logging.py`: capture-specific secret-field redaction.
- `frontend/composables/useApi.js`: capture API methods.
- `frontend/pages/decrypt.vue`: launch/resume the wizard and accept a validated key.
- `desktop/scripts/build-backend.cjs`: stage source-public native-core, XKey, and integrity inputs.
- `desktop/scripts/macos-xkey-packaging.cjs`: accept the validated source-public XKey directory.
- `desktop/scripts/native-core-before-pack.cjs`: skip private-PKI evidence for source-public packages.
- `desktop/scripts/verify-macos-native.cjs`: verify the source-public inputs used by local builds.
- `desktop/src/native-core-runtime.cjs`: allow the exact source-public profile in a frozen local package.
- `desktop/src/main.cjs`: skip private-PKI trust installation for a source-public package.
- `src/wechat_decrypt_tool/native_core_client.py`: accept exact source-public native-core manifests when frozen.
- `src/wechat_decrypt_tool/macos_db_key_helper.py`: accept exact source-public XKey manifests when frozen.
- `desktop/scripts/macos-package-verifier.cjs`: verify source-public packages without protected host signer pins.
- `desktop/scripts/smoke-macos-package.cjs`: exercise the source-public packaged runtime.
- `tools/audit_macos_key_capture_release.py`: reject capture state/cache files in an app or ZIP.

**New tests**

- `tests/test_macos_key_capture_state.py`
- `tests/test_macos_process_rebind.py`
- `tests/test_macos_key_capture_service.py`
- `tests/test_macos_key_capture_router.py`
- `frontend/tests/macos-key-capture-wizard.test.js`
- `tests/test_macos_key_capture_frontend.py`
- `desktop/tests/macos-source-runtime-build.test.cjs`

---

### Task 1: Versioned Capture State and Encrypted Probe Selection

**Files:**
- Modify: `src/wechat_decrypt_tool/key_service.py`
- Modify: `src/wechat_decrypt_tool/macos_db_key_capture.py`
- Modify: `src/wechat_decrypt_tool/macos_inplace_capture.py`
- Test: `tests/test_macos_key_capture_state.py`
- Test: `tests/test_macos_inplace_capture.py`
- Test: `tests/test_wechat_decrypt_key_modes.py`

**Interfaces:**
- Produces: `resolve_probe_database(db_storage_path: str | Path | None) -> Path`
- Produces: `read_in_place_capture_state(debug_root: Path) -> dict[str, Any]`
- Produces: `update_in_place_capture_state(debug_root: Path, *, stage: str, changes: Mapping[str, Any] | None = None) -> dict[str, Any]`
- Changes: `prepare_in_place_capture(wechat_install_path: str | Path | None, *, backup_root: Path, debug_root: Path = DEFAULT_DEBUG_ROOT, transaction_id: str | None = None) -> dict[str, Any]`
- Preserves: schema-v1 state remains recovery-readable but cannot continue into capture.

- [ ] **Step 1: Write probe-selection and state-safety tests**

```python
def test_resolve_probe_database_prefers_encrypted_message_database(tmp_path: Path) -> None:
    storage = tmp_path / "db_storage"
    (storage / "message").mkdir(parents=True)
    (storage / "MicroMsg.db").write_bytes(b"SQLite format 3\x00" + b"\x00" * 4096)
    encrypted = storage / "message" / "message_0.db"
    encrypted.write_bytes(bytes(range(256)) * 16)
    assert resolve_probe_database(storage) == encrypted.resolve()


def test_state_writer_rejects_secret_fields(tmp_path: Path) -> None:
    write_in_place_capture_state(
        tmp_path,
        {"schema_version": 2, "transaction_id": "tx-1", "stage": "backup_verified"},
    )
    with pytest.raises(MacOSDBKeyCaptureFailure, match="敏感"):
        update_in_place_capture_state(
            tmp_path,
            stage="capturing",
            changes={"db_key": "ab" * 32},
        )
```

- [ ] **Step 2: Run the new tests and verify the missing interfaces fail**

Run: `uv run pytest tests/test_macos_key_capture_state.py -q`

Expected: collection fails because `resolve_probe_database` and public state helpers do not exist.

- [ ] **Step 3: Extract the shared encrypted probe resolver**

```python
def resolve_probe_database(db_storage_path: str | Path | None) -> Path:
    candidate = Path(_normalize_user_path(db_storage_path)).expanduser()
    files = _database_candidates_for_probe(candidate)
    for database in sorted(set(files), key=_sort_key_for_v4_probe):
        resolved = database.resolve(strict=True)
        with resolved.open("rb") as handle:
            page1 = handle.read(4096)
        if len(page1) >= 4096 and not page1.startswith(b"SQLite format 3"):
            return resolved
    raise RuntimeError(f"未在路径中找到可用于密钥校验的加密数据库文件: {candidate}")


def _resolve_v4_probe_db_file(db_storage_path: str | Path | None) -> Path:
    return resolve_probe_database(db_storage_path)
```

Keep `_resolve_v4_probe_db_file` as a compatibility wrapper so existing Windows tests and imports remain stable.

- [ ] **Step 4: Add schema-v2 public state helpers and a secret-field allowlist**

```python
STATE_SCHEMA_VERSION = 2
CAPTURE_STAGES = frozenset({
    "backup_verified", "resigned", "launched", "preflight_passed",
    "waiting_restart", "rebound", "capturing", "restoring",
    "cancelled_restored", "failed_restored", "recovery_required",
})
SENSITIVE_STATE_KEYS = frozenset({
    "db_key", "database_key", "key", "passphrase", "registers", "memory",
})


def update_in_place_capture_state(debug_root: Path, *, stage: str, changes=None):
    if stage not in CAPTURE_STAGES:
        raise MacOSDBKeyCaptureFailure("capture_stage_invalid", f"未知捕获阶段: {stage}")
    additions = dict(changes or {})
    if SENSITIVE_STATE_KEYS.intersection(str(key).lower() for key in additions):
        raise MacOSDBKeyCaptureFailure("capture_state_sensitive", "拒绝把敏感值写入捕获状态")
    state = read_in_place_capture_state(debug_root)
    state.update(additions)
    state["stage"] = stage
    state["updated_at"] = int(time.time())
    _write_state(debug_root, state)
    return state
```

`prepare_in_place_capture` generates or accepts a `uuid.uuid4().hex` transaction ID and persists version/build, original signature metadata, `prepared_at`, and initial PID. Recovery accepts schema 1 or 2; continuation APIs require schema 2.

Immediately after low-level preparation, the service adds non-secret probe identity metadata with `update_in_place_capture_state`: `probe_path_sha256 = sha256(os.fsencode(str(probe.resolve())))`, device, inode, and size. Before starting capture it stats the same runtime-only `_probe_db_path` and rejects `probe_database_changed` if those fields differ. The raw probe path and first-page bytes stay out of durable state.

- [ ] **Step 5: Run state, existing PR, and Windows resolver tests**

Run: `uv run pytest tests/test_macos_key_capture_state.py tests/test_macos_inplace_capture.py tests/test_wechat_decrypt_key_modes.py -q`

Expected: all tests pass; existing V4 selection behavior remains unchanged.

- [ ] **Step 6: Commit the state contract**

```bash
git add src/wechat_decrypt_tool/key_service.py src/wechat_decrypt_tool/macos_db_key_capture.py src/wechat_decrypt_tool/macos_inplace_capture.py tests/test_macos_key_capture_state.py tests/test_macos_inplace_capture.py tests/test_wechat_decrypt_key_modes.py
git commit -m "feat(macos): define capture state and probe selection"
```

---

### Task 2: Safe WeChat Process Identity and PID Rebind

**Files:**
- Modify: `src/wechat_decrypt_tool/macos_db_key_capture.py`
- Modify: `src/wechat_decrypt_tool/macos_inplace_capture.py`
- Test: `tests/test_macos_process_rebind.py`
- Test: `tests/test_macos_inplace_capture.py`

**Interfaces:**
- Consumes: schema-v2 state helpers from Task 1.
- Produces: immutable `MacOSWeChatProcess(pid: int, executable: Path, uid: int, create_time: float)`.
- Produces: `list_wechat_main_processes(wechat_app: Path) -> tuple[MacOSWeChatProcess, ...]`.
- Produces: `rebind_prepared_in_place_capture(wechat_install_path, *, backup_root, debug_root, timeout, cancel_event=None) -> dict[str, Any]`.
- Guarantees: breakpoint addresses are rediscovered after the PID changes.

- [ ] **Step 1: Write positive and negative identity tests**

```python
def test_rebind_accepts_one_new_same_user_process_and_repreflights(tmp_path: Path) -> None:
    replacement = MacOSWeChatProcess(202, WECHAT_EXE, 501, 1010.0)
    write_prepared_state(tmp_path, debug_pid=101, prepared_at=1000.0)
    with (
        patch("wechat_decrypt_tool.macos_inplace_capture.list_wechat_main_processes", return_value=(replacement,)),
        patch("wechat_decrypt_tool.macos_inplace_capture.os.getuid", return_value=501),
        patch("wechat_decrypt_tool.macos_inplace_capture._prepared_signature_is_valid", return_value=True),
        patch("wechat_decrypt_tool.macos_inplace_capture.preflight_capture_breakpoints", return_value={"pid": 202, "pbkdf_locations": 1, "key_return_locations": 0}) as preflight,
    ):
        result = rebind_prepared_in_place_capture(
            "/Applications/WeChat.app", backup_root=tmp_path / "backups",
            debug_root=tmp_path, timeout=1,
        )
    assert result["debug_pid"] == 202
    preflight.assert_called_once_with(pid=202, debug_root=tmp_path)


def test_rebind_rejects_multiple_eligible_processes(tmp_path: Path) -> None:
    write_prepared_state(tmp_path, debug_pid=101, prepared_at=1000.0)
    candidates = (
        MacOSWeChatProcess(202, WECHAT_EXE, 501, 1010.0),
        MacOSWeChatProcess(203, WECHAT_EXE, 501, 1011.0),
    )
    with (
        patch("wechat_decrypt_tool.macos_inplace_capture.list_wechat_main_processes", return_value=candidates),
        patch("wechat_decrypt_tool.macos_inplace_capture.os.getuid", return_value=501),
        patch("wechat_decrypt_tool.macos_inplace_capture._prepared_signature_is_valid", return_value=True),
        pytest.raises(MacOSDBKeyCaptureFailure) as failure,
    ):
        rebind_prepared_in_place_capture(
            "/Applications/WeChat.app", backup_root=tmp_path / "backups",
            debug_root=tmp_path, timeout=0,
        )
    assert failure.value.code == "debug_process_ambiguous"
```

Add equally explicit fixtures for wrong user (`debug_process_wrong_user`), pre-transaction start time (`debug_process_too_old`), wrong executable, cancellation, timeout, signature change, and zero renewed breakpoint locations.

- [ ] **Step 2: Run rebind tests and confirm they fail**

Run: `uv run pytest tests/test_macos_process_rebind.py -q`

Expected: FAIL because process identity and rebind functions are missing.

- [ ] **Step 3: Implement process enumeration with psutil**

```python
@dataclass(frozen=True)
class MacOSWeChatProcess:
    pid: int
    executable: Path
    uid: int
    create_time: float


def list_wechat_main_processes(wechat_app: Path) -> tuple[MacOSWeChatProcess, ...]:
    expected = (wechat_app / "Contents/MacOS/WeChat").resolve()
    matches = []
    for process in psutil.process_iter(("pid", "exe", "uids", "create_time")):
        try:
            executable = Path(str(process.info["exe"] or "")).resolve()
            uids = process.info["uids"]
            if executable == expected and uids is not None:
                matches.append(MacOSWeChatProcess(
                    pid=int(process.info["pid"]), executable=executable,
                    uid=int(uids.real), create_time=float(process.info["create_time"]),
                ))
        except (OSError, psutil.Error, TypeError, ValueError):
            continue
    return tuple(sorted(matches, key=lambda item: item.pid))
```

Retain `_find_wechat_main_pid` as a compatibility wrapper that returns a PID only for exactly one matching process.

- [ ] **Step 4: Implement explicit rebind and renewed preflight**

```python
def rebind_prepared_in_place_capture(
    wechat_install_path, *, backup_root: Path, debug_root: Path,
    timeout: float = 120.0, cancel_event=None,
) -> dict[str, Any]:
    state = read_in_place_capture_state(debug_root)
    wechat_app = normalize_wechat_app_path(wechat_install_path)
    _validate_state_target(state, wechat_app)
    _safe_backup_from_state(state, backup_root)
    if not _prepared_signature_is_valid(wechat_app):
        raise MacOSDBKeyCaptureFailure("in_place_signature_changed", "临时调试微信签名状态已变化", wechat_modified=True)
    _wait_until_pid_exits(int(state["debug_pid"]), timeout=timeout, cancel_event=cancel_event)
    replacement = _wait_for_single_replacement(
        wechat_app, old_pid=int(state["debug_pid"]), expected_uid=os.getuid(),
        prepared_at=float(state["prepared_at"]), timeout=timeout,
        cancel_event=cancel_event,
    )
    preflight = preflight_capture_breakpoints(pid=replacement.pid, debug_root=debug_root)
    state = update_in_place_capture_state(
        debug_root, stage="rebound",
        changes={"debug_pid": replacement.pid, "rebound_at": int(time.time()),
                 "preflight_pid": replacement.pid,
                 "pbkdf_locations": int(preflight.get("pbkdf_locations") or 0),
                 "key_return_locations": int(preflight.get("key_return_locations") or 0)},
    )
    return {**preflight, "debug_pid": replacement.pid, "transaction_id": state["transaction_id"]}
```

On timeout, cancellation, signature change, ambiguous candidates, or zero renewed breakpoints, raise `MacOSDBKeyCaptureFailure` with `wechat_modified=True`; the service in Task 3 owns terminal restoration.

`_wait_until_pid_exits` must observe the original PID as absent before replacement selection. `_wait_for_single_replacement` rechecks each returned candidate's canonical executable path, UID, PID inequality, and creation time even though `list_wechat_main_processes` already filters them; this keeps a mocked, raced, or stale enumeration result from bypassing identity checks.

- [ ] **Step 5: Make capture require the rebound preflight PID**

Update `_require_prepared_process` and `capture_prepared_in_place` so `stage` must be `rebound`, `preflight_pid == debug_pid`, and the on-disk breakpoint preflight PID equals the rebound PID. Do not auto-accept a different current PID.

- [ ] **Step 6: Run the complete low-level capture suite**

Run: `uv run pytest tests/test_macos_process_rebind.py tests/test_macos_inplace_capture.py tests/test_macos_db_key_capture.py tests/test_macos_clone_capture.py -q`

Expected: all tests pass, including original PR #103 tests.

- [ ] **Step 7: Commit safe rebind**

```bash
git add src/wechat_decrypt_tool/macos_db_key_capture.py src/wechat_decrypt_tool/macos_inplace_capture.py tests/test_macos_process_rebind.py tests/test_macos_inplace_capture.py
git commit -m "feat(macos): rebind restarted WeChat process safely"
```

---

### Task 3: Capture Service, Background Worker, and Recovery

**Files:**
- Create: `src/wechat_decrypt_tool/macos_key_capture_service.py`
- Modify: `src/wechat_decrypt_tool/macos_clone_capture.py`
- Modify: `src/wechat_decrypt_tool/macos_inplace_capture.py`
- Test: `tests/test_macos_key_capture_service.py`

**Interfaces:**
- Consumes: `resolve_probe_database`, preparation/preflight/rebind/capture/cleanup low-level functions.
- Produces: singleton `MACOS_KEY_CAPTURE`.
- Produces: `MacOSKeyCaptureService.status() -> dict[str, Any]`.
- Produces: `MacOSKeyCaptureService.inspect(wechat_install_path: str, db_storage_path: str) -> dict[str, Any]`, which performs no mutation.
- Produces: `MacOSKeyCaptureService.prepare(wechat_install_path: str, db_storage_path: str) -> dict[str, Any]`.
- Produces: `MacOSKeyCaptureService.start_capture(transaction_id: str) -> dict[str, Any]`.
- Produces: `MacOSKeyCaptureService.cancel(transaction_id: str | None = None) -> dict[str, Any]`.
- Produces: `MacOSKeyCaptureService.recover() -> dict[str, Any]`, `recover_on_startup()`, and `shutdown(timeout: float = 20.0)`.
- Changes: `capture_salt_matched_passphrase(*, pid: int, expected_salts: Iterable[str | bytes], probe_db_path: str | Path, timeout: int = 240, enable_key_return_fallback: bool = True, on_ready: Callable[[dict[str, int]], None] | None = None) -> str`; it invokes the callback only after LLDB has installed at least one live breakpoint.
- Changes: `capture_prepared_in_place(wechat_install_path: str | Path | None, *, backup_root: Path, probe_db_path: str | Path | None, timeout: int = 240, debug_root: Path = DEFAULT_DEBUG_ROOT, on_ready: Callable[[dict[str, int]], None] | None = None, on_stage: Callable[[str], None] | None = None) -> dict[str, Any]`; it forwards readiness and invokes `on_stage("restoring")` immediately before every terminal restoration path.

- [ ] **Step 1: Write service state-machine tests**

```python
def test_prepare_runs_backup_launch_and_preflight_before_waiting(tmp_path: Path) -> None:
    service = make_service(tmp_path)
    with (
        patch(SERVICE + ".resolve_probe_database", return_value=tmp_path / "message_0.db"),
        patch(SERVICE + ".prepare_in_place_capture", return_value={"transaction_id": "tx-1", "debug_pid": 101}),
        patch(SERVICE + ".preflight_prepared_in_place_capture", return_value={"pbkdf_locations": 1, "key_return_locations": 0}),
    ):
        status = service.prepare("/Applications/WeChat.app", str(tmp_path / "db_storage"))
    assert status["stage"] == "preflight_passed"
    assert status["transaction_id"] == "tx-1"
    assert "db_key" not in repr(status)


def test_inspect_validates_probe_and_signature_without_mutation(tmp_path: Path) -> None:
    service = make_service(tmp_path)
    with (
        patch(SERVICE + ".resolve_probe_database", return_value=tmp_path / "message_0.db"),
        patch(SERVICE + ".inspect_wechat_signature", return_value=OFFICIAL_SIGNATURE),
        patch(SERVICE + ".prepare_in_place_capture") as prepare,
    ):
        value = service.inspect("/Applications/WeChat.app", str(tmp_path / "db_storage"))
    assert value["environment"]["probe_database_readable"] is True
    assert value["environment"]["official_wechat_verified"] is True
    prepare.assert_not_called()


def test_worker_restores_before_exposing_validated_key(tmp_path: Path) -> None:
    service = make_service(tmp_path)
    service._status.transaction_id = "tx-1"
    service._probe_db_path = tmp_path / "message_0.db"
    with (
        patch(SERVICE + ".rebind_prepared_in_place_capture", return_value={"debug_pid": 202}),
        patch(SERVICE + ".capture_prepared_in_place", return_value={
            "db_key": "ab" * 32, "official_wechat_verified": True,
            "official_wechat_restored": True,
        }),
    ):
        service._run_capture_worker("tx-1")
    status = service.status()
    assert status["stage"] == "completed"
    assert status["result"]["db_key"] == "ab" * 32
```

Also add concrete tests for duplicate prepare conflict, cancel during rebind, worker exception restoration, startup stale recovery, recovery failure, wrong transaction ID, and shutdown timeout.

- [ ] **Step 2: Run service tests and verify they fail**

Run: `uv run pytest tests/test_macos_key_capture_service.py -q`

Expected: collection fails because `macos_key_capture_service` does not exist.

- [ ] **Step 3: Implement the service status contract and one-active lock**

```python
@dataclass
class _RuntimeStatus:
    transaction_id: str = ""
    stage: str = "idle"
    message: str = ""
    error_code: str = ""
    error_message: str = ""
    result: dict[str, Any] | None = None


class MacOSKeyCaptureService:
    def __init__(self, *, data_root: Path | None = None):
        self.recovery_root = Path(data_root or get_data_dir()) / "recovery"
        root = self.recovery_root / "macos-key-capture"
        self.debug_root = root / "state"
        self.default_backup_root = root / "wechat-app-backups"
        self._lock = threading.RLock()
        self._cancel_event = threading.Event()
        self._worker: threading.Thread | None = None
        self._status = _RuntimeStatus()
        self._backup_root = self.default_backup_root

    def status(self) -> dict[str, Any]:
        with self._lock:
            return _public_status(self._status, self.debug_root)
```

Use a lock file created with `O_CREAT | O_EXCL | O_NOFOLLOW`, store the backend PID, and remove it only if owned by the current process. A live foreign lock returns `capture_already_running`; a stale lock is recoverable only after confirming its PID is absent.

Before creating a new WeChat archive, `_select_backup_root` reads the installed version/build and signature, searches only regular files matching `recovery_root/*/WeChat-{version}-{build}-original.zip`, and calls `verify_original_wechat_backup` with the expected version and CDHash. It reuses the parent of the first verified match; otherwise it uses `default_backup_root`. On recovery, the recorded backup parent must resolve inside `recovery_root` and must not be a symlink. This reuses the retained `pr103-20260821` backup on the target machine without hardcoding that dated directory.

`inspect` verifies the platform/architecture, LLDB path, normalized default WeChat bundle identity/signature, encrypted probe readability, and reusable-backup availability. It returns version/build and boolean checks but never quits, launches, signs, attaches, creates a backup, or writes transaction state.

- [ ] **Step 4: Implement synchronous prepare and asynchronous capture**

```python
def start_capture(self, transaction_id: str) -> dict[str, Any]:
    with self._lock:
        self._require_transaction(transaction_id, allowed={"preflight_passed"})
        self._cancel_event.clear()
        self._set_status(stage="waiting_restart", message="等待微信重启")
        self._worker = threading.Thread(
            target=self._run_capture_worker, args=(transaction_id,),
            name="macos-key-capture", daemon=True,
        )
        self._worker.start()
        return self.status()


def _run_capture_worker(self, transaction_id: str) -> None:
    try:
        rebound = rebind_prepared_in_place_capture(
            DEFAULT_WECHAT_APP, backup_root=self._backup_root,
            debug_root=self.debug_root, cancel_event=self._cancel_event,
        )
        self._set_status(stage="rebound", message="已连接，现在登录",
                         safe_details={"debug_pid": rebound["debug_pid"]})
        update_in_place_capture_state(self.debug_root, stage="capturing")
        result = capture_prepared_in_place(
            DEFAULT_WECHAT_APP, backup_root=self._backup_root,
            probe_db_path=self._probe_db_path, debug_root=self.debug_root,
            on_ready=lambda counts: self._set_status(
                stage="capturing", message="已连接，现在登录",
                safe_details={"monitor_ready": True, **counts},
            ),
            on_stage=lambda stage: self._set_status(stage=stage, message="正在恢复原版微信"),
        )
        if result.get("official_wechat_verified") is not True:
            raise MacOSDBKeyCaptureFailure("official_restore_verify_failed", "原版微信恢复验证未通过")
        self._set_status(stage="completed", message="密钥已验证", result={"db_key": result["db_key"]})
    except Exception as exc:
        self._restore_after_worker_error(exc)
```

The service logger receives only transaction ID, stage, safe error code, version/build, PID, and breakpoint counts. Never pass `result` or arbitrary LLDB exception data to a logger.

Add the optional `on_stage` callback to the low-level function and call it before `_restore_after_terminal_path` in both its `except` and success branches. Callback failure is logged as a safe status-update error but must not skip restoration.

Implement monitor readiness with a root-owned temporary `ready.json` beside the existing result file. The generated LLDB `_setup` callback atomically writes only `pbkdf_locations` and `key_return_locations` after breakpoint installation. A short-lived Python watcher thread polls that file while `_run_as_administrator` blocks, validates both fields as non-negative integers with a positive sum, then invokes `on_ready`. It never reads `result.json`. The watcher always stops and joins in `finally`, and ready-file contents are deleted with the existing temporary directory.

- [ ] **Step 5: Implement cancel, startup recovery, and shutdown**

`cancel` sets the event and joins the worker for up to 20 seconds. If LLDB is already attached and the join times out, it calls `cleanup_in_place_capture`, whose force-for-restore path terminates the exact temporary WeChat process and lets LLDB exit; it then joins once more before returning. `recover_on_startup` checks the low-level state before any new capture and attempts `recover_stale_in_place_capture`. A failed recovery leaves status `recovery_required` and the durable state untouched. `shutdown` invokes the same path and never silently deletes state.

- [ ] **Step 6: Run service and low-level regression tests**

Run: `uv run pytest tests/test_macos_key_capture_service.py tests/test_macos_process_rebind.py tests/test_macos_inplace_capture.py -q`

Expected: all tests pass without background threads remaining alive.

- [ ] **Step 7: Commit the service**

```bash
git add src/wechat_decrypt_tool/macos_key_capture_service.py src/wechat_decrypt_tool/macos_clone_capture.py src/wechat_decrypt_tool/macos_inplace_capture.py tests/test_macos_key_capture_service.py
git commit -m "feat(macos): orchestrate recoverable key capture"
```

---

### Task 4: FastAPI Contract, Capability Reporting, and Lifecycle Hooks

**Files:**
- Create: `src/wechat_decrypt_tool/routers/macos_key_capture.py`
- Modify: `src/wechat_decrypt_tool/api.py`
- Modify: `src/wechat_decrypt_tool/platform_support.py`
- Modify: `src/wechat_decrypt_tool/routers/__init__.py`
- Test: `tests/test_macos_key_capture_router.py`
- Test: `tests/test_macos_platform_support.py`

**Interfaces:**
- Consumes: singleton service from Task 3.
- Produces: the five `/api/macos-key-capture/*` endpoints from the design.
- Produces capability fields: `database_key_capture_lldb`, `database_key_capture_lldb_note`, and `database_key_capture_recovery_required`.

- [ ] **Step 1: Write direct-router and capability tests**

```python
def test_capture_start_returns_background_status() -> None:
    with patch.object(router_module.MACOS_KEY_CAPTURE, "start_capture", return_value={
        "transaction_id": "tx-1", "stage": "waiting_restart", "terminal": False,
    }) as start:
        response = asyncio.run(router_module.start_capture(CaptureRequest(transaction_id="tx-1")))
    assert response["stage"] == "waiting_restart"
    start.assert_called_once_with("tx-1")


def test_capability_exposes_lldb_even_when_private_helper_is_unavailable() -> None:
    with (
        patch.object(platform_support, "current_platform", return_value="macos"),
        patch.object(platform_support.platform, "machine", return_value="arm64"),
        patch("wechat_decrypt_tool.platform_support.inspect_lldb_capture_capability", return_value={"available": True, "note": "ready", "recovery_required": False}),
        patch("wechat_decrypt_tool.macos_db_key_helper.inspect_macos_db_key_bundle", side_effect=RuntimeError("missing")),
    ):
        value = platform_support.runtime_capabilities()
    assert value["database_key_extraction"] is True
    assert value["database_key_capture_lldb"] is True
```

- [ ] **Step 2: Run router/capability tests and verify failure**

Run: `uv run pytest tests/test_macos_key_capture_router.py tests/test_macos_platform_support.py -q`

Expected: new endpoint and capability assertions fail.

- [ ] **Step 3: Implement Pydantic models and router error translation**

```python
class PrepareRequest(BaseModel):
    wechat_install_path: str = "/Applications/WeChat.app"
    db_storage_path: str
    confirmed: bool = False


class CaptureRequest(BaseModel):
    transaction_id: str


@router.post("/api/macos-key-capture/prepare")
async def prepare_capture(request: PrepareRequest):
    operation = MACOS_KEY_CAPTURE.prepare if request.confirmed else MACOS_KEY_CAPTURE.inspect
    return await _call_service(
        operation,
        request.wechat_install_path,
        request.db_storage_path,
    )


async def _call_service(function, *args):
    try:
        return await asyncio.to_thread(function, *args)
    except MacOSDBKeyCaptureFailure as exc:
        status = 409 if exc.code in {"capture_already_running", "capture_transaction_mismatch"} else 400
        raise HTTPException(status_code=status, detail={
            "code": exc.code, "message": str(exc),
            "recovery_required": bool(exc.wechat_modified),
        }) from None
```

Implement `status`, `capture`, `cancel`, and `recover` with the same stable detail shape. Unknown exceptions return a generic `capture_internal_error`; their raw strings are logged only through structured redaction.

The first wizard call sends `confirmed: false` and populates the environment-check screen. Only the explicit confirmation action repeats the request with `confirmed: true`, which is the sole branch allowed to call the mutating service method.

- [ ] **Step 4: Register the router and lifecycle hooks**

```python
app.include_router(_macos_key_capture_router)


@app.on_event("startup")
async def _startup_macos_capture_recovery() -> None:
    if is_macos():
        await asyncio.to_thread(MACOS_KEY_CAPTURE.recover_on_startup)


@app.on_event("shutdown")
async def _shutdown_macos_capture() -> None:
    if is_macos():
        await asyncio.to_thread(MACOS_KEY_CAPTURE.shutdown, 20.0)
```

Recovery failure must not prevent the API from starting; the service records `recovery_required` so the UI can offer retry.

- [ ] **Step 5: Add non-mutating capability inspection**

`inspect_lldb_capture_capability` checks Darwin, arm64, `/usr/bin/lldb`, default WeChat path, current signature or trusted pending state, writable recovery directories, and whether recovery is required. It does not quit, sign, launch, or attach to WeChat.

- [ ] **Step 6: Run router, lifecycle, capability, and request-redaction tests**

Run: `uv run pytest tests/test_macos_key_capture_router.py tests/test_macos_platform_support.py tests/test_request_log_redaction.py -q`

Expected: all tests pass; existing `/api/get_keys` tests still pass unchanged.

- [ ] **Step 7: Commit the API**

```bash
git add src/wechat_decrypt_tool/routers/macos_key_capture.py src/wechat_decrypt_tool/routers/__init__.py src/wechat_decrypt_tool/api.py src/wechat_decrypt_tool/platform_support.py tests/test_macos_key_capture_router.py tests/test_macos_platform_support.py
git commit -m "feat(api): expose macOS key capture workflow"
```

---

### Task 5: Vue Capture API and Wizard

**Files:**
- Modify: `frontend/composables/useApi.js`
- Create: `frontend/components/MacosKeyCaptureWizard.vue`
- Test: `frontend/tests/macos-key-capture-wizard.test.js`

**Interfaces:**
- Produces composable methods: `getMacosKeyCaptureStatus`, `inspectMacosKeyCapture`, `prepareMacosKeyCapture`, `startMacosKeyCapture`, `cancelMacosKeyCapture`, `recoverMacosKeyCapture`.
- Wizard props: `open`, `wechatInstallPath`, `dbStoragePath`, `capabilities`.
- Wizard emits: `captured(key: string)`, `close`, and `status(status: object)`.

- [ ] **Step 1: Write Vitest behavior tests**

```javascript
it('waits for rebound before asking the user to log in', async () => {
  api.getMacosKeyCaptureStatus
    .mockResolvedValueOnce({ stage: 'waiting_restart', transaction_id: 'tx-1' })
    .mockResolvedValueOnce({ stage: 'rebound', transaction_id: 'tx-1' })
  const wrapper = mount(MacosKeyCaptureWizard, { props: readyProps, global: apiProvide(api) })
  await wrapper.get('[data-action="start-capture"]').trigger('click')
  expect(wrapper.text()).toContain('完整退出并重新打开微信')
  await vi.advanceTimersByTimeAsync(500)
  expect(wrapper.text()).toContain('已连接，现在登录')
})


it('cancels and restores instead of closing while WeChat is modified', async () => {
  api.getMacosKeyCaptureStatus.mockResolvedValue({ stage: 'capturing', wechat_modified: true, transaction_id: 'tx-1' })
  const wrapper = mount(MacosKeyCaptureWizard, { props: readyProps, global: apiProvide(api) })
  await wrapper.get('[data-action="close"]').trigger('click')
  expect(api.cancelMacosKeyCapture).toHaveBeenCalledWith({ transaction_id: 'tx-1' })
  expect(wrapper.emitted('close')).toBeFalsy()
})
```

Add explicit tests for environment gating, prepare confirmation, recovery-required mode, completed-key emission, polling cleanup on unmount, retryable errors, and duplicate-click suppression.

- [ ] **Step 2: Run the wizard test and confirm failure**

Run: `npm --prefix frontend exec vitest run tests/macos-key-capture-wizard.test.js`

Expected: FAIL because component and composable methods do not exist.

- [ ] **Step 3: Add capture methods to `useApi`**

```javascript
const getMacosKeyCaptureStatus = () => request('/macos-key-capture/status')
const inspectMacosKeyCapture = (body) => request('/macos-key-capture/prepare', { method: 'POST', body: { ...body, confirmed: false } })
const prepareMacosKeyCapture = (body) => request('/macos-key-capture/prepare', { method: 'POST', body: { ...body, confirmed: true } })
const startMacosKeyCapture = (body) => request('/macos-key-capture/capture', { method: 'POST', body })
const cancelMacosKeyCapture = (body = {}) => request('/macos-key-capture/cancel', { method: 'POST', body })
const recoverMacosKeyCapture = () => request('/macos-key-capture/recover', { method: 'POST' })
```

Return all six methods from `useApi`.

- [ ] **Step 4: Implement a stage-driven wizard**

```javascript
const stagePresentation = {
  idle: { step: 0, title: '检查环境', message: '确认微信、数据库与恢复条件' },
  preflight_passed: { step: 2, title: '准备完成', message: '监测启动后再退出微信' },
  waiting_restart: { step: 3, title: '等待微信重启', message: '完整退出并重新打开微信' },
  rebound: { step: 3, title: '已连接，现在登录', message: '请登录刚才选择的同一账号' },
  capturing: { step: 4, title: '正在捕获', message: '请保持微信和 WCDA 打开' },
  restoring: { step: 4, title: '正在恢复原版微信', message: '完成前不要关闭应用' },
  completed: { step: 5, title: '密钥已验证', message: '腾讯原版微信已恢复' },
  recovery_required: { step: 5, title: '需要恢复原版微信', message: '恢复完成前不能开始新任务' },
}
```

Use a 500 ms polling interval only for non-terminal active stages. Use `aria-live="polite"`, a focus-trapped dialog, clear stage text, one primary action, and a persistent “取消并恢复原版微信” action after mutation. Follow the existing green/ivory visual language and mobile layout; do not introduce a new global design system.

- [ ] **Step 5: Emit a key only after completed status**

```javascript
watch(status, (value) => {
  const key = String(value?.result?.db_key || '').trim().toLowerCase()
  if (value?.stage === 'completed' && /^[0-9a-f]{64}$/.test(key)) {
    emit('captured', key)
    stopPolling()
  }
}, { deep: true })
```

Never render the key in the wizard or browser console.

- [ ] **Step 6: Run focused and full frontend tests**

Run: `npm --prefix frontend exec vitest run tests/macos-key-capture-wizard.test.js`

Run: `npm --prefix frontend test`

Expected: all tests pass.

- [ ] **Step 7: Commit the wizard**

```bash
git add frontend/composables/useApi.js frontend/components/MacosKeyCaptureWizard.vue frontend/tests/macos-key-capture-wizard.test.js
git commit -m "feat(ui): add macOS key capture wizard"
```

---

### Task 6: Decrypt Page Integration and Recovery Resume

**Files:**
- Modify: `frontend/pages/decrypt.vue`
- Test: `tests/test_macos_key_capture_frontend.py`
- Test: `tests/test_decrypt_image_keys_frontend.py`

**Interfaces:**
- Consumes: wizard and composable methods from Task 5.
- Produces: macOS “自动获取密钥” launches the wizard, not the legacy long `/api/get_keys` request.
- Preserves: Windows V4/Hook prompts and existing manual-key behavior.

- [ ] **Step 1: Write source-contract regression tests**

```python
def test_macos_decrypt_page_uses_capture_wizard_not_private_helper_request() -> None:
    source = (ROOT / "frontend/pages/decrypt.vue").read_text(encoding="utf-8")
    mac_start = source.index("const handleGetDbKey")
    mac_end = source.index("const shouldContinue", mac_start)
    mac_branch = source[mac_start:mac_end]
    assert "macosKeyCaptureOpen.value = true" in mac_branch
    assert "key_mode: 'macos_private_helper'" not in mac_branch
    assert "<MacosKeyCaptureWizard" in source
    assert "@captured=\"handleMacosKeyCaptured\"" in source


def test_page_resumes_pending_recovery_on_mount() -> None:
    source = (ROOT / "frontend/pages/decrypt.vue").read_text(encoding="utf-8")
    assert "getMacosKeyCaptureStatus" in source
    assert "recovery_required" in source
    assert "macosKeyCaptureOpen.value = true" in source
```

- [ ] **Step 2: Run the frontend contract tests and verify failure**

Run: `uv run pytest tests/test_macos_key_capture_frontend.py tests/test_decrypt_image_keys_frontend.py -q`

Expected: new assertions fail against the legacy macOS `/api/get_keys` branch.

- [ ] **Step 3: Mount the wizard and replace only the macOS branch**

```vue
<MacosKeyCaptureWizard
  :open="macosKeyCaptureOpen"
  :wechat-install-path="formData.wechat_install_path || '/Applications/WeChat.app'"
  :db-storage-path="formData.db_storage_path"
  :capabilities="platformCapabilities"
  @captured="handleMacosKeyCaptured"
  @close="macosKeyCaptureOpen = false"
/>
```

```javascript
const handleMacosKeyCaptured = (key) => {
  formData.key = key
  formErrors.key = ''
  error.value = ''
  warning.value = '数据库密钥已验证，腾讯原版微信已恢复。现在可以开始解密。'
  macosKeyCaptureOpen.value = false
}
```

`handleGetDbKey` clears stale form errors, verifies `database_key_capture_lldb`, and sets `macosKeyCaptureOpen.value = true`. Leave the Windows branch unchanged.

- [ ] **Step 4: Resume a pending or recovery-required transaction**

After platform capabilities load on mount, call `getMacosKeyCaptureStatus`. Open the wizard automatically only for `wechat_modified`, an active non-terminal stage, or `recovery_required`. Do not open it for `idle`, `completed`, or a restored terminal state.

- [ ] **Step 5: Run page, wizard, and existing decrypt tests**

Run: `uv run pytest tests/test_macos_key_capture_frontend.py tests/test_decrypt_image_keys_frontend.py tests/test_decrypt_step_navigation_frontend.py -q`

Run: `npm --prefix frontend exec vitest run tests/macos-key-capture-wizard.test.js`

Expected: all pass; Windows source-contract assertions remain intact.

- [ ] **Step 6: Generate the Nuxt static UI**

Run: `npm --prefix frontend run generate`

Expected: Nuxt exits 0 and produces `frontend/.output/public` with no hydration or import errors.

- [ ] **Step 7: Commit page integration**

```bash
git add frontend/pages/decrypt.vue tests/test_macos_key_capture_frontend.py tests/test_decrypt_image_keys_frontend.py
git commit -m "feat(ui): wire macOS capture into decrypt flow"
```

---

### Task 7: Source-Public Runtime Packaging for Local arm64 Builds

**Files:**
- Create: `desktop/scripts/macos-source-runtime-build.cjs`
- Modify: `desktop/scripts/build-backend.cjs`
- Modify: `desktop/scripts/macos-xkey-packaging.cjs`
- Modify: `desktop/scripts/native-core-before-pack.cjs`
- Modify: `desktop/scripts/verify-macos-native.cjs`
- Modify: `desktop/scripts/sign-macos.cjs`
- Modify: `desktop/scripts/after-pack.cjs`
- Modify: `desktop/scripts/macos-package-verifier.cjs`
- Modify: `desktop/scripts/smoke-macos-package.cjs`
- Modify: `desktop/src/native-core-runtime.cjs`
- Modify: `desktop/src/main.cjs`
- Modify: `src/wechat_decrypt_tool/native_core_client.py`
- Modify: `src/wechat_decrypt_tool/macos_db_key_helper.py`
- Modify: `desktop/package.json`
- Test: `desktop/tests/macos-source-runtime-build.test.cjs`
- Test: `desktop/tests/macos-xkey-packaging.test.cjs`
- Test: `desktop/tests/macos-native-core-packaging.test.cjs`
- Test: `desktop/tests/native-core-before-pack.test.cjs`
- Test: `desktop/tests/macos-xkey-signing.test.cjs`
- Test: `desktop/tests/package-config.test.cjs`
- Test: `desktop/tests/native-core-runtime.test.cjs`
- Test: `tests/test_macos_native_core_policy.py`
- Test: `tests/test_macos_db_key_helper.py`

**Interfaces:**
- Produces: `resolveMacosSourceBuildRuntime({ env, ensureImpl }) -> { profile, runtimeDir, nativeDir, dbKeyBundleDir, integrityNativePath, manifest }`.
- Changes: local `npm run dist:mac` automatically uses the pinned source-public runtime when protected producer variables are absent.
- Preserves: protected distribution build behavior and all Windows packaging paths.

- [ ] **Step 1: Write packaging tests for a source-public fixture**

```javascript
test('source build runtime resolves all three validated component roots', () => {
  const expected = {
    runtimeDir: '/cache/runtime', nativeDir: '/cache/runtime/native-core',
    dbKeyBundleDir: '/cache/runtime/db-key',
    integrityNativePath: '/cache/runtime/integrity/libwce_integrity.dylib',
    policy: { artifactState: 'source-public' },
    manifest: { releaseTag: 'macos-source-runtime-fixture' },
  }
  const env = {}
  const actual = resolveMacosSourceBuildRuntime({ env, ensureImpl: () => expected })
  assert.equal(actual.profile, 'macos-source-public')
  assert.equal(env.WCE_NATIVE_CORE_SOURCE_DIR, expected.nativeDir)
  assert.equal(env.WECHAT_TOOL_MACOS_DB_KEY_BUNDLE, expected.dbKeyBundleDir)
  assert.equal(env.WCE_INTEGRITY_NATIVE_PATH, expected.integrityNativePath)
})


test('beforePack does not require private PKI evidence for source-public manifest', () => {
  const result = prepareMacosSigningEvidence({
    manifest: { schemaVersion: 3, platform: 'macos', sourceRuntime: true,
                macosHostVerification: 'same-user-direct-parent' },
    signingDir,
  })
  assert.equal(result.profile, 'macos-source-public')
  assert.deepEqual(fs.readdirSync(signingDir), ['.gitkeep'])
})


test('source-public signing preserves every producer binary', () => {
  for (const name of [
    'wda_xkey_helper', 'libwechatdb_client.dylib',
    'wechatdb_broker', 'libwce_integrity.dylib',
  ]) {
    assert.match(signingSource, new RegExp(name.replaceAll('.', '\\\\.')))
  }
  assert.match(signingSource, /WCE_MACOS_SOURCE_PUBLIC_BUILD/)
  assert.match(signingSource, /identity:\s*"-"/)
})


test('packaged runtime accepts only the complete source-public profile', () => {
  const sourcePublic = sourcePublicManifestFixture()
  const policy = resolveNativeCoreRuntimePolicy({
    isPackaged: true, nativeDir: writeRuntime(sourcePublic),
    platform: 'darwin', nowUnix: sourcePublic.buildIssuedAtUnix + 1,
  })
  assert.equal(policy.artifactState, 'source-public')
  assert.throws(() => resolveNativeCoreRuntimePolicy({
    isPackaged: true,
    nativeDir: writeRuntime({ ...sourcePublic, macosHostVerification: 'unexpected' }),
    platform: 'darwin', nowUnix: sourcePublic.buildIssuedAtUnix + 1,
  }))
})
```

Add assertions that XKey source staging copies the exact allowlisted files, integrity uses the validated explicit path, protected artifact behavior is unchanged, and unknown external source paths are rejected.

- [ ] **Step 2: Run packaging tests and verify failure**

Run: `node --test desktop/tests/macos-source-runtime-build.test.cjs desktop/tests/macos-xkey-packaging.test.cjs desktop/tests/macos-native-core-packaging.test.cjs desktop/tests/native-core-before-pack.test.cjs desktop/tests/macos-xkey-signing.test.cjs desktop/tests/package-config.test.cjs desktop/tests/native-core-runtime.test.cjs`

Expected: source-public build input tests fail because current packagers require protected producer metadata and private-PKI evidence.

- [ ] **Step 3: Implement one validated source-runtime build resolver**

```javascript
function resolveMacosSourceBuildRuntime({ env = process.env, ensureImpl = ensureSourceNativeCore } = {}) {
  const result = ensureImpl({ arch: 'arm64', env, platform: 'darwin' })
  if (result?.policy?.artifactState !== 'source-public') {
    throw new Error('macOS local build requires the validated source-public runtime')
  }
  applySourceRuntimeEnvironment(env, result)
  return Object.freeze({
    profile: 'macos-source-public', runtimeDir: result.runtimeDir,
    nativeDir: result.nativeDir, dbKeyBundleDir: result.dbKeyBundleDir,
    integrityNativePath: result.integrityNativePath, manifest: result.manifest,
  })
}
```

Resolve once per build process and pass the returned object explicitly; do not independently trust three environment paths.

- [ ] **Step 4: Add source-public branches to backend staging**

`stageNativeCoreArtifacts` copies only `libwechatdb_client.dylib`, `wechatdb_broker`, and `wechatdb_native_build.json` from `sourceRuntime.nativeDir`. `stageMacosXkeyArtifacts` copies its exact `ARTIFACT_FILE_NAMES` from `sourceRuntime.dbKeyBundleDir`. `buildIntegrityNativeBinary` returns `sourceRuntime.integrityNativePath`. Each branch verifies files are regular, inside `sourceRuntime.runtimeDir`, and still match the runtime manifest before copying.

`validatePackagedBackend` accepts either the existing protected production manifest or the exact source-public profile (`sourceRuntime === true`, `macosHostVerification === "same-user-direct-parent"`) through `isSourcePublicNativeCoreManifest`. It rejects manifests that partially declare those fields.

- [ ] **Step 5: Make local verification and beforePack understand source-public**

```javascript
function prepareMacosSigningEvidence({ manifest, signingDir, env = process.env }) {
  if (manifest?.sourceRuntime === true && manifest?.macosHostVerification === 'same-user-direct-parent') {
    resetSigningEvidenceDirectory(signingDir)
    return { profile: 'macos-source-public', signingDir }
  }
  return stageMacosPrivatePkiEvidence({ env, manifest, signingDir })
}
```

`verify-macos-native.cjs` obtains local source inputs from the new resolver and verifies architecture, min OS, strict producer signature, manifest profile, XKey helper, integrity dylib, image helper, and ffmpeg. Protected `MACOS_DISTRIBUTION_BUILD=1` continues to require the existing protected variables.

For `WCE_MACOS_SOURCE_PUBLIC_BUILD=1`, `after-pack.cjs` must not run `codesign --force --deep`, because that would replace producer signatures before the custom signer runs. `sign-macos.cjs` uses explicit ad-hoc identity `-`, disables timestamps, preserves all four producer paths in its ignore predicate, records their SHA-256 hashes and signature identities before signing, signs the backend/Electron/app layers, and verifies the four hashes and identities are unchanged afterward. Ordinary protected distribution signing remains byte-for-byte behavior-compatible.

- [ ] **Step 6: Allow the exact source-public profile in frozen local runtime adapters**

In `desktop/src/native-core-runtime.cjs`, change the packaged gate from `!production` to `!production && !sourcePublic`, and return `artifactState: "source-public"` plus reason `source-public-artifacts` for that exact manifest. In `src/wechat_decrypt_tool/native_core_client.py`, accept `_is_source_public_native_core_build_manifest(manifest)` in the frozen macOS branch and still call `validate_native_core_authorization_policy` before returning. In `src/wechat_decrypt_tool/macos_db_key_helper.py`, remove only the `sys.frozen` rejection from the already exact `sourceRuntime + same-user-direct-parent` branch; retain every manifest, signature, provenance, expiry, and file allowlist check.

Add tests that a frozen exact source-public fixture passes and partial fields, wrong host verification, development builds, expired builds, signature mismatches, and source-public Windows artifacts still fail.

- [ ] **Step 7: Make packaged startup and verification profile-aware**

`desktop/src/main.cjs` resolves native-core policy before macOS trust setup. It calls `ensureMacosPrivatePkiTrust` only for `artifactState === "production"`; source-public logs `private-pki=not-required` and continues. `macos-package-verifier.cjs` and `smoke-macos-package.cjs` branch on `packagedNative.profile`: protected production keeps every current private-root/host-leaf/designated-requirement assertion, while source-public requires no private root, requires `sourceRuntime === true`, requires both direct-parent policies, verifies producer client/broker/helper/integrity hashes and signatures, and requires an ad-hoc backend/app signature.

Run: `uv run pytest tests/test_macos_native_core_policy.py tests/test_macos_db_key_helper.py -q`

Run: `node --test desktop/tests/native-core-runtime.test.cjs desktop/tests/package-config.test.cjs desktop/tests/macos-xkey-signing.test.cjs`

Expected: exact frozen source-public fixtures pass and all malformed/expired fixtures fail.

- [ ] **Step 8: Add a local source build script entry**

```json
"dist:mac": "npm run dist:mac:arm64:source",
"dist:mac:arm64:source": "cross-env WCE_MACOS_SOURCE_PUBLIC_BUILD=1 node scripts/macos-source-runtime-build.cjs -- npm run dist:mac:arm64:prepared",
"dist:mac:arm64:prepared": "npm run verify:mac:native && npm run build:ui && npm run build:backend && npm run build:icon && electron-builder --mac dmg zip --arm64 --publish never"
```

The wrapper forwards the validated environment to the child and rejects any command other than the fixed prepared build command.

- [ ] **Step 9: Run all desktop packaging tests**

Run: `node --test desktop/tests/*.test.cjs`

Expected: all tests pass; Windows and protected macOS policies remain unchanged.

- [ ] **Step 10: Commit packaging support**

```bash
git add desktop/scripts/macos-source-runtime-build.cjs desktop/scripts/build-backend.cjs desktop/scripts/macos-xkey-packaging.cjs desktop/scripts/native-core-before-pack.cjs desktop/scripts/verify-macos-native.cjs desktop/scripts/sign-macos.cjs desktop/scripts/after-pack.cjs desktop/scripts/macos-package-verifier.cjs desktop/scripts/smoke-macos-package.cjs desktop/src/native-core-runtime.cjs desktop/src/main.cjs src/wechat_decrypt_tool/native_core_client.py src/wechat_decrypt_tool/macos_db_key_helper.py desktop/package.json desktop/tests/macos-source-runtime-build.test.cjs desktop/tests/macos-xkey-packaging.test.cjs desktop/tests/macos-native-core-packaging.test.cjs desktop/tests/native-core-before-pack.test.cjs desktop/tests/macos-xkey-signing.test.cjs desktop/tests/package-config.test.cjs desktop/tests/native-core-runtime.test.cjs tests/test_macos_native_core_policy.py tests/test_macos_db_key_helper.py
git commit -m "build(macos): package the public source runtime"
```

---

### Task 8: Secret Redaction and Release Audit Gates

**Files:**
- Modify: `src/wechat_decrypt_tool/request_logging.py`
- Modify: `tools/audit_macos_key_capture_release.py`
- Modify: `tests/test_request_log_redaction.py`
- Modify: `tests/test_key_log_redaction.py`
- Modify: `tests/test_macos_key_capture_release_audit.py`
- Test: `tests/test_macos_key_capture_service.py`

**Interfaces:**
- Consumes: service/router status contract.
- Produces: capture-specific fields are redacted by shared request/error logging.
- Produces: release audit rejects state/cache/recovery artifacts and personal data.

- [ ] **Step 1: Write failing redaction and audit tests**

```python
def test_capture_payload_redacts_passphrase_and_debug_values() -> None:
    payload = redact_sensitive_log_data({
        "passphrase": "ab" * 32,
        "lldb_registers": {"x0": "secret"},
        "memory_dump": "private-bytes",
        "stage": "capturing",
    })
    assert payload["passphrase"] == "<redacted>"
    assert payload["lldb_registers"] == "<redacted>"
    assert payload["memory_dump"] == "<redacted>"
    assert payload["stage"] == "capturing"


def test_release_audit_rejects_capture_recovery_state(tmp_path: Path) -> None:
    app = tmp_path / "Example.app"
    state = app / "Contents/Resources/recovery/prepared-in-place-capture.json"
    state.parent.mkdir(parents=True)
    state.write_text("{}", encoding="utf-8")
    assert any("捕获状态" in item for item in _AUDIT.audit_directory(app))
```

- [ ] **Step 2: Run redaction/audit tests and verify failure**

Run: `uv run pytest tests/test_request_log_redaction.py tests/test_key_log_redaction.py tests/test_macos_key_capture_release_audit.py tests/test_macos_key_capture_service.py -q`

Expected: new capture-specific assertions fail.

- [ ] **Step 3: Extend normalized sensitive keys and audit names**

```python
_SECRET_LOG_KEYS.update({
    "passphrase", "lldbregisters", "registerdump", "memorydump", "databasepage",
})

CAPTURE_STATE_ENTRY_NAMES = {
    "prepared-in-place-capture.json", "breakpoint-preflight.json",
    "wechat-passphrase.json", "macos-key-capture.lock",
}
```

Audit directory and ZIP entry basenames case-insensitively. Retain existing personal-path and `.db`/`.log` checks.

- [ ] **Step 4: Prove service logs are metadata-only**

Use `caplog` around a simulated success and simulated LLDB exception containing a 64-hex secret. Assert the transaction ID and safe error code are present while the secret, its first eight characters, and its last eight characters are absent.

- [ ] **Step 5: Run targeted and complete Python tests**

Run: `uv run pytest tests/test_request_log_redaction.py tests/test_key_log_redaction.py tests/test_macos_key_capture_release_audit.py tests/test_macos_key_capture_service.py -q`

Run: `uv run pytest -q`

Expected: complete Python suite passes.

- [ ] **Step 6: Commit privacy gates**

```bash
git add src/wechat_decrypt_tool/request_logging.py tools/audit_macos_key_capture_release.py tests/test_request_log_redaction.py tests/test_key_log_redaction.py tests/test_macos_key_capture_release_audit.py tests/test_macos_key_capture_service.py
git commit -m "test(macos): enforce capture privacy and recovery gates"
```

---

### Task 9: Build, Cover-Install, and End-to-End Export Acceptance

**Files:**
- Verify: `desktop/dist/mac-arm64/WeChatDataAnalysis.app`
- Verify: `desktop/dist/WeChatDataAnalysis-2.0.11-mac-arm64.dmg`
- Verify: `desktop/dist/WeChatDataAnalysis-2.0.11-mac-arm64.zip`
- Preserve: `/Applications/WeChatDataAnalysis.app`
- Preserve: `/Applications/WeChat.app`

**Interfaces:**
- Consumes: all implementation tasks.
- Produces: installed local arm64 WCDA, timestamped WCDA rollback bundle, package artifacts, fork commits, and a successful local HTML/ZIP chat export.

- [ ] **Step 1: Confirm the branch, worktree, disk, and official WeChat baseline**

Run:

```bash
git status --short --branch
git log --oneline --decorate -10
df -h /Users/weidian/project/WeChatDataAnalysis
/usr/bin/codesign --verify --deep --strict --verbose=2 /Applications/WeChat.app
/usr/bin/codesign -dv --verbose=4 /Applications/WeChat.app
```

Expected: worktree clean, at least 12 GB free before dependency/build expansion, strict WeChat verification passes, and `TeamIdentifier=5A4RE8SF68` is present.

- [ ] **Step 2: Install locked dependencies**

Run:

```bash
uv sync --extra build --extra voice-transcription
npm --prefix frontend ci
npm --prefix desktop ci
```

Expected: all commands exit 0. If direct dependency download fails, rerun only the failed command with both uppercase and lowercase proxy variables from Global Constraints.

- [ ] **Step 3: Run all automated gates**

Run:

```bash
uv run pytest -q
npm --prefix frontend test
node --test desktop/tests/*.test.cjs
```

Expected: all suites pass. Record counts and elapsed times for delivery.

- [ ] **Step 4: Build arm64 DMG, ZIP, and unpacked app**

Run: `npm --prefix desktop run dist:mac`

Expected: the pinned source runtime is a `downloaded` or `verified-cache` result; all three artifacts exist under `desktop/dist`.

- [ ] **Step 5: Verify architecture, signatures, smoke behavior, and privacy**

Run:

```bash
/usr/bin/file desktop/dist/mac-arm64/WeChatDataAnalysis.app/Contents/Resources/backend/wechat-backend
/usr/bin/codesign --verify --deep --strict --verbose=2 desktop/dist/mac-arm64/WeChatDataAnalysis.app
npm --prefix desktop run smoke:mac -- desktop/dist/mac-arm64/WeChatDataAnalysis.app
uv run python tools/audit_macos_key_capture_release.py desktop/dist/mac-arm64/WeChatDataAnalysis.app desktop/dist/WeChatDataAnalysis-2.0.11-mac-arm64.zip
```

Expected: backend reports arm64, recursive codesign passes, smoke exits 0, and the audit finds no personal path, database, log, key cache, or capture state.

- [ ] **Step 6: Create a timestamped rollback copy of the installed WCDA**

Set the exact backup destination without reusing system variables:

```bash
WDA_ROLLBACK_ROOT="/Users/weidian/Library/Application Support/WeChatDataAnalysis/recovery/wcda-app-20260821"
/bin/mkdir -p "$WDA_ROLLBACK_ROOT"
/usr/bin/ditto /Applications/WeChatDataAnalysis.app "$WDA_ROLLBACK_ROOT/WeChatDataAnalysis-2.1.0-before-pr103.app"
/usr/bin/codesign --verify --deep --strict --verbose=2 "$WDA_ROLLBACK_ROOT/WeChatDataAnalysis-2.1.0-before-pr103.app"
```

Expected: backup exists and verifies before the installed app is touched.

- [ ] **Step 7: Stage and atomically replace WCDA**

Quit only WCDA, stage on the Applications volume, and verify the stage:

```bash
/usr/bin/osascript -e 'tell application id "com.lifearchive.wechatdataanalysis" to quit' || true
/usr/bin/ditto desktop/dist/mac-arm64/WeChatDataAnalysis.app /Applications/.WeChatDataAnalysis.codex-stage.app
/usr/bin/codesign --verify --deep --strict --verbose=2 /Applications/.WeChatDataAnalysis.codex-stage.app
uv run python -c 'from pathlib import Path; from wechat_decrypt_tool.macos_db_key_capture import _atomic_swap_paths; _atomic_swap_paths(Path("/Applications/WeChatDataAnalysis.app"), Path("/Applications/.WeChatDataAnalysis.codex-stage.app"))'
/bin/mv /Applications/.WeChatDataAnalysis.codex-stage.app /Applications/.WeChatDataAnalysis.codex-rollback.app
/usr/bin/codesign --verify --deep --strict --verbose=2 /Applications/WeChatDataAnalysis.app
```

The atomic swap leaves the previous WCDA at the stage path, which is then renamed to the rollback path. If final verification fails, atomically swap `/Applications/WeChatDataAnalysis.app` with `/Applications/.WeChatDataAnalysis.codex-rollback.app`, verify the restored app, and stop. The failed new bundle remains at the rollback path after the second swap; rename it to `.codex-failed.app`. Do not delete either bundle.

- [ ] **Step 8: Launch the installed app and run packaged health checks**

Run:

```bash
/usr/bin/open /Applications/WeChatDataAnalysis.app
/bin/sleep 5
/usr/bin/pgrep -fl '/Applications/WeChatDataAnalysis.app'
```

Expected: Electron and packaged `wechat-backend` processes are running. Verify the platform capability response in the app reports arm64 native runtime, realtime WCDB available, and LLDB capture available or a specific recoverable prerequisite.

- [ ] **Step 9: Perform the real WeChat 4.1.13 build 269578 capture**

In the decrypt page, choose the exact account `db_storage` directory, open “自动获取密钥”, pass environment checks, confirm temporary signing, and start monitoring. Fully exit and reopen WeChat. Wait until WCDA displays “已连接，现在登录”, then log into the same account.

Expected: status records old and new PIDs, renewed breakpoint count is positive, capture completes, the key is placed in the decrypt form, and no key value appears in logs.

- [ ] **Step 10: Verify official WeChat immediately after capture**

Run:

```bash
/usr/bin/codesign --verify --deep --strict --verbose=2 /Applications/WeChat.app
/usr/bin/codesign -dv --verbose=4 /Applications/WeChat.app
```

Expected: strict verification passes and `TeamIdentifier=5A4RE8SF68`. Confirm no pending state/lock is reported by the wizard.

- [ ] **Step 11: Decrypt and export representative chat data**

Use the captured key to decrypt the selected account. Open a representative conversation and export it as HTML/ZIP with the normal export UI. Open the output and inspect message count/time range, text, and available media.

Expected: export completes without native-core or integrity errors; the HTML opens locally and shows the selected conversation accurately. Personal export files remain outside the repository and are not uploaded.

- [ ] **Step 12: Finalize rollback placement and publish commits**

After successful capture/export, move the hidden rollback bundle into the verified recovery directory and re-verify both installed and rollback apps:

```bash
/bin/mv /Applications/.WeChatDataAnalysis.codex-rollback.app "/Users/weidian/Library/Application Support/WeChatDataAnalysis/recovery/wcda-app-20260821/WeChatDataAnalysis-2.1.0-atomic-rollback.app"
/usr/bin/codesign --verify --deep --strict --verbose=2 /Applications/WeChatDataAnalysis.app
/usr/bin/codesign --verify --deep --strict --verbose=2 "/Users/weidian/Library/Application Support/WeChatDataAnalysis/recovery/wcda-app-20260821/WeChatDataAnalysis-2.1.0-atomic-rollback.app"
git status --short --branch
git push origin codex/pr103-macos-capture
```

Expected: fork branch is current, worktree contains no personal/build artifacts, and delivery notes contain fork URL, commits, artifact paths, rollback paths, test results, WeChat signature result, and export acceptance result.
