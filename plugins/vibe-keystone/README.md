# Vibe Keystone

**Writes a `CLAUDE.md` that earns every line. Cuts what your agent can already derive; keeps what it would otherwise get wrong.**

Vibe Keystone is a Claude Code plugin that writes the `CLAUDE.md` for a repository. It inventories the repo, interviews you about whose repo it is and where decisions are logged, then gates every candidate line with two questions. Could a session get this from `ls`, the manifest, or `--help`? Would the model's default assumption be right without it? A line is cut only when both answers are yes.

What survives is gotchas, rationale, and non-standard conventions. Persona, voice, taste, and priorities are never cut for length. When a repo has nothing non-obvious to say yet, the plugin writes nothing instead of an empty skeleton. It proposes nested keystones, skills, and agents but does not create them. It shows a diff and asks before it overwrites an existing `CLAUDE.md`.

## Commands

The plugin ships two skills, which run as slash commands. It has no `commands/` folder.

| Command | What it does |
| --- | --- |
| `/keystone` (or `/vibe-keystone:keystone`) | Inventory the repo, interview for tenant context, gate each line, and write the root `CLAUDE.md` |
| `/vibe-keystone:evolve-keystone` | Read the opt-in capture log and propose edits to the skeleton and repo-type classifier. It needs at least 5 entries. Nothing auto-applies |

## What is in this folder

- `.claude-plugin/`: the plugin manifest.
- `skills/keystone/`: the main skill, plus `references/` for the gate, the skeleton, protected content, repo types, file ownership, progressive disclosure, the tenant interview, and the capture format.
- `skills/evolve-keystone/`: the reflection skill.

The plugin folder has no scripts.

## What it stores, and where

Everything is local. The privacy policy states that the plugin makes no outbound network calls and collects no telemetry.

- `CLAUDE.md` at your repo root: the output.
- `~/.claude/profiles/builder.json`: read only, to honor your persona and voice preferences.
- `~/.claude/plugins/data/vibe-keystone/captures.jsonl`: an opt-in log, off by default. It is written only if you say yes at the end of a run. It holds structural notes (repo type, sections kept or dropped, line count) and never code, file paths, or repo names.
- `proposed-changes.md` at the repo root: where `/vibe-keystone:evolve-keystone` writes its proposals.

Full statement: [PRIVACY.md](https://github.com/estevanhernandez-stack-ed/vibe-Keystone/blob/main/PRIVACY.md).

## Install

```text
/plugin marketplace add estevanhernandez-stack-ed/vibe-plugins
/plugin install vibe-keystone@vibe-plugins
```

Then open a repo and run `/keystone`.

## More

- [Repository README](https://github.com/estevanhernandez-stack-ed/vibe-Keystone#readme): the gate, the guard, and validation notes
- [CHANGELOG](https://github.com/estevanhernandez-stack-ed/vibe-Keystone/blob/main/CHANGELOG.md): release history
- [Vibe Plugins marketplace](https://github.com/estevanhernandez-stack-ed/vibe-plugins): the rest of the family

Built by [626Labs LLC](https://626labs.dev), Fort Worth, TX. MIT license.
