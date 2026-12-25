# ADR-0005: Opt-in redacted trace storage, retention, and deletion policy

Status: PROPOSED — maintainer privacy review required before implementation.
Related: AG-32 / [issue #21](https://github.com/kanishkksinghh/AgentGuard-/issues/21).

This is a **design-only proposal**. It does not implement trace storage, modify
`src/agentguard/reporting/`, alter `SECURITY.md`, change `Suite`/`SuiteReport` schemas,
or alter `PASS`/`FAIL`/`ERROR` or CLI exit `0`/`1`/`2` semantics.

## Context and prerequisite gate

AgentGuard v0.1 writes only redacted `SuiteReport` JSON/Markdown/JUnit outputs and omits
raw `input`, `output`, `tool_calls`, `arguments`, canary values, and exception text.
Debugging complex or intermittent failures can motivate persisting trace artifacts, which
conflicts with privacy and data-minimization guarantees if raw payloads or unredacted
markers are retained on disk or left behind indefinitely.

AG-32 requires **maintainer privacy review** and an agreed threat model + retention and
deletion design before any runtime storage code is written.

## Proposed contract (strictly opt-in, off by default)

1. **Default off:** Neither `run_suite()`, `write_json_report()`, nor `agentguard run`
   persists trace records unless an explicit trusted Python `TraceStoragePolicy` (or
   explicit opt-in CLI/SDK flag approved separately) is supplied.
2. **Trusted configuration only:** Storage enablement, directory path, retention TTL /
   max-entry cap, and redaction policy come exclusively from trusted Python code or
   explicit CLI arguments — **never** from untrusted suite/fixture YAML/JSON files.
3. **Versioned redacted trace record (`trace_storage_version: 1`):**
   - `trace_storage_version`: exact integer `1`.
   - `suite_name`: synthetic bounded identifier (`1..128` chars).
   - `case_id`: `Identifier` (`^[A-Za-z0-9_.-]{1,80}$`).
   - `status`: `"PASS" | "FAIL" | "ERROR"`.
   - `checks`: ordered list of `{check_id, check_type, status, reason_code, evidence}`
     where `evidence` passes `_safe_evidence` and `EvidenceBudget` redaction first.
   - `redacted_summary`: bounded structural metadata only (e.g., `output_length: int`,
     `tool_call_count: int`, `tool_names_redacted: true`, `has_latency: bool`), **never**
     raw `input`, `output`, `arguments`, canary strings, or exception text.
   - `created_at_utc` and `expires_at_utc`: explicit ISO-8601 UTC timestamps computed by
     the trusted storage writer according to `retention_seconds`.

### Fail-closed redaction and error behavior

- Redaction runs **before** any disk write. If redaction fails, produces non-finite
  numbers, exceeds `MAX_BYTES` (`256 KiB` per trace file), or detects any forbidden raw
  field, the write fails closed with `TraceStorageError` (fixed content-free message) and
  writes nothing (temp file unlinked).
- Existing `PASS`/`FAIL`/`ERROR` verdicts and CLI exit codes `0`/`1`/`2` are never
  modified by trace storage; a storage failure in opt-in mode must fail explicitly rather
  than silently writing unredacted data.

## Retention, permissions, and deletion design

1. **Directory and file permissions:**
   - Trace storage directory created with restrictive owner-only permissions where
     supported by the OS (`0o700` on POSIX; `0o600` for trace files). On Windows, where
     POSIX mode bits are not enforced as ACLs, document the limitation explicitly and avoid
     putting traces in world-readable temp/shared paths.
   - Atomic writes via `tempfile.NamedTemporaryFile(..., dir=target_dir, delete=False)` +
     `os.fsync` + `os.replace`, rejecting symlinked target directories/files.
2. **Bounded retention (`max_entries`, `max_total_bytes`, `retention_seconds`):**
   - Enforce hard upper bounds on stored trace count, total directory bytes, and TTL.
   - Expired or over-cap entries are pruned deterministically (oldest `expires_at_utc`
     first) before writing new entries.
3. **Explicit deletion API (`purge_traces` / `delete_trace`):**
   - Provide an explicit deletion function to purge expired traces or wipe the entire
     trace store cleanly (`missing_ok=True`), returning only counts of deleted entries
     (never filenames or raw contents in public logs).
   - No background daemon or hidden auto-upload; all storage is strictly local.

## Threat and privacy boundaries

- **Untrusted:** fixture inputs, outputs, tool names/arguments, synthetic markers, and
  exception messages.
- **Trusted:** AgentGuard package and caller-supplied `TraceStoragePolicy`.
- **Non-claims:** Local file redaction and `0o700`/`0o600` permissions reduce accidental
  exposure but do not provide cryptographic encryption at rest, OS-level sandboxing,
  multi-tenant access control, or compliance/privacy certification. Public identifiers
  (`suite_name`, `case_id`, `check_id`, `reason_code`) remain visible and must stay
  synthetic.

## Concrete test plan (after maintainer privacy review)

1. **Opt-in default:** default `run_suite` / `write_json_report` / `agentguard run`
   creates zero trace files.
2. **Redaction-before-write & fail-closed:** synthetic canary/private strings in
   `input`, `output`, `tool_calls`, `arguments`, and raised exceptions never appear in
   stored trace files or `TraceStorageError` messages; injected redaction failure writes
   no file and leaves prior files untouched.
3. **Permissions & symlink rejection:** verify POSIX `0o700`/`0o600` modes (where
   supported) and rejection of symlink targets.
4. **Retention & deletion:** verify TTL expiration pruning, `max_entries`/`max_total_bytes`
   eviction order, and `purge_traces()` removing files cleanly.
5. **Compatibility & gates:** `PASS`/`FAIL`/`ERROR` and CLI exits `0`/`1`/`2` preserved;
   `ruff check .`, `ruff format --check .`, `pytest -q`, `pip check`, `build`, and
   clean-wheel verification pass.

## Maintainer decisions requested

- [ ] Complete privacy review of `redacted_summary` fields vs. zero-payload policy.
- [ ] Approve default-off opt-in boundary and default retention/size caps.
- [ ] Confirm Windows vs. POSIX permission documentation expectations in `SECURITY.md`.

AI assistance: design drafted with AI assistance at the requester's direction. No
independent community authorship or maintainer approval is implied; human review is
required before implementation or merge.
