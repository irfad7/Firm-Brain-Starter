# Changelog

## 2026-07-24 — v1.0.0

First public release of **Firm Brain Starter**, the folder a law firm's AI reads
before it writes anything.

- `CLAUDE.md` — the operating manual template, with hard rules covering
  drafts-only output, privilege, conflict checks, source citation, and a
  standing rule that deadlines and statutes of limitations are quoted from a
  document, never computed.
- `examples/CLAUDE.filled.md` — a complete filled-in version for a fictional
  firm, so nobody has to guess what "done" looks like.
- `matters/EXAMPLE-2026-014/notes.md` — a worked matter note.
- `.env.example` — paths, timezone, and optional Slack, Google Sheets, Clio and
  Lawmatics credentials.
- `.claude/skills/firm-brain-sync` — pull, push and status in plain English, so
  attorneys never learn git.
- `.claude/skills/daily-leads-briefing` — morning leads and CPL summary to Slack.
- `voice/`, `intake-rules/`, `templates/` — the skeletons a firm fills in.
- `SETUP.md` — a solo path and a whole-team path, the second using GitHub
  Desktop so nobody touches a terminal.
- Docs site, `llms.txt`, `CITATION.cff`, MIT `LICENSE`.

Note on `.gitignore`: `.claude/skills/` is tracked deliberately. An earlier
internal version ignored all of `.claude/`, which silently dropped both skills
from any clone.
