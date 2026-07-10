# codex-status-line

A compact, built-in status-line preset for the Codex CLI.

Codex renders this line itself; the project deliberately does not ship a shell
script, hook, or background process. It is a focused counterpart to a custom
Claude Code status line, using only the status items Codex exposes natively.

## What it shows

```
gpt-5.6-terra medium · ~/project · feature/login · Context 42% used · 5h 88% · weekly 97%
```

The preset displays:

- active model and reasoning effort;
- current directory;
- Git branch, when available;
- context-window usage;
- remaining five-hour and weekly Codex capacity.

Codex omits an item when its data is unavailable (for example, Git branch
outside a repository).

## Install

Copy the contents of [config.toml.example](config.toml.example) into the
`[tui]` section of `~/.codex/config.toml`, then start a new Codex session.

```toml
[tui]
status_line = [
  "model-with-reasoning",
  "current-dir",
  "git-branch",
  "context-used",
  "five-hour-limit",
  "weekly-limit",
]
```

The same selection can be changed interactively with `/statusline`.

## Relation to a Claude Code custom status line

| Claude-style signal | Codex equivalent |
| --- | --- |
| Directory | `current-dir` |
| Git branch | `git-branch` |
| Model and effort | `model-with-reasoning` |
| Context budget | `context-used` |
| 5-hour and weekly limits | `five-hour-limit`, `weekly-limit` |

Codex's status line currently has a fixed set of built-in items. It cannot run
an arbitrary renderer, set custom warning thresholds or colors, print absolute
context-token counts, or show custom Git change counters. Those features are
intentionally not emulated here: this repository stays dependency-free and
works entirely through Codex configuration.

## Optional items

Add `"fast-mode"` if you want Fast mode shown when it is active. You can use
`"context-remaining"` instead of `"context-used"` when remaining capacity is
more useful than consumption.

## Compatibility

The preset was verified with Codex CLI 0.144.1. It relies on the documented
`tui.status_line` configuration key and current built-in item identifiers.

## License

MIT. See [LICENSE](LICENSE).
