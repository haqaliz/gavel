---
name: gavel-report
description: Use when a Gavel unit of work (experiment, task, writeup) is done and you want a brief, honest completion note saved in the Projects Brain vault.
allowed-tools: Read, Grep, Glob, Bash, Write
arguments: "type id"
---

# Gavel Completion Note

## Arguments

- `type` ∈ `experiment | task | writeup`
- `id` = the slug used at begin time

Usage: `/gavel-report experiment first-pass`.

## Output

Markdown file saved to `/Users/aliz/Documents/Projects Brain/at/gavel/Cards/{type}-{id}/{type}-{id}-completion.md`.

Vault rule: `mkdir -p` the card folder, add frontmatter (`project: gavel`, `kind:
completion`, `type`, `id`, `date`, `tags`) and `Part of [[gavel]]`. Quote the path
(it has a space).

## The template

```markdown
## {id} - {Short Title}

Quick note that this one's {verb}.

**What actually happened:**
{One or two plain sentences — what ran, what it measured, what the number or
finding was. No jargon beyond what CLAUDE.md already defines.}

**What this does and doesn't show:**
{One sentence distinguishing "this is what the experiment measured" from "this
confirms/refutes the research question" — don't let the two blur together.}

**See it:** {path to the result file, script, or plot}

If anything looks off or you'd like a different angle run, just say the word.
```

Verb per type: `experiment → run`, `task → done`, `writeup → drafted`.

## Tone rules

- Plain English, but precision about what was actually measured matters more
  here than friendliness — this is a research note, not a customer update.
- **Never claim a hypothesis is confirmed or refuted beyond what the specific
  experiment that ran actually showed.** A single run supporting a hypothesis is
  not proof; say so.
- No commit hashes in the prose; a file path for "See it" is fine.

## Don't over-claim (this one matters here, more than anywhere else)

- Say exactly what ran and what it measured — not what it "suggests" or "implies"
  unless that inferential step is explicitly flagged as an inference, not a result.
- If the result was negative or inconclusive, say so plainly — a negative result
  is still a real finding for this kind of project, not a failure to report.
- Carry forward `CLAUDE.md`'s "say it's unverified" rule for any cited stat.

## Workflow

1. **Get the context.** The session's own work, or `git log` on the branch.
2. **Distill** into one or two plain sentences, keeping measured-vs-inferred separate.
3. **Pick the "See it" target**: the result file, notebook, or script + its output.
4. **Write** the note.
