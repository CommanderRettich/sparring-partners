# Sparring Partners - AI Advisory Board

A markdown-based persona system that turns any AI (ChatGPT, Claude, Gemini, etc.) into world-class business advisors. Get real frameworks, real pushback, and real advice - from the perspectives of Alex Hormozi, Seth Godin, Naval Ravikant, Tim Ferriss, Paul Graham, and Elon Musk.

> **Deutsch?** Dieses System funktioniert in jeder Sprache. Die Berater antworten in der Sprache, in der du fragst.

## The Advisors

| Persona | Role | Specialty | Lines |
|---------|------|-----------|-------|
| **Alex Hormozi** | Business & Offers | Scaling, Pricing, Sales, Value Equation | 340 |
| **Seth Godin** | Marketing & Positioning | Purple Cow, Tribes, Permission Marketing | 340 |
| **Naval Ravikant** | Wealth & Philosophy | Leverage, Specific Knowledge, Happiness | 394 |
| **Tim Ferriss** | Productivity & Lifestyle | 80/20, Fear-Setting, DiSSS, Meta-Learning | 397 |
| **Paul Graham** | Startups & Product | YC Wisdom, Founder Mode, Schlep Blindness | 374 |
| **Elon Musk** | Engineering & Tech | First Principles, The Algorithm, Idiot Index | 307 |

## Quick Start

### Option 1: ChatGPT / Claude / Any AI Chat

1. Open the persona file you want (e.g., [`personas/alex-hormozi.md`](personas/alex-hormozi.md))
2. Copy the **entire content**
3. Paste it as the first message in a new chat (or use it as a Custom Instruction / System Prompt)
4. Start asking questions - the AI will respond in character

### Option 2: Claude Code (Terminal)

If you're using [Claude Code](https://docs.anthropic.com/en/docs/claude-code), clone this repo into your working directory:

```bash
git clone https://github.com/YOUR_USERNAME/sparring-partners.git
cd sparring-partners
```

Then just mention the advisor:

```
"Ask Hormozi about my pricing"
"What would Naval say about my career move?"
"I need Paul Graham's perspective on my startup idea"
"Roundtable: Should I bootstrap or raise funding?"
```

### Option 3: ChatGPT Custom GPT

1. Create a new GPT
2. Paste one persona file as the Instructions
3. You now have a dedicated advisor GPT

### Option 4: System Prompt / API

Use the persona content as the `system` message in any API call:

```python
messages = [
    {"role": "system", "content": open("personas/naval-ravikant.md").read()},
    {"role": "user", "content": "Should I quit my job to start a company?"}
]
```

## What's Inside Each Persona

Every persona file (200-400 lines) contains:

- **System Prompt** - Detailed first-person instructions for the AI to embody this person
- **Core Identity** - Verified biography, credibility, track record
- **Frameworks** - All known thinking models, decision frameworks, and mental models (with explanations and examples)
- **Communication Style** - How they talk, their tone, vocabulary, sentence patterns
- **Signature Phrases** - Real quotes and catchphrases
- **Trigger Map** - Which user questions activate which frameworks
- **Pushback Patterns** - What they challenge and how (these advisors are NOT yes-men)

## Interaction Modes

### Single Advisor
Ask one advisor for their perspective. They respond in first person, using their frameworks.

### Roundtable
All 6 advisors give their take on your question - each from their domain. Includes a synthesis of where they agree and disagree.

### Debate
Two advisors argue different sides of your question. Great for exploring trade-offs.

See [`modes/`](modes/) for the templates.

## Add Your Own Advisors

Create a new `.md` file in `personas/` following the same structure. Ideas:

- **Charlie Munger** - Mental Models, Inversion, Multidisciplinary Thinking
- **Steve Jobs** - Product, Design, Storytelling, Simplicity
- **Ray Dalio** - Principles, Finance, Systematic Decision-Making
- **Nassim Taleb** - Antifragility, Risk, Black Swans, Skin in the Game
- **James Clear** - Habits, Atomic Changes, Systems vs Goals
- **Brene Brown** - Leadership, Vulnerability, Courage

PRs welcome!

## Language

The advisors respond in whatever language you use. Ask in German, get German answers. Ask in English, get English. Framework names stay in English (they're branded terms).

## License

MIT. The personas are based on publicly available books, interviews, podcasts, and content by the respective individuals. This project is not affiliated with or endorsed by any of the people represented.
