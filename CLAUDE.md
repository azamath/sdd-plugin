# SDD Plugin

This is a Claude Code plugin following standard plugin conventions.

## Structure

```
./
├── .claude-plugin/plugin.json  # Plugin manifest
├── commands/                 # Default commands location
├── agents/                   # Default agents location
├── skills/                   # Agent Skills
│   ├── [name]/
│   │   └── SKILL.md
│   └── [name]/
│       ├── SKILL.md
│       └── scripts/
├── hooks/                   # Hook configurations
├── settings.json            # Default settings for the plugin
├── .mcp.json                # MCP server definitions
├── .lsp.json                # LSP server configurations
├── scripts/                 # Hook and utility scripts
├── LICENSE                  # License file
└── CHANGELOG.md             # Version history
```
