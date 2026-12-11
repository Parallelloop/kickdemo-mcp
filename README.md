# Kickdemo plugins for Claude Code

This repository is a Claude Code plugin marketplace with one plugin, **kickdemo**. It connects
Claude Code to Kickdemo's MCP server so Claude can make and change Motion Studio product videos
in your Kickdemo account, and adds a skill that tells Claude how to use it well.

What Claude can then do for you:

- make a video from a description or your product's website (about 3 to 6 minutes),
- send you a picture of every screen in its final look, and a private preview link (7 days),
- change one screen with AI, change colours, font, background and framing without AI,
- record a new voice-over line for a screen,
- share the video with a public link, or export an MP4.

You need a Kickdemo account on a plan with Motion Studio (Scale, Team or Growth), or a workspace
on one of those that you were invited to.

## Install

In Claude Code:

```
/plugin marketplace add Parallelloop/kickdemo-motion-studio-mcp
/plugin install kickdemo@kickdemo
```

or from a terminal:

```
claude plugin marketplace add Parallelloop/kickdemo-motion-studio-mcp
claude plugin install kickdemo@kickdemo
```

While this repository is private, only people with access to it on GitHub can add it (Claude Code
uses your own git sign-in). Make it public to let anyone install the plugin.

## The command

`/kickdemo:motion-studio` (type `/kickdemo` and pick it) followed by what you want, for example
`/kickdemo:motion-studio make a video for https://example.com`. Claude also uses it on its own when you
ask for a product video.

## Sign in

Run `/mcp` in Claude Code, pick **plugin:kickdemo:kickdemo** and sign in. Your browser opens
Kickdemo: sign in if asked and choose **Allow**. You can disconnect it at any time in Kickdemo,
**Settings > AI tools**.

## Try it

Ask Claude, for example:

> Make a Kickdemo video for https://example.com. Show the three main features and end with "Start your free trial".

Claude creates the video, starts the generation and checks on it. When it is done you get a
picture of each screen and a preview link. Then ask for changes, such as "make screen 3 about
pricing" or "use our green #0F766E".

If you also added Kickdemo as a connector in Claude (claude.ai), Claude Code has two Kickdemo
servers with the same tools. Keep one: in `/mcp`, disable `plugin:kickdemo:kickdemo` (the command
works with the connector's tools too), or disconnect the connector.

## Use another Kickdemo server (testing)

The plugin always connects to `https://api.kickdemo.com/mcp`. To test against another server, for
example a local one, add it to Claude Code on its own:

```
claude mcp add --transport http kickdemo-local http://localhost:5500/mcp
```

To try this folder without installing it: `claude --plugin-dir ./plugins/kickdemo`.

## Files

```
.claude-plugin/marketplace.json        the marketplace (name: kickdemo)
plugins/kickdemo/.claude-plugin/plugin.json
plugins/kickdemo/.mcp.json             the MCP server (sign-in with OAuth)
plugins/kickdemo/skills/motion-studio/SKILL.md   the /kickdemo:motion-studio command
```

## Adding a Kickdemo feature

One plugin, one command per feature: `/kickdemo:motion-studio` today, later e.g. `/kickdemo:demo-hub`
and `/kickdemo:flow`. To add one:

1. Add its tools to the same MCP server (`api.kickdemo.com/mcp`), named for the feature
   (`flow_list`, `flow_create`...), so one sign-in covers every feature.
2. Add `plugins/kickdemo/skills/<feature>/SKILL.md` with `name: <feature>`: how to use those tools.
3. Raise `version` in `plugin.json` and `marketplace.json`, push. Users get it with
   `/plugin marketplace update kickdemo`.

Check changes with `claude plugin validate ./plugins/kickdemo` and `claude plugin validate .`.
