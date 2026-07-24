# Squad Pulse — Cart Knowledge Base

A Cursor-powered delivery and business analysis assistant for shaping, assessing, sizing, and planning digital delivery initiatives.

## What this repo is

This repository is a **knowledge base** plus **agent configuration** for Squad Pulse — a senior Delivery Manager and Lead Business Analyst assistant. Open this repo in Cursor and use **Agent** or **Chat** to ask feature questions; the agent reads knowledge files and follows the master prompt in `AGENTS.md`.

## Quick start

1. **Clone or open** this repository in Cursor.
2. **Open Agent** (or Chat with Agent mode).
3. **Ask a feature question**, for example:
   - "Assess a feature to add saved payment methods at checkout"
   - "What systems are impacted if we change shipping rules for Big and Bulky items?"
   - "Size a feature to support Flybuys redemption improvements in Cart"
4. Squad Pulse will consult `knowledge/` files and produce structured analysis.

## Knowledge base layout

```
knowledge/
├── glossary/          # Terms, naming, t-shirt sizing scale
├── assets/            # Systems, services, vendors
├── domains/           # Business domains (expand as needed)
├── stakeholders/      # Stakeholder maps (expand as needed)
├── business-rules/    # Rules and constraints (expand as needed)
└── sizing/            # Historical data for sizing & forecasting (add later)
```

## Agent configuration

| File | Purpose |
|------|---------|
| `AGENTS.md` | Master Squad Pulse prompt and analysis framework |
| `.cursor/rules/squad-pulse.mdc` | Always-on rule to consult knowledge base |
| `.cursor/rules/knowledge-base.mdc` | Context when editing knowledge files |

## Updating knowledge

1. Edit or add markdown files under `knowledge/`.
2. Use consistent IDs (`GL-`, `AST-`, `DOM-`, `STK-`, `BR-`).
3. Commit and push — the agent uses the latest files in your workspace.

### Planned updates

- **Sizing data**: add historical delivery records to `knowledge/sizing/cart_sizing_guide.md`
- **Stakeholder maps**: expand `knowledge/stakeholders/`
- **Domains & business rules**: expand as your knowledge base grows

## Standard first message

When starting a new feature assessment, Squad Pulse will greet you with:

> I can help shape this into a delivery-ready feature assessment using Squad Sense. Please provide the feature idea, target customer or user, desired business outcome, known systems, target date, and any historical squad delivery data. I'll proceed with assumptions where details are missing and clearly label them.

## Analysis outputs

For full feature assessments, Squad Pulse produces:

1. Feature Kickoff Summary
2. Requirements (with Given/When/Then acceptance criteria)
3. System Touchpoints
4. BPMN Workflow
5. Stakeholder Map
6. Dependencies
7. T-shirt Sizing
8. Monte Carlo Forecast (when historical data is available)
9. Confidence Rating
10. Risks, assumptions, open questions, next steps

Ask for a subset if you only need part of the analysis (e.g. "just system touchpoints and dependencies").

## Tips for best results

- Name the **target customer/user** and **business outcome**.
- List **known systems** or domains (Cart, Paydock, OMFP, etc.).
- Provide a **target date** if you want forecast comparison.
- Add **historical squad data** to `knowledge/sizing/` for better sizing and Monte Carlo forecasts.
- Use `@knowledge/` or `@AGENTS.md` in chat to explicitly reference files.

## License

Internal use — Kmart Cart squad knowledge base.
