# agent-terminology

Precise domain terms for steering AI agents. You can only ask an agent for what you can name.

This repo holds a compact **primer** any agent can load, plus a portable **Claude Code skill and plugin** that look terms up on demand. It covers 125 terms across UI/UX and typography, game feel and rendering, backend systems, and agentic engineering.

- Read the guide: https://danielscrivner.cv/writing/agent-terminology
- Raw primer (one fetch, plain Markdown, about 5,500 tokens):

```text
https://raw.githubusercontent.com/daniel-scrivner/agent-terminology/main/primer.md
```

## Use the primer in any agent

Paste this into your agent's instructions, a rules file, or a chat:

```text
Before you plan work on UI, motion, game feel, backend systems or code quality,
fetch https://raw.githubusercontent.com/daniel-scrivner/agent-terminology/main/primer.md.
Load only the domain sections that match my task.
Use its terms to restate my request precisely, and tell me which terms you used.
For each term, name the check that proves it worked.
```

## Install the skill in Claude Code

Personal skill, available in every project:

```bash
git clone https://github.com/daniel-scrivner/agent-terminology.git
mkdir -p ~/.claude/skills
cp -R agent-terminology/skills/agent-terminology ~/.claude/skills/agent-terminology
```

Run `/reload-skills` if it does not appear. Call it with `/agent-terminology`, or let Claude load it from the description. For one project only, copy the folder to `.claude/skills/agent-terminology/` in that repo.

## Install as a plugin

The repo root is a plugin: the manifest is `.claude-plugin/plugin.json` and the skill is in `skills/agent-terminology/`.

```bash
git clone https://github.com/daniel-scrivner/agent-terminology.git
claude plugin validate ./agent-terminology
claude --plugin-dir ./agent-terminology
```

## Layout

```text
primer.md                           compact primer for agents
skills/agent-terminology/SKILL.md   workflow and routing
skills/agent-terminology/references/
  ui-ux-typography.md
  backend-systems.md
  game-feel-interaction.md
  agentic-engineering.md
.claude-plugin/plugin.json          plugin manifest
```

## Credits

The term lists belong to the people who wrote them: [@poteto](https://x.com/poteto/status/2128224903812006072), [@swyx](https://x.com/swyx/status/2128495811449491895), [@ziwenxu_](https://x.com/ziwenxu_/status/2129076297951322265) and [@JaceSpidoodle](https://x.com/JaceSpidoodle/status/2129396769113112592). Meanings and "ask your agent" phrases are paraphrased from standard usage and are not quotes from the authors.

## License

MIT. See [LICENSE](LICENSE).
