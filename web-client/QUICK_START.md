# Quick Start Guide

## 🎯 Goal
Transform this into your own AI assistant in 5 minutes.

## 📋 Checklist

### 1. Copy Example Config
```bash
cp config.example.json config.json
```

### 2. Edit config.json

**Minimum Required Changes:**
```json
{
  "app": {
    "name": "Your App Name",        // Change this
    "description": "What it does"   // Change this
  },
  "mcp": {
    "servers": {
      "primary": {
        "url": "http://localhost:8000"  // Your MCP server
      }
    }
  },
  "ai": {
    "systemPrompt": "You are a..."  // Your instructions
  }
}
```

### 3. Set Environment Variable
```bash
echo "ANTHROPIC_API_KEY=sk-ant-your-key" > .env.local
```

### 4. Start Server
```bash
npm install
npm run dev
```

### 5. Test
Open http://localhost:3000

## 🎨 Optional: Customize Theme

In `config.json`:
```json
{
  "theme": {
    "colors": {
      "primary": "#YOUR_COLOR",
      "background": "#YOUR_COLOR"
    }
  }
}
```

## 💡 Optional: Add Quick Prompts

In `config.json`:
```json
{
  "ui": {
    "quickPrompts": [
      "Your suggested prompt 1",
      "Your suggested prompt 2",
      "Your suggested prompt 3"
    ]
  }
}
```

## 📚 Need More Help?

- **Full Configuration Guide**: [CONFIG.md](./CONFIG.md)
- **Detailed Documentation**: [README.md](./README.md)
- **Migration Info**: [MIGRATION.md](./MIGRATION.md)

## 🔧 Common Issues

### "MCP server connection failed"
→ Make sure your MCP server is running on the URL in `config.json`

### "Missing API key"
→ Check `.env.local` has `ANTHROPIC_API_KEY=sk-ant-...`

### "Config not loading"
→ Restart dev server after changing `config.json`

## 📦 Production Deployment

1. Set environment variables in your hosting platform
2. Update `config.json` with production MCP URL (or use env var)
3. Run `npm run build && npm run start`

That's it! 🎉

