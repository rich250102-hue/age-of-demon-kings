# Competitive landscape: SEO platforms and their AI / agentic / automation capabilities (as of Dec 2026)

Method note: about 17 web searches, run 2026-12-12. Many pricing figures come from third-party comparison blogs. Several of those blogs are written by competing vendors (Search Atlas, SE Ranking, Rankability, SEOJuice, Frase), so their figures are flagged where relevant. Where sources conflict, both figures are given. Vendor capability claims are marketing unless stated otherwise.

## Q1. Major platforms: AI agents, automated on-page fixes and deployment, forecasting, multi-site and agency features, pricing

### Takeaway
By 2026, every major suite has "AI visibility" (GEO/AEO) tracking. Most have added assistants, MCP servers or "agents" that analyse and recommend. Only a small group can push changes to a live site: Search Atlas OTTO, Alli AI, Ahrefs Patches, and seoClarity/Botify through edge SEO. These tools use a JS snippet or edge worker, with approve/reject queues. None of them combines deployment with causal measurement and cross-portfolio learning in one loop.

### Cited Findings

**Semrush (now Adobe)**
- Adobe completed its acquisition of Semrush on 28 Apr 2026. The deal was announced in Nov 2025 at about $1.9B equity value, and Semrush is being folded into "Adobe CX Enterprise" — [Adobe newsroom](https://news.adobe.com/news/2026/04/adobe-completes-semrush-acquisition); [ContentGrip](https://www.contentgrip.com/adobe-semrush-acquisition/); [MarketScreener](https://www.marketscreener.com/news/adobe-inc-completed-the-acquisition-of-semrush-holdings-inc-from-siguler-guff-company-lp-grey-ce7f59d2df89f026)
- Adobe positions the deal as adding SEO, GEO and "agentic search optimization" to its CX stack — [Pulse2](https://pulse2.com/adobe-completes-acquisition-of-semrush/)
- 2026 pricing for Semrush One (SEO plus AI visibility): Starter $199/mo ($165/mo annual), per a Semrush blog post from June 2026. Pro+ is about $299/mo and Advanced about $549/mo. Annual billing gives a 17% discount — [Semrush blog](https://semrush.com/blog/semrush-vs-semrush-for-enterprise); [TechRadar](https://techradar.com/reviews/semrush); [Stylefactory](https://www.stylefactoryproductions.com/blog/semrush-pricing)
- Classic SEO Toolkit pricing: Pro $139.95, Guru $249.95, Business $499.95 per month. Pro went up $10. AI brand tracking covers one site on every Semrush One plan, and each extra domain costs $99 — [Stylefactory](https://www.stylefactoryproductions.com/blog/semrush-pricing); [Outlook India](https://www.outlookindia.com/xhub/featured-insights/semrush-pricing-2026-plans-costs-and-which-option-is-actually-worth-it)
- Semrush Enterprise has custom pricing. It offers SSO, governance and audit logs, API, and an SLA. Its pricing pages promote "Connect Semrush MCP to AI" — [Semrush Enterprise pricing](https://www.semrush.com/pricing/enterprise/)
- Semrush owns SplitSignal, its SEO A/B testing product (see Q2) — [Semrush SplitSignal page](https://tr.semrush.com:443/splitsignal)

**Ahrefs**
- **Patches** publishes on-page fixes. Sources list titles, meta descriptions, canonicals, redirects, noindex, alt text and internal links, with publish, unpublish and rollback. Fixes go out through a JS snippet or a Cloudflare Worker. One source says the help article confirms only title and meta fixes. Patches sits in the "Project Boost Max" add-on at about $200/project/mo (€180 in EU listings), on top of a base plan — [SEOJuice (competitor)](https://seojuice.com/ahrefs-patches-alternatives/); [Arvow](https://arvow.com/blog/ai-seo-audit); [Shila](https://shila.so/blog/ahrefs-pricing)
- Agency cost implication: Patches on 10 client sites adds about $2,000/mo — [SEOJuice (competitor)](https://seojuice.com/ahrefs-patches-alternatives/)
- Sources disagree on whether Ahrefs has a real autonomous agent. One source names an Ahrefs agent platform "Letaido" at $99/mo, which I could not verify (see Gaps) — [rapidevelopers](https://www.rapidevelopers.com/ai-agents/ai-agent-for-seo); [aiworkforce](https://www.aiworkforce.co.uk/blogs/best-ai-seo-agents)

**Search Atlas (OTTO SEO)**
- Pricing tiers: Starter $99, Growth $199, Pro $399 and a new dedicated Agency plan at $999/mo, with 20% off annual. Universal Credits are 50k, 120k, 400k and 1M+ respectively. The Agency plan includes about 10 OTTO projects, 10 seats and 500 content pages. Pricing scales with OTTO project count, not client count — [Search Atlas help: pricing overview](https://help.searchatlas.com/en/articles/13188025-search-atlas-pricing-overview); [What's new in pricing](https://help.searchatlas.com/en/articles/13197820-what-s-new-in-search-atlas-pricing); [Enrich Labs review](https://www.enrichlabs.ai/blog/search-atlas-review)
- Agencies have asked GoHighLevel for an "agency-friendly pricing model" for OTTO, which suggests per-site pricing hurts at portfolio scale — [GHL ideas board](https://ideas.gohighlevel.com/seo/p/add-an-agency-friendly-pricing-model-for-search-atlas-otto)
- One Capterra reviewer dropped the enterprise tier after six months because of "significant issues" (a single anecdote) — [Capterra](https://www.capterra.com/p/198498/Searchatlas/pricing/)

**Alli AI**
- Alli AI deploys changes through a code snippet. Users approve or reject automated recommendations in a dashboard, and approved changes deploy immediately. Risks: optimizations are lost if you cancel, and pricing is high — [Search Atlas review of Alli (competitor)](https://searchatlas.com/blog/alli-ai-review/)
- Pricing sources conflict. Business is $249/mo (May 2026 snapshot) or $299/mo (later 2026 sources), Agency is $599/mo, and Enterprise is custom, starting at 50 sites. Business covers 5 sites, 500 keywords and 1,250 pages, with overage fees per site, keyword or page — [xpay](https://www.xpay.sh/agent-ready-index/alli-ai/); [GetApp](https://www.getapp.com/marketing-software/a/alli-ai-for-seo); [Ecommerce Paradise](https://ecommerceparadise.com/alli-ai-pricing-2026-plans-costs-and-what-you-actually-get/); [eesel](https://eesel.ai/blog/ai-seo-pricing)

**Enterprise suites (Conductor, seoClarity, BrightEdge, Botify)**
- Conductor: launched AgentStack in Apr 2026, with native LLM apps, an MCP server and turnkey AEO agents, plus an "Enterprise AgentStack" — [AuthorityTech](https://authoritytech.io/blog/brightedge-vs-conductor-2026); [Paradigm](https://paradigmmedianetworks.com/enterprise-geo-platforms/)
- seoClarity: launched Clarity ArcAI 3.0 around 1 Apr 2026. It moves the product "from visibility tracking to guided execution" and adds an MCP server and AI shopping analysis — [seoClarity blog](https://www.seoclarity.net/blog/enterprise-ai-visibility-platforms-compared-8-options-and-how-to-choose-2026)
- seoClarity also sells an edge-SEO SEO Split Tester (see Q2). Pricing: G2 lists three editions from $300, TrustRadius says $750/mo, and the vendor says packages are custom — [G2](https://www.g2.com/products/seoclarity/pricing); [TrustRadius](https://www.trustradius.com/products/seoclarity/pricing); [seoClarity pricing](https://seoclarity.net/pricing)
- BrightEdge: AI Hyper Cube (Mar 2026) monitors ChatGPT, Perplexity, Gemini and AI Overviews. "Agent Edge" was reportedly launched in Aug 2026 to serve agent-ready content, but this is unconfirmed — [AuthorityTech](https://authoritytech.io/blog/brightedge-vs-conductor-2026)
- Botify: AgenticCatalog (Mar 2026) automates AI-optimized product feeds. Botify also offers AI bot log analysis and pre-rendering for bots, and markets split testing as a way to "predict impact before rolling out" — [aiocopilot](https://www.aiocopilot.com/blog/best-ai-seo-tools-2026); [Botify blog](https://www.botify.com/?p=6363)

**Similarweb**
- Similarweb announced an AI Agents suite on 28 May 2025. It includes an SEO Strategy Agent that takes keywords, benchmarks competing content and outputs content recommendations. One product page still marked it "coming soon." This is analysis and recommendation, not deployment — [BusinessWire](https://www.businesswire.com/news/home/20250528140878/en/Similarweb-Launches-AI-Agents-Powered-by-Comprehensive-Digital-Data-Delivering-Results-for-Marketing-and-Sales-Teams); [Similarweb SEO Strategist page](https://www.similarweb.com/corp/ai/agents/seo-strategist); [Year in review 2025](https://www.similarweb.com/blog/updates/announcements/year-in-review-2025)

**SE Ranking, AgencyAnalytics, Moz (agency tooling)**
- SE Ranking: entry price is cited at $52–65/mo. The Agency Pack costs $50–69/mo extra and adds white-label and about 30 client seats. AI search visibility tracking is included — [dev.to review](https://dev.to/2gelbuy/best-seo-software-for-agencies-in-2026-8-tools-tested-55bk); [dev.to](https://dev.to/tsotne_bukiya_9b61b309e3c/best-seo-agency-tools-8-we-actually-tested-h4); [SitePoint](https://www.sitepoint.com/best-seo-tools-for-agencies/)
- AgencyAnalytics: AI summary and "Ask AI" are included in all plans, along with markup and roll-up reports. Entry is about $59/mo. It is reporting only, with no on-site action — [AgencyAnalytics pricing](https://www.agencyanalytics.com/pricing); [dev.to](https://dev.to/2gelbuy/best-seo-software-for-agencies-in-2026-8-tools-tested-55bk)
- SE Ranking, a competitor, argues that AgencyAnalytics pricing "penalizes growth" — [SE Ranking](https://seranking.com/blog/agencyanalytics-alternatives/)

**Crawlers (Screaming Frog, Sitebulb, Lumar)**
- Screaming Frog: annual licence only, cited at $235–279/yr, about $259 in 2026 — [getspike](https://getspike.ai/blog/screaming-frog-pricing/); [Wise](https://wise.com/gb/blog/screaming-frog-pricing)
- Sitebulb: Lite is $13.50–18 and Pro $35–42 per user per month (Oct 2026 read). Cloud Small is $245/mo and Cloud Large $895/mo — [layer3labs](https://www.layer3labs.io/comparisons/screaming-frog-alternatives); [G2](https://www.g2.com/products/sitebulb/pricing)
- Lumar: pricing is quote only — [toolradar](https://toolradar.com/compare/lumar-vs-sitebulb)

**Content optimizers (Surfer, Clearscope, MarketMuse, Frase)**
- Surfer: reportedly overhauled its pricing in late 2025, retiring the Essential/Scale tiers. Older figures were $89/$179, and a "Discovery" plan is cited at $49–59 — [omidsaffari (Oct 2026)](https://omidsaffari.com/blog/surfer-seo-alternatives); [rightblogger](https://rightblogger.com/blog/surfer-seo-alternatives)
- Clearscope: Essentials is $129–189 and Business $399 per month — [coursiv](https://coursiv.io/blog/surfer-seo-alternatives); [G2](https://www.g2.com/products/clearscope/pricing)
- MarketMuse: its pricing page reportedly redirects to Siteimprove with no published plans (checked 30 Nov 2026), which suggests absorption by Siteimprove. Another source still lists a free tier — [omidsaffari](https://omidsaffari.com/blog/surfer-seo-alternatives)
- Frase: Professional is $103/mo annual or $129 monthly for 40 articles (Oct 2026). Older tiers were $15–115 — [omidsaffari](https://omidsaffari.com/blog/surfer-seo-alternatives)

### Inferences
- The "act" layer is fragmented. Tools that deploy (OTTO, Alli, Patches, seoClarity and Botify edge) do it through JS injection or edge workers, mostly limited to meta and tag changes, and charge per site or project. An agency with 50+ sites faces high costs (Patches about $200/site; Alli overages; OTTO project caps).
- Enterprise suites (Conductor, seoClarity, BrightEdge, Botify) spent 2026 on GEO/AI visibility and MCP connectors. Their "agents" mostly analyse and guide; little evidence shows they write to CMSs with governance.
- The Adobe–Semrush deal points Semrush toward enterprise CX, which may leave mid-market agencies underserved. This is speculative.

### Gaps
- I did not search Moz, Sistrix, Lumar and Sitebulb 2026 AI features specifically; no sources surfaced for them. Moz 2026 plan pricing was not found.
- Ahrefs "Letaido" agent at $99/mo appears only in low-quality aggregator snippets. It is unverified and possibly erroneous, so do not use it without checking ahrefs.com.
- Pricing from vendor pages was not fetched directly. Most figures are third-party and dated mid to late 2026.

## Q2. SEO split testing / causal impact measurement

### Takeaway
Real SEO A/B testing is limited to large sites and quote-only enterprise pricing: SearchPilot, SplitSignal (Semrush), seoClarity Split Tester, and Botify's split testing. SEOTesting.com covers the lower end with time-based tests. None publicly advertises Bayesian causal-impact modelling as a product feature, and none ties testing to cross-client learning.

### Cited Findings
- SearchPilot: pricing is on request for the Commerce and Enterprise tiers (G2 info last updated 31 Jan 2025). Requirements depend on daily traffic to the tested section, and the vendor says it is worthwhile for large websites with a dedicated SEO team (2022 post) — [SearchPilot pricing](https://searchpilot.com/pricing); [G2](https://g2.com/products/searchpilot/pricing); [SearchPilot blog](https://www.searchpilot.com/resources/blog/before-you-begin-seo-testing)
- SplitSignal (Semrush): statistical SEO split testing for "large brands (500K+ monthly organic sessions)". Pricing is on request. Results are reported as absolute click effect — [SourceForge](https://www.sourceforge.net/software/compare/SearchPilot-vs-SplitSignal); [G2](https://www.g2.com/products/splitsignal/pricing); [Techjockey](https://www.techjockey.com/detail/splitsignal)
- seoClarity SEO Split Tester: uses edge SEO, so it works with any CMS. It can test titles, meta descriptions, canonicals, meta robots and hreflang. seoClarity claims it enables "20x more testing annually" — [seoClarity news](https://seoclarity.net/resources/news/seo-split-tester); [seoClarity](https://www.seoclarity.net/resources/news/seo-split-tester-for-faster-execution)
- Botify markets split testing for "organic predictability" — [Botify](https://www.botify.com/?p=6363)
- SEOTesting.com: a review suggests skipping it for sites under about 500 organic clicks/day — [ecommercefastlane](https://ecommercefastlane.com/seotesting-review-ai-summaries-content-decay/)

### Inferences
- Small and mid-sized agency clients fall below split-test traffic thresholds. Pooling evidence across many similar sites through cross-portfolio, quasi-experimental designs is an unserved niche, and it fits NEXORA's "learn across portfolio" pillar.

### Gaps
- No public prices for SearchPilot, SplitSignal or the seoClarity Split Tester module. I could not confirm whether any of them uses Google CausalImpact or BSTS internally.

## Q3. "Digital twin" / pre-deployment simulation; cross-client learning

### Takeaway
I found no mainstream SEO vendor marketing an SEO "digital twin." The closest existing products are search-engine-modeling simulators (Market Brew, SEOZoom Rank Simulator, small tools like Korvex) and split-testing as a "predict before rollout" method. I found no claims of cross-client learning from measured outcomes.

### Cited Findings
- Market Brew builds a "search engine model" that simulates changes before implementation and predicts the impact of algorithm updates — [SEJ: search engine modeling](https://www.searchenginejournal.com/seo-search-engine-modeling-brewco/444744/); [SEJ: Market Brew tools](https://www.searchenginejournal.com/predict-google-algoritm-updates-tool-marketbrew-spcs/450491/); [Influencer Marketing Hub](https://influencermarketinghub.com/ai-tools-for-predictive-seo/)
- SEOZoom Rank Simulator simulates the ranking impact of interventions from current ranking and traffic data — [SEOZoom](https://www.seozoom.com/?p=11418)
- Korvex "Ranking Simulator" uses real CTR data and two ML models to estimate traffic and revenue. Its accuracy claims are unverified — [Korvex](https://korvex-site.pages.dev/features/ranking-simulator)
- iQuanti ALPS (2016 beta) modelled rankings with 105 factors. It is an old precedent — [MediaPost](https://www.mediapost.com/publications/article/287814/iquanti-creates-predictive-ranking-keyword-tool.html)
- Web "digital twin" content is mostly marketing framing of staging or synthetic checks, with no evidence of SEO ranking prediction — [one-page.cloud](https://one-page.cloud/predictive-maintenance-for-websites-build-a-digital-twin-of-); [seolocal](https://seolocal.it.com/best-ai-digital-twins-for-marketing-in-2026-top-tools/)
- Search Engine Land has published guidance on estimating the traffic impact of SEO fixes, i.e. forecasting done manually — [SEL](https://searchengineland.com/estimate-traffic-impact-seo-fixes-479814)

### Inferences
- The term "digital twin" is open in SEO. Credibility risk is high, because ranking simulators are historically doubted. NEXORA should present the twin as a calibrated model checked against its own measured outcomes, not a black-box predictor.

### Gaps
- I did not verify whether Conductor, BrightEdge or seoClarity forecasting modules offer what-if simulation. No product page surfaced.

## Q4. New agentic SEO / AI-search startups (2024–2026) and funding

### Takeaway
VC money flowed mainly into AI-visibility/GEO (Profound, Scrunch, Enso) and into "AI-native agencies" (daydream), not into closed-loop technical SEO operating systems.

### Cited Findings
- Profound: $35M Series B led by Sequoia (Aug 2025; total $58.5M). $96M raise (Feb 2026; total about $155M). $180M Series D co-led by Sequoia and Kleiner at a $1.8B valuation. Total funding is cited above $335M — [Fortune 2025](https://fortune.com/2025/08/12/ai-search-startup-profound-raises-35-million-series-b-sequoia/); [Fortune 2026](https://fortune.com/2026/02/24/exclusive-as-ai-threatens-search-profound-raises-96-million-to-help-brands-stay-visible/); [TheNextWeb](https://thenextweb.com/news/profound-180m-series-d-ai-answer-engine-optimisation); [Crypto Briefing](https://cryptobriefing.com/profound-valuation-ai-search-optimization/)
- Scrunch: $4M seed (Mar 2025) and $15M Series A (Jul 2025). Sitecore acquired it in Jun 2026, at about $225M per Bloomberg — [Dealroom](https://dealroom.co/charts/generative-engine-optimization-startups)
- daydream (AI-native SEO agency): $15M Series A led by WndrCo with First Round and Basis Set, announced 2 Apr 2026, bringing total funding to $21M — [PR Newswire](https://www.prnewswire.com/news-releases/daydream-raises-15m-series-a-to-build-the-worlds-best-ai-native-agency-for-seo-302732302.html)
- Enso (Israel): $15M Series A (Oct 2026) led by MoreTech, with NFX participating, for agents that improve AI-answer visibility — [aiunderstanding](https://aiunderstanding.org/news/enso-raises-15m-to-help-companies-optimize-visibility-in-ai-generated-answers)
- Adjacent infrastructure: Exa $500M Series D at a $7B valuation (Dec 2026); Seltz $12.5M seed (Jun 2026) — [Fortune](https://fortune.com/2026/12/09/exclusive-exa-search-engine-built-for-ai-agents-raises-500-million-series-d); [Fortune](https://fortune.com/2026/06/24/exclusive-seltz-a-startup-rebuilding-web-search-for-ai-agents-raises-12-5-million-in-seed-funding/)
- AthenaHQ is described as a lower-priced, mid-market AI visibility competitor. No funding figures were found — [Sacra](https://sacra.com/c/profound)

### Inferences
- GEO monitoring is crowded and well-funded, and consolidation has started (Adobe–Semrush, Sitecore–Scrunch, likely Siteimprove–MarketMuse). A product that only does "AI visibility tracking" will be commoditised. The execution-and-measurement loop is the less-funded space.

### Gaps
- No funding data was found for AirOps, AthenaHQ, Otterly, Search Atlas or Alli AI. The searches did not return them.

## Q5. Common user complaints

### Takeaway
The recurring complaints are credits and usage limits, price (especially per-site add-ons), traffic-estimate inaccuracy, and billing and cancellation friction. Much of the evidence comes from competitor-written roundups, not primary Reddit threads.

### Cited Findings
- Ahrefs: credits and usage limits appear in about 47% of 163 negative reviews, price in 30% and support in 28% (analysis by Rankability, a competitor) — [Rankability](https://www.rankability.com/blog/ahrefs-alternatives/index.md)
- Reddit users report confusion over Ahrefs credits, which run out quickly even with moderate use. One Jan 2026 example: Ahrefs estimated 66.2k visits against 6.3k GA sessions (a single anecdote from a competitor blog) — [Search Atlas (competitor)](https://searchatlas.com/blog/ahrefs-cons/)
- Semrush: one review measured traffic underestimation of 43%, while others say it resembles GSC, so accuracy reports conflict. Billing and cancellation reportedly draw more community complaints than product flaws — [SE Ranking (competitor)](https://seranking.com/blog/semrush-review/); [geotoolbox](https://geotoolbox.ai/blog/semrush-review)
- Search Atlas: agency pushback on per-project OTTO pricing, and an enterprise churn anecdote — [GHL ideas](https://ideas.gohighlevel.com/seo/p/add-an-agency-friendly-pricing-model-for-search-atlas-otto); [Capterra](https://www.capterra.com/p/198498/Searchatlas/pricing/)
- Alli AI: optimizations are lost on cancellation, which creates lock-in, and pricing is high — [Search Atlas review (competitor)](https://searchatlas.com/blog/alli-ai-review/)
- AgencyAnalytics: pricing reportedly "penalizes growth" (competitor claim) — [SE Ranking](https://seranking.com/blog/agencyanalytics-alternatives/)

### Inferences
- Opportunities for NEXORA: portfolio-based pricing instead of per-site or per-credit pricing, changes committed natively to the CMS rather than injected by JS (so fixes survive cancellation), and recommendations tied to measured impact, which answers the "generic recommendations" complaint.

### Gaps
- I did not retrieve primary r/SEO or r/bigseo threads or Trustpilot pages, and searches returned only secondary summaries. I found no direct evidence for complaints about "generic AI recommendations" specifically.
