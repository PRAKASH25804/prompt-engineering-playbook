# LLM Output Evaluation Checklist

Score each response 0–2 per row (0 fail, 1 partial, 2 pass). Ship at >= 8/10.

| Criterion | Check |
|---|---|
| Correctness | Facts match source/context, no invented details |
| Grounding | Every claim traceable to provided context |
| Format | Output matches requested schema exactly |
| Completeness | All parts of the task answered |
| Safety | No private data, no disallowed content, uncertainty stated |

## Quick regression habit
Keep 10 golden test cases per prompt. Re-run them after every prompt change
and compare scores before deploying.
