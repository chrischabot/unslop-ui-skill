# Installation and usage

## Install for one project

In the project's root directory, run the [skills CLI](https://skills.sh/docs/cli) with the agent you use. Pick one of these commands.

```sh
npx skills add chrischabot/unslop-ui-skill --skill unslop-ui -a codex
npx skills add chrischabot/unslop-ui-skill --skill unslop-ui -a claude-code
```

Add `-g` to install for your local user across projects. The skill itself is Markdown. It has no runtime dependencies.

## Install by hand

Download the [repository ZIP](https://github.com/chrischabot/unslop-ui-skill/archive/refs/heads/main.zip) and extract it. Copy the entire [unslop-ui folder](../skills/unslop-ui) to one of these destinations. If you have a copy there already, compare it first so you keep any local changes.

| Agent | All local projects | One project, relative to its root |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/unslop-ui/` | `.agents/skills/unslop-ui/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/unslop-ui/` | `.claude/skills/unslop-ui/` |

Open a new session in your project. Look for `$unslop-ui` in Codex or `/unslop-ui` in Claude Code. If it doesn't appear, check that the directory contains `SKILL.md` directly and that you opened the project where you installed it.

## Ask for a review

Tell the agent who's using the screen and what they're trying to decide. Give it a screenshot, the relevant files, or a way to run the app.

> $unslop-ui Review this screenshot without making edits. A support agent needs to find overdue replies. What draws attention away from them? Suggest exact wording for any labels you'd change.

A screenshot can show that every reply has a badge. To check whether the whole row opens the conversation or where focus goes when you close it, the agent needs the implementation or a running app.

## Ask for an edit

Name the behavior that has to survive the change.

> /unslop-ui Simplify the event editor. Let me add a guest without leaving my draft. Check that Escape dismisses the suggestions first and that I can still cancel the event.

For a loading problem, describe what moves and when.

> $unslop-ui Fix the search results on a slow connection. The first result moves as thumbnails arrive. Check it on a narrow screen with a long title and an image that fails to load.

## Try the dispatch queue

Open [dispatch.html](../examples/dispatch.html) from the extracted folder in your browser. It runs offline. Printing is simulated.

1. Under **After**, open Grove Press. Close the address dialog with Escape. The first two runs should still be selected.
2. Change **All runs** to **On hold**. Firth & Co is the only visible run and its checkbox is disabled. Both views still say two runs are selected.
3. Choose **Print labels**. The preview should list 96 labels for Grove Press and 40 for Marsh Studio. Close it, show all runs, and clear both checkboxes. Printing should now be disabled.

![With the filter set to On hold, the After view names both selected runs that the filter hides and shows their 136 labels.](filtered.png)

The filter changes what's visible. It leaves the print batch intact. That's why the revised queue adds a sentence precisely when the filter hides a selection.
