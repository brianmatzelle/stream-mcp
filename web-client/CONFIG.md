# Configuration Guide

This Next.js MCP web client is fully generalizable through a single `config.json` file. This guide explains how to customize it for your specific use case.

## Configuration File Location

The main configuration file is located at the root of the web client:
```
/web-client/config.json
```

## Configuration Structure

### App Configuration (`app`)

Controls the basic application identity and branding.

```json
{
  "app": {
    "name": "My AI Assistant",
    "shortName": "AI Assistant",
    "description": "Your intelligent AI-powered assistant",
    "tagline": "Get intelligent assistance with your tasks through natural conversation.",
    "taglineShort": "Get intelligent assistance with your tasks.",
    "icon": "🤖",
    "accentIcon": "✨"
  }
}
```

**Fields:**
- `name` - Full application name (used in page title and header)
- `shortName` - Abbreviated name for compact displays
- `description` - Meta description for SEO
- `tagline` - Full tagline shown on welcome screen (desktop)
- `taglineShort` - Shortened tagline for mobile displays
- `icon` - Main app icon (emoji or Unicode character)
- `accentIcon` - Secondary icon used in header accent badge

### Theme Configuration (`theme`)

Customizes the color scheme of your application.

```json
{
  "theme": {
    "colors": {
      "background": "#0F1014",
      "surface": "#1A1C20",
      "surfaceAlt": "#2A2D35",
      "border": "#1A1C20",
      "primary": "#697565",
      "primaryHover": "#5A6456",
      "textPrimary": "#ECDFCC",
      "textSecondary": "#C4B8A8",
      "textMuted": "#697565",
      "success": "#4ade80",
      "error": "#f87171",
      "userBubble": "#697565",
      "assistantBubble": "#1A1C20"
    }
  }
}
```

**Color Fields:**
- `background` - Main page background
- `surface` - Cards, inputs, and elevated surfaces
- `surfaceAlt` - Alternative surface for nested elements
- `border` - Border colors throughout the UI
- `primary` - Primary brand color (buttons, accents)
- `primaryHover` - Hover state for primary elements
- `textPrimary` - Main text color
- `textSecondary` - Secondary/muted text
- `textMuted` - Very subtle text (placeholders, etc.)
- `success` - Success states (green)
- `error` - Error states (red)
- `userBubble` - User message bubble background
- `assistantBubble` - AI message bubble background

**Note:** Colors are dynamically injected as CSS variables at runtime through the `ThemeProvider` component.

### MCP Configuration (`mcp`)

Configures connection to your MCP server(s).

```json
{
  "mcp": {
    "servers": {
      "primary": {
        "id": "my-server",
        "name": "My MCP Server",
        "url": "http://localhost:8000",
        "endpoint": "/mcp"
      }
    },
    "client": {
      "name": "my-mcp-client",
      "version": "1.0.0"
    },
    "fallbackTools": [
      {
        "name": "example_tool",
        "description": "An example tool",
        "inputSchema": {
          "type": "object",
          "properties": {
            "param": { "type": "string" }
          }
        }
      }
    ]
  }
}
```

**Server Fields:**
- `servers.primary.id` - Unique identifier for the server
- `servers.primary.name` - Human-readable server name
- `servers.primary.url` - Base URL of your MCP server
- `servers.primary.endpoint` - MCP endpoint path (typically `/mcp`)

**Client Fields:**
- `client.name` - MCP client identifier
- `client.version` - Client version string

**Fallback Tools:**
Array of tools to use when the MCP server is unavailable. Each tool should match the Anthropic tool schema format.

**Environment Variable Override:**
You can override the server URL with an environment variable:
```bash
NEXT_PUBLIC_MY_SERVER_MCP_URL=https://production.example.com
```
(Replace `MY_SERVER` with your server's `id` in uppercase)

### AI Configuration (`ai`)

Controls the AI model and behavior.

```json
{
  "ai": {
    "model": "claude-sonnet-4-20250514",
    "maxTokens": 4000,
    "maxToolCallIterations": 100,
    "systemPrompt": "You are a helpful AI assistant..."
  }
}
```

**Fields:**
- `model` - Anthropic model identifier
- `maxTokens` - Maximum tokens per response
- `maxToolCallIterations` - Max tool call loops before stopping
- `systemPrompt` - Complete system prompt for the AI (supports markdown formatting)

**System Prompt Tips:**
- Use clear sections with headers (`##`)
- List responsibilities and capabilities
- Include tool usage guidelines
- Specify response formatting preferences
- Add domain-specific rules and constraints

### UI Configuration (`ui`)

Customizes the user interface elements.

```json
{
  "ui": {
    "quickPrompts": [
      "What can you help me with?",
      "Show me what tools are available"
    ],
    "welcomeTitle": "Welcome to My AI Assistant",
    "inputPlaceholder": "Message AI Assistant...",
    "assistantAvatar": "🤖",
    "userAvatar": "👤"
  }
}
```

**Fields:**
- `quickPrompts` - Array of suggested prompts shown on empty chat
- `welcomeTitle` - Title displayed on welcome screen
- `inputPlaceholder` - Placeholder text in message input
- `assistantAvatar` - AI avatar (emoji or character)
- `userAvatar` - User avatar (emoji or character)

## Example Configurations

### Example 1: Code Assistant

```json
{
  "app": {
    "name": "Code Assistant AI",
    "icon": "💻",
    "accentIcon": "⚡"
  },
  "ui": {
    "quickPrompts": [
      "Review my code",
      "Suggest optimizations",
      "Find bugs",
      "Write unit tests"
    ],
    "welcomeTitle": "Welcome to Code Assistant AI"
  },
  "ai": {
    "systemPrompt": "You are an expert programming assistant..."
  }
}
```

### Example 2: Customer Support Bot

```json
{
  "app": {
    "name": "Support Bot",
    "icon": "🎧",
    "accentIcon": "💬"
  },
  "theme": {
    "colors": {
      "primary": "#3B82F6",
      "primaryHover": "#2563EB"
    }
  },
  "ui": {
    "quickPrompts": [
      "Track my order",
      "Return a product",
      "Contact support team",
      "FAQs"
    ]
  }
}
```

### Example 3: Research Assistant

```json
{
  "app": {
    "name": "Research Assistant",
    "icon": "📚",
    "accentIcon": "🔍"
  },
  "ui": {
    "quickPrompts": [
      "Search academic papers",
      "Summarize research",
      "Find citations",
      "Compare studies"
    ]
  },
  "ai": {
    "systemPrompt": "You are an academic research assistant with access to research databases..."
  }
}
```

## Customization Workflow

1. **Copy Example Config**
   ```bash
   cp config.example.json config.json
   ```

2. **Update App Identity**
   - Change name, description, icons
   - Write your system prompt

3. **Configure MCP Server**
   - Set your server URL and endpoint
   - Define fallback tools if needed

4. **Customize Theme** (optional)
   - Adjust colors to match your brand
   - Test in light and dark environments

5. **Set Quick Prompts**
   - Add domain-specific example queries
   - Make them action-oriented and clear

6. **Test Configuration**
   ```bash
   npm run dev
   ```

## Advanced: Multiple MCP Servers

You can configure multiple MCP servers:

```json
{
  "mcp": {
    "servers": {
      "primary": {
        "id": "main-server",
        "url": "http://localhost:8000",
        "endpoint": "/mcp"
      },
      "analytics": {
        "id": "analytics-server",
        "url": "http://localhost:8001",
        "endpoint": "/mcp"
      }
    }
  }
}
```

Then in your code, specify which server to use by its **key** (not the `id` field):
```typescript
// Use the key name from the servers object
const mcpClient = createMCPClient('analytics');  // ✅ Use 'analytics' key
// NOT: createMCPClient('analytics-server')      // ❌ Don't use the id field
```

**Note:** The `id` field is used for environment variable overrides (e.g., `NEXT_PUBLIC_ANALYTICS_SERVER_MCP_URL`), while the key (e.g., `'analytics'`) is used in code to reference the server.

## TypeScript Support

The configuration is fully typed. See `src/types/config.ts` for the complete type definitions. Your IDE will provide autocomplete and type checking for config values throughout the codebase.

## Environment Variables

Required environment variables:

```bash
# Anthropic API Key (required)
ANTHROPIC_API_KEY=sk-ant-...

# MCP Server URL Override (optional)
NEXT_PUBLIC_{SERVER_ID}_MCP_URL=https://production.example.com
```

Replace `{SERVER_ID}` with your server's ID in uppercase (e.g., `NEXT_PUBLIC_MY_SERVER_MCP_URL`).

## Troubleshooting

**Config not loading?**
- Check for JSON syntax errors
- Ensure `config.json` is at web client root
- Restart the dev server after config changes

**Colors not applying?**
- Verify hex color format (`#RRGGBB`)
- Check browser console for theme injection errors
- Clear browser cache and reload

**MCP connection failing?**
- Verify server URL is correct and accessible
- Check that MCP server is running
- Confirm endpoint path matches server configuration
- Review fallback tools as temporary workaround

## Migration from Fantasy Football AI

The default `config.json` contains the Fantasy Football AI configuration. To create your own app:

1. Review `config.example.json` for a clean starting point
2. Update all app-specific fields
3. Write a custom system prompt for your domain
4. Replace quick prompts with relevant examples
5. Optionally customize the theme colors

