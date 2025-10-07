# Troubleshooting Guide

Common issues and solutions for MCP Agent Toolkit.

## Installation Issues

### Tools Not Showing Up in Editor

**Symptoms:**
- MCP tools not visible in editor
- `@` command shows no tools
- Claude/Cursor doesn't recognize MCPs

**Solutions:**

1. **Restart your editor** (most common fix)
   - Completely close and reopen your editor
   - MCPs are loaded only on startup

2. **Verify configuration file**
   ```bash
   # Claude Code (Mac)
   cat ~/Library/Application\ Support/Claude/claude_desktop_config.json

   # Claude Code (Windows)
   type %APPDATA%\Claude\claude_desktop_config.json

   # Cursor
   cat ~/.cursor/mcp_config.json

   # Windsurf
   cat ~/.windsurf/mcp_config.json
   ```

3. **Check JSON syntax**
   - Ensure valid JSON (no trailing commas, proper quotes)
   - Use a JSON validator: https://jsonlint.com/

4. **Reinstall with wizard**
   ```bash
   npx @j0kz/mcp-agents@latest
   ```

### Permission Errors During Installation

**Symptoms:**
- `EACCES` or `EPERM` errors
- Cannot write to config file
- npm permission issues

**Solutions:**

1. **Clear npm cache**
   ```bash
   npm cache clean --force
   ```

2. **Run with proper permissions (Mac/Linux)**
   ```bash
   sudo npx @j0kz/mcp-agents@latest
   ```

3. **Fix npm permissions (Mac/Linux)**
   ```bash
   sudo chown -R $(whoami) ~/.npm
   sudo chown -R $(whoami) /usr/local/lib/node_modules
   ```

4. **Use nvm instead of global npm**
   ```bash
   # Install nvm
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

   # Use nvm
   nvm install node
   nvm use node
   ```

### Config File Malformed

**Symptoms:**
- Editor shows JSON parse error
- Tools partially working
- Config not loading

**Solutions:**

1. **Automatic fix with wizard**
   ```bash
   npx @j0kz/mcp-agents@latest
   ```
   The installer automatically fixes malformed JSON.

2. **Manual fix**
   - Backup current config: `cp config.json config.json.backup`
   - Validate JSON at https://jsonlint.com/
   - Fix syntax errors (commas, quotes, brackets)
   - Restore from backup if needed

3. **Reset to default**
   ```bash
   # Backup existing config
   mv ~/.config/claude/claude_desktop_config.json ~/.config/claude/claude_desktop_config.json.backup

   # Reinstall
   npx @j0kz/mcp-agents@latest
   ```

## Configuration Problems

### Individual Tool Not Working

**Symptoms:**
- One tool missing while others work
- Specific MCP shows errors
- Tool appears but doesn't execute

**Solutions:**

1. **Verify tool in config**
   ```json
   {
     "mcpServers": {
       "smart-reviewer": {
         "command": "npx",
         "args": ["@j0kz/smart-reviewer-mcp"]
       }
     }
   }
   ```

2. **Test tool individually**
   ```bash
   npx @j0kz/smart-reviewer-mcp
   ```

3. **Reinstall specific tool**
   ```bash
   npm install -g @j0kz/smart-reviewer-mcp
   ```

4. **Check Node.js version**
   ```bash
   node --version  # Should be v18 or higher
   ```

### Multiple Editors Conflicting

**Symptoms:**
- Works in one editor but not another
- Config changes affect wrong editor
- Tools disappear after switching editors

**Solutions:**

1. **Use editor-specific installation**
   ```bash
   npx @j0kz/mcp-agents@latest cursor    # For Cursor
   npx @j0kz/mcp-agents@latest windsurf  # For Windsurf
   ```

2. **Verify correct config file**
   - Claude Code: `~/Library/Application Support/Claude/`
   - Cursor: `~/.cursor/`
   - Windsurf: `~/.windsurf/`

3. **Check environment variables**
   ```bash
   # Ensure no conflicting MCP configs
   env | grep MCP
   ```

## Common Errors

### "MCP Server Not Responding"

**Cause:** Tool crashed or timed out

**Solutions:**

1. **Increase timeout** (if supported by editor)
2. **Reduce workload**
   - Scan fewer files
   - Lower coverage targets
   - Skip non-critical checks
3. **Check tool logs**
   ```bash
   # Claude Code logs (Mac)
   cat ~/Library/Logs/Claude/mcp-*.log
   ```

### "Tool Not Found"

**Cause:** MCP not installed or PATH issue

**Solutions:**

1. **Verify installation**
   ```bash
   which npx
   npm list -g @j0kz/smart-reviewer-mcp
   ```

2. **Reinstall tools**
   ```bash
   npm install -g @j0kz/smart-reviewer-mcp
   npm install -g @j0kz/test-generator-mcp
   # ... etc
   ```

3. **Check PATH**
   ```bash
   echo $PATH
   # Should include npm global bin directory
   ```

### "Invalid Configuration"

**Cause:** Config schema mismatch

**Solutions:**

1. **Use latest config format**
   ```json
   {
     "mcpServers": {
       "tool-name": {
         "command": "npx",
         "args": ["@j0kz/tool-name-mcp"]
       }
     }
   }
   ```

2. **Remove deprecated fields**
   - Old format: `"stdio": "inherit"`
   - New format: Just `command` and `args`

3. **Validate against schema**
   Check official MCP documentation for your editor

## Performance Issues

### Slow Tool Execution

**Symptoms:**
- Tools take minutes to complete
- Editor becomes unresponsive
- Timeouts occur frequently

**Solutions:**

1. **Reduce scope**
   ```
   # Instead of entire project
   "Scan just the src/ directory"

   # Instead of all files
   "Review only changed files"
   ```

2. **Exclude large directories**
   ```typescript
   {
     "excludePatterns": ["node_modules", "dist", "build", ".git"]
   }
   ```

3. **Increase maxFileSize limit**
   ```typescript
   {
     "maxFileSize": 2097152  // 2MB instead of 1MB
   }
   ```

4. **Use batch operations**
   ```
   # Instead of 10 individual reviews
   "Batch review these 10 files"
   ```

### High Memory Usage

**Symptoms:**
- Editor crashes
- System slows down
- Out of memory errors

**Solutions:**

1. **Limit concurrent operations**
   - Process files in smaller batches
   - Don't run multiple heavy tools simultaneously

2. **Clear cache**
   ```bash
   # Clear MCP cache
   rm -rf ~/.cache/mcp-agents/

   # Clear npm cache
   npm cache clean --force
   ```

3. **Restart editor periodically**
   - Close and reopen after large operations

## Editor-Specific Issues

### Claude Code Issues

**Problem:** Tools not appearing after installation

**Solution:**
1. Check config location: `~/Library/Application Support/Claude/claude_desktop_config.json` (Mac)
2. Restart Claude Code completely
3. Check logs: `~/Library/Logs/Claude/`

**Problem:** "Command not found: npx"

**Solution:**
1. Ensure Node.js is installed: `node --version`
2. Add npm to PATH: `export PATH="$PATH:$(npm bin -g)"`
3. Use full path in config: `"command": "/usr/local/bin/npx"`

### Cursor Issues

**Problem:** MCP config not loading

**Solution:**
1. Verify file location: `~/.cursor/mcp_config.json`
2. Check Cursor settings: Cursor Settings → MCP → Edit Configuration
3. Ensure Cursor is updated to latest version

**Problem:** Tools work intermittently

**Solution:**
1. Disable and re-enable MCP in Cursor settings
2. Clear Cursor cache: Cursor → Help → Clear Cache
3. Reinstall Cursor extensions

### Windsurf Issues

**Problem:** Config changes not taking effect

**Solution:**
1. Verify file location: `~/.windsurf/mcp_config.json`
2. Restart Windsurf completely (not just reload window)
3. Check Windsurf version supports MCP

**Problem:** Permission errors

**Solution:**
1. Check file permissions: `ls -la ~/.windsurf/`
2. Fix permissions: `chmod 644 ~/.windsurf/mcp_config.json`
3. Reinstall with proper permissions

## Advanced Troubleshooting

### Enable Debug Logging

```json
{
  "mcpServers": {
    "smart-reviewer": {
      "command": "npx",
      "args": ["@j0kz/smart-reviewer-mcp"],
      "env": {
        "DEBUG": "mcp:*"
      }
    }
  }
}
```

### Test MCP Directly

```bash
# Test tool execution
npx @j0kz/smart-reviewer-mcp

# Test with specific input
echo '{"method":"review_file","params":{"filePath":"test.js"}}' | npx @j0kz/smart-reviewer-mcp
```

### Check MCP Protocol Version

```bash
# Verify MCP SDK version
npm list @modelcontextprotocol/sdk
```

### Validate JSON-RPC Communication

```bash
# Monitor MCP communication
tail -f ~/Library/Logs/Claude/mcp-*.log
```

## Getting Help

If issues persist:

1. **Check GitHub Issues**
   https://github.com/j0KZ/mcp-agents/issues

2. **Open New Issue**
   Include:
   - Operating system and version
   - Editor and version
   - Node.js version (`node --version`)
   - Config file contents (remove sensitive data)
   - Error messages or logs
   - Steps to reproduce

3. **Join Discussions**
   https://github.com/j0KZ/mcp-agents/discussions

## Related Resources

- [Quick Start Guide](Quick-Start)
- [Installation Guide](Installation)
- [Full Documentation](Home)
- [GitHub Issues](https://github.com/j0KZ/mcp-agents/issues)

---

**Still stuck?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) with detailed information about your problem.
