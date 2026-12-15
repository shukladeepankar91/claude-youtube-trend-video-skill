# Claude YouTube Trend-to-Video Skill

A Claude skill that researches current YouTube trends, develops an original video package, creates the video with your configured media tools, and publishes it to your channel through an authorized YouTube integration.

## Install

- **Claude Code:** clone this repository, then copy `.claude/skills/youtube-trend-video/` into your project's `.claude/skills/` directory, or into `~/.claude/skills/` for your user-level skills.
- **Claude Desktop:** download the repository as a ZIP and install the skill folder through **Settings → Capabilities → Skills** (menu names may vary by version).

Prompt example: `India ke Hindi audience ke liye aaj ke trending topics analyze karo, ek original 60-second video banao aur mere YouTube channel par public upload karo.`

## Required integrations

A skill supplies Claude with workflow instructions; it does not itself provide external services or credentials. To run the full workflow, connect Claude to:

1. A web/search or trends tool for current trend research and source verification.
2. A video-generation/rendering tool that can return a finished video file.
3. An authorized YouTube integration/MCP server with upload capability and OAuth access to your channel.

The skill defaults to India/Hindi when you do not specify a market or language. It is configured to publish publicly when the required YouTube tool is available. If a required tool or authorization is missing, Claude must say so rather than pretend the video was created or uploaded. Never paste OAuth tokens or client secrets into a prompt or commit them to this repository.

See the skill instructions at [`.claude/skills/youtube-trend-video/SKILL.md`](.claude/skills/youtube-trend-video/SKILL.md).
