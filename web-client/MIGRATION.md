# Migration from Fantasy Football AI to Generalizable MCP Client

This document explains all the changes made to transform the Fantasy Football-specific web client into a fully generalizable MCP Next.js template.

## What Changed

### ✅ New Files Created

1. **`config.json`** - Main configuration file containing all app-specific settings
2. **`config.example.json`** - Example/starter configuration
3. **`CONFIG.md`** - Comprehensive configuration documentation
4. **`MIGRATION.md`** - This file
5. **`src/types/config.ts`** - TypeScript types for configuration
6. **`src/lib/config.ts`** - Configuration loading utilities
7. **`src/components/ThemeProvider.tsx`** - Dynamic theme injection component

### ✏️ Modified Files

1. **`src/app/layout.tsx`**
   - Imports config for metadata (title, description)
   - Wraps app in `ThemeProvider` for dynamic theming

2. **`src/components/ChatInterface.tsx`**
   - Loads app name, description, icons from config
   - Uses UI config for quick prompts, avatars, placeholders
   - No more hardcoded "Fantasy Football AI" text

3. **`src/app/api/chat/route.ts`**
   - Loads system prompt from config
   - Uses AI config for model, tokens, iteration limits
   - Fallback tools loaded from config

4. **`src/lib/mcp-client.ts`**
   - Dynamic MCP server loading from config
   - Client name/version from config
   - Environment variable override support

5. **`src/app/globals.css`**
   - CSS variables for theme colors
   - Dynamic theme loading from config
   - Legacy variable aliases for compatibility

6. **`README.md`** - Updated with generalization documentation

### 🗑️ Removed/Deprecated

- Hardcoded "Fantasy Football AI" branding
- Hardcoded system prompt
- Hardcoded MCP server URLs
- Hardcoded theme colors
- Hardcoded quick prompts

## How It Works Now

### Configuration Flow

1. **App starts** → `config.json` is imported
2. **Config utilities** → Type-safe accessors provide config values
3. **Components/APIs** → Use config helpers to get settings
4. **Theme** → `ThemeProvider` injects CSS variables on mount
5. **Runtime** → Environment variables can override config values

### Key Design Decisions

**Single Source of Truth**: Everything configurable is in `config.json`

**Type Safety**: Full TypeScript types ensure config correctness

**No Code Changes**: Customization doesn't require modifying code

**Environment Overrides**: Production URLs can override config via env vars

**Fallback Values**: CSS has defaults if theme injection fails

## Current Configuration

Your current `config.json` contains the original Fantasy Football AI settings. This preserves the existing functionality while making it easy to customize.

## Creating Your Own App

### Quick Start

```bash
# Start with clean example
cp config.example.json config.json

# Edit config.json with your settings
# - Change app name and description
# - Update MCP server URL
# - Write custom system prompt
# - Set quick prompts for your domain
# - Optionally customize theme colors

# Restart dev server
npm run dev
```

### What to Customize

**Essential (Required):**
- `app.name` - Your application name
- `app.description` - What your app does
- `mcp.servers.primary.url` - Your MCP server URL
- `ai.systemPrompt` - Instructions for the AI

**Recommended:**
- `ui.quickPrompts` - Relevant example queries
- `app.icon` - Icon that fits your domain
- `ui.welcomeTitle` - Custom welcome message

**Optional:**
- `theme.colors.*` - Match your brand colors
- `mcp.fallbackTools` - Tools when server offline
- `ai.model` - Different Claude model
- `ai.maxTokens` - Response length limits

## Configuration Examples

### Code Review Assistant

```json
{
  "app": {
    "name": "Code Review AI",
    "icon": "💻",
    "accentIcon": "⚡"
  },
  "ui": {
    "quickPrompts": [
      "Review my code",
      "Find potential bugs",
      "Suggest optimizations"
    ]
  }
}
```

### Data Analysis Bot

```json
{
  "app": {
    "name": "Data Analyst AI",
    "icon": "📊",
    "accentIcon": "🔍"
  },
  "theme": {
    "colors": {
      "primary": "#8B5CF6",
      "primaryHover": "#7C3AED"
    }
  }
}
```

### Customer Support

```json
{
  "app": {
    "name": "Support Assistant",
    "icon": "🎧",
    "accentIcon": "💬"
  },
  "ui": {
    "quickPrompts": [
      "Track my order",
      "Return a product",
      "Common questions"
    ]
  }
}
```

## Environment Variables

### Required

```bash
ANTHROPIC_API_KEY=sk-ant-api-...
```

### Optional Overrides

```bash
# Override MCP server URL (replaces config.json value)
NEXT_PUBLIC_{SERVER_ID}_MCP_URL=https://production.example.com
```

The `{SERVER_ID}` should match your server's `id` field in config, converted to uppercase. For example:

- Server ID: `my-server` → `NEXT_PUBLIC_MY_SERVER_MCP_URL`
- Server ID: `analytics` → `NEXT_PUBLIC_ANALYTICS_MCP_URL`

## Testing Your Configuration

1. **Start dev server**: `npm run dev`
2. **Check title**: Should show your `app.name`
3. **View welcome screen**: Should show your icon and welcome title
4. **Try quick prompts**: Should show your custom prompts
5. **Send message**: AI should follow your system prompt
6. **Check theme**: Colors should match your theme config

## Backward Compatibility

The Fantasy Football AI configuration is preserved in the default `config.json`. The app will continue to work exactly as before until you modify the configuration.

## Need Help?

- **Configuration Options**: See [CONFIG.md](./CONFIG.md)
- **General Setup**: See [README.md](./README.md)
- **MCP Server**: Visit [modelcontextprotocol.io](https://modelcontextprotocol.io/)

## Rollback

To revert to the original non-configurable version:

```bash
git checkout HEAD~1 -- src/
```

(This assumes the generalization changes are in the most recent commit)

## Summary

Your MCP Next.js client is now fully generalizable! 🎉

- ✅ Zero hardcoded values
- ✅ Single configuration file
- ✅ Full TypeScript support
- ✅ Dynamic theming
- ✅ Environment overrides
- ✅ Comprehensive documentation

Simply edit `config.json` to create any type of AI assistant powered by your MCP server.

