# Assistant pour Revit

[English](README.md) · **Français**

Le plug-in Revit de l'**Assistant Aggio Labs** : un panneau ancrable de Revit qui converse avec **Claude** à propos du modèle ouvert, sur le même cœur que le plug-in AutoCAD.

> **État : prévu.** Ce plug-in vient après celui d'AutoCAD ([Assistant-forAutocad](https://github.com/Aggio-Labs/Assistant-forAutocad)). Ce dépôt est réservé pour lui.

## Ce qui est prévu

- **Un panneau ancrable** de Revit pour la conversation, avec un bouton du ruban.
- **Des lectures libres** du modèle et **des écritures approuvées** une à une par l'utilisateur, faites dans une transaction de Revit (`ExternalEvent`) et annulables.
- **Le même cœur** ([Assistant-Core](https://github.com/Aggio-Labs/Assistant-Core)) : Claude Code connecté par l'utilisateur avec son propre compte, isolé, et un serveur MCP local (`aggiolabs-revit`) avec un jeton par session.

## Ce qui en sortira

`AggioLabs.Assistant.Revit.bundle` et son setup, avec ses propres identifiants : il s'installe, se met à jour et se désinstalle sans toucher au plug-in AutoCAD.

## La famille de l'Assistant Aggio Labs

| Dépôt | Rôle |
|---|---|
| [Assistant-Core](https://github.com/Aggio-Labs/Assistant-Core) | Le cœur commun, sans dépendance à un logiciel d'Autodesk |
| [Assistant-forAutocad](https://github.com/Aggio-Labs/Assistant-forAutocad) | Le plug-in AutoCAD |
| [Assistant-forRevit](https://github.com/Aggio-Labs/Assistant-forRevit) | Le plug-in Revit (plus tard) |
| [AutodeskConnector-forClaude](https://github.com/Aggio-Labs/AutodeskConnector-forClaude) | Le plugin de l'annuaire de Claude |

## Licence

Copyright © 2026 Aggio Labs. Distribué sous la licence publique générale GNU, version 3 ([GPL v3](LICENSE)) : chacun peut utiliser, modifier et redistribuer ce code, à condition que toute version distribuée reste sous GPL v3 avec son code source.

