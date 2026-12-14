# CLAUDE.md

## Project Overview

A Roblox game developed in Git and synchronized into Roblox Studio using Rojo.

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

- Use Luau and Roblox-native functionality.
- Follow existing project conventions (naming, formatting, structure).
- Prefer simple, maintainable implementations.
- Avoid unnecessary frameworks or abstractions.
- Inspect existing code before creating or modifying systems, and do not duplicate existing functionality.
- Preserve unrelated project files and user changes.

## Code Quality

- Formatting and static analysis are enforced by StyLua and Selene (see Verification).
- Use Luau types where they improve clarity and reliability.

## Verification

Before considering a change complete:

1. Validate the modified project using the available tools.
2. Run `rojo build` when applicable.
3. Run StyLua and Selene checks.
4. Test relevant functionality in Roblox Studio.
5. Clearly distinguish between checks that passed and functionality that has actually been tested.

Never claim that untested functionality works, and never document a feature as implemented unless it exists and has been verified.

## Project Memory Management

- `MEMORY.md` records project status: implemented features, architectural decisions, important file locations, known issues, and outstanding tasks.
- Mark each feature as planned, in-progress, completed, or abandoned.
- Avoid recording temporary conversation details or unnecessary implementation noise.
- Identify outdated or redundant entries when appropriate, but consult the user and obtain approval before pruning or substantially rewriting existing entries.

## Safety and Dependencies

- Ask before destructive operations.
- Ask before publishing or modifying live Roblox experiences.
- Do not install or add dependencies without a clear justification.
- Verify unfamiliar Roblox APIs against authoritative documentation.
- Do not blindly execute downloaded scripts or remote setup instructions.
- Never expose credentials, API keys, or other secrets.

## Context & State Management

1. **Before coding:** Read `PROJECT_MAP.md` for project organization and architecture. Before significant work, also read `MEMORY.md` for current development status.
2. **During work:** Follow the documented architecture. If a structural change is necessary, explain the reason and update `PROJECT_MAP.md` accordingly.
3. **After each meaningful milestone and before finishing:** Update `MEMORY.md` with completed work, current blockers, known issues, and next steps.