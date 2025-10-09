# Quick Start Guide

Get up and running with MCP Agent Toolkit in **5 minutes**!

## 🚀 Installation

```bash
npx @j0kz/mcp-agents@latest
```

That's it! The installer automatically:
- ✅ Detects your editor (Claude Code, Cursor, Windsurf, Qoder, VS Code, Roo)
- ✅ Configures all 9 MCP tools with universal compatibility
- ✅ Adds proper `type: stdio` for maximum compatibility
- ✅ Clears npm cache to prevent issues
- ✅ Works in English and Spanish

**Restart your editor and you're ready to go!**

<details>
<summary>📱 Editor-Specific Installation (optional)</summary>

```bash
npx @j0kz/mcp-agents@latest claude    # Claude Code
npx @j0kz/mcp-agents@latest cursor    # Cursor
npx @j0kz/mcp-agents@latest windsurf  # Windsurf
npx @j0kz/mcp-agents@latest qoder     # Qoder
npx @j0kz/mcp-agents@latest vscode    # VS Code
npx @j0kz/mcp-agents@latest roo       # Roo Code
```

</details>

---

## ✅ Test It's Working

After restarting your editor, try one of these commands:

### Quick Health Check
```
"Check MCP server status"
```

### Your First Command (English / Español)
```
"Review my package.json"
"Revisar mi package.json"
```

**Expected**: Claude will analyze the file and show code quality insights. If you see a detailed report, everything is working! 🎉

---

## 💡 Try These Next

### Code Review
```
"Review my auth.js file"
"Revisar mi archivo auth.js"
```

### Generate Tests
```
"Generate tests for calculatePrice function"
"Generar pruebas para la función calculatePrice"
```

### Security Scan
```
"Scan for security vulnerabilities"
"Escanear vulnerabilidades de seguridad"
```

### Architecture Analysis
```
"Find circular dependencies in my project"
"Encontrar dependencias circulares en mi proyecto"
```

---

## 🆘 Not Working?

<details>
<summary>Click here for common issues and solutions</summary>

### Tools not appearing in chat?
- **Solution**: Restart your editor completely (close all windows)
- If still not working: Clear cache and reinstall
  ```bash
  npm cache clean --force
  npx @j0kz/mcp-agents@latest
  ```

### Commands not recognized?
- Try both English and Spanish variants
- Use natural language: "Review this file" instead of technical syntax
- Ask: "What MCP tools are available?" to see loaded tools

### Installation failed?
- Check you're on Node.js 18+ (`node --version`)
- Try with sudo/admin if permission issues
- Check your editor's config file was updated correctly

### "Module not found" errors?
- Run: `npm cache clean --force`
- Reinstall: `npx @j0kz/mcp-agents@latest`
- Restart editor

**Still stuck?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)

</details>

---

## 📚 Next Steps

- **[Tool Documentation](Home#-9-powerful-tools)** - Learn about each tool in detail
- **[Troubleshooting](Troubleshooting)** - Comprehensive troubleshooting guide
- **[Installation](Installation)** - Advanced installation options
- **[Contributing](Contributing)** - Help improve the toolkit

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View full documentation](Home)
