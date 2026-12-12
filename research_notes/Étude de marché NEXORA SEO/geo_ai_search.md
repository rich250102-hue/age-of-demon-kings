# GEO / AI Search Visibility Market and the Shift of Search to AI Answers (state as of Dec 2026)

> Method note (researcher): Research done 12 Dec 2026 using web search. Direct page fetches were blocked in this session (searchengineland.com, dealroom.co, arxiv.org, valueaddvc.com failed DNS resolution in the sandbox), so most findings come from **search-result snippets of the cited pages**, not full-page reads. Many sources are SEO/GEO vendor blogs that re-quote primary studies. Treat every figure as "as reported by the linked page" and verify against the primary source before publishing. Where sources conflict, both are given.

## 1. AI Overviews / AI Mode prevalence, CTR impact, zero-click, LLM referral traffic, publisher lawsuits

### Takeaway
On queries that show an AI Overview, organic CTR falls by roughly 35-60% (most rigorous estimate ~38%; meta-median ~43%), while being cited inside the Overview partially offsets the loss. LLM referral traffic is growing fast but is still tiny (~1% of site traffic vs ~25% from organic search, mid-2026). Publisher antitrust suits against AI Overviews (Penske, Chegg) were dismissed in Sept 2026; Penske has appealed.

### Cited Findings
**CTR impact**
- Pew Research (published 22 Jul 2025; 900 US adults, browsing tracked via KnowledgePanel Digital, March 2025 data): users clicked a traditional result in 8% of visits when an AI summary appeared vs 15% without; only 1% of visits clicked a link inside the summary; 60% of queries starting with question words (who/what/when/why) triggered an AI summary; Wikipedia, YouTube and Reddit were the most cited sources — [Pew Research](https://www.pewresearch.org/internet/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)
- Seer Interactive panel (5.47M queries, 53 brands): organic CTR on AI Overview queries fell ~61% (1.76% -> 0.61%); but CTR on non-AIO queries also fell 41% over the same period, so not all decline is attributable to AIO. Seer's 2026 update reported partial recovery: 1.31% in Dec 2025, 2.36% by Feb 2026; being cited in an AIO yields ~120% more organic clicks per impression than not being cited — as reported by [Driven Metrics, "8 Studies Compared"](https://driven-metrics.com/blog/ai-overview-click-through-rate/) and [WordsAtScale](https://wordsatscale.com/ai-overviews-ctr-statistics-2026/)
- Ahrefs (Feb 2026 update): position-1 CTR ~58% lower than expected when an AIO is present — [Driven Metrics](https://driven-metrics.com/blog/ai-overview-click-through-rate/); [SlateHQ](https://slatehq.com/blog/google-ai-overviews-statistics)
- Randomized experiment (2026, 1,065 desktop Chrome users, AIOs hidden for treatment group): outbound organic clicks fell ~38% on AIO-triggering queries; no effect on ad clicks — reported by [Driven Metrics](https://driven-metrics.com/blog/ai-overview-click-through-rate/) (primary paper not located; verify)
- Meta-review of 8 studies: estimates range 15.5%-61.0% CTR reduction, median 43.3%, "typical" ~40% — [Driven Metrics](https://driven-metrics.com/blog/ai-overview-click-through-rate/)
- Google's position: total click volume to the web is "relatively stable"/no significant aggregate drop — reported in context of the Pew study ([Pew](https://www.pewresearch.org/internet/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/); CNET via [Yahoo Tech](https://tech.yahoo.com/ai/articles/people-click-links-less-frequently-224600776.html))

**Prevalence of AI Overviews / AI Mode (trackers disagree sharply)**
- BrightEdge: AIOs on ~48% of tracked queries (Feb 2025-Feb 2026, 9 industries), +58% YoY; healthcare 88%, education 83%, B2B tech 82%, restaurants 78%, e-commerce ~4% — reported by [GEOToolbox](https://geotoolbox.ai/blog/state-of-ai-search-2026) / [Omnibound](https://www.omnibound.ai/blog/google-ai-overviews-statistics). BrightEdge's keyword set skews commercial/informational.
- Other trackers: Semrush peaked ~24.61% (Jul 2025), ~15.69% (Nov 2025, after recalibration); Conductor 25.11% (Q1 2026); Pew ~18% of real user searches; Similarweb panel 43% (method unpublished) — [Keywords Everywhere AIO tracker](https://keywordseverywhere.com/news/ai-overviews/); [Arvow](https://arvow.com/blog/ai-overviews-ai-mode-statistics-2026)
- AI Mode users: ~75M DAU / 100M+ MAU (Digital Applied, March 2026), ads in ~25% of AI results — [Digital Applied](https://www.digitalapplied.com/blog/google-ai-mode-75m-users-ads-in-ai-results-2026); a claim that Google said at I/O 2026 AI Mode passed 1B monthly users appears in [GEOToolbox](https://geotoolbox.ai/blog/state-of-ai-search-2026) but was NOT confirmed against a Google primary source.

**Zero-click**
- SparkToro (using Similarweb clickstream): 68.01% of US Google searches ended without a click, Jan-Apr 2026 — as cited by [dbotmaker](https://dbotmaker.io/ai-search-statistics) / [Fondure](https://fondure.com/2026/08/29/ai-search-publisher-traffic-2026/) (secondary)

**LLM referral traffic**
- Similarweb benchmark (summary dated June 2026): AI referrals ~1.08% of average website traffic vs ~25% from organic search — via [Salience](https://salience.co.uk/insight/similarweb-2026-generative-ai-landscape) / [ritiknamdev](https://ritiknamdev.com/blog/ai-referral-traffic-statistics/)
- Similarweb: ChatGPT share of worldwide gen-AI web traffic fell from ~76% (Jun 2025) to ~53% (May 2026); Gemini rose to ~27-28% — [Salience](https://salience.co.uk/insight/similarweb-2026-generative-ai-landscape)
- ChatGPT interface change on 7 May 2026 made brand links more prominent: Similarweb estimated total ChatGPT referrals +157.7% WoW and homepage referrals +354.7%; homepage share of ChatGPT referrals went from ~25-29% to ~60-63% — [Sigzen](https://sigzenai.com/insights/ai-engines-send-traffic-chatgpt-share); [SEO Francisco](https://seofrancisco.com/insights/chatgpt-referral-traffic-clicky-future/)
- Goodie B2B panel (2026): ChatGPT fell from 89% to 63% of AI referral traffic; Claude rose to #2 at 18.5% — [Goodie 2026 AI Referral Traffic Report](https://higoodie.com/blog/ai-search-traffic-report-2026/) (vendor panel, B2B skew)
- Crawl-to-referral (Cloudflare Radar, as compiled by third parties): Google ~4.8:1 (late Oct 2026); OpenAI 251:1 and Anthropic 1,917:1 (July 2026); Anthropic reported falling from 11,197:1 (Apr 2026) to 490:1 (Oct 2026); 51.8% of AI crawler requests are for training vs 9.3% for search — [SEOmator Oct 2026](https://seomator.com/blog/crawl-to-refer-ratio-ai-crawlers-llm-bots); [ecorpit](https://ecorpit.com/ai-crawler-crawl-to-referral-ratio-2026-geo-decision/); [Ai DigiSphere](https://www.aidigisphere.com/blog/ai-crawl-to-refer-ratio-explained/). Ratios are window-dependent; do not average.
- Publishers increasingly block training bots while allowing answer/search bots (Q3 2026 robots.txt analysis across Cloudflare's network) — [TechnologyChecker](https://technologychecker.io/blog/robots-txt-ai-crawlers-blocking-report)

**Lawsuits**
- Penske Media v. Google (No. 1:25-cv-03192, D.D.C., filed Sept 2025) and a parallel Chegg suit were dismissed by Judge Amit Mehta on 30 Sept 2026: no plausible separate-product tying (AIO vs general search), no implied "content for traffic" bargain; reciprocal-dealing/monopolization claims not adequately pleaded; reportedly without prejudice — [Search Engine Land](https://searchengineland.com/penske-media-lawsuit-over-google-ai-overviews-dismissed-493022); [AI Lawsuit Tracker](https://ailawsuittracker.com/cases/penske-media-corporation-v-google-llc-1-25-cv-03192/); [Technology.org, 2 Oct 2026](https://www.technology.org/2026/10/02/judge-dismisses-penske-chegg-google-ai-overviews-lawsuits/)
- Penske filed an appeal (report dated 5 Nov 2026, updated 7 Dec 2026) — [Teck Hustlers](https://teckhustlers.com/penske-media-appeals-google-ai-overviews-antitrust-dismissal/)

### Inferences
- The CTR loss is real but heterogeneous by vertical and by query type; a platform that measures *per-query AIO presence x citation status x click outcome* for the client's own keywords (joined with GSC data) would answer the question every client asks ("how much did AIO cost me?") better than industry averages.
- Citation inside AIO materially recovers clicks, so "AIO citation share" is a monetizable KPI distinct from rank.
- Legal route for publishers is weak in the US after Sept 2026 dismissal; publishers' leverage shifts to bot blocking / pay-per-crawl and licensing — a tooling need (crawl economics dashboards per bot).
- LLM referral traffic is small but high-intent and increasingly homepage-directed (post May 2026), which breaks page-level attribution; brand-level measurement matters more.

### Gaps
- Primary Seer, Ahrefs, BrightEdge and Similarweb 2026 reports could not be fetched; figures are secondhand.
- The randomized 1,065-user experiment's authors/publication not identified.
- No reliable primary data on AI Mode CTR specifically (vs AI Overviews); no confirmed Google figure for AI Mode MAU.
- EU/UK publisher complaints (e.g. EU Commission complaint, CMA strategic market status conduct requirements) not researched in this pass.

## 2. GEO tool vendors: features, pricing, funding, valuations, M&A

### Takeaway
The category has consolidated fast: one unicorn pure-play (Profound, $1.8B valuation Sept 2026), a wave of well-funded enterprise players (Bluefish, Evertune, Peec), SMB-priced trackers ($29-$500/mo), and incumbents buying in (Adobe closed Semrush for $1.9B in Apr 2026; Sitecore bought Scrunch). Prompt-tracking itself is commoditizing; pricing is mostly "per tracked prompt x engine".

### Cited Findings
**Funding / valuation / M&A**
- Profound: $96M Series C led by Lightspeed at $1B valuation (Feb 2026); $180M Series D at $1.8B co-led by Sequoia and Kleiner Perkins (Sept 2026); total raised reported as >$335M across 5 rounds — [Dealroom GEO startups chart](https://dealroom.co/charts/generative-engine-optimization-startups); [TurboAudit](https://turboaudit.ai/profound-ai); [Value Add VC (Oct 2026): "$604M raised, Profound holds $335M"](https://valueaddvc.com/blog/ai-search-optimization-startups-2026-geo-aeo-funding-investors). Conflict: a June 2026 review gives ~$155M total (pre-Series D).
- Category total: ~$604M raised by AI-search-optimization startups as of Oct 2026, Profound = $335M of it — [Value Add VC](https://valueaddvc.com/blog/ai-search-optimization-startups-2026-geo-aeo-funding-investors) (title-level claim)
- Peec AI (Berlin): $21M Series A led by Singular (Nov 2025); Sifted reported talks at ~$200M pre-money (June 2026), closing not confirmed — [Everything-PR](https://everything-pr.com/profound-vs-peec-ai); [Dealroom](https://dealroom.co/charts/generative-engine-optimization-startups)
- Scrunch: acquired by Sitecore, reported ~$225M (Bloomberg; price undisclosed by Sitecore) — [Dealroom](https://dealroom.co/charts/generative-engine-optimization-startups) (date not confirmed in snippets)
- AthenaHQ: $2.2M seed (June 2025), valuation undisclosed — [Deepsmith](https://deepsmith.ai/blog/profound-vs-athenahq-vs-scrunch)
- Bluefish: ~$4-5M seed (2024); $20M Series A led by NEA and Salesforce Ventures (Aug 2025); $43M Series B co-led by Threshold Ventures and NEA (Apr 2026); ~$63-68M total; other investors include Amex Ventures, TIAA Ventures, Bloomberg Beta — [Softcircles](https://softcircles.com/blog/best-funded-ai-visibility-startups); [Dealroom](https://dealroom.co/charts/generative-engine-optimization-startups)
- Evertune: $15M Series A led by Felicis (Aug 2025), ~$19-20M total; a $103M Series B claim on LinkedIn is unverified — [Menra](https://www.menra.ai/vs/evertune-vs-bluefish-ai); [ai-search-tools.com](https://ai-search-tools.com/guides/bluefish-ai-vs-evertune-vs-profound-which-enterprise-geo-platform-actually-fits-fortune-500-brands-in-2026)
- Evertune differentiator: "EverPanel", ~150M-person consumer panel grounding visibility metrics; Bluefish sells five integrated modules (platform play) — [Deepsmith](https://deepsmith.ai/blog/bluefish-vs-evertune)
- Goodie AI: no funding news found; entry plan "Goodie Core" $295/mo — [Goodie](https://higoodie.com/blog/best-aeo-software-tools/)
- Adobe-Semrush: announced 19 Nov 2025, all-cash $12/share, ~$1.9B equity value (~77% premium); stockholders approved 3 Feb 2026; Bundeskartellamt cleared 20 Mar 2026; closed 28 Apr 2026. Rationale: brand visibility across LLMs, search and web for Adobe's CX stack — [Adobe press release PDF](https://news.adobe.com/news/downloads/pdfs/2025/11/adobe-to-acquire-semrush.pdf); [StockTitan 8-K](https://www.stocktitan.net/sec-filings/SEMR/8-k-se-mrush-holdings-inc-reports-material-event-ffb33e197e44.html)
- Incumbents (Ahrefs, Semrush, Conductor) pushing back with bundled AI-visibility features as pure plays raise $300M+ — [Everything-PR](https://everything-pr.com/ahrefs-semrush-and-conductor-push-back-as-geo-pure-plays-raise-hundreds-of-millions)

**Pricing (secondary comparison sites, mid/late 2026)**
- Otterly.AI: Lite $29/mo (15 prompts, 4 engines); Standard $189; Premium $489 — [get-ryze](https://www.get-ryze.ai/blog/ai-visibility-tools-pricing-compared-2026); [entropyand](https://entropyand.co/blog/ai-visibility-tools-pricing-comparison)
- Peec AI: ~$95 (or EUR 85+)/mo for 50 prompts; Pro $245/150 prompts; Advanced $495/350 prompts; extra engines (Claude, DeepSeek, Grok) EUR 30-140/mo — [growably](https://www.growably.de/blog/ai-visibility-tools); [get-ryze](https://www.get-ryze.ai/blog/ai-visibility-tools-pricing-compared-2026)
- Profound: earlier $99/$399 self-serve; reportedly retired Starter/Growth plans in Sept 2026 to go enterprise-only (custom contracts); one source cites ~$499/mo Lite — [loudmink](https://loudmink.ai/blog/profound-vs-peec-vs-otterly); [Everything-PR](https://everything-pr.com/profound-vs-peec-ai) (conflicting)
- Semrush AI toolkit ~$99/domain/mo; Ahrefs Brand Radar $398 / $699 — single source, [ud.hk (3 Sept 2026)](https://www.ud.hk/en-US/blogs/insight/article/ai-visibility-tool-pricing-2026-09-03); unverified
- Price band across the category: US$29 to US$400+/mo for SMB/mid-market; enterprise custom — [ud.hk](https://www.ud.hk/en-US/blogs/insight/article/ai-visibility-tool-pricing-2026-09-03)

### Inferences
- Profound's move upmarket (if confirmed) plus Adobe/Sitecore acquisitions leave the SMB/agency mid-market served mainly by cheaper trackers (Otterly, Peec) and incumbents' add-ons; a gap exists for affordable tools that go beyond "share of voice" into diagnosis and action.
- Per-prompt pricing caps sample size, which directly worsens measurement validity (see section 3) — a structural tension a new entrant can exploit (e.g., statistically sized sampling, confidence intervals as a feature).

### Gaps
- No verified data on Similarweb's or Conductor's AI-visibility product pricing; Scrunch deal date; AthenaHQ/Goodie later rounds; Peec round closing.
- Vendor revenue/ARR figures not found.

## 3. How tools measure, and methodological weaknesses

### Takeaway
Tools sample a fixed list of prompts across engines either via model APIs or by scraping/driving the consumer UI; results differ materially between the two paths (one widely cited test: ~41% average visibility shift), answers are stochastic, personalized and location-dependent, and most vendors don't disclose run counts or variance. Academic surveys find no GEO technique with stable, longitudinal, cross-platform causal effect.

### Cited Findings
- API vs UI: test of 555 prompts run 47 times each through ChatGPT UI vs API (>52,000 chats; Aug 2026) found brand visibility shifted 41% on average — reported by [Rhinegold Compendium](https://insights.rhinegold.de/compendium/api-vs-ui-llm-visibility/) and [Xela](https://www.xela.au/saas/every-ai-visibility-tool-is-lying-to-you-3d19b9) (primary study not verified)
- Rhinegold's counterpoint: neither path observes "the" answer; absolute visibility values are not portable across access paths; no published study quantifies how UI answers vary across accounts (personalization/memory) — [Rhinegold](https://insights.rhinegold.de/compendium/api-vs-ui-llm-visibility/)
- Surfer claims up to 25% difference between interface and API results (methodology unpublished); Semrush states its prompt responses are captured from real requests, not LLM APIs — as reported by [Xela](https://www.xela.au/saas/every-ai-visibility-tool-is-lying-to-you-3d19b9) / [Amicited](https://www.amicited.com/blog/how-ai-search-visibility-tools-work/)
- Runs-per-prompt is the largest driver of divergence between two tools measuring the same brand; most vendors don't publish it; repeated runs reduce variance but not path bias; one vendor reports a brand appearing in 15-18% of chat trials and 0% of API trials — [Honeyb](https://www.honeyb.ai/blog/ai-visibility-data-accuracy); [Petra Labs](https://www.petralabs.com/intelligence/how-accurate-are-ai-visibility-tools)
- Critique that prompt trackers "sell certainty they cannot measure" (prompt lists are invented by the vendor/client, not real user query volume) — [SEO Francisco](https://seofrancisco.com/insights/ai-visibility-prompt-trackers/)
- Tracker prevalence estimates for AIOs differ 3x (15.7% to 48%) depending on keyword set — see section 1 ([Keywords Everywhere](https://keywordseverywhere.com/news/ai-overviews/))
- Agentic browsers (Comet; ChatGPT Atlas) present Chrome-identical user agents/Client Hints, so analytics can't separate agent visits from humans by UA; signed requests (e.g. ChatGPT cloud browser `Signature-Agent: https://chatgpt.com`) and IP ranges are more reliable — [Centinel Analytica](https://www.centinelanalytica.com/blog/ai-browser-agents); [Roe AI](https://www.roe-ai.com/guides/browser-agents); [Taggrs](https://taggrs.io/ai-browsers-tracking-attribution/)

### Inferences
- Unmet need: a transparent measurement layer (publish access path, N runs, confidence intervals, geo/persona controls) and calibration against real outcomes (referral sessions, branded search lift, conversions). "Prompt volume" (what users actually ask) remains largely unknown; panel-based approaches (Evertune EverPanel, Similarweb clickstream) are the main attempts.
- Attribution is broken at both ends: AI referrals land on homepages and agent visits look like Chrome users.

### Gaps
- No peer-reviewed study on cross-account personalization variance in consumer AI answers found.
- Primary source of the 41% API-vs-UI study not identified.

## 4. Academic research on GEO, LLM citation behavior, llms.txt, agentic browsing and commerce protocols

### Takeaway
GEO research has grown from Aggarwal et al. (2023, KDD 2024) to measurement frameworks and critical surveys; the 2026 consensus is that relevance and context position are the reproducible levers, generic "GEO tricks" transfer poorly, and adversarial/manipulative GEO is a recognized threat. llms.txt is widely adopted by some panels but almost never requested by AI crawlers. Agentic commerce consolidated around Google's UCP after OpenAI shut ChatGPT Instant Checkout (ACP) in March 2026.

### Cited Findings
**Academic**
- Aggarwal et al., "GEO: Generative Engine Optimization" (arXiv 2311.09735, Nov 2023; KDD 2024) introduced GEO-bench and reported content tactics (citations, quotations, statistics) boosting source visibility in generative answers by up to ~40% — [arXiv 2311.09735](https://arxiv.org/abs/2311.09735) (from prior knowledge of the paper; page not fetched this session)
- Critical survey of GEO 2023-2026 (arXiv 2607.14035, Jul 2026): already-retrieved content can causally alter its citation/use, but no reviewed technique shows a stable, longitudinal, cross-platform causal effect on organic discoverability or downstream behavior; topical relevance and context position are the most reproducible levers; generic heuristics transfer poorly; competition erodes individual gains — [arXiv 2607.14035](https://arxiv.org/html/2607.14035v1)
- Citation selection vs absorption framework (arXiv 2604.25707, Apr 2026): ChatGPT cites 3.4 sources per answer on average vs Perplexity 17.7; Google AIO/Gemini broader in selection but lower in absorption — [arXiv 2604.25707](https://arxiv.org/html/2604.25707v1)
- Structural feature engineering (GEO-SFE, arXiv 2603.29979, Mar 2026): macro/meso/micro content structure affects citation probability — [arXiv 2603.29979](https://arxiv.org/abs/2603.29979)
- Defending generative search against malicious GEO (arXiv 2609.02964, Sept 2026) — [arXiv](https://arxiv.org/pdf/2609.02964)
- CITECHOICE causal audit of how document presentation redistributes citation credit in agentic search (arXiv 2609.15164) — [arXiv](https://arxiv.org/pdf/2609.15164)
- Observational study of 2 million AI citations across 10,000 pages (arXiv 2609.35077); "Understanding ChatGPT Citations" across model generations (arXiv 2610.15382); proposed common GEO evaluation standard (arXiv 2610.23541) — titles only seen; findings not read — [2609.35077](https://arxiv.org/pdf/2609.35077); [2610.15382](https://arxiv.org/pdf/2610.15382); [2610.23541](https://arxiv.org/pdf/2610.23541)
- Startup robots.txt treatment of AI search vs training crawlers (arXiv 2611.36714) and platform-default consent signals (arXiv 2611.18213) — [2611.36714](https://arxiv.org/pdf/2611.36714); [2611.18213](https://arxiv.org/pdf/2611.18213)

**llms.txt**
- Ahrefs: 137,210 domains tracked; 97% of llms.txt files got zero requests in May 2026; AI retrieval bots ~1.1% of requests that did arrive — via [automationbyexperts](https://automationbyexperts.com/blog/does-llms-txt-work-ai-crawlers-ignore-it-2026); [agentexperience.tech (Sept 2026)](https://agentexperience.tech/insights/state-of-llms-txt/)
- Limy: 500M+ AI bot visits over 90 days, only 408 requests to llms.txt; Otterly: 84 requests out of 62,100+ AI bot visits — [Limy](https://limy.ai/blog/llms-txt-in-2026-the-full-guide); [1clickreport](https://www.1clickreport.com/blog/llms-txt-evidence-2026)
- Google: Search (incl. AIO and AI Mode) does not use llms.txt; SE Ranking found no link between llms.txt and AI citations; adoption 10.13% of ~300k domains (SE Ranking) vs 51.8% of a curated 219-host panel (3 Aug 2026) — [Optimizely](https://www.optimizely.com/field-notes/articles/does-llms-txt-work); [Project LLMs.txt](https://projectllmstxt.com/blog/llms-txt-adoption-2026)

**Agentic browsing / agents as visitors**
- ChatGPT Atlas reportedly shut down 9 Aug 2026, with browsing folded into the ChatGPT desktop app — [Wikipedia: ChatGPT Atlas](https://en.wikipedia.org/wiki/ChatGPT_Atlas) (surprising; verify)
- Ninth Circuit opinion in Amazon v. Perplexity (Comet) focused on Perplexity not using a user-agent string signalling an AI agent — as described by [Roe AI](https://www.roe-ai.com/guides/browser-agents) (verify)
- HUMAN Security found agentic browsers (Comet/Atlas) usable for form/carding fraud — [leadgen-economy](https://www.leadgen-economy.com/blog/agentic-browser-form-fraud-comet-atlas/)
- Claim "AI agents now make up the majority of web traffic" — [WorkOS](https://workos.com/blog/ai-agent-web-traffic-what-developers-need-to-change) (vendor claim; definition of "agent" likely includes crawlers)

**Agentic commerce protocols**
- OpenAI ACP (with Stripe) powered ChatGPT Instant Checkout from 29 Sept 2025; Instant Checkout shut down March 2026, spec remains — [Digital Applied](https://www.digitalapplied.com/blog/agentic-commerce-standards-ucp-acp-ap2-2026-merchant-guide); [eco.com](https://eco.com/support/en/articles/14839400-what-is-agentic-commerce-the-2026-guide)
- Google Universal Commerce Protocol (UCP) unveiled at NRF Jan 2026, co-developed with Shopify and large retailers, 20+ payment/retail partners, covers discovery to post-purchase; Shopify merchants get access via Agentic Storefronts; UCP checkout launching at Nike, Sephora, Target, Walmart, Wayfair — [Google blog](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/); [Digital Applied (verified Nov 2026)](https://www.digitalapplied.com/blog/agentic-commerce-standards-ucp-acp-ap2-2026-merchant-guide)
- Google AP2 (Agent Payments Protocol) is the third standard in comparisons — [Digital Applied](https://www.digitalapplied.com/blog/agentic-commerce-standards-ucp-acp-ap2-2026-merchant-guide)

### Inferences
- "GEO tactics" sold by tools have weak causal evidence; a differentiated platform could run controlled experiments (A/B content variants, holdouts) and report causal lift rather than correlational visibility.
- llms.txt is a low-value checkbox; machine-readable product feeds/UCP endpoints and MCP servers are the more consequential "AI-readiness" surfaces.
- Agent readiness auditing (can an agent find, compare, and check out on your site via UCP/ACP/MCP? are you blocking it via bot defenses?) is an emerging, under-tooled need.

### Gaps
- No full-text read of any 2026 arXiv paper (arxiv.org blocked); findings from abstracts/snippets.
- MCP-for-websites adoption data (e.g., NLWeb, site MCP servers) not found.
- Quantified agentic-commerce GMV not verified (one blog cites "$385B", speculative: [Ekamoira](https://www.ekamoira.com/blog/universal-commerce-protocol-ucp-complete-2026-guide-to-agentic-commerce-visibility-implementation-and-strategy)).

## 5. Emerging needs: AI agents as buyers, brand representation in training data, AI ads

### Takeaway
AI ads are now a real channel (ChatGPT ads live since 9 Feb 2026, self-serve since May 2026; Google AI Mode shows ads), while Perplexity exited ads. Buying moves to agents via UCP. Measurement of paid+organic presence inside AI answers, agent-readiness, and training-data brand representation are the least-served needs.

### Cited Findings
- ChatGPT ads launched 9 Feb 2026 for logged-in adult US users on Free and Go tiers; launch advertisers included Target, Williams-Sonoma, Albertsons; beta ~$60 CPM with $200,000 minimum — [ALM Corp](https://almcorp.com/blog/chatgpt-ads-aggressive-placement-pricing-analysis/); [Digital Applied](https://www.digitalapplied.com/blog/ai-search-advertising-chatgpt-google-perplexity-2026)
- Self-serve OpenAI Ads Manager opened to all US businesses 5 May 2026 with CPC + CPM bidding and no minimum spend (another source cites $25 minimum daily budget); third-party CPM estimates range $20-95 — [Sunny Patel](https://sunnypatel.co.uk/blog/chatgpt-ads/); [New Public Media](https://www.newpublicmedia.company/blog/chatgpt-ads-for-performance-marketers)
- Perplexity stopped taking new advertisers Oct 2025 and removed sponsored answers by Feb 2026 (one outdated source says it still tests native ads) — [Astiva](https://astiva.ai/blog/ai-search-ads-2026-zero-click-market); [Tru Commerce](https://trucommerce.ai/insights/chatgpt-ads-vs-perplexity-ads)
- Google AI Mode: ads appearing in ~25% of AI results (2026) — [Digital Applied](https://www.digitalapplied.com/blog/google-ai-mode-75m-users-ads-in-ai-results-2026)
- Training-data vs search-time: 51.8% of AI crawler requests are for training vs 9.3% for search (Cloudflare data, via [SEOmator](https://seomator.com/blog/crawl-to-refer-ratio-ai-crawlers-llm-bots)); publishers block training bots but allow answer bots ([TechnologyChecker Q3 2026](https://technologychecker.io/blog/robots-txt-ai-crawlers-blocking-report)) — implying brands that block training crawlers may weaken their representation in parametric model knowledge.
- Agent-mediated shopping via UCP at major retailers (see section 4) — [Google blog](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/)

### Inferences (candidate unserved needs for a new SEO/GEO platform)
1. **Causal, statistically honest measurement**: disclosed access path, N runs, confidence intervals, persona/geo controls, UI+API dual sampling, tied to GSC/analytics outcomes.
2. **AIO impact accounting**: per-keyword AIO presence, citation status and estimated lost/recovered clicks for the client's own site.
3. **Agent readiness and agent analytics**: identify agent visits (signed requests, IP lists, behaviour), audit agent task success (find/compare/checkout), UCP/ACP feed validation, bot-blocking conflicts.
4. **Paid + organic AI share of voice**: track ChatGPT and AI Mode ads alongside organic citations (no vendor found covering both).
5. **Crawler economics / access policy**: per-bot crawl vs referral dashboards to decide block/allow/pay-per-crawl, separating training from answer bots.
6. **Training-data brand representation**: what models "know" without retrieval (parametric) vs with retrieval, and decisions about training crawler access.
7. **Mid-market gap**: if Profound is enterprise-only and Semrush/Scrunch are inside Adobe/Sitecore suites, independent agencies and SMBs need affordable action-oriented tooling (Otterly/Peec cover tracking, less on remediation).

### Gaps
- No verified vendor currently offering combined ChatGPT ads + organic AI visibility tracking was searched explicitly; claim (4) is an inference from absence in results.
- No data on ChatGPT ads revenue or advertiser counts from OpenAI.
- No sourced study on measuring brand representation in training data (parametric knowledge audits) beyond crawler-access inference.
