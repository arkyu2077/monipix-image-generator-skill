# Monipix AI Image Generator (`monipix-image-generator`)

Generate 1K, 2K, and native 4K images from text prompts or reference photos across 8 studio models with Monipix AI Image Generator.

Powered by **Monipix** Remote MCP (`https://image-generator.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-image-generator-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-image-generator-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-image-generator": {
      "url": "https://image-generator.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Generate a native 4K 16:9 studio hero visual of a frosted skincare serum bottle on dark volcanic stone using Nano Banana 2.1`
- `List all 8 Monipix image models and quote a 2K 4:5 campaign poster with Seedream 5.5`
- `Open Monipix Image Studio to browse all 8 image models and my recent creations`

## Links
- Product page: https://monipix.com/tools/text-to-image
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
