# skills

Agent skills for AI coding assistants, installable with [skills.sh](https://skills.sh/) and the Skills CLI.

[![skills.sh](https://skills.sh/b/tomshlomo/skills)](https://skills.sh/tomshlomo/skills)

Skills follow the [Agent Skills](https://agentskills.io/) format (`SKILL.md` with YAML frontmatter).

## Install

Install one skill globally (recommended for personal workflows):

```bash
npx skills add tomshlomo/skills@iron -g -y
```

Install into a project only:

```bash
npx skills add tomshlomo/skills@iron -y
```

List skills in this repo without installing:

```bash
npx skills add tomshlomo/skills -l
```

## Available skills

### iron

Clarifies requirements before implementation by asking focused text-based questions, one at a time, with numbered options in chat (not the built-in questions UI). Invoke with `/iron` when you want to remove ambiguity before coding.

**Use when:**

- Starting a feature or change where scope or trade-offs are unclear
- You want a short Q&A pass instead of jumping straight into code
- You prefer replying with option numbers rather than long free-text answers

### orchestrator

Keeps the main chat focused on planning and decisions while subagents handle
execution. Use it when you want to discuss new work in the same chat while
existing assignments continue. Invoke `orchestrator` from your client's skill
picker or command menu.

```bash
npx skills add tomshlomo/skills@orchestrator -g -y
```

### pace

Breaks the explanation of the current topic into smaller steps, so a question or disagreement near the start is not treated as if the rest was already read. Invoke with `/pace` for that topic only. When the topic is finished, replies go back to normal.

**Use when:**

- You are about to ask an agent to explain something and want room to steer along the way
- A long single answer would hide a question or disagreement near the start

### pytom

PyTom provides conventions for writing, editing, and refactoring Python, with
an emphasis on correctness, immutability, strict typing, maintainability, and
minimal boilerplate. The main guide covers data modeling, API design, resource
lifetimes, and code organization, including package boundaries in `uv`
workspaces. On-demand guides cover CLIs, marimo notebooks, structured logging,
and testing with pytest.

Install PyTom globally:

```bash
npx skills add tomshlomo/skills@pytom -g -y
```

## Adding skills

Add a new directory under `skills/<name>/` with a `SKILL.md` file. Optionally register it in `skills.sh.json` for grouping on [skills.sh](https://skills.sh/).

```bash
npx skills init my-new-skill
# move or merge into skills/my-new-skill/
```

## License

MIT
