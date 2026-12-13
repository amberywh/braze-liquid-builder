# Braze Liquid Builder (AI Agent Skill)

A reusable, production-tested **AI Agent Skill** (`SKILL.md`) that converts raw lifecycle marketing copy into QA-checked, deployment-ready **Braze Liquid templates** across **Email, Push, and In-App (Pop-up & Slide-up)** channels.

Built from real-world global B2C subscription CRM workflows (11 international markets, 270+ custom attributes), this skill encodes the schema guardrails, localization branching, character-limit checks, and edge-case QA rules that typically require repetitive manual coding and debugging, **cutting Liquid drafting and QA down to ~5 minutes**.

---

## Why This Exists

Generic LLM prompts frequently break in production Braze campaigns because they:
- Hallucinate undocumented `custom_attribute` or `event_properties` names
- Forget `| default:` fallbacks, causing blank or broken sentences for sparse user profiles
- Nest `{{ }}` inside `{% %}` Liquid logic blocks (syntax errors)
- Ignore worst-case rendered character lengths (e.g., long user/item names truncating Push notifications)
- Skip edge-case QA profiles (empty arrays, missing regions, multi-currency mismatches)

**Braze Liquid Builder** solves these failure modes by embedding deterministic CRM engineering guardrails directly into an agent skill.

---

## Key Capabilities

- **Channel-Aware Output Structure:** Automatically formats blocks for Email (`Subject`, `Preheader`, `Title`, `Paragraph`, `Image`, `Button`), Push (`Title`, `Body`), In-App Pop-up, and In-App Slide-up.
- **Schema & Fallback Guardrails:** Enforces `{{custom_attribute.${key} | default: '...'}}`, prevents invalid Liquid syntax, and flags undocumented fields instead of guessing.
- **Length-Safe Nested Array Logic:** Includes a reusable multi-item loop pattern with automatic character-length fallback when concatenated names exceed mobile display limits.
- **Multi-Region Localization:** Groups markets sharing copy/currency (`$`, `£`, `€`), enforces an `{% else %}` default branch, and adapts tone by locale.
- **Built-In Copy QA & Worst-Case Limit Check:** Runs a 4-point copy QA pass, calculates worst-case rendered character/word counts, suggests 3–5 data-backed personalization ideas, and outputs a **Braze Preview & Test Checklist**.

---

## Repository Structure (Bring Your Own Schema)

```text
braze-liquid-builder/
├── SKILL.md            # Core agent instructions, Liquid guardrails, QA rules & output template
├── schema.example.md   # Configurable Braze attributes, events, banned fields & currency rules
├── example-output.md   # End-to-end sample: raw copy input -> multi-region Liquid & QA checklist
├── README.md           # Overview and quick-start guide
└── LICENSE             # MIT License
```

Because every company names its Braze custom attributes differently, the workspace schema is cleanly separated from the core Liquid engineering logic.

## Quick Start

### 1. Plug In Your Own Braze Schema
Copy [`schema.example.md`](./schema.example.md) to `schema.md` and replace the example tables with your team's real Braze custom attributes, custom events, deprecated fields, and regional currency mapping. (Keep `schema.md` private/gitignored if your schema is internal.)

### 2. Optional: Adjust Brand Voice
Update **Section 7** of [`SKILL.md`](./SKILL.md) with your brand's tone, capitalization, and CTA rules.

### 3. Use With Your AI Agent
- **Antigravity / Gemini / Claude Code / Agent Skills:** Drop the `braze-liquid-builder/` folder (with your `schema.md`) into your skills directory and invoke it whenever you paste campaign copy.
- **Claude Projects / Custom GPTs:** Upload `SKILL.md` as project instructions and attach your `schema.md` as a reference doc.

### 3. Example Prompt
> *"Channel: Push. Audience: Trial users expiring in 2 days. Goal: Revenue (convert to paid). Attributes: `user_items`, `service_region`, `expiration_date`. Localization: Yes (US, UK, EU). Copy: Your trial ends in 2 days! Keep protecting [item] with 20% off your yearly plan."*

### 4. What You Get Back (in ~5 minutes)
See a full end-to-end sample in [`example-output.md`](./example-output.md). Each run outputs:
1. Confirmed assumptions (channel, audience, AARRR goal)
2. Top-level shared Liquid block (`assign` statements, length-safe array loop, currency/region logic)
3. Annotated `[Title]` and `[Body]` Liquid blocks ready to paste into Braze
4. Copy QA notes + worst-case rendered character count check
5. 3–5 follow-up personalization ideas tied to real attributes
6. Braze Preview test checklist (0 items, 1 item, 3 long-named items, missing region, UK/EU/US branches)

---

## Author

**Amber (Yi-Wen) Ho** — Lifecycle & Growth Marketing Manager | Braze Certified Practitioner (2025–2028)
- LinkedIn: [linkedin.com/in/amber-ho](https://www.linkedin.com/in/amber-ho/)
- AI Workflow Portfolio: [AI Comms Hub](https://tomofun-ai-comms-hub.lovable.app/)

## License

MIT License — feel free to fork, customize for your own Braze schema, and share with your CRM team.
