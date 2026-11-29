# Claude Assistant for Revit

**English** · [Français](README.fr.md)

The Revit plug-in of **Claude Assistant**: a Revit dockable pane that chats with **Claude** about the open model, on the same core as the AutoCAD plug-in.

> **Status: planned.** This plug-in comes after the AutoCAD one ([ClaudeAssistant-forAutocad](https://github.com/Aggio-Labs/ClaudeAssistant-forAutocad)). This repository is reserved for it.

## What is planned

- **A Revit dockable pane** for the conversation, with a ribbon button.
- **Free reads** of the model and **writes approved** one by one by the user, made in a Revit transaction (`ExternalEvent`) and undoable.
- **The same core** ([ClaudeAssistant-Core](https://github.com/Aggio-Labs/ClaudeAssistant-Core)): Claude Code signed in by the user with their own account, isolated, and a local MCP server (`aggiolabs-revit`) with one token per session.

## What it will produce

`AggioLabs.Assistant.Revit.bundle` and its setup, with identifiers of its own: it installs, updates and uninstalls without touching the AutoCAD plug-in.

## The Claude Assistant family

| Repository | Role |
|---|---|
| [ClaudeAssistant-Core](https://github.com/Aggio-Labs/ClaudeAssistant-Core) | The shared core, independent of any Autodesk software |
| [ClaudeAssistant-forAutocad](https://github.com/Aggio-Labs/ClaudeAssistant-forAutocad) | The AutoCAD plug-in |
| [ClaudeAssistant-forRevit](https://github.com/Aggio-Labs/ClaudeAssistant-forRevit) | The Revit plug-in (later) |
| [Autodesk-forClaudeAssistant](https://github.com/Aggio-Labs/Autodesk-forClaudeAssistant) | The Claude directory plugin |

## License

Copyright © 2026 Aggio Labs. Released under the GNU General Public License, version 3 ([GPL v3](LICENSE)): anyone may use, modify and redistribute this code, provided that any distributed version stays under GPL v3 with its source code.

