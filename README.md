# Fettle

Work on UI in the browser, with the agent that builds it.

Fettle opens your running app in a window with review tools around it. Leave notes on the page, ask for an audit, compare before and after, and accept or reject each fix. Claude Code does the work, and the results show up in the same window. It works with any framework and adds nothing to your app.

Fettle also looks after your design rules. It drafts a `DESIGN.md` from what your UI already does, checks pages against it, and helps you fix or remove rules that don't hold up.

## Install

You need [Claude Code](https://claude.com/claude-code), and Chrome, Edge, Brave or Chromium, on macOS or Linux. Paste this into a terminal:

```sh
curl -fsSL https://github.com/h-jennings/fettle-releases/releases/latest/download/install.sh | sh
```

Then start Claude Code in a project with a UI and type `/fettle`. In a session that's already open, run `/reload-plugins` first.

**To update,** run `fettle update`, or the same line again. Windows that are already open show **Reopen to update**.

**To uninstall,** run `fettle uninstall`. It closes Fettle and keeps your reviews and sign-ins in `~/.fettle`. To delete those too, add `--all`.

If your terminal can't find `fettle`, use `~/.claude/skills/fettle/bin/fettle` instead.

## Good to know

- Fettle uses its own browser profile, so sign in to your app once in its window.
- Reviews and screenshots stay on your computer, except what Claude Code reads to do the work.
- While its window is open, other programs on your computer can control it through Chrome's DevTools address.

This repo has the downloads. The source isn't public yet.
