# Grounded Q&A (RAG) Template

Use this when an LLM must answer **only** from retrieved documents — for
example, answering student questions from course material in CampusAI —
and must say so when the documents do not contain the answer.

## Template

```text
You answer questions using ONLY the sources below. Do not use outside
knowledge, even if you are confident it is correct.

Sources:
{{#each chunks}}
[{{id}}] {{text}}
{{/each}}

Question: {{question}}

Rules:
1. Every factual claim must end with the source id it came from,
   e.g. "The exam is on 12 May [doc-3]."
2. If the sources do not answer the question, reply exactly:
   "I don't have that in the provided sources." — and nothing else.
3. If sources disagree, state both versions with their ids; do not
   pick one silently.
4. Quote numbers, dates, and names exactly as written in the source.
5. Keep the answer under {{max_words}} words.
```

## Why each rule exists

| Rule | Failure it prevents |
| --- | --- |
| Source id per claim | Fluent answers that cannot be checked |
| Exact fallback sentence | Hallucinated answers when retrieval missed; also easy to detect in code/logs |
| Surface disagreements | Stale document silently overriding a newer one |
| Exact quotes for figures | Rounded or transposed dates/numbers |
| Word cap | Padding that drifts beyond the sources |

## Before shipping

- [ ] Test with a question the sources cannot answer — expect the exact fallback.
- [ ] Test with two conflicting sources — expect both, with ids.
- [ ] Test with an empty retrieval result — the prompt must still produce the fallback, not an error or an invented answer.
- [ ] Log the fallback rate; a rising rate usually means retrieval, not the prompt, needs fixing.
