# Public design foundations

This package combines public documentation with original implementation
choices. It does not claim that any cited organization endorses this skill.

## Perplexity documentation

Perplexity describes its Search API as returning ranked results and extracted
snippets, not full-page reading:
https://docs.perplexity.ai/docs/search/overview

Perplexity documents citation identifiers and source URLs for Agent API
citations:
https://docs.perplexity.ai/docs/agent-api/tools/web-search.md#response-shape

Perplexity's citation guide explains that multi-step responses may contain
multiple source-result batches that must be accumulated:
https://docs.perplexity.ai/docs/cookbook/articles/streaming-citations/README.md

Perplexity documents custom skills as ZIP bundles with one shared top-level
folder and exactly one `SKILL.md`:
https://docs.perplexity.ai/docs/agent-api/skills.md

## Verification standards

- IFCN application guidelines:
  https://www.ifcncodeofprinciples.poynter.org/application-guidelines.pdf
- SPJ Code of Ethics (Oct 2026):
  https://www.spj.org/wp-content/uploads/2026/10/2026-10-04-Approved-SPJ-Code-of-Ethics.pdf
- ICMJE recommendations:
  https://www.icmje.org/news-and-editorials/icmje-recommendations_annotated_jan26.pdf
- Crossref Crossmark:
  https://www.crossref.org/documentation/crossmark/

## Security and skill packaging

- OWASP Prompt Injection (LLM01):
  https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- OWASP Sensitive Information Disclosure (LLM02):
  https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/
- Agent Skills specification:
  https://agentskills.io/specification
