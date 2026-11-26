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

## License

MIT
