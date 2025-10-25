# Generalizable MCP Next.js Web Client

A fully configurable Next.js web client for Model Context Protocol (MCP) servers. Build custom AI assistants with streaming responses, tool calling, and a beautiful UI - all configured through a single JSON file.

## Features

✨ **Fully Generalizable** - Configure everything through `config.json`  
🎨 **Themeable** - Custom colors loaded as CSS variables  
🔧 **MCP Integration** - Connect to any MCP server with HTTP transport  
💬 **Streaming Chat** - Real-time streaming responses from Claude  
🛠️ **Tool Calling** - Visual tool execution with request/response display  
📱 **Responsive Design** - Beautiful UI that works on all devices  
⚡ **TypeScript** - Full type safety throughout  

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Your App

Copy the example config and customize it:

```bash
cp config.example.json config.json
```

Edit `config.json` to set your app name, theme, MCP server URL, system prompt, and more. See [CONFIG.md](./CONFIG.md) for detailed configuration options.

### 3. Set Environment Variables

Create a `.env.local` file:

```bash
# Required
ANTHROPIC_API_KEY=sk-ant-...

# Optional: Override MCP server URL
NEXT_PUBLIC_MY_SERVER_MCP_URL=http://localhost:8000
```

### 4. Start Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Configuration

All app customization is done through `config.json`. No code changes required!

### Main Configuration Sections

- **`app`** - Application name, description, icons
- **`theme`** - Color scheme and styling
- **`mcp`** - MCP server connection and fallback tools
- **`ai`** - Model selection, system prompt, token limits
- **`ui`** - Quick prompts, placeholders, avatars

### Example Configuration

```json
{
  "app": {
    "name": "My AI Assistant",
    "description": "Your intelligent AI-powered assistant",
    "icon": "🤖",
    "accentIcon": "✨"
  },
  "mcp": {
    "servers": {
      "primary": {
        "id": "my-server",
        "url": "http://localhost:8000",
        "endpoint": "/mcp"
      }
    }
  },
  "ai": {
    "model": "claude-sonnet-4-20250514",
    "maxTokens": 4000,
    "systemPrompt": "You are a helpful AI assistant..."
  }
}
```

See [CONFIG.md](./CONFIG.md) for complete documentation and examples.

## Project Structure

```
/web-client/
├── config.json              # Main configuration file
├── config.example.json      # Example/starter config
├── CONFIG.md               # Configuration documentation
├── src/
│   ├── app/                # Next.js app directory
│   │   ├── api/chat/      # Streaming chat API route
│   │   └── layout.tsx     # Root layout with theme
│   ├── components/
│   │   ├── ChatInterface.tsx    # Main chat UI
│   │   ├── ThemeProvider.tsx    # Dynamic theme loader
│   │   └── ui/                  # Reusable UI components
│   ├── lib/
│   │   ├── config.ts      # Config loading utilities
│   │   └── mcp-client.ts  # MCP client implementation
│   └── types/
│       └── config.ts      # TypeScript config types
└── package.json
```

## MCP Server Requirements

Your MCP server must:

1. Support HTTP transport
2. Implement the MCP protocol
3. Expose tools via `list_tools` endpoint
4. Handle tool calls via `call_tool` endpoint

Example MCP server setup:

```python
from fastmcp import FastMCP

mcp = FastMCP("My MCP Server")

@mcp.tool()
def example_tool(message: str) -> str:
    """An example tool"""
    return f"Processed: {message}"

if __name__ == "__main__":
    mcp.run(transport="http", port=8000)
```

## Customization Examples

### Example 1: Code Review Assistant

```json
{
  "app": {
    "name": "Code Review AI",
    "icon": "💻"
  },
  "ui": {
    "quickPrompts": [
      "Review my code",
      "Suggest optimizations",
      "Find potential bugs",
      "Write unit tests"
    ]
  },
  "ai": {
    "systemPrompt": "You are an expert code reviewer..."
  }
}
```

### Example 2: Customer Support Bot

```json
{
  "app": {
    "name": "Support Bot",
    "icon": "🎧"
  },
  "theme": {
    "colors": {
      "primary": "#3B82F6"
    }
  },
  "ui": {
    "quickPrompts": [
      "Track my order",
      "Return a product",
      "Contact support"
    ]
  }
}
```

See [CONFIG.md](./CONFIG.md) for more examples and detailed customization options.

## Development

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

### Technology Stack

- **Framework**: Next.js 15.5.2 (App Router)
- **React**: 19.1.0
- **TypeScript**: 5
- **Styling**: Tailwind CSS 4
- **AI**: Anthropic Claude SDK
- **MCP**: Model Context Protocol SDK

## Deployment

### Build for Production

```bash
npm run build
npm run start
```

### Environment Variables for Production

Ensure these are set in your production environment:

```bash
ANTHROPIC_API_KEY=sk-ant-...
NEXT_PUBLIC_MY_SERVER_MCP_URL=https://your-mcp-server.com
```

### Deploy to Vercel

1. Push your code to GitHub
2. Import repository in Vercel
3. Set environment variables
4. Deploy

The client will automatically use production URLs from your config or environment variables.

## Troubleshooting

### MCP Connection Issues

1. Verify your MCP server is running
2. Check the URL in `config.json` or environment variables
3. Ensure CORS is configured on your MCP server
4. Review fallback tools as a temporary workaround

### Theme Not Loading

1. Clear browser cache
2. Check `config.json` for valid hex colors
3. Restart development server after config changes
4. Verify `ThemeProvider` is in the layout

### TypeScript Errors

1. Run `npm install` to ensure dependencies are up to date
2. Delete `.next` folder and rebuild
3. Check `tsconfig.json` paths are correct

## Contributing

This is a generalizable template. Feel free to:

- Create new theme presets
- Add UI customization options
- Improve documentation
- Share example configurations

## License

MIT

## Credits

Built with:
- [Next.js](https://nextjs.org/)
- [Anthropic Claude](https://www.anthropic.com/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Tailwind CSS](https://tailwindcss.com/)

## Support

For configuration help, see [CONFIG.md](./CONFIG.md).

For MCP server setup, visit [Model Context Protocol Documentation](https://modelcontextprotocol.io/).
