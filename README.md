# Fettle

Work on UI in the browser, with the agent that builds it.

Fettle opens your running app in a window with review tools around it. Leave notes on the page, ask for an audit, compare before and after, and accept or reject each fix. Claude Code does the work, and the results show up in the same window. It works with any framework and adds nothing to your app.

## Install

You need [Claude Code](https://claude.com/claude-code), and Chrome, Edge, Brave or Chromium, on macOS or Linux. Paste this into a terminal:

```sh
curl -fsSL https://github.com/h-jennings/fettle-releases/releases/latest/download/install.sh | sh
```

Then start Claude Code in a project with a UI and type `/fettle`. In a session that's already open, run `/reload-plugins` first.

**To update,** run the same line again.

**To uninstall,** delete `~/.claude/skills/fettle` and `~/.local/bin/fettle`. Your reviews and sign-ins are in `~/.fettle`, so delete that too if you don't want them.

## Good to know

- Fettle uses its own browser profile, so sign in to your app once in its window.
- Reviews and screenshots stay on your computer, except what Claude Code reads to do the work.
- While its window is open, other programs on your computer can control it through Chrome's DevTools address.

This repo has the downloads. The source isn't public yet.
