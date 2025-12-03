# Copilot Instructions for aswe-2025-template

This repository is a **Workshop Dev Container Template** for running labs and exercises in a pre-configured development environment.

## Repository Overview

- **Primary Purpose**: Provide a multi-language dev container environment with Python, Node.js, Deno, and Java pre-installed
- **Target Audience**: Workshop participants learning about agentic software engineering
- **Main Components**:
  - `.devcontainer/` - Dev container configuration files
  - `.copilot/` - Copilot CLI MCP server configuration
  - `hello-python-temp/` - Example Python project using uv

## Coding Standards

### Python
- Use Python 3.13 features (pre-installed version)
- Use `uv` as the package manager (not pip directly)
- Run Python scripts with `uv run <script.py>`
- Follow PEP 8 style guidelines

### Shell Scripts
- Use bash for shell scripts in `.devcontainer/`
- Ensure scripts work in Linux/container environments
- Handle Windows line endings with `sed -i 's/\r$//'` when needed

### Configuration Files
- Use JSON for configuration files (`.copilot/mcp-config.json`, `.vscode/settings.json`)
- Use JSONC (JSON with comments) for VS Code config files where supported

## Dev Container Guidelines

When modifying the dev container:
- Test changes work in VS Code Dev Containers
- Keep the base image lightweight when possible
- Document any new features or ports in the README.md
- Add new VS Code extensions to `.devcontainer/devcontainer.json` customizations

## Testing

- For Python projects, run scripts with `uv run`
- There is no formal test suite; verify changes manually
- Test dev container rebuilds when modifying `.devcontainer/`

## Important Notes

- This is a template repository intended to be used as a starting point
- MCP servers are configured in `.copilot/mcp-config.json` for enhanced Copilot CLI usage
- Port forwarding is pre-configured for common development ports (3000, 5173, 8000, 8182)
