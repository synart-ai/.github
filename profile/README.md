<p align="center">
  <a href="https://synart.ai" target="_blank" rel="noopener noreferrer">
    <img width="1024" src="./assets/banner.jpg" alt="Synart">
  </a>
</p>

<h1 align="center">
  Synart
</h1>

<p align="center">
  One platform for generating content. Turn ideas into node-based AI workflows for your whole team.
</p>

<p align="center">
  <a aria-label="Visit synart.ai" href="https://synart.ai">
    <img alt="Visit synart.ai" src="https://img.shields.io/badge/Visit%20synart.ai-black.svg?style=for-the-badge">
  </a>
  <a aria-label="Connect via MCP" href="https://synart.ai/#mcp">
    <img alt="MCP Server" src="https://img.shields.io/badge/MCP%20Server-black.svg?style=for-the-badge&logo=modelcontextprotocol&logoColor=white">
  </a>
</p>

## About

[Synart](https://synart.ai) is a node-based AI studio for generating images and video in one browser workspace. Chain prompts, models, edits, and upscaling in a single file — and collaborate with your team or connect AI agents over MCP.

- **Node-based studio**: Connect prompts, image generation, video, edits, and up to 4× upscaling in one graph. Update any node and rerun only what changed.
- **55 image & video models**: Run Nano Banana Pro, Nano Banana 2.1, Seedream 5.0 Flash, Seedance 2.5, Veo 3.1, Kling 4.0, FLUX 3 Video, Wan 3.0, and more in one file — no local GPU required.
- **Teamwork in one project**: Share files by invite with view or edit access, see live cursors, and leave comments next to generated results.
- **Ready-made templates**: Start fast with built-in workflows for product ad sets, photo shoots, marketplace cards, virtual try-on, character sheets, and storyboards.

## MCP Server

Connect AI coding and creative agents directly to Synart via our hosted MCP server at `https://synart.ai/mcp`. It uses Streamable HTTP with browser OAuth — no API keys or custom headers required.

### Claude Code

```bash
claude mcp add --transport http synart https://synart.ai/mcp
```

Then run `/mcp`, pick `synart`, and choose **Authenticate**.

### Codex

```bash
codex mcp add synart --url https://synart.ai/mcp
codex mcp login synart
```

### Other MCP clients (Cursor, Antigravity, etc.)

```json
{
  "mcpServers": {
    "synart": {
      "url": "https://synart.ai/mcp"
    }
  }
}
```

## Early Access

Synart is currently in closed beta. Request access at [synart.ai](https://synart.ai).
