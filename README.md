# Prompt Engineering Playbook

Practical, reusable prompt patterns I use when building LLM applications — from my work on CampusAI, SuccessAI, and verified prompt-engineering practice (insiderOne Expert level, 93/100).

## What's inside
- `structured-output-template.md` — schema-first prompts for parseable JSON output
- `few-shot-classification-template.md` — closed-label classification with anchored examples and a fallback rule
- `evaluation-checklist.md` — simple checklist for scoring LLM outputs: correctness, grounding, format, safety
- `rag-grounded-qa-template.md` — answer-only-from-sources Q&A with per-claim citations and an exact fallback when retrieval misses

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
