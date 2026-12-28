# workcharter-skills

> **These skills have moved to [conductory](https://github.com/nguyenquocduyloc/conductory).** This repository is archived since 28 December 2026 and stays at version 0.20.0. What you installed keeps working, but gets no repairs any more.
>
> To change over, remove the old skills first, or you have them twice:
>
> - **Skills command:** `npx skills remove`, choose the skills from here, then `npx skills add nguyenquocduyloc/conductory --skill '*'`.
> - **Claude Code plugin:** `/plugin uninstall workcharter@workcharter`, then `/plugin marketplace add nguyenquocduyloc/conductory` and `/plugin install conductory@conductory`. The skills are then called `/conductory:…` instead of `/workcharter:…`.
>
> Three have a new name: `advisor-associate` is `advisor-quick`, `grant-authority` is `work-while-away`, and `model-domain` is `define-terms`. `write-skill` became the page [CONTRIBUTING.md](https://github.com/nguyenquocduyloc/conductory/blob/main/CONTRIBUTING.md).

The agent workflow of [workcharter](https://github.com/nguyenquocduyloc/workcharter), distributed as a bundle of [Agent Skills](https://agentskills.io). Install it with the skills CLI or as a Claude Code plugin.

**How it was made.** Everything under `skills/` is generated from a workcharter release tag and is never edited by hand. The first mirror is **v0.4.0**; [mirror.json](mirror.json) records the source commit, excluded skills and complete bundle. The plugin version is the source tag without its `v` prefix.

## What is included

| Skill | Purpose | Only you start it |
| --- | --- | --- |
| `advisor-associate` | Everyday work in any field: finds out what you want, recommends, then writes a brief or does the work. | Yes |
| `advisor-partner` | Large, uncertain or costly decisions: compares the ways, recommends one, then writes a brief or has the work done. | Yes |
| `grant-authority` | Finish agreed work while you are away, after asking what it needs from you. | Yes |
| `progress-report` | Check the evidence for each task of a plan and report how much is done. Changes nothing. | Yes |
| `brainstorm` | Collect and develop ideas together, before anybody judges them. | — |
| `second-opinion` | Get another model's view on a choice, or give one. | — |
| `orchestrate-work` | Run work that needs several agents, with an independent check. | — |
| `plan-work` | Write work down so that another session can go on with it. | — |
| `merge-work` | Take a finished change through its check and into the default branch, or undo a merge. | — |
| `review-work` | Check somebody else's change in a fresh session. | — |
| `review-security` | Look for security and privacy faults in a change. | — |
| `research-question` | Answer a question with sources, confidence and gaps. | — |
| `record-decision` | Record a decision with its options, outcome and consequences. | — |
| `model-domain` | Sharpen the terms that a project uses. | — |
| `write-doc` | Write or update a documentation page. | — |
| `write-skill` | Create or revise a skill. | — |

The skills do not need a workcharter project. In one, they also follow its limits and use its tools and work list; without it, they skip those parts. Some skills refer to each other, so install the whole bundle when you use `advisor-partner` or `orchestrate-work`. [Which one to take](https://github.com/nguyenquocduyloc/workcharter#readme) is explained in the source repository.

The skills that only you start receive `disable-model-invocation: true` for Claude Code and `policy.allow_implicit_invocation: false` in `agents/openai.yaml` for Codex. Other hosts may interpret these controls differently. In the Claude plugin, for example, use `/workcharter:advisor-partner`.

`tailor-template` is excluded because it only points to a guide in a generated workcharter project. New upstream skills are included automatically in a reviewed sync PR unless added to the generator's exclude list.

## Install with the skills CLI

Requires Git and Node.js 22.20 or newer. The commands below were checked with `skills@1.10.1`.

```bash
# Choose skills and target agents interactively.
npx skills add nguyenquocduyloc/workcharter-skills

# Select the whole bundle.
npx skills add nguyenquocduyloc/workcharter-skills --skill '*'

# Select one skill.
npx skills add nguyenquocduyloc/workcharter-skills --skill write-doc

# Install the whole bundle globally, across projects.
npx skills add nguyenquocduyloc/workcharter-skills --skill '*' -g

# Pin the bundle to a published distribution tag.
npx skills add nguyenquocduyloc/workcharter-skills@v0.4.0 --skill '*'
```

Project installation is the default. Add `--agent claude-code` or another supported agent to select a host. For a noninteractive Claude Code installation that copies files:

```bash
npx skills add nguyenquocduyloc/workcharter-skills --skill '*' --agent claude-code --copy -y
```

Update this bundle in the current project, discovering newly added skills and pruning unchanged skills removed upstream:

```bash
npx skills update -p -y --source nguyenquocduyloc/workcharter-skills --discover --prune
```

For a global installation:

```bash
npx skills update -g -y --source nguyenquocduyloc/workcharter-skills --discover
```

An installation pinned to a tag stays on that tag. To change its release, run `skills add` again with the desired tag or omit the tag to follow the repository.

## Install as a Claude Code plugin

In Claude Code:

```text
/plugin marketplace add nguyenquocduyloc/workcharter-skills
/plugin install workcharter@workcharter
```

The plugin exposes namespaced skills such as `/workcharter:write-doc` and `/workcharter:advisor-partner`.

**Use one installation channel in Claude Code. Installing both this plugin and the skills CLI copy creates duplicate skills.**

Refresh the marketplace in Claude Code:

```text
/plugin marketplace update workcharter
```

Or update the installed plugin from a shell, then restart Claude Code:

```bash
claude plugin update workcharter@workcharter
```

## Get the full workflow

The full workflow, including protocols, roles, tools and tracker, comes from the [workcharter Copier template](https://github.com/nguyenquocduyloc/workcharter#quick-start). With Python 3.13+, Git and Copier 9.6+ installed:

```bash
copier copy --trust gh:nguyenquocduyloc/workcharter ./my-project
```

`--trust` allows the template's generation tasks to run. Follow workcharter's quick start and bootstrap guide for project setup. This skills distribution contains only the skill folders and their supporting files.

## License and credits

[MIT](LICENSE), by Nguyễn Quốc Duy Lộc. The skills come from workcharter; its [ACKNOWLEDGEMENTS.md](https://github.com/nguyenquocduyloc/workcharter/blob/v0.4.0/ACKNOWLEDGEMENTS.md) credits the people, models and agent harnesses that built the workflow.
