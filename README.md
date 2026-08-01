# explain-bash-plainly

> A Claude skill that makes an agent explain every bash command in plain language *before* it runs — so non-technical users can see, and trust, exactly what's happening on their machine.

Not everyone reads shell. When an agent fires off `find … -exec rm {}`, a non-technical user has no idea it's about to **delete** things. This skill makes the agent narrate each command in everyday words first — what it does, what it touches, and whether it's risky — turning an opaque terminal into something anyone can follow.

**Transparency, not a safety gate.** Seeing a command is not the same as approving it — genuinely dangerous actions should still be stopped by a real permission gate (a hook). This skill makes the agent *visible*; it doesn't make it *safe*.

## What it does

Before any non-trivial command, the agent says, in plain language:

1. **What it does** — one sentence, no jargon.
2. **What it touches** — just reading? or changing / deleting / sending / installing? which files or data?
3. **Risk** — reversible? dangerous?

**Example:**

> 🔵 **This command** deletes every `.tmp` scratch file on your Desktop. It only touches `.tmp` files, and once deleted they **can't be recovered**.
> ```bash
> find ~/Desktop -name "*.tmp" -delete
> ```

## Calibration (built in)

- **Trivial read-only** (`ls`, `pwd`, `git status`) → one-liner or skipped, no over-explaining.
- **Destructive / irreversible / outward** (`rm`, overwrite, `git push`, publish, install, config changes) → **always** explained and flagged with ⚠️, never run silently.
- **Speaks the user's language** — matches the user's Chinese/English; unavoidable jargon gets a plain-language aside.

## Install

```bash
git clone https://github.com/<you>/explain-bash-plainly.git ~/.claude/skills/explain-bash-plainly
```

Works with Claude Code and any agent runtime that reads `~/.claude/skills/`.

## License

MIT — see [LICENSE](LICENSE).
