# Attribution & Drittanbieter-Lizenzen

Diese Vorlage für das AI Automation Bootcamp nutzt und bündelt Arbeit von Romuald Członkowski (n8n-mcp / n8n-skills). Vielen Dank!

## Grundlage / Inspiration
- Die Idee und Grundlage dieses Starters stammt von **snipKI**: https://snipki.de

## n8n-mcp (MCP-Server)
- Quelle: https://github.com/czlonkowski/n8n-mcp
- In dieser **Web-Variante** über einen **HTTP-MCP-Endpoint** angebunden (via `.mcp.json`); der Server selbst ist nicht in diesem Repo enthalten.

## Gebündelte n8n-Skills (vendored)
Die folgenden Skills unter `.claude/skills/` stammen aus dem Projekt
[`czlonkowski/n8n-skills`](https://github.com/czlonkowski/n8n-skills), Fassung 1.39.0, und stehen unter MIT-Lizenz:

`n8n-agents`, `n8n-binary-and-data`, `n8n-code-javascript`, `n8n-code-python`,
`n8n-code-tool`, `n8n-error-handling`, `n8n-expression-syntax`, `n8n-mcp-tools-expert`,
`n8n-node-configuration`, `n8n-subworkflows`, `n8n-validation-expert`, `n8n-workflow-patterns`

**Angepasst (Dezember 2026):** Beispiele und Aussagen sind gegen n8n 2.50 und n8n-mcp 2.105 geprüft und,
wo nötig, berichtigt. Die Beschreibungen sind gekürzt, dazu kommen kurze Abschnitte zu typischen Stolperstellen.

**Update:** Diese Skills sind ein Snapshot. Wer eine neuere Version aus `czlonkowski/n8n-skills` (`skills/*`)
nachzieht, überschreibt diese Anpassungen.

```
MIT License

Copyright (c) 2025 Romuald Członkowski (https://www.aiadvisors.pl/en)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

## grill-me (Skill)
Der Skill `.claude/skills/grill-me/` ist **adaptiert** von
[mattpocock/skills](https://github.com/mattpocock/skills) (`grilling` + `grill-me`),
MIT-Lizenz, © Matt Pocock.

## Eigene Skills & Code
Alle übrigen Skills (`idee-klaeren`, `n8n-dokumentation`, `n8n-testdaten`, `n8n-pruefbericht`,
`n8n-security-audit`, `frontend-build`, `frontend-scaffold`, `backend-fastapi` sowie die
Themen-Skills des Bootcamps, sobald sie ergänzt sind)
sowie `frontend-starter/` und `backend-example/` stehen unter der MIT-Lizenz dieses
Repos (siehe `LICENSE`).

## Bewusst nicht enthalten
Die Office-Skills von Anthropic (`pptx`, `docx`, `xlsx` aus
[anthropics/skills](https://github.com/anthropics/skills)) stehen unter einer proprietären
Lizenz. Sie sind in dieser Vorlage weder kopiert noch als Grundlage für eigene Skills verwendet.
