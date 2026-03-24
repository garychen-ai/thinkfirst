# thinkfirst

A Claude Code skill that transforms brain dumps into well-structured prompts. Think first, prompt second.

## What it does

Most people jump straight into prompting and wonder why AI gives them mediocre output. The problem isn't the AI — it's that they haven't figured out what they actually want.

**thinkfirst** forces you to slow down. Instead of generating a prompt immediately, it walks you through a structured conversation to clarify your thinking across seven dimensions: outcome, stakes, success criteria, failure modes, hidden context, components, and the hard part. Only after your intent is clear does it produce the prompt.

The result: prompts that work on the first try, not after five rounds of "that's not what I meant."

## Install

### Claude Code (slash command)

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/thinkfirst

# Copy the skill file
cp SKILL.md ~/.claude/skills/thinkfirst/SKILL.md
```

Then in Claude Code, just say "help me write a prompt" or invoke `/thinkfirst`.

### Manual

Copy `SKILL.md` into wherever your AI tool reads skill/system prompt files.

## How it works

1. **You brain dump** — describe what you want in plain language, as rough as you like
2. **It asks questions** — one at a time, conversationally, to fill in the gaps you didn't think about
3. **It drafts the prompt** — structured, specific, following best practices
4. **You iterate** — refine until it's right, then copy and use

## The Seven Dimensions

These are the areas thinkfirst explores before writing your prompt:

| Dimension | What it covers |
|-----------|---------------|
| **Outcome** | What you're actually trying to accomplish (not the task, the result) |
| **Stakes** | Why it matters — determines how much precision the prompt needs |
| **Success Criteria** | What "done" looks like — format, length, tone, audience |
| **Failure Modes** | What would make you say "no, that's not it" — becomes constraints |
| **Hidden Context** | Domain knowledge an outsider wouldn't know — makes it explicit |
| **Components** | The pieces of the task and their dependencies |
| **The Hard Part** | Where the judgment calls are — gets the tightest constraints |

## Example

**You say:**
> I need to write a competitive analysis for my boss

**Without thinkfirst**, AI produces a generic 2000-word report with surface-level comparisons.

**With thinkfirst**, it first asks:
- "What decision is this analysis supposed to inform?"
- "Who's reading this — just your boss, or will it go to the board?"
- "What would make this useless to you? Like, what kind of output would you look at and say 'this isn't what I needed'?"

Then it produces a prompt that gets you exactly what you need on the first try.

## License

MIT
