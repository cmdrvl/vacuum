# vacuum

![vacuum: delivery survey, read-only. A painterly dashboard showing an incoming delivery of 47 mixed-type files (CSV, XLSX, PDF, HTML, TMP, Unknown) being surveyed by a read-only scanning sweep into a structured manifest with path, size, type, mtime, and mode columns. A counts summary shows the type breakdown and one flagged tmp file. A WHAT VACUUM WILL NOT DO panel shows four crossed-out actions: open, parse, modify, move. A receiving clerk's clipboard on the desk holds a handwritten delivery receipt stamped SURVEYED READ-ONLY.](docs/images/vacuum.webp)

> *Know what's there before you touch anything.*

<div align="center">

[![CI](https://github.com/cmdrvl/vacuum/actions/workflows/ci.yml/badge.svg)](https://github.com/cmdrvl/vacuum/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub release](https://img.shields.io/github/v/release/cmdrvl/vacuum)](https://github.com/cmdrvl/vacuum/releases)

**Know what's there before you touch anything.**

```bash
brew install cmdrvl/tap/vacuum
```

</div>

> **Try the interactive browser simulator:** Step through `vacuum`'s local CLI rules offline at **[cmdrvl.com/tools/vacuum/](https://cmdrvl.com/tools/vacuum/)** (zero uploads; runs as a browser simulator of the native CLI) · Browse all 17 interactive CLI demos at **[cmdrvl.com/tools/](https://cmdrvl.com/tools/)**.

---

You receive a data delivery. 47 files in a directory — CSVs, Excel workbooks, PDFs, a stray `.tmp` someone forgot to delete. Before you can hash them, fingerprint them, or lock them down, you need the answer to the simplest question in data: *what's actually there?*

**vacuum walks directories and emits a deterministic JSONL manifest — the same files in, the same manifest out, every time.** Each file gets a record with its path, size, modification time, and MIME type. No content reading, no transformation, no heuristics. Just enumeration — the reliable starting point for everything downstream.

### What makes this different

- **Deterministic by construction** — records sorted by `(relative_path, root)` byte-order. Same directory always produces byte-identical output.
- **Multi-root scanning** — scan `/data/q3` and `/data/q4` in one invocation; records from all roots interleave deterministically in a single manifest.
- **Nothing is silently dropped** — files that can't be stat'd produce `_skipped` records with warnings, not silent omissions.
- **Pipeline native** — JSONL output feeds directly into `hash`, `fingerprint`, and `lock` via Unix pipes.

---

## Quick Example

```bash
$ vacuum /data/dec
```

```jsonl
{"version":"vacuum.v0","path":"/data/dec/model.xlsx","relative_path":"model.xlsx","root":"/data/dec","size":2481920,"mtime":"2025-12-31T12:00:00.000Z","extension":".xlsx","mime_guess":"application/vnd.openxmlformats-officedocument.spreadsheetml.sheet","tool_versions":{"vacuum":"0.1.0"}}
{"version":"vacuum.v0","path":"/data/dec/tape.csv","relative_path":"tape.csv","root":"/data/dec","size":847201,"mtime":"2025-12-15T08:30:00.000Z","extension":".csv","mime_guess":"text/csv","tool_versions":{"vacuum":"0.1.0"}}
```

Two files inventoried — sorted, typed, timestamped, ready for `hash`.

```bash
# Filter to specific extensions:
$ vacuum /data/dec --include "*.csv" --include "*.xlsx"

# Exclude scratch files:
$ vacuum /data --exclude "*.tmp" --exclude ".DS_Store"

# Multiple roots, single manifest:
$ vacuum /data/q3 /data/q4 > q3q4-manifest.jsonl

# Full pipeline into lockfile:
$ vacuum /data/dec | hash | fingerprint --fp csv.v0 \
    | lock --dataset-id "dec" > dec.lock.json
```

---

## Where vacuum Fits

`vacuum` is the **first tool** in the stream pipeline — it discovers what exists.

```
vacuum  →  hash  →  fingerprint  →  lock  →  pack
(scan)    (hash)    (template)     (pin)    (seal)
```

Each tool reads JSONL from stdin and emits enriched JSONL to stdout. `vacuum` starts the chain by walking directories and producing the initial manifest.

---

## What vacuum Is Not

`vacuum` does not replace downstream tools.

| If you need... | Use |
|----------------|-----|
| Compute SHA256/BLAKE3 hashes | [`hash`](https://github.com/cmdrvl/hash) |
| Match files against template definitions | [`fingerprint`](https://github.com/cmdrvl/fingerprint) |
| Pin artifacts into a self-hashed lockfile | [`lock`](https://github.com/cmdrvl/lock) |
| Check structural comparability of CSVs | [`shape`](https://github.com/cmdrvl/shape) |
| Explain numeric changes between CSVs | [`rvl`](https://github.com/cmdrvl/rvl) |
| Bundle into immutable evidence packs | [`pack`](https://github.com/cmdrvl/pack) |

`vacuum` only answers: **what files exist, how big are they, and when were they last modified?**

---

## The Two Outcomes

`vacuum` emits exactly one domain outcome. Note: there is **no exit code 1** — either the scan completes or it refuses.

### 1. SCAN_COMPLETE (exit `0`)

All roots were enumerated. Individual file-level failures (e.g., permission denied on a single file) are recorded as `_skipped` records in the output stream — they don't prevent a successful scan.

```bash
$ vacuum /data/dec
# exit 0 — all files inventoried (some may be _skipped)
```

### 2. REFUSAL (exit `2`)

Cannot begin scanning. The root directory doesn't exist, isn't readable, or a filesystem error prevents the scan from starting.

```json
{
  "code": "E_ROOT_NOT_FOUND",
  "message": "Root path does not exist",
  "detail": { "root": "/data/nonexistent/" },
  "next_command": null
}
```

Refusals always include the error code and detail. Mechanical misuse cases, like passing a file instead of a directory, also include a concrete `next_command`.

---

## How vacuum Compares

| Capability | vacuum | `find` / `ls` | Custom script | `tree --json` |
|------------|--------|---------------|---------------|---------------|
| Deterministic sorted output | Yes | No | Depends | No |
| Structured JSONL records | Yes | No | You write it | Partial |
| Skipped file tracking | Yes (with warnings) | Silent | You write it | No |
| Multi-root interleaved output | Yes | No | You write it | No |
| Include/exclude glob filters | Yes | `find` only | You write it | No |
| MIME type guessing | Yes | No | You write it | No |
| Pipeline integration (hash/lock) | Yes | No | No | No |
| Audit trail (witness ledger) | Yes | No | No | No |

**When to use vacuum:**
- Start of a data pipeline — discover what artifacts exist before hashing and locking
- Audit and compliance — produce a reproducible inventory of a directory
- CI automation — machine-readable manifests that feed into downstream tools

**When vacuum might not be ideal:**
- You need recursive file search with complex predicates — use `find`
- You need file content analysis — use downstream tools (`hash`, `fingerprint`, `shape`)
- You need real-time filesystem watching — vacuum is a point-in-time snapshot

---

## Installation

### Homebrew (Recommended)

```bash
brew install cmdrvl/tap/vacuum
```

### Shell Script

```bash
curl -fsSL https://raw.githubusercontent.com/cmdrvl/vacuum/main/scripts/install.sh | bash
```

### From Source

```bash
cargo build --release
./target/release/vacuum --help
```

---

## CLI Reference

```bash
vacuum <ROOT>... [OPTIONS]
vacuum --robot-triage
vacuum capabilities --json
vacuum robot-docs guide
vacuum doctor <health|capabilities|triage|robot-docs> [OPTIONS]
vacuum doctor triage --json
vacuum witness <query|last|count> [OPTIONS]
```

### Arguments

- `<ROOT>...`: One or more directories to scan. At least one required.

### Options

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--include <GLOB>` | string | all files | Include pattern (repeatable) |
| `--exclude <GLOB>` | string | none | Exclude pattern (repeatable) |
| `--no-follow` | flag | `false` | Do not follow symlinks |
| `--no-witness` | flag | `false` | Suppress witness ledger recording |
| `--json` | flag | `false` | Accepted explicit machine-output intent; scans already emit JSONL |
| `--robot-triage` | flag | `false` | Emit one JSON health/capability/command payload for agents |
| `--describe` | flag | `false` | Print compiled `operator.json` to stdout, exit `0` |
| `--schema` | flag | `false` | Print JSONL record JSON schema, exit `0` |
| `--progress` | flag | `false` | Emit structured progress JSONL to stderr |
| `--version` | flag | `false` | Print `vacuum <semver>` to stdout, exit `0` |

### Agent Discovery

These commands are read-only and do not scan roots or append witness records:

```bash
vacuum --robot-triage
vacuum capabilities --json
vacuum robot-docs guide
```

Use `vacuum --json <ROOT>...` when you want to be explicit in automation. The flag is accepted as a no-op because normal scan stdout is already JSONL.

### Doctor Mode

`vacuum doctor` is a read-only diagnostic surface for agents and operators. It does not scan roots, read dataset file contents, append witness records, create witness directories, write `.doctor` artifacts, rewrite metadata, or use the network.

```bash
vacuum doctor health
vacuum doctor health --json
vacuum doctor capabilities --json
vacuum doctor triage --json
vacuum doctor robot-docs
vacuum doctor --robot-triage  # deprecated alias for doctor triage
```

There is no fix mode in this release. `vacuum doctor --fix` exits `2` and prints safe alternatives until a future fixer has detector, backup, inverse, and fixture coverage.

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | SCAN_COMPLETE (all roots enumerated) |
| `1` | Doctor found an unhealthy diagnostic (`cmdrvl.doctor.v1`) |
| `2` | REFUSAL or CLI error |

### Streams

- `stdout`: JSONL manifest records (one per file)
- `stderr`: progress diagnostics (with `--progress`) or warnings

---

## Output Record

Every discovered file produces one `vacuum.v0` record:

```json
{
  "version": "vacuum.v0",
  "path": "/data/dec/tape.csv",
  "relative_path": "tape.csv",
  "root": "/data/dec",
  "size": 847201,
  "mtime": "2025-12-15T08:30:00.000Z",
  "extension": ".csv",
  "mime_guess": "text/csv",
  "tool_versions": { "vacuum": "0.1.0" }
}
```

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `version` | string | no | Always `"vacuum.v0"` |
| `path` | string | no | Absolute path (OS-native separators) |
| `relative_path` | string | no | Path relative to root (forward slashes) |
| `root` | string | no | Absolute path of scan root |
| `size` | u64 | no | File size in bytes |
| `mtime` | string | no | ISO 8601 UTC with millisecond precision |
| `extension` | string | yes | File extension including dot (null if none) |
| `mime_guess` | string | yes | MIME type from extension lookup (null if unknown) |
| `tool_versions` | object | no | `{ "vacuum": "<semver>" }` |

### Skipped Records

Files that can't be stat'd (permission denied, broken symlinks) produce a skipped record:

```json
{
  "version": "vacuum.v0",
  "path": "/data/dec/protected.xlsx",
  "relative_path": "protected.xlsx",
  "root": "/data/dec",
  "size": null,
  "mtime": null,
  "extension": ".xlsx",
  "mime_guess": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
  "_skipped": true,
  "_warnings": [
    { "tool": "vacuum", "code": "E_FILE_PERMISSION", "message": "Cannot read file metadata", "detail": { "error": "Permission denied" } }
  ],
  "tool_versions": { "vacuum": "0.1.0" }
}
```

Skipped records flow downstream — `hash` passes them through, `lock` collects them in the `skipped` array.

---

## Refusal Codes

| Code | Trigger | Next Step |
|------|---------|-----------|
| `E_ROOT_NOT_FOUND` | Root path doesn't exist | Check path spelling and that directory exists |
| `E_ROOT_PERMISSION` | Can't read root directory | Check directory permissions |
| `E_IO` | Filesystem error preventing scan start | Check disk/mount health, or scan the parent directory if you passed a file |

Multiple roots: fail-fast on the first failing root.

---

## Troubleshooting

### "E_ROOT_NOT_FOUND" — directory doesn't exist

Check that the path is correct and the directory exists:

```bash
ls -la /data/dec/  # verify directory exists
vacuum /data/dec
```

### "E_ROOT_PERMISSION" — can't read directory

You don't have permission to read the root directory:

```bash
ls -la /data/  # check permissions on parent
# Fix: adjust permissions or run with appropriate access
```

### "E_IO" — passed a file instead of a directory

`vacuum` scans directories, not individual files. If you passed a file path like `vacuum analysis_results.json`, rerun it against the parent directory or `.`:

```bash
vacuum .
# or
vacuum reports/
```

### Skipped files in output

Individual files may be skipped due to permission issues or broken symlinks. These still produce records with `_skipped: true` — they don't prevent the scan from completing (exit 0). Check the `_warnings` array for details:

```bash
vacuum /data/dec | jq 'select(._skipped == true) | .path'
```

### Empty output — no files found

The directory exists but contains no files matching your include/exclude patterns:

```bash
# Check what's actually in the directory:
ls -la /data/dec/

# Check your patterns:
vacuum /data/dec --include "*.csv"  # too narrow?
```

### Include/exclude patterns not matching

Patterns are matched against `relative_path` (forward-slash normalized), not the absolute path:

```bash
# Wrong — matching against absolute path:
vacuum /data --include "/data/*.csv"

# Right — matching against relative path:
vacuum /data --include "*.csv"
vacuum /data --include "subdir/*.csv"
```

---

## S3 Scanning

Homebrew installs two commands: `vacuum` for local directories and `s3-to-vacuum` for S3 inventories. The adapter converts `aws s3 ls --recursive` output into `vacuum.v0` JSONL. From a source checkout, invoke it as `scripts/s3-to-vacuum`.

```bash
# Scan an S3 prefix
TZ=UTC s3-to-vacuum s3://my-bucket/data/2025/

# Multiple prefixes
TZ=UTC s3-to-vacuum s3://bucket/q3/ s3://bucket/q4/

# Check delivery completeness before downloading (with fingerprint struct-check)
TZ=UTC s3-to-vacuum s3://bucket/delivery/ \
  | fingerprint struct-check --rules package.sf.yaml

# If complete, pull down and run full pipeline locally
aws s3 sync s3://bucket/delivery/ /data/q3/
vacuum /data/q3 | hash | fingerprint --fp appraisal.v1 \
  | lock --dataset-id q3 > q3.lock.json
```

**Requirements:** Bash 4 or newer on `PATH`, an authenticated `aws` CLI with permission to list the bucket, and `jq`. Set `TZ=UTC` as above because the adapter labels listing timestamps as UTC without converting them.

The adapter uses the same required `vacuum.v0` fields as the local scanner: `path` and `root` use `s3://` URIs, `relative_path` is the key minus the normalized prefix, and `tool_versions` identifies the adapter. Records from all prefixes are sorted by `(relative_path, root)` and emitted as one JSONL stream. Listing failures and empty prefixes produce a refusal envelope on stdout and exit `2`; a completed inventory exits `0`.

**Limitations:** The adapter reads object listings, not object contents. It has no local scanner filters, symlink handling, per-file `_skipped` records, or witness recording. It buffers listings in memory and records in a temporary file before sorting, and its line-based parser cannot represent keys containing newlines. The full `vacuum → hash → fingerprint → lock` pipeline requires local files because hashing reads file contents; use `aws s3 sync` before running that pipeline.

---

## Limitations

| Limitation | Detail |
|------------|--------|
| **In-memory collection** | All records collected before emission (deterministic ordering requires it) |
| **Extension-based MIME** | MIME guessing uses file extension, not content sniffing — unknown extensions → `null` |
| **No content hashing** | vacuum doesn't read file contents — use `hash` for that |
| **No recursive exclude** | `--exclude` patterns match against relative paths, not directory tree structure |
| **Point-in-time snapshot** | No file watching — re-run vacuum to detect changes |
| **No scan verdict exit code 1** | Per-file failures are `_skipped` records, not partial outcomes (unlike `hash`/`lock`); `1` is reserved for unhealthy doctor state |

---

## FAQ

### Why a separate tool instead of using `find`?

`find` produces unstructured text that requires parsing. vacuum produces deterministic JSONL with rich metadata (size, mtime, MIME type, extension) that pipes directly into the rest of the pipeline. Same directory always produces identical output.

### Why does a scan never use exit code 1?

vacuum's job is enumeration, not transformation. Either the scan starts (exit 0) or it can't (exit 2). Per-file issues like permission denied are recorded as `_skipped` records in the output stream — they don't prevent the scan from completing.

### Why does vacuum collect all records before emitting?

Deterministic ordering. Records are sorted by `(relative_path, root)` byte-order, which requires seeing all files before emitting any. This trades latency for reproducibility.

### How does multi-root scanning work?

Records from all roots are interleaved by `relative_path`, with `root` as tiebreaker. This means files with the same relative path from different roots appear adjacent in the output.

### Can I scan multiple directories?

Yes — pass multiple roots:

```bash
vacuum /data/q3 /data/q4 /data/q1
```

All files from all roots appear in a single sorted manifest.

### How are symlinks handled?

By default, vacuum follows symlinks that resolve within the scanned root and resolves their
targets to canonical paths. A symlink escaping the root is emitted as `_skipped` with an
`E_SYMLINK_ESCAPE` warning and is never hashed or locked. Use `--no-follow` to retain link
metadata without traversing symlink directories.

### What MIME types does vacuum recognize?

Extension-based lookup from a built-in table: `.csv`, `.tsv`, `.txt`, `.json`, `.jsonl`, `.xml`, `.pdf`, `.xlsx`, `.xls`, `.parquet`, `.zip`, `.gz`, `.yaml`/`.yml`, and others. Unknown extensions produce `null`.

---

## Agent / CI Integration

For the full toolchain guide, see the [Agent Operator Guide](https://github.com/cmdrvl/.github/blob/main/profile/AGENT_PROMPT.md).

### Self-describing contract

```bash
$ vacuum --describe | jq '.exit_codes'
{
  "0": { "meaning": "SCAN_COMPLETE" },
  "2": { "meaning": "REFUSAL" }
}

$ vacuum --describe | jq '.pipeline'
{
  "upstream": [],
  "downstream": ["hash", "fingerprint", "lock", "pack"]
}
```

### Agent workflow

```bash
# 1. Scan directory
vacuum /data/dec > manifest.jsonl

case $? in
  0) echo "scan complete"
     wc -l manifest.jsonl ;;
  2) echo "refusal"
     cat manifest.jsonl | jq '.code'
     exit 1 ;;
esac

# 2. Count skipped files
skipped=$(jq -s '[.[] | select(._skipped == true)] | length' manifest.jsonl)
echo "skipped: $skipped"

# 3. Pipe into rest of pipeline
cat manifest.jsonl | hash | lock --dataset-id "dec" > dec.lock.json
```

### What makes this agent-friendly

- **Exit codes** — `0`/`2` map to success/error branching (no ambiguous exit 1)
- **Structured JSONL only** — stdout is always machine-readable
- **`--describe`** — prints `operator.json` so an agent discovers the tool without reading docs
- **`--schema`** — prints the record JSON schema for programmatic validation
- **Skipped records inline** — agents can filter `_skipped` records without separate error streams

---

<details>
<summary><strong>Witness Subcommands</strong></summary>

`vacuum` records every scan to an ambient witness ledger. You can query this ledger:

```bash
# Query by date range or outcome
vacuum witness query --tool vacuum --since 2026-01-01 --outcome SCAN_COMPLETE --json

# Get the most recent scan
vacuum witness last --json

# Count scans matching a filter
vacuum witness count --since 2026-02-01
```

### Subcommand Reference

```bash
vacuum witness query [--tool <name>] [--since <iso8601>] [--until <iso8601>] \
  [--outcome <SCAN_COMPLETE|REFUSAL>] [--input-hash <substring>] \
  [--limit <n>] [--json]

vacuum witness last [--json]

vacuum witness count [--tool <name>] [--since <iso8601>] [--until <iso8601>] \
  [--outcome <SCAN_COMPLETE|REFUSAL>] [--input-hash <substring>] [--json]
```

### Exit Codes (witness subcommands)

| Code | Meaning |
|------|---------|
| `0` | One or more matching records returned |
| `1` | No matches (or empty ledger for `last`) |
| `2` | CLI parse error or witness internal error |

### Ledger Location

- Default: `~/.cmdrvl/state/witness/witness.jsonl`
- First-run migration: if `~/.epistemic/witness.jsonl` exists and the
  canonical ledger is absent, `vacuum` copies it into `~/.cmdrvl/`, records
  the migration, and leaves a deprecation notice under `~/.cmdrvl/notices/`.
- Override: set `EPISTEMIC_WITNESS` as an explicit operator override.
- Malformed ledger lines are skipped; valid lines continue to be processed.

</details>

---

## Spec and Development

The full specification is [`docs/PLAN.md`](./docs/PLAN.md). This README covers intended v0 behavior; the spec adds implementation details, edge-case definitions, and testing requirements.

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

---

## Part of the CMD+RVL Open-Source Suite

- **Interactive browser simulator: [cmdrvl.com/tools/vacuum/](https://cmdrvl.com/tools/vacuum/)**
- **hashbytes (`hash`)** ([demo](https://cmdrvl.com/tools/hash/) · [GitHub](https://github.com/cmdrvl/hash)) — compute constant-memory parallel SHA-256 / BLAKE3 digests over manifests (`hashbytes`)
- **`fingerprint`** ([demo](https://cmdrvl.com/tools/fingerprint/) · [GitHub](https://github.com/cmdrvl/fingerprint)) — classify incoming files deterministically against versioned structural templates
- **`lock`** ([demo](https://cmdrvl.com/tools/lock/) · [GitHub](https://github.com/cmdrvl/lock)) — pin artifact hashes, fingerprints, and tool versions into a self-hashed lockfile
- **`pack`** ([demo](https://cmdrvl.com/tools/pack/) · [GitHub](https://github.com/cmdrvl/pack)) — seal locks, reports, and profiles into an offline-verifiable evidence pack
- **`veil`** ([simulator](https://cmdrvl.com/tools/veil/) · [GitHub](https://github.com/cmdrvl/veil)) — block direct agent reads of sensitive local files via Claude Code hooks

**Pairing with hosted data & MCPs:** `vacuum` inventories local folders and S3 prefixes. When workflows also trace upstream publisher ingestion and warehouse tables, pair it with [**Evidence MCP**](https://cmdrvl.com/tools/evidence/) (keyed lineage and ingestion receipts) and [**Reveal MCP**](https://cmdrvl.com/tools/reveal/) (keyed dataset catalog).

Browse all 17 interactive CLI demos at **[cmdrvl.com/tools/](https://cmdrvl.com/tools/)** or inspect the full open-source suite at **[github.com/cmdrvl](https://github.com/cmdrvl)**.

---

*`vacuum` is part of the open-source toolchain from [CMD+RVL](https://cmdrvl.com) ([CLI demos](https://cmdrvl.com/tools/) · [MCP servers](https://cmdrvl.com/mcp-servers/) · [workshops & engagements](https://cmdrvl.com/packages/)). MIT-licensed. Contributions welcome from any practice or stack.*
