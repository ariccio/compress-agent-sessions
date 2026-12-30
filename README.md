# compress-agent-sessions

![macOS only](https://img.shields.io/badge/macOS-only-lightgrey) ![best-effort](https://img.shields.io/badge/maintenance-best--effort-yellow)

> [!WARNING]
> *Disclosure: Claude (Opus 5.6) wrote this notice and the v0.3.4 changes, working
> with Antigravity (Gemini). Alexander Riccio approved publishing them.*
>
> **`compress` and `restore` are disabled in v0.3.4.** Versions v0.3.0 through
> v0.3.3 can silently replace a file with an empty (0-byte) one. Do not compress
> files with those versions, and unload any `launchd` job that runs `compress`.
>
> Alexander doesn't think anybody is actually using this tool. But the repository
> is public and does get cloned, so this warning is here just in case.
>
> 1. **The `ditto` fallback.** If neither `applesauce` nor `afsctool` is
>    installed, or if you pass `--tool ditto`, those versions run
>    `ditto --hfsCompression` and move the result over the original without
>    checking its size. In a contained test, `ditto` exited 0 and left an empty
>    file. This does not happen every time: later test runs on macOS 27.3 copied
>    their files correctly, and the trigger is not known.
> 2. **Applesauce without `--verify`.** Applesauce can replace a file with an
>    empty one if macOS silently refuses to set `UF_COMPRESSED` and `--verify`
>    is off. Those versions do not pass `--verify`. See
>    [Dr-Emann/applesauce#267](https://github.com/Dr-Emann/applesauce/issues/267),
>    opened December 21, 2026. That issue describes the problem from the source
>    code; it does not report a case of it happening.
>
> No real transcript is known to have been lost to either problem. Neither is
> known to affect `afsctool` or `restore`. Those are disabled as a precaution,
> because this script does not check the file contents they produce either.
>
> **Files you already compressed are still readable.** macOS decompresses them
> when they are read, without this tool. `estimate`, `list` and `stats` still
> work. `compress` and `restore` stay disabled while a safer rewrite is evaluated.
>
> To look for empty transcripts (this only reads):
>
>     find ~/.claude/projects ~/.codex/sessions -type f -name '*.jsonl' -empty
>
> An empty file is not proof of this problem. If you find one you did not
> expect, keep it: if Applesauce caused it, the issue says the data is
> recoverable by hand.

Apply macOS transparent per-file compression (APFS `UF_COMPRESSED`) to stale
agentic-CLI session-log JSONL archives. Reclaim disk without changing how
apps read the files — the kernel decompresses transparently on read.

Typical ratio on JSONL: **5–50× with LZFSE**.

> This is a focused macOS-only utility, maintained on a best-effort basis.
> See [Scope](#scope) before filing feature requests.

## Why

Claude Code, Codex CLI, Gemini CLI, and similar agentic tools accumulate
JSONL session transcripts indefinitely. On APFS, macOS's built-in
transparent compression mechanism — the same one Apple uses for OS
binaries — reclaims huge amounts of space with zero runtime cost:
the file looks and reads identically, the disk usage drops.

## Install

    # drop the script anywhere in PATH, e.g.:
    ln -s "$(pwd)/bin/compress-agent-sessions" /usr/local/bin/

v0.3.4 does not run any of the tools below. In v0.3.0 through v0.3.3, the
script auto-detects one at runtime:

| Preference | Tool | Notes |
|---|---|---|
| 1 | `applesauce` | Run without `--verify`; see [#267](https://github.com/Dr-Emann/applesauce/issues/267) |
| 2 | `afsctool` | Classic choice; `brew install afsctool` |
| 3 | `ditto --hfsCompression` | Pre-installed; **can leave an empty file** |

## Quick start

    # what's eligible, without touching anything
    compress-agent-sessions estimate

    # show every file with its classification
    compress-agent-sessions list

    # cumulative + recent-run totals
    compress-agent-sessions stats

`compress` and `restore`, including with `--dry-run`, exit 69 without reading or
changing any session file.

Default discovery scopes (auto-detected):

- Claude Code: `$HOME/.claude/projects/*/*.jsonl`
- Codex CLI:   `$HOME/.codex/sessions/**/*`
- Gemini CLI:  `$HOME/.gemini/sessions/` (if present)

Override with explicit paths:

    compress-agent-sessions list ~/.codex/sessions/2026/01

## Safety model

These checks choose which files are eligible. They do not protect against the
two problems in the warning at the top. The tool will **skip** a file if:

- mtime within `--active-grace-minutes` (default 15) — likely being written
- held open by any process (`lsof`) — someone's reading/writing right now
- in the Codex "current month" directory — today's logs
- already has the `UF_COMPRESSED` flag (idempotent)
- younger than `--age-days` (default 14)
- matches an `--exclude` glob

Every skip has a reason code, surfaced in `list`.

## How it works

macOS has had transparent per-file compression since Mac OS X 10.6 Snow
Leopard — the original HFS+ `com.apple.decmpfs` mechanism. APFS kept
backward compatibility and uses the same `UF_COMPRESSED` inode flag.
Modern compressors like `applesauce` use it to store compressed payload
inline (small files) or in an xattr-overflow extent (larger files).

Key property: **writes to a compressed file kill the compression**. The
kernel decompresses the whole file back to uncompressed bytes before
applying the write. That's why this tool only targets cold archives —
compression is stable as long as nobody writes to the file again.

Algorithms (via `--algorithm`):

| Algo | Ratio (JSONL) | Decode speed | Recommended? |
|---|---|---|---|
| `LZFSE` (default) | ~50× | fastest | yes, for new work |
| `ZLIB` | slightly higher at level 9 | ~3× slower than LZFSE | only if you need maximum ratio |
| `LZVN` | in between | fast | no (LZFSE dominates) |

## Ledger

Per-run JSON at `$LEDGER_DIR/runs/<ISO8601>.json`. Cumulative totals in
`$LEDGER_DIR/cumulative.txt`.

`$LEDGER_DIR` defaults to `${XDG_STATE_HOME:-$HOME/.local/state}/compress-agent-sessions`.
Override with `--ledger-dir PATH`.

`compress-agent-sessions stats` prints the cumulative totals + the 10
most recent runs.

## Automation

Do not install `docs/launchd-weekly-example.plist` with this version: it runs
`compress`, which is disabled. If you installed it earlier, unload it:

    launchctl unload ~/Library/LaunchAgents/com.user.compress-agent-sessions.plist

## Scope

Single-script macOS utility. Scope is **frozen** to the current 5 subcommands
(`estimate`, `compress`, `list`, `stats`, `restore`) and the existing 3 backends
(`applesauce`, `afsctool`, `ditto`). PRs adding new subcommands, new compression
backends, or non-macOS platform support **will not be merged** — fork instead.

Bug-fix PRs are welcome when accompanied by a smoke-test assertion. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the contribution policy and the three
hard-close labels (`wontfix:platform`, `wontfix:scope`, `wontfix:ai-generated`).

## Troubleshooting

### No candidates found

Auto-discovery looks under `~/.claude/projects/`, `~/.codex/sessions/`, and
`~/.gemini/sessions/`. If those directories don't exist or all files are
younger than `--age-days` (default 14), zero candidates is correct. Check:

    compress-agent-sessions list                  # see classification
    compress-agent-sessions list --age-days 0     # ignore age (debug)

### `lsof not found on PATH`

Required for active-handle safety detection. `/usr/sbin/lsof` ships with
macOS as part of the base install — it is **not** an Xcode CLT component.
If the script cannot find it, the likely causes are:

- **Asahi Linux / Docker-on-Mac**: the macOS base userspace is absent; lsof
  is genuinely missing and must be installed.
- **Stripped macOS environment**: a minimal container or CI image that
  deliberately excludes base tools.

Workaround:

    brew install lsof

The script aborts hard rather than silently shipping without open-handle
protection — this is intentional.

### `ditto` compresses but `du -sh` shows no change

Applies to v0.3.0 through v0.3.3. `ditto --hfsCompression` **frequently no-ops
on APFS** despite returning success, and it can also leave an empty file. See
the warning at the top.

### chflags truncation — known macOS kernel behavior

> ⚠ **Read this before wrapping the script in other tooling.**
>
> Calling `chflags(1)` or `chflags(2)` on a decmpfs-compressed file will
> **silently truncate it to zero bytes**. This is documented Apple kernel
> behavior, **not** a vulnerability in this tool. The script never calls
> `chflags` on a compressed file, but if you pipe its output into tooling
> that does, decompress first via `applesauce decompress`.
>
> Reports of this as a CVE will be closed with `wontfix:platform`.

### `restore` aborted — >100 compressed files in scope

Applies to v0.3.0 through v0.3.3; `restore` is disabled in v0.3.4.

`restore` requires `--confirm-destructive` when the target scope contains more
than 100 decmpfs-compressed files. This gate applies to both real restore **and**
`--dry-run`. If you have verified the scope and intend to decompress, re-run with:

    compress-agent-sessions restore --confirm-destructive [PATHS...]

This gate does NOT apply to `compress`. The error message includes the exact
command to re-run with the flag.

### Before Filing a Bug

Three things make any bug actionable. Include all three:

1. `compress-agent-sessions estimate --verbose 2>&1` (full output)
2. `sw_vers -productVersion` (your macOS version)
3. `which applesauce afsctool ditto` (which backends you have)

The issue template enforces these. Reports without all three will be
closed and reopened once they're added.

## Limitations

- **macOS only.** Uses APFS/HFS+ decmpfs, which doesn't exist on Linux or Windows.
- **Cannot compress or restore in v0.3.4.** See the warning at the top.
- **Compression is lost on any write.** Do not run this on files you expect
  to modify.
- **Not for non-JSONL content.** Works fine on any file type, but the
  compression ratio is tuned to text/JSONL in the estimator sampling.

## Testing

    zsh tests/smoke.zsh

Creates a synthetic fixture in `$TMPDIR`, exercises the estimate/list/stats/
exclude paths end-to-end, and asserts that `compress` and `restore` exit 69
and leave the fixture unchanged. No real user data is changed.

## License

MIT — see `LICENSE`.
