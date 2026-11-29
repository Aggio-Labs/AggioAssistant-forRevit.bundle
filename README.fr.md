# Claude Assistant pour Revit

[English](README.md) · **Français**

Le plug-in Revit de **Claude Assistant** : un panneau ancrable de Revit qui converse avec **Claude** à propos du modèle ouvert, sur le même cœur que le plug-in AutoCAD.

> **État : prévu.** Ce plug-in vient après celui d'AutoCAD ([ClaudeAssistant-forAutocad](https://github.com/Aggio-Labs/ClaudeAssistant-forAutocad)). Ce dépôt est réservé pour lui.

## Ce qui est prévu

- **Un panneau ancrable** de Revit pour la conversation, avec un bouton du ruban.
- **Des lectures libres** du modèle et **des écritures approuvées** une à une par l'utilisateur, faites dans une transaction de Revit (`ExternalEvent`) et annulables.
- **Le même cœur** ([ClaudeAssistant-Core](https://github.com/Aggio-Labs/ClaudeAssistant-Core)) : Claude Code connecté par l'utilisateur avec son propre compte, isolé, et un serveur MCP local (`aggiolabs-revit`) avec un jeton par session.

## Ce qui en sortira

`AggioLabs.Assistant.Revit.bundle` et son setup, avec ses propres identifiants : il s'installe, se met à jour et se désinstalle sans toucher au plug-in AutoCAD.

## La famille Claude Assistant

| Dépôt | Rôle |
|---|---|
| [ClaudeAssistant-Core](https://github.com/Aggio-Labs/ClaudeAssistant-Core) | Le cœur commun, sans dépendance à un logiciel d'Autodesk |
| [ClaudeAssistant-forAutocad](https://github.com/Aggio-Labs/ClaudeAssistant-forAutocad) | Le plug-in AutoCAD |
| [ClaudeAssistant-forRevit](https://github.com/Aggio-Labs/ClaudeAssistant-forRevit) | Le plug-in Revit (plus tard) |
| [Autodesk-forClaudeAssistant](https://github.com/Aggio-Labs/Autodesk-forClaudeAssistant) | Le plugin de l'annuaire de Claude |

## Licence

Copyright © 2026 Aggio Labs. Distribué sous la licence publique générale GNU, version 3 ([GPL v3](LICENSE)) : chacun peut utiliser, modifier et redistribuer ce code, à condition que toute version distribuée reste sous GPL v3 avec son code source.

