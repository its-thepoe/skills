---
name: ai-seo
description: >-
  Use when improving a product, SaaS site, or public documentation for answer-engine visibility
  (AEO, GEO, AI search, or LLM SEO): audit whether ChatGPT, Perplexity, Google AI features,
  Claude, Gemini, or Copilot can find, understand, cite, and accurately describe it. Prefer
  seo-audit for a conventional SEO audit; verify current platform and crawler guidance before
  making technical or policy changes.
---

# AI Search Optimization

Improve the chance that answer engines can discover a product, describe it accurately, cite useful pages, and send qualified buyers. Treat AEO as an evidence-led extension of SEO, not a ranking guarantee or a bag of hacks.

## Workflow

1. **Define the target.** Identify the product, audience, category, market, primary buyer jobs, priority engines, conversion goal, and requested scope. Use supplied analytics, sales/support questions, search queries, and product facts when available. State assumptions instead of inventing missing facts.
2. **Build a reproducible baseline.** Create 20–30 canonical buyer prompts across unbranded category, use case, comparisons, alternatives, pricing, integrations, objections, and branded/entity questions. Map each prompt to the one URL that should answer it. Run each prompt at least three times on the engines buyers use, recording date, model or mode, market/language, exact prompt, answer, citations, mention, accuracy, and competitors. Do not treat one answer as a rank or nudge an answer to mention the product.
3. **Diagnose the evidence.** Check search/index eligibility and readable page content; consistency of product facts; whether the right page exists for each prompt; citation gaps; and visibility in third-party sources that already appear in real answers. Separate a missing page from a page that exists but is not discovered or trusted.
4. **Prioritize work.** Fix blockers and factual contradictions first. Then improve high-intent pages and public documentation, followed by ethical third-party visibility. Tie each recommendation to observed evidence, impact, effort, an owner if known, and a metric. Do not recommend paid tracking until a manual baseline establishes what needs to be measured.
5. **Implement only within scope.** When asked to make changes in a website repository, inspect its framework and existing conventions, then make focused, testable edits to the relevant pages, metadata, structured data, or rendering. Do not fabricate claims, prices, customer proof, or competitor comparisons. Do not publish content or contact third parties without authorization. Before changing crawler access, WAF rules, Search Console settings, or training-data preferences, explain the distinct effects and get approval.
6. **Re-measure.** Keep canonical prompts and run conditions stable. Compare mention, accuracy, citation, and competitor rates by prompt type and engine; also track qualified referrals and conversions where attribution is available. Use weekly spot checks, a monthly review, and a quarterly full baseline as a starting cadence, adjusting to the team's capacity.

## Guardrails

- Verify current crawler names, behavior, IP ranges, platform controls, and product capabilities from the platform's official documentation before recommending or changing them.
- Distinguish search/retrieval crawlers, user-triggered fetchers, and model-training controls. A training opt-out is not automatically a search-visibility opt-out, and vice versa.
- Keep important product facts in accessible text. Structured data must match visible content; schema is not an AI-citation switch. Treat `llms.txt` as optional documentation convenience, not a prerequisite.
- Make comparisons fair, dated, and specific, including where the product is not a fit. Prefer useful original evidence over keyword stuffing or generic AI-generated pages.
- Do not astroturf communities, manufacture reviews, or create promotional Wikipedia content. Pursue earned mentions only where the product is genuinely relevant.
- Label vendor case studies and vendor research as such. Treat visibility as probabilistic; never promise inclusion, ranking, citations, or a traffic lift.

## Deliverable

For an audit, return a short summary and a prioritized table with finding, evidence, impact, recommended fix, effort, and verification metric. Include the prompt set and baseline status. For implementation, report the changed pages/files, tests or checks run, and any decisions that still need the user's approval. Load [the operating playbook](references/operating-playbook.md) for prompt templates, measurement definitions, technical checks, and rollout planning.
