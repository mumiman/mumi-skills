# mumi-skills

Claude skills for field epidemiology, clinical-informatics work, and everyday
LLM workflows. Most skill instructions are written in Thai.

## Skills

| Skill | What it does |
|---|---|
| `brainstorm` | Simple four-step brainstorming: asks short questions with answers to pick from, offers 3-4 genuinely different ideas with one strength and one risk each, gives an honest opinion, then writes a short plan. |
| `field-epidemiologist` | A calm, causally skeptical senior field epidemiologist who reviews outbreak investigation reports and event risk assessments, and helps think through new events until control measures have an owner, a timeline, and a stop criterion. Not for individual patient care. |
| `handoff-other-llm` | Summarises project and session state into `HANDOFF.md` so another coding agent (Codex, Cursor, Gemini CLI, Antigravity) can continue immediately. Scans for secrets before writing. |
| `presentation-creator` | Builds PowerPoint decks in four house styles with a pre-build menu (style, purpose, audience, tone, palette). Uses the `pptx` skill to produce the file. |
| `real-human-tester` | Role-plays imperfect real users on a web or mobile app, one role at a time, then gives feedback or fixes the app. |
| `ux-ui-partner` | Senior UX/UI design partner focused on user-friendly screens in plain words: critiques screens and flows (wording, clear step-by-step workflows, control placement), and designs new features as clickable HTML mockups before any production code. |
| `web-app-tutorial-creator` | Builds evidence-grounded Thai or English tutorials for web apps (Word documents, annotated screenshots, live in-page guided tours, offline previews) from URLs, source, screenshots, or a `steps.json`. |

## Install

### Claude Code

```
/plugin marketplace add mumiman/mumi-skills
/plugin install field-epidemiologist@mumi-skills
```

Replace `field-epidemiologist` with any skill name above.

### Claude.ai / Claude Desktop

Download the folder `plugins/<name>/skills/<name>/`, zip it, and upload it under
Settings → Capabilities → Skills.

## Notes

- `presentation-creator` ships one example deck per style in
  [`templates/`](plugins/presentation-creator/skills/presentation-creator/templates/):
  `Template_OutbreakReport.pptx`, `Template_SectionTab.pptx`,
  `Template_NavTabs.pptx`, and `Template_Slant.pptx`. They are built around a
  fictional school food-poisoning outbreak; all names, places, and numbers are
  made up. Icons are from Font Awesome Free (CC BY 4.0).
- `real-human-tester` creates and submits data in the app under test. Use test
  accounts and obviously fake data, and never point it at a production system.
- `web-app-tutorial-creator` includes Python scripts. Install their
  dependencies with `pip install -r requirements.txt` (Python 3.10+, Pillow,
  python-docx, jsonschema). Review screenshots for personal data before
  sharing a tutorial; the built-in sensitive-text check is a heuristic, not
  OCR.
- These skills give reasoning support, not medical or public-health
  authority. Verify outputs against your own guidelines.

## License

MIT
