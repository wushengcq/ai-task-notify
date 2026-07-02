# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file Python script (`notify.py`, stdlib only — no dependencies, no virtualenv) that fires a notification when an AI coding agent finishes a task. It's invoked as a hook by Claude Code (stdin) and as a notify command by Codex CLI (argv), then dispatches a formatted message to one or more channels (WeCom, Feishu, DingTalk, Email).

There is no build, lint, or test suite.

## Running / testing

```bash
# Simulate a Codex invocation (JSON passed as argv)
python3 notify.py '{"type": "agent-turn-complete", "test": true}'

# Simulate a Claude Code Stop hook (JSON piped to stdin)
echo '{"session_id": "test", "cwd": "/tmp"}' | python3 notify.py

# Run with no channels enabled — prints "No notification channels enabled" and exits 0
python3 notify.py
```

Requires a `.env` in the project root (copy from `.env.example`). `NOTIFY_CHANNELS` (comma-separated: `wecom,feishu,dingtalk,email`) gates which `send_*` handlers run; an unconfigured channel is silently skipped.

## Architecture

The entire program is the data path `parse_input → format_message → send_notification`, configured by `load_env`. Key non-obvious behaviors:

**Dual-mode input dispatch (`parse_input`).** The two callers are distinguished by *how* they deliver JSON:
- **Codex CLI** passes JSON as the first command-line argument. The presence of `sys.argv[1]` selects this path, and **only `agent-turn-complete` events are processed** — any other `type` returns early with `data=None` (a graceful no-op, exit 0).
- **Claude Code** pipes the Stop-hook JSON payload over stdin. Selected only when there is no argv AND stdin is not a TTY.

Order matters: argv is checked first; stdin is only read as a fallback.

**Config precedence (`get_config`).** Real environment variables win over `.env` values, which win over the default. This lets hook callers override per-invocation without editing `.env`. `load_env` is a hand-rolled parser (no `python-dotenv`), so `.env` values are taken literally — no quotes, no interpolation.

**Exit-code contract (important for hook integration).** `main()` returns:
- `0` when no channels are enabled — so a misconfigured `.env` never breaks the agent hook.
- `0` when at least one channel succeeded.
- `1` only when notifications were *attempted* and *every* channel failed.

Per-channel exceptions are caught and recorded as failures (never crash the hook); success/failure is printed to stdout as a summary. HTTP errors return `(0, str(e))` rather than raising.

**Channel dispatch (`CHANNEL_HANDLERS` / `send_notification`).** A name→handler dict; `send_notification` iterates the enabled channels and calls each handler. Each `send_*` handler returns its own bool and is self-contained (fetches its own config, does its own HTTP). To add a channel: write `send_x`, register it in `CHANNEL_HANDLERS`, and add its name to the `NOTIFY_CHANNELS` options in `.env.example`.

**Signing — Feishu vs DingTalk are NOT the same.** Both are HMAC-SHA256, but the key/message roles and timestamp granularity differ, and getting them mixed up produces silent `sign mismatch` failures:
- **Feishu** (`gen_feishu_sign`): `string_to_sign` (`timestamp\nsecret`) is the HMAC **key**, empty message. Timestamp in **seconds**. Sent as top-level `timestamp`/`sign` JSON fields.
- **DingTalk** (`gen_dingtalk_sign`): `secret` is the HMAC **key**, `string_to_sign` is the message. Timestamp in **milliseconds**. Appended as `?timestamp=&sign=` query params on the webhook URL. Signing is optional for both (triggered by the presence of `*_SECRET`).

**Message formatting (`format_message`).** Branches on `source` (`claude-code` / `codex` / unknown). For Claude Code the Stop hook passes `transcript_path` (a JSONL file), **not** an inline `transcript` array — `parse_transcript_file` reads it and `analyze_claude_session` extracts: the last assistant text block (the work summary), tool-use counts (Edit/Read/Bash/Agent) plus the distinct list of edited files, total output tokens, duration, git branch, and model. `format_message` composes these into a multi-block markdown layout joined by `---`. Falls back to `data["transcript"]` (inline) for older callers, and degrades gracefully (omits empty sections) when no transcript is available. All channels send markdown; WeCom/DingTalk wrap it in a `### {title}` heading, Feishu uses an interactive card, Email renders both plain-text and HTML parts.

DingTalk markdown does **not** render GFM tables (the summary may contain them as raw text). Keep this in mind when adjusting `_truncate_text` / the layout.

## Integration wiring (not in this repo)

This script is wired up as a hook/command *outside* this repo — in `~/.claude/settings.json` under `hooks.Stop`, and in `~/.codex/config.toml` under `notify`. The README documents the exact JSON/TOML. When editing `parse_input` or `format_message`, keep these contracts intact since the payload shapes come from those callers.
