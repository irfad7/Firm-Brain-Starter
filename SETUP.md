# Setting up your firm brain

Two paths. Pick the one that matches your team.

- **Path A — Solo or small team, one computer.** Ten minutes. No GitHub.
- **Path B — Whole team, shared brain.** Thirty minutes once, then everyone
  clicks two buttons forever.

---

## Path A — Just you

### 1. Get the folder

Download this repo as a ZIP (green **Code** button → **Download ZIP**) and put
the folder somewhere you'll find it. `Documents/FirmBrain` is fine.

Or, if you'd rather Claude do it, open [Claude Code](https://claude.com/claude-code)
and say:

> Clone https://github.com/irfad7/Firm-Brain-Starter into my Documents folder,
> open it, and help me fill in CLAUDE.md for my firm.

### 2. Fill in CLAUDE.md

This is the step that matters. Open `CLAUDE.md` and replace every `{placeholder}`.

Stuck on what "good" looks like? Read
[`examples/CLAUDE.filled.md`](examples/CLAUDE.filled.md). It's a complete,
filled-in version for a fictional firm. Copy its structure.

**You can just talk to Claude about this.** Point it at the folder and say
"interview me and fill in CLAUDE.md." Answer its questions. It writes the file.

### 3. Set up your .env

```bash
cp .env.example .env
```

Open `.env` and fill in `FIRMBRAIN_PATH` and `FIRM_TIMEZONE`. Everything else is
optional and can wait until you need it.

### 4. Fill in the three files that earn their keep

In order of payoff:

1. `voice/how-we-write.md` — three rules, three examples of your actual writing
2. `intake-rules/qualification-checklist.md` — what makes a case yours
3. `intake-rules/disqualifiers.md` — what makes it someone else's

Everything else can stay as shipped until you need it.

### 5. Use it

Open the folder in Claude and ask for something real:

> Draft a decline email for a slip-and-fall where the statute ran out in March.

If it sounds like your firm, the brain is working. If it doesn't, your
`voice/` files need another pass. That feedback loop is the whole system.

---

## Path B — Your whole team

Same as Path A, plus GitHub so everyone shares one brain. Your team never sees
a terminal.

### 1. Make a private repo

On GitHub, create a **private** repository named `FirmBrain` for your firm.

> **Private. Not public.** Your matter notes, intake rules and client details go
> in here. This is privileged material. Double-check the setting before you push
> anything real.

### 2. Push the starter into it

```bash
git clone https://github.com/irfad7/Firm-Brain-Starter.git FirmBrain
cd FirmBrain
rm -rf .git
git init && git branch -M main
git add . && git commit -m "start our firm brain"
git remote add origin https://github.com/YOUR-FIRM/FirmBrain.git
git push -u origin main
```

Fill in `CLAUDE.md` and the `voice/` files **before** you invite the team.
Walking into a folder full of `{placeholders}` kills adoption on day one.

### 3. Add your team

Repo → **Settings** → **Collaborators** → add each person's GitHub account.

### 4. Each teammate does this once

1. Install [GitHub Desktop](https://desktop.github.com)
2. Sign in with the account you invited
3. **File → Clone repository** → pick `FirmBrain`
4. Open the folder in Claude

That's it. They never type a git command.

### 5. The daily habit

- **Before you start working:** open GitHub Desktop, click **Pull origin**
- **When you've changed something:** click **Push origin**

Or just tell Claude "pull" or "push" and the `firm-brain-sync` skill handles it,
including explaining any conflict in plain English.

---

## Rules that keep this safe

**The repo stays private.** Everything in `matters/` is confidential client
information. A public firm brain is a malpractice headline.

**`.env` never gets committed.** It's already in `.gitignore`. Leave it there.
If you ever paste a key into a chat, an email or a screenshot, rotate it.

**Redact your voice examples.** Names, case numbers, dollar figures, dates.

**Delete the example matter** once you have real ones.
`matters/EXAMPLE-2026-014/` is fictional and exists only to show the format.

**A human reviews everything that leaves the building.** That rule is written
into `CLAUDE.md` and it should stay there.

---

## When something breaks

**Claude doesn't seem to know my firm.** It didn't read `CLAUDE.md`. Make sure
the file is at the root of the folder you opened, and that you opened the folder
itself, not a parent directory.

**The skills aren't loading.** They live in `.claude/skills/`. Confirm the folder
came through, especially if you copied files by hand. `.gitignore` in this repo
is written to keep `.claude/skills/` tracked, so a plain `git clone` will have
them.

**GitHub Desktop says there's a conflict.** Two people edited the same file. Ask
Claude: "help me resolve this conflict." It'll walk you through picking a
version. Don't guess.

**Someone committed a real client name to a public fork.** Deleting the file is
not enough, it stays in git history. Rotate anything sensitive, and treat the
history as compromised. This is why the repo is private.
