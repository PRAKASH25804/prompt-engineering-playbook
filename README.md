# Prompt Engineering Playbook

Practical, reusable prompt patterns I use when building LLM applications — from my work on CampusAI, SuccessAI, and verified prompt-engineering practice (insiderOne Expert level, 93/100).

## What's inside
- `templates/` — copy-paste prompt templates (task, context, constraints, audience, output format)
- `evaluation/` — simple checklists for scoring LLM outputs: correctness, grounding, format, safety
- `examples/` — before/after prompt repairs

## Core pattern
Every production prompt I write answers five questions:
1. **Task** — what exactly should the model do?
2. **Context** — what facts may it use (and only those)?
3. **Constraints** — length, tone, what to avoid, what to do when unsure
4. **Audience** — who reads the output?
5. **Output format** — schema/example so results are parseable

## Rules that save debugging time
- Few-shot examples beat long instructions.
- Ask for structured output (JSON) whenever code consumes the result.
- Tell the model what to do when information is missing — never let it invent facts.
- Decompose big tasks; evaluate each step separately.
- Version prompts like code. A prompt change is a behaviour change.

## Author
Prakash S — Full-Stack AI Developer, final-year CSE (AI) @ SRMIST '27
Portfolio: https://prakash-portfolio-xi.vercel.app
