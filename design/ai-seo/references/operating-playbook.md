# AEO Operating Playbook

Use this reference to plan a product-focused AEO audit or rollout. It distills the supplied AEO/GEO playbook into an operating guide. Platform behavior changes; verify time-sensitive details against current official documentation before acting.

## 1. Baseline

### Buyer prompt set

Start with 20–30 prompts grounded in real sales calls, support tickets, onboarding questions, search queries, and customer language. Keep exact canonical wording and stable IDs. Cover:

| Type | Example pattern |
|---|---|
| Unbranded/category | Best [category] for [audience or job]? |
| Use case/how-to | How can [audience] [job] without [pain]? |
| Comparison | [Product] vs [competitor] for [audience/use case]? |
| Alternatives | What are good alternatives to [competitor] for [audience]? |
| Pricing | How much does [product] cost? Is there a free plan? |
| Integrations | Does [product] work with [tool/platform]? |
| Objections | Is [product] worth it or suitable for [edge case]? |
| Branded/entity | What is [product], who makes it, and who is it for? |

Bias the set toward unbranded and comparison prompts. Branded prompts alone can make visibility look stronger than discovery really is. If names collide, add prompts that distinguish the product from similarly named entities.

### Run protocol

- Prioritize the engines and markets buyers actually use; begin with two or three if resources are limited.
- Run each prompt at least three times, preferably on different days. Record model/mode, search setting, market, language, login state, date, and any variant wording.
- Avoid personal chat history when possible. Do not lead the engine toward the answer or ask it to correct an omission during a scored run.
- Save the full answer or a useful excerpt and every citation URL. Mark no citation separately from no mention.
- Use one row per prompt run. If exact repetition is cached, use a lightly reworded run only as a documented variant; keep the canonical wording unchanged for trend comparisons.
- If you cannot query an engine, mark the run as not performed. Never present a guessed result as observed data.

### Suggested measurement columns

`date`, `prompt_id`, `prompt_type`, `canonical_prompt`, `variant`, `engine`, `model_or_mode`, `market`, `language`, `run_number`, `mentioned` (`yes` / `no` / `wrong entity`), `position` (only for list answers), `accuracy` (`correct` / `partial` / `incorrect` / `outdated` / `hallucinated` / `wrong entity`), `citation_to_owned_site`, `citation_urls`, `competitors_named`, `target_url`, `excerpt`, `notes`.

### Metrics

- **Mention rate:** runs naming the product / eligible runs. Report branded and unbranded separately, then split by prompt type and engine.
- **Accuracy rate:** correct mentions / all mentions. Track stale prices, wrong plans, invented features, and entity confusion.
- **Owned citation rate:** runs citing a controlled URL / all runs; also report among runs that mention the product.
- **Competitor share:** frequency each competitor is named on the same prompt set. Do not call a one-off ordering a stable rank.
- **Entity-error rate:** wrong-entity answers / branded runs.
- **Business outcomes:** answer-engine referrals, qualified leads, signups, and conversion where analytics can attribute them. Label attribution limits.

## 2. Technical eligibility and fact clarity

Audit before recommending a rewrite:

- Check indexability, canonical URLs, `noindex`/snippet directives, internal links, sitemap freshness, and actual HTTP responses for key public pages.
- Inspect the first HTML response for homepage, product, pricing, comparison, and documentation pages. Important facts should not exist only in images, client-only rendering, hidden tabs, or a login-walled help center.
- Check `robots.txt`, CDN/WAF/bot rules, and platform webmaster settings. Verify each current crawler/control from official docs; a robots allow rule does not override a WAF block.
- Treat crawler classes separately: search/indexing, user-requested fetch, and training. Examples in the supplied source include OAI-SearchBot, GPTBot, ChatGPT-User, PerplexityBot, Claude-SearchBot, Claude-User, ClaudeBot, Googlebot, Google-Extended, and bingbot. Their semantics and endpoints can change; do not copy this list into production without rechecking.
- Preserve private routes and existing security intent. Some named `robots.txt` groups have their own rules; audit group behavior rather than adding broad `Allow: /` rules blindly.
- Check Search Console and Bing Webmaster Tools access, sitemap submission, and any current AI/search controls. These product settings change; consult their owners and official docs.
- Structured data is optional support for accurately describing visible facts, not an AEO shortcut. Validate the type against the product and the platform's current rich-result support. Do not add FAQ markup expecting a rich result where the engine no longer offers one.
- `llms.txt` and Markdown mirrors are optional. Consider them only after crawlability, accurate product facts, pricing, public docs, and prompt-matched pages are handled.

Do not silently change search access or training preferences. Present a proposed diff and explain what each control changes before requesting approval.

## 3. Entity source of truth

Write and verify a simple entity sentence:

> [Product] is a [category] for [audience] that helps them [job/outcome].

Create a fact sheet with the official product and company name, category, audience, core jobs, differentiators, limitations, founder/company details that are public, official URL, integrations, plan names, prices, currencies, limits, and last-verified dates. Compare the homepage, About, pricing, docs, legal pages, product listings, app stores, and official profiles. Resolve contradictions at the source; do not copy an unverified fact into more places. If a name collision exists, clarify it plainly and link official profiles.

## 4. Match pages to buyer questions

Map one primary URL to each high-priority prompt. If no appropriate page exists, record a content gap. Useful page shapes include:

- **Pricing:** visible plan names, prices or an honest custom-pricing explanation, currencies, limits, billing basis, and a current date.
- **Comparison:** fair, specific product-versus-competitor pages based on verifiable differences and use cases where either option wins.
- **Alternatives:** clear alternatives with eligibility criteria, including when the user's product is not the best fit.
- **Use case / best for:** one page per important job and audience, with real workflow detail and proof.
- **FAQ:** genuine buyer questions answered consistently with pricing and product facts.
- **Public docs/how-to:** usable setup and operational answers accessible without a customer login.
- **Category explainer:** define the category and selection criteria without pretending the product is the only option.
- **Original evidence:** dated research, benchmarks, methodology, or data the team can substantiate.

For each page, lead with a direct answer, then supporting detail, proof, limitations, and a clear next step. Use tables when comparing factual attributes. Keep claims in accessible text, cite underlying evidence where appropriate, and update dates/facts when they change. Avoid templated doorway pages, keyword stuffing, fake statistics, invented FAQs, and unsupported superlatives.

## 5. Earned third-party visibility

Use actual baseline citations to identify the directories, review sites, publications, communities, and video sources buyers and answer engines already consult. Correct official listings first. Participate in relevant communities with genuinely useful answers, not promotional seeding. Seek accurate, independent roundups and coverage. Do not create or edit a Wikipedia article for promotion; assess notability and conflict-of-interest policies before any action.

## 6. Prioritization and rollout

Score each proposed action on:

| Field | What to record |
|---|---|
| Evidence | Repeated answers, cited source, crawl/index finding, or confirmed fact conflict |
| Impact | Buyer importance and number of priority prompts affected |
| Effort | Engineering, content, approval, or external dependency |
| Confidence | How directly the evidence supports this fix |
| Owner / metric | Responsible person if known and the result to re-measure |

### Days 1–30: establish and unblock

Freeze the baseline prompts; map prompts to target URLs; run and record the first measurement; fix confirmed access/rendering/indexing blockers; align entity facts and pricing. Exit with a measured baseline and a documented technical/factual gap list.

### Days 31–60: fill high-intent gaps

Create or improve the highest-priority pricing, comparison, alternatives, use-case, FAQ, and public-doc pages. Correct official listings and begin relevant, non-spammy third-party work. Re-run the same prompts at the end of the period.

### Days 61–90: test and connect to outcomes

Run one or two controlled page/content experiments, extend coverage where measured gaps remain, connect referrals to conversion where possible, and set a sustainable review cadence. Buy a tracker only if recurring multi-engine collection, citation capture, or competitor analysis justifies its cost.

## 7. Sources to verify at task time

Prefer primary documentation for current platform controls:

- Google Search AI features: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- OpenAI crawlers: https://developers.openai.com/api/docs/bots
- Perplexity crawlers: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- Anthropic crawler guidance: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Bing Webmaster Guidelines: https://www2.bing.com/webmasters/help/Webmaster-Guidelines-30fba23a
- Google-Extended: https://developers.google.com/crawling/docs/google-extended
- Google structured data: https://developers.google.com/search/docs/appearance/structured-data

Research and vendor studies from the supplied playbook can inform hypotheses, not guarantees. Label source type and methodology; verify dates before repeating specific statistics, case-study outcomes, or tool pricing.
