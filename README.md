# YouTube Skills

A public collection of agent skills for YouTube production, video editing, and motion graphics.

## Skills

| Skill | Description |
|---|---|
| [after-effects-scripting](after-effects-scripting/SKILL.md) | Speeds up After Effects scripting with reusable tools and best practices. |

## Install

Mac only. Paste this to Claude Code:

```
Install this skill globally for Claude Code, into ~/.claude/skills/after-effects-scripting: https://github.com/Maciejdziuba/youtube-skills/tree/main/after-effects-scripting . Install Pillow for python3 if it is missing.
```

Or do it by hand:

```bash
git clone https://github.com/Maciejdziuba/youtube-skills.git
mkdir -p ~/.claude/skills
cp -R youtube-skills/after-effects-scripting ~/.claude/skills/after-effects-scripting
python3 -m pip install pillow
```

## What you need

- **macOS.** The skill talks to After Effects with `osascript`, so it does not run on Windows.
- **After Effects 2026 or 2027**, open with a project.
- **python3 with Pillow.** The contact sheet script needs it. The Python that ships with macOS does not have it, so run the `pip install` line once.

## Your After Effects version

The commands in the skill say `Adobe After Effects 2026`. If you have another version, use the name of the app you have installed:

```bash
ls /Applications | grep "After Effects"
```

Put that name in every `osascript` command, and pass it as the third argument to the runner:

```bash
~/.claude/skills/after-effects-scripting/scripts/ae-run.sh /tmp/ae "MY COMP" "<your app name>"
```

## Free Premiere Pro MCP

A Premiere Pro MCP connects your AI agent (Claude Code, Codex and other MCP apps) to Adobe Premiere Pro, so the agent can read your project and edit your timeline. You don't need to buy anything to start. These two are free and open source (MIT). I showed one in each video:

| MCP | Shown in |
|---|---|
| [leancoderkavy/premiere-pro-mcp](https://github.com/leancoderkavy/premiere-pro-mcp) | [Claude Code can do anything in Premiere Pro now](https://www.youtube.com/watch?v=f_IlWvfDG5k) |
| [hetpatel-11/Adobe_Premiere_Pro_MCP](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP) | [I Fully Automated My Video Editing With AI (Beginners Guide)](https://www.youtube.com/watch?v=P3zf5c96_jA) |

Pick one. Don't install both: they use the same command name (`premiere-pro-mcp`).

**Install.** Open a new Claude Code session and paste this prompt. Swap the link if you picked the other MCP.

```text
https://github.com/leancoderkavy/premiere-pro-mcp set this connection up for me with Claude Code. Follow the README. When it is connected, run verify_premiere_connection and make no changes to my project.
```

Your jobs: have Premiere Pro and Node.js 20.19 or newer on the same computer, restart Premiere Pro when the agent asks, and open the MCP panel in Premiere Pro (Window > Extensions).

## License

MIT
