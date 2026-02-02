# Scoop Bucket for Rusty Commit

[![rusty-commit](https://img.shields.io/badge/rusty-commit-AI--powered%20commit%20message%20generator-blue)](https://github.com/hongkongkiwi/rusty-commit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)

Official [Scoop](https://scoop.sh/) bucket for [Rusty Commit](https://github.com/hongkongkiwi/rusty-commit) - an AI-powered commit message generator written in Rust.

## What is Rusty Commit?

Rusty Commit (`rco`) is a modern, AI-powered git commit message generator that helps you create meaningful, standardized commit messages following Conventional Commits. It supports 100+ AI providers including:

- **OpenAI** (GPT-4, GPT-4o)
- **Anthropic** (Claude)
- **Google Gemini**
- **Groq**, **Cerebras**, **DeepSeek**
- **Ollama** (local models)
- And 90+ more...

## Install

```powershell
# Add the bucket
scoop bucket add rusty-commit https://github.com/hongkongkiwi/scoop-rusty-commit

# Install rusty-commit
scoop install rusty-commit
```

## Quick Start

```powershell
# Interactive mode (recommended)
rco

# Dry run to preview
rco --dry-run

# Auto-commit without confirmation
rco -y

# With extra context
rco -c "What this change does"
```

## Requirements

- Windows 10+ / Windows Server 2016+
- PowerShell 5.1+ or PowerShell Core
- Git for Windows

## Update

```powershell
# Update to latest version
scoop update rusty-commit

# Update all installed apps
scoop update *
```

## Uninstall

```powershell
scoop uninstall rusty-commit
```

## Features

- Generates Conventional Commits and GitMoji messages
- Supports 100+ AI providers
- Multi-account support (work/personal)
- Interactive and non-interactive modes
- MCP server integration for AI editors

## Resources

- [Rusty Commit GitHub](https://github.com/hongkongkiwi/rusty-commit)
- [Rusty Commit Documentation](https://github.com/hongkongkiwi/rusty-commit#readme)
- [Scoop](https://scoop.sh/)
