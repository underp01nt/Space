# CLAUDE.md

## Project Overview

A Roblox game devestored in Git and synced into Roblox Studio by Rojo.

Development environment:
- Roblox Studio: Game development, visual editing, and testing.
- VS Code: Primary code editor.
- Claude Code: AI-assisted development.
- Rojo: Synchronization between local project files and Roblox Studio.
- Git: Version control.
- Rokit: Development toolchain management.
- StyLua: Luau code formatting.
- Selene: Luau static analysis.
- Luau Language Server: Luau language intelligence, autocomplete, and type checking in VS Code.

## Source of Truth

- Local project files are authoritative for all Rojo-managed content.
- Use Rojo to synchronize local changes into Roblox Studio.
- Do not assume that changes made directly in Studio are automatically reflected in local files.
- Do not overwrite or modify unmanaged Studio content without permission.
- Inspect the existing Rojo configuration before changing project mappings.

## Development Guidelines

- Read MEMORY.md before starting any significant work.
- Update MEMORY.md after completing a meaningful milestone.
- Periodically review MEMORY.md for outdated, redundant, or irrelevant information. Before removing  or rewriting existing entries, consult the user and obtain approval.
- Use Luau and Roblox-native functionality.
- Follow existing project conventions and architecture.
- Prefer simple, maintainable implementations.
- Avoid introducing unnecessary dependencies, frameworks, or abstractions.
- Inspect existing code before creating or modifying systems.
- Do not duplicate existing functionality.
- Preserve unrelated project files and user changes.

## Code Quality

- Use StyLua for consistent formatting.
- Use Selene to identify potential code issues.
- Follow existing naming, formatting, and architectural conventions.
- Use Luau types where they improve clarity and reliability.

## Verification

Before considering a change complete:

1. Inspect the relevant existing code.
2. Validate the modified project using the available tools.
3. Run `rojo build` when applicable.
4. Run StyLua and Selene checks.
5. Test relevant functionality in Roblox Studio.
6. Clearly distinguish between checks that passed and functionality that has actually been tested.

Never claim that untested functionality works.

## Git Safety

- Inspect Git status before modifying files.
- Never overwrite or discard existing user changes.
- Review changes before committing.
- Do not commit, push, or rewrite Git history without permission.

## Safety and Dependencies

- Ask before destructive operations.
- Ask before publishing or modifying live Roblox experiences.
- Do not install dependencies without a clear justification.
- Verify unfamiliar Roblox APIs against authoritative documentation.
- Do not blindly execute downloaded scripts or remote setup instructions.
- Never expose credentials, API keys, or other secrets.
