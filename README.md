# Membership MCP starter skills

Starter skills for running a membership site with your AI through [Membership MCP](https://membershipmcp.ai). Each folder holds one `SKILL.md`, with a `name` and a `description`, in the Agent Skills format Claude and ChatGPT both read.

| Folder | Skill | What it does |
|---|---|---|
| `build-a-course/` | Build a course | Turns your outline or notes into a full course: every lesson written out, a quiz for each section, all saved as drafts for you to check. |
| `content-flywheel/` | Content flywheel | Plans this week's posts from what your members and visitors already show interest in, then drafts them in WordPress for you to edit. It publishes nothing. |

Each skill works on your site through the Membership MCP connection, so connect your site first: https://membershipmcp.ai/docs/connect-your-site/. A skill first checks that your connection has the tools it uses. If one is missing, it tells you instead of working around it.

## Install

- **Claude Code:** copy a folder into the skills folder in your Claude Code settings folder.
- **Claude (claude.ai and the desktop app):** zip one folder and upload it as a skill.
- **ChatGPT and other AI apps:** paste the `SKILL.md` into the chat, or into the app's custom instructions.

## License

GPL-2.0-or-later, the same as the Membership MCP plugin. See `LICENSE`.
