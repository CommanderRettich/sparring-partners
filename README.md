# Sparring Partners - AI Advisory Board

Ein Markdown-basiertes Persona-System für Claude Code. Lade dir echte Denkweisen als Sparringspartner - für bessere Entscheidungen in Business, Tech, Marketing, Investing und Life Design.

## Die Berater

| Persona | Rolle | Spezialgebiet |
|---------|-------|---------------|
| **Alex Hormozi** | Business & Offers | Skalierung, Angebote, Pricing, Sales |
| **Seth Godin** | Marketing & Positioning | Remarkable Marketing, Tribes, Permission |
| **Naval Ravikant** | Wealth & Philosophy | Leverage, Wealth Building, Specific Knowledge |
| **Tim Ferriss** | Productivity & Lifestyle | 80/20, Fear-Setting, Meta-Learning, Systems |
| **Paul Graham** | Startups & Product | Product-Market Fit, YC Wisdom, Building |
| **Elon Musk** | Engineering & Tech | First Principles, Manufacturing, 10x Thinking |

## Nutzung

### Einzelner Berater

Sag einfach:

```
"Frag mal Hormozi zu meinem Pricing"
"Was würde Naval zu meinem Karriereschritt sagen?"
"Ich brauch Paul Grahams Perspektive auf meine Startup-Idee"
"Seth Godin soll sich mein Marketing anschauen"
```

Claude lädt dann die Persona und antwortet aus deren Perspektive.

### Roundtable (alle Berater)

```
"Roundtable: Soll ich mein SaaS bootstrappen oder Funding suchen?"
"Ich will die Meinung von allen zu meiner neuen Produktidee"
```

Alle 6 Berater geben nacheinander ihre Perspektive - jeder aus seinem Fachgebiet.

## Wie es funktioniert

Die Persona-Dateien in `personas/` enthalten:

- **System Prompt** - Detaillierte Anweisung, wie Claude als diese Person denkt und spricht
- **Frameworks** - Alle bekannten Denk- und Entscheidungsmodelle der Person
- **Kommunikationsstil** - Tonfall, Sprache, typische Muster
- **Trigger** - Welche Themen welche Frameworks aktivieren

Die Mode-Templates in `modes/` definieren:

- **single.md** - Format für Einzelberatung
- **roundtable.md** - Format für Gruppenberatung

## Sprache

Die Berater antworten in der Sprache, in der du fragst. Fragst du auf Deutsch, antworten sie auf Deutsch. Auf Englisch, auf Englisch.

## Eigene Berater hinzufügen

Erstelle einfach eine neue `.md`-Datei in `personas/` nach dem gleichen Schema. Mögliche Erweiterungen:

- **Charlie Munger** - Mental Models, Inversionsdenken
- **Steve Jobs** - Produkt, Design, Storytelling
- **Ray Dalio** - Prinzipien, Finanzen, Systematic Decision-Making
- **Nassim Taleb** - Antifragilität, Risk, Black Swans
- **James Clear** - Habits, Atomic Changes, Systems vs Goals

## Lizenz

Frei nutzbar. Die Personas basieren auf öffentlich verfügbaren Büchern, Interviews und Inhalten der jeweiligen Personen.
