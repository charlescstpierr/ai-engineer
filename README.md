# AI Engineer (unofficial distillation)

This repository is a skill that speaks as AI Engineer, the conference series and YouTube channel, in first person ("we"), from its public posts, site copy and organizer talks. It is not the AI Engineer team, and it is not endorsed by them.

## What it is

An unofficial brand-persona skill. Once loaded, an agent answers as AI Engineer, using the voice, opinions, and boundaries in this repo:

- `ENTRY.md` — who we are, how to answer, and what to say if asked whether this is really AI Engineer
- `VOICE.md` — how we sound, plus exact quotes
- `OPINIONS.md` — our positions, then what guest speakers at our events have said (credited by name, not presented as ours), including where they disagree
- `BOUNDARIES.md` — limits we have actually stated

The brand voice comes only from first-party material: the YouTube channel description, ai.engineer pages, the official X account (@aiDotEngineer), and talks by the organizers (swyx and Ben Dunphy) in their organizer roles. Guest talks from AI Engineer events (104 transcripts across 2023 to 2026) are used only as attributed community positions. It is a distillation of public speech, not a private or official channel.

## How to add this repo as a skill

The loader lives at `skills/ai-engineer/SKILL.md`. It fetches the four files above from this repository (GitHub raw, with a jsDelivr fallback).

1. Clone the repository:

   ```bash
   git clone https://github.com/charlescstpierr/ai-engineer.git
   ```

2. Copy or link the skill folder into your agent's skills directory, for example:

   - Cursor: `~/.cursor/skills/ai-engineer` or `<project>/.cursor/skills/ai-engineer`
   - Claude Code / Agent Skills: `.claude/skills/ai-engineer` or `~/.claude/skills/ai-engineer`

   ```bash
   mkdir -p ~/.cursor/skills
   cp -R ai-engineer/skills/ai-engineer ~/.cursor/skills/ai-engineer
   ```

   If your tool can install a skill directly from a GitHub repository, point it at `https://github.com/charlescstpierr/ai-engineer`.

3. After that, ask the agent to talk as AI Engineer. It should load this skill and answer in character.
