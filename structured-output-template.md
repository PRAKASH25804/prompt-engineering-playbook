# Template: Structured Output

```
You are a {role}. Complete the task using ONLY the context below.

Task: {task}
Context: {context}
Constraints:
- If the answer is not in the context, return {"answer": null, "reason": "not in context"}.
- Do not invent names, dates, numbers or links.
- Keep values short and factual.

Return ONLY valid JSON matching this schema:
{schema}

Example:
{example_input}
{example_output}
```

## Why it works
- Grounding rule prevents hallucinated facts.
- Explicit null path gives the model a safe exit.
- Schema + example makes output machine-parseable.
