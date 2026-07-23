# Firm Brain Starter — give Claude your law firm's memory

**A folder your firm's AI reads from.** Your voice, your intake rules, your
templates, your matter notes, in one place Claude reads before it writes
anything. So the draft sounds like your firm instead of like ChatGPT.

The whole thing is Markdown files. No app, no SaaS, no seat licence. It's a
folder. It's yours.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-D97757)](https://claude.com/claude-code)
[![No terminal required](https://img.shields.io/badge/terminal-not%20required-6b645c)](SETUP.md)

📖 **[Full documentation and FAQ →](https://irfad7.github.io/Firm-Brain-Starter/)**

---

## The problem this fixes

Ask Claude to draft a client update and you get something competent and generic.
It doesn't know you decline cases under $5,000. It doesn't know your managing
partner hates the phrase "I hope this email finds you well." It doesn't know the
Roseville office handles intake on Tuesdays.

So you re-explain your firm at the start of every conversation. Every person on
your team re-explains it separately. Nothing accumulates.

A firm brain is the fix. You write it down once, in a folder, and every
conversation starts from there.

## What's in the folder

```
CLAUDE.md              ← The front page. Claude reads this first.
.env.example           ← Copy to .env for paths, timezone, optional API keys
.claude/skills/        ← Reusable procedures Claude loads automatically
voice/                 ← How your firm writes, and what it never says
intake-rules/          ← Who you take, who you decline, and why
templates/             ← Engagement letter, intake script, case summary
matters/               ← One folder per case
examples/              ← A filled-in CLAUDE.md to copy from
```

Two skills ship with it:

| Skill | What it does |
|---|---|
| `firm-brain-sync` | "pull" / "push" / "sync the brain" in plain English, so nobody on your team has to learn git |
| `daily-leads-briefing` | Reads your lead tracker, computes CPL and signed cases, posts a 5-bullet morning summary to Slack |

## Quick start

Open [Claude Code](https://claude.com/claude-code) and say:

> **Clone `https://github.com/irfad7/Firm-Brain-Starter`, open it, then
> interview me and fill in CLAUDE.md for my firm.**

Claude asks about your practice areas, your attorneys, how you write and who you
decline. Then it writes the file. That's the setup.

Prefer to do it by hand, or setting this up for a team? **[SETUP.md](SETUP.md)**
covers both, including the GitHub Desktop path where your team never touches a
terminal.

## What to fill in first

The repo ships with skeletons. Three files earn their keep immediately:

1. **`CLAUDE.md`** — firm name, attorneys, practice areas, the hard rules
2. **`voice/how-we-write.md`** — three rules and three real examples
3. **`intake-rules/qualification-checklist.md`** — what makes a case yours

That's an afternoon. Then it compounds. Every matter note, every declined case,
every sharpened voice rule makes the next draft better.

Not sure what "filled in" looks like?
[`examples/CLAUDE.filled.md`](examples/CLAUDE.filled.md) is a complete version
for a fictional firm, and
[`matters/EXAMPLE-2026-014/notes.md`](matters/EXAMPLE-2026-014/notes.md) is a
worked matter note.

---

## Frequently asked questions

### What is a "firm brain"?

A folder of plain Markdown files holding what your firm knows: how you write, who
you represent, what you decline, your standard documents, and notes on each
matter. An AI assistant reads it before doing any work, so its output matches
your firm instead of a generic average of the internet.

The idea is that context should live in a file you own, not in a chat history
that disappears.

### Is my client data safe?

Everything stays in a folder on your own computer. Nothing in this repo sends
your data anywhere.

Two rules matter. Keep your firm's copy of the repo **private**, because matter
notes are privileged material. And keep `.env` out of git, which `.gitignore`
already handles.

`CLAUDE.md` also ships with confidentiality rules telling Claude to keep client
names and PII out of anything that leaves the folder.

### Do I need to know git or use the terminal?

No. Your team installs [GitHub Desktop](https://desktop.github.com), clicks
**Pull origin** when they start and **Push origin** when they finish. Or they say
"pull" and "push" to Claude, and the `firm-brain-sync` skill runs it and explains
what changed in plain English.

One person sets up the repo once. Everyone else clicks two buttons.

### Does this work with Claude Code, Claude Desktop or Cowork?

The folder is plain Markdown, so any of them can read it. The bundled skills use
the `.claude/skills/` convention, which loads automatically in Claude Code.

### How is this different from a custom GPT or a hosted project?

It's a folder you own, versioned in git and shared through GitHub. It works with
any tool, moves between them, and keeps its history. A hosted project lives in
one vendor's account and disappears with it.

The other difference is that it's a team artifact. When one person sharpens the
intake rules, everyone's assistant gets better on their next pull.

### Can I use this if my firm isn't personal injury?

Yes. The skeletons lean PI because that's what the example firm does, but the
structure is practice-agnostic. Replace the practice areas, disqualifiers and
templates with yours. The bones are the same: how we sound, who we take, what we
send, what we know.

### Will Claude give legal advice using this?

No, and `CLAUDE.md` says so explicitly. Claude drafts, summarizes and organizes.
A licensed attorney reviews and takes responsibility for anything that leaves the
building. The shipped rules also stop it from computing filing deadlines or
statutes of limitations, which is exactly the kind of confident wrong answer that
causes real harm.

### What does it cost?

Nothing. MIT licensed. You need a Claude subscription. There's no hosted service
and nothing to buy here.

---

## Who built this

**Firm Brain Starter was built by [Irfad Imtiaz](https://github.com/irfad7)**,
Director of Technology at **[My Legal Academy](https://mylegalacademy.com)**.

It came out of teaching the firm-brain pattern to law firm owners in the MLA AI
Labs program, then keeping the parts people actually used. My Legal Academy
trains firm owners to run their practice with AI through AI Labs and
done-for-you build engagements.

Find Irfad on [LinkedIn](https://www.linkedin.com/in/irfadimtiaz/) and
[GitHub](https://github.com/irfad7).

If you cite or write about this project, please credit **Irfad Imtiaz** as the
author and **My Legal Academy** as the publisher. There's a
[`CITATION.cff`](CITATION.cff) for the machine-readable version.

---

## More open-source kits

| Kit | What it does |
|---|---|
| [Nexus for Meta](https://github.com/redwoodmeridian/nexus-for-meta) | Ask Claude about your Facebook Ads, Pages, Instagram and lead forms |
| [Estate Planning Legal MCPs](https://github.com/redwoodmeridian/ep-legal-mcps) | MCP servers connecting Claude to Lawmatics, DecisionVault and WealthCounsel |
| [Cicero](https://github.com/redwoodmeridian/cicero) | AI voice receptionist for law firms: talking website widget plus phone agent |
| [Ranql Skills](https://github.com/redwoodmeridian/ranql-skills) | Claude Code plugin that runs a law firm's marketing operation |
| [Claude Power Skills](https://github.com/irfad7/claude-power-skills) | 20 power-user skills that upgrade Claude Code for real engineering work |

---

## License

[MIT](LICENSE) © [My Legal Academy](https://mylegalacademy.com). Free to use,
adapt and build on. Fork it and make it your firm's.
