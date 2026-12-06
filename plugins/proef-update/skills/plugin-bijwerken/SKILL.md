---
name: plugin-bijwerken
description: Gebruik als iemand vraagt of er een nieuwe versie van proef-update is, of de plugin wil bijwerken, of zegt dat Radicle een nieuwe versie heeft gemeld.
---

# Kijken of er een nieuwe versie is

Deze plugin is versie 0.0.4. Dat nummer staat ook in `plugin.json`; ze zijn altijd gelijk.

1. Haal de nieuwste versie op uit `https://raw.githubusercontent.com/radicle-ventures/proef-marketplace/main/plugins/proef-update/.claude-plugin/plugin.json` en lees het veld `version`. Gebruik daarvoor wat je hebt: ophalen van een webpagina, of `curl` in je omgeving.
2. Lukt het ophalen niet, zeg dat dan in één zin en ga door naar stap 4.
3. Is de nieuwste versie gelijk aan 0.0.4, zeg dan: "Je hebt de nieuwste versie, 0.0.4." en stop.
4. Is er een nieuwere versie, of kon je het niet nagaan, zeg dan wat de gebruiker doet, één stap per regel:
   - Open in Claude "Customize" en dan "Plugins".
   - Klik rechtsboven op de drie puntjes en kies "Manage marketplaces".
   - Klik bij "proef-marketplace" op de drie puntjes en kies "Check for updates".
   - Begin daarna een nieuw gesprek. De nieuwe versie werkt pas in een nieuw gesprek.

Doe zelf niets aan de instellingen; alleen de gebruiker kan op die knop klikken.
