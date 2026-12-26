# Unslop UI

Unslop UI helps coding agents review and simplify existing interfaces. In the dispatch queue below, you can cut the sentence explaining how to use a dropdown. Keep the warning that printing labels marks the runs as dispatched and emails customers, because that can change whether you print.

![Two dispatch queues with the same runs selected. Only the held run has a badge on the right.](docs/dispatch.png)

Open the [dispatch queue](examples/dispatch.html) locally from a [downloaded copy](https://github.com/chrischabot/unslop-ui-skill/archive/refs/heads/main.zip). Both views share the filter and selection. Printing is simulated.

In **After**, click a name to check the address or tick the checkbox to select the run. Grove Press and Marsh Studio start selected. Change the filter to **On hold** and both runs disappear. The revised queue tells you whose 136 labels you'd still print.

## Install

With Node.js and Git installed, run the [skills CLI](https://skills.sh/docs/cli) from your terminal.

```sh
npx skills add chrischabot/unslop-ui-skill --skill unslop-ui -g -a codex claude-code
```

This installs the skill for both agents across your local projects. [Installation and usage](docs/guide.md) covers individual agents, project installs and manual setup.

## Try it

Use `$unslop-ui` in Codex or `/unslop-ui` in Claude Code. Either agent can review without editing files or implement a change.

```text
$unslop-ui Review the dispatch queue. Can I tell which labels will
print after filtering? Give me recommendations only.
```

```text
/unslop-ui Simplify this order list. Let me open an order by clicking
the row. Keep its checkbox and actions menu independent.
```

[Skill instructions](skills/unslop-ui/SKILL.md) · [MIT](LICENSE) © 2026 Chris Chabot
