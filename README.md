# design-links

A Claude skill for design work in Paper and Figma.

When Claude makes or changes a screen, it replies with a link to that screen, what changed, and what it needs from you. Click the link and the canvas zooms to the right place.

> [Cart]: moved the total above the button.
> [Cart A] or [Cart B]? I'd pick A, because the total is visible sooner.

## What it does

- Links every new or changed screen by name, with one line on what changed.
- Puts decisions on the screens they are about, one link per option.
- Keeps the old screen beside a big change, so before and after is two clicks.
- Groups screens behind named frames (Paper) or in sections (Figma), so a link to a group zooms out to fit it.
- Checks that every linked frame still exists before replying.

## Install

As a Claude Code plugin:

```
/plugin marketplace add alirezamohammadpoor/design-links
/plugin install design-links@design-links
```

Or copy `skills/design-links/` into `~/.claude/skills/`.

You also need Claude connected to your design tool, through the Paper or Figma MCP server.

## Status

Tested on 1 January 2027 in Paper (0.5.21) and Figma. The skill file says which behaviours were not tested.

Before you share design links outside your team, check the file's share settings. A link can expose every page in the file.
