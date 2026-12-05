# Monipix: Poster Maker (`monipix-poster-maker`)

Create event, movie, concert, conference, and promotional posters with crisp typography and custom aspect ratios via Monipix.

Powered by **Monipix** Remote MCP (`https://poster-maker.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-poster-maker-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-poster-maker-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-poster-maker": {
      "url": "https://poster-maker.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Design a 2:3 concert poster with headline 'MIDNIGHT JAZZ' and date 'Dec 20 · Blue Note'`
- `Quote the credits for 2 minimalist art exhibition posters in 3:4`
- `Create a movie poster featuring my uploaded photo with headline 'HORIZON ZERO'`

## Links
- Product page: https://monipix.com/
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
