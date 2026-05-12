# Francisco Oteiza

Chilean operator and founder. Stanford GSB MBA '24. Previously ~8 years across private equity, investment banking, and a $4B family office (Inversiones Odisea, Villarica Partners).

Today I run [Ezora Health](https://ezorahealth.com) — a women's wellness DTC brand I founded (Shopify, Klaviyo, Amazon, Meta) — and I'm building [Tu Marca en IA](https://tumarcaenia.com), a B2B AI-visibility product for the Chilean market.

I ship most of the systems behind both companies myself with [Claude Code](https://claude.com/claude-code). The AI-creative pipeline below took our Meta CPM from **$200 → $25** at Ezora. The AI-visibility product below has moved our own Ezora brand presence in ChatGPT, Gemini, and Perplexity. The repos are how I did both.

Bilingual ES/EN, returning to LATAM context.

---

## Pinned

### [tumarcaenia](https://github.com/franciscooteiza/tumarcaenia) — Tu Marca en IA

A B2B SaaS I built for Chilean brands that need to know how generative AI models (ChatGPT, Claude, Gemini, Perplexity) describe them. Runs prompts across all four providers via OpenRouter, scores each response with an LLM-as-judge (status, rank, sentiment, competitors mentioned, sources), and tracks Share-of-Voice trends in a dashboard. Spanish-first, deployed on Railway, designed for the Chilean market.

I ran it on Ezora Health itself first — and used the gaps it surfaced to lift our brand visibility on ChatGPT, Gemini, and Perplexity. That's the playbook I sell to Chilean clients now.

`Node 22 · Express · SQLite · OpenRouter · React (UMD) · Railway`

### [andromeda](https://github.com/franciscooteiza/andromeda) — AI for ad creative

PyTorch autoencoder trained on CLIP embeddings of 1k+ scraped competitor ads (Meta Ads Library). Predicts winner-vs-kill purely from visual features, with a gradient-reversal head that adversarially debiases brand identity out of the latent space. Hits 62.4% val accuracy and 68.2% test-vs-kill — and produces a 32d latent map I use to find visual whitespace for new creative at Ezora. The angles it surfaced fed directly into the pipeline that took our Meta CPM from $200 to $25.

`PyTorch · CLIP ViT-B/32 · Playwright · Claude Vision · UMAP`

### [claude-skills](https://github.com/franciscooteiza/claude-skills) — How I run an AI-native business

Three custom Claude Code skills I use to operate Ezora and Tu Marca en IA:

- **`tumarca-narrative-audit`** — turns a brand's audit DB rows into a Spanish editorial PDF with per-model lectura, prompt-by-prompt quote cards, and prioritized recommendations.
- **`geo-report-tumarcaenia`** — generates a 14-page sales-ready GEO checklist PDF for any client brand in Chile (cream/coral editorial design, Instrument Serif headlines, Spanish neutro).
- **`face-swap-video`** — Higgsfield CLI + GPT Image 2 + Seedance 2.0 pipeline for genuinely face-swapping TikTok-style clips. The unlock: drop `--video`, use `--start-image` only — otherwise the model locks identity to the source.

### [ezora-creative-pipeline](https://github.com/franciscooteiza/ezora-creative-pipeline) — How AI ships our ads

The end-to-end pipeline that produces Ezora's paid social creative — competitor scraping, LORA training on product photography (fal.ai), Firefly-generated scenes, GPT Image 2 composites, Seedance 2.0 video generation, and ffmpeg stitching. Same pipeline that produced our skin-pinch and POTS-funnel ad variants.

**Took our Meta CPM from $200 to $25 — an 8× improvement** — by giving us enough creative throughput to test angles weekly instead of monthly.

`fal.ai · LORA · Firefly · Seedance 2.0 · GPT Image 2 · ffmpeg · Python`

---

## Other things I've built

**AI-native operations**
- [claude-scheduled-agents](https://github.com/franciscooteiza/claude-scheduled-agents) — six cron-driven Claude Code routines that run my businesses without me: 3-hour inbox monitor across 4 Gmail accounts + WhatsApp + LinkedIn, weekly Ezora AI-visibility audit, daily Meta + Shopify dashboard refresh, nightly Reddit reply-opportunity scanner, weekly blog post against a 12-post content calendar.
- [opportunity-score](https://github.com/franciscooteiza/opportunity-score) — scrapes Reddit and Google Trends to surface trending problems my products solve, scores each angle on volume + engagement + freshness. Drives weekly creative angles for our paid social.

**DTC operator stack**
- [ezora-klaviyo-flows](https://github.com/franciscooteiza/ezora-klaviyo-flows) — welcome / BOGO / POTS-funnel email templates and design specs that drive Ezora's retention.
- [ezora-shopify-theme](https://github.com/franciscooteiza/ezora-shopify-theme) — Shopify theme fork with custom blog templates and AI-generated badge-on-image components.

---

## Stack

Python, Node, vanilla JS, PyTorch, SQLite, Shopify Liquid, Klaviyo, Meta Marketing API, GA4 (MCP), OpenRouter, Claude Code, fal.ai, Firefly, Seedance 2.0, Higgsfield, ffmpeg.

If you want to see how I think about building AI-native businesses for the Chilean / LATAM market, [tumarcaenia](https://github.com/franciscooteiza/tumarcaenia) and [claude-skills](https://github.com/franciscooteiza/claude-skills) are the best place to start.

---

## Contact

[oteiza@stanford.edu](mailto:oteiza@stanford.edu) · [LinkedIn](https://www.linkedin.com/in/franciscooteiza/) · [ezorahealth.com](https://ezorahealth.com) · [tumarcaenia.com](https://tumarcaenia.com)
