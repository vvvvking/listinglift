# ListingLift 馃摝

**One product description 鈫?marketplace-ready listing in the local language.**

ListingLift is a small open-source AI app for cross-border sellers. Paste your product details (optionally add a photo) and pick a target marketplace; it writes a localized listing in the local language: title, 5 benefit bullets, description, backend search terms, tags, SEO title/meta description, plus localization and compliance notes. Copy it as Markdown, or paste each field into Amazon / Etsy / Shopify / TikTok Shop.

- **Hosted app (use it now):** https://aiapi-pro.com/apps/listinglift/
- **All NovAI apps:** https://aiapi-pro.com/apps/
- **License:** MIT 路 **BYOK** (bring your own API key) 路 **single HTML file**, no build step, no ListingLift server.

![ListingLift turning a product description into a localized listing](docs/screenshot-listing.png)

## Why

Cross-border sellers know the drill: a product sheet in Chinese or English, then hours of rewriting it for each marketplace 鈥?translating awkwardly, guessing local search terms, trimming titles to the character limit, worrying about prohibited claims. ListingLift gives you a strong first draft in the buyer's language and search habits, with the character counts and compliance flags visible so you can finish it fast.

## Features

- **10 marketplaces**: Amazon US/UK/DE/FR/ES/IT/JP, Etsy, Shopify/own store, TikTok Shop 鈥?each with its own language and layout rules.
- **Structured output**: title (with live char count), 5 bullets, description, backend search terms (with char count), tags, SEO title, meta description, localization notes, compliance notes, confidence.
- **Optional product photo**: attach one image (vision model) so visible details like material, colour or packaging can enrich the copy.
- **Tone**: professional, friendly, premium, playful.
- **One-click copy** per field, or copy the whole listing / download `.md` / copy JSON.
- **Model choice**: `deepseek-v4.1-flash` (default, fast & cheapest), `deepseek-v4-pro` (stronger reasoning), `qwen4-max` / `glm-5.4` (best with photos), or any OpenAI-compatible model.
- **Privacy**: key and product data stay in your browser; requests go directly to the API base URL you configure.

## Quick start

1. Open the hosted app: **https://aiapi-pro.com/apps/listinglift/**
2. (First time) In **API settings**, paste your API key 鈥?free NovAI key with $2 credit at https://aiapi-pro.com/register; any OpenAI-compatible key works.
3. Fill in product name + details, choose **marketplace** and **tone**; add a photo if you have one.
4. Click **Generate listing 鈫?*, then copy title / bullets / description / keywords (or copy all / download `.md`).

Cost: a full listing on DeepSeek V4 Pro is typically ~1-2K tokens in and ~1K out 鈥?well under a cent. Using Qwen4-Max with a photo is still only a few cents.

### Model notes

| Model | Input / 1M | Output / 1M | Best for |
|---|---|---|---|
| `deepseek-v4-pro` (default) | $0.57 | $1.15 | Text-only listings, lowest cost |
| `qwen4-max` | $1.425 | $4.275 | Product photos (vision) |
| `glm-5.4` | $1.25 | $4.00 | Photos + long reasoning |
| `deepseek-v4.1-flash` | $0.308 | $1.231 | High-volume drafts |

Prices are NovAI list prices (0% platform markup) 鈥?see https://aiapi-pro.com/pricing.

## What it will not do

- It writes **drafts**, not final legal or compliance copy. Always check the compliance notes and your marketplace's current policy (prohibited claims, restricted categories, required disclosures).
- It will not invent certifications, awards, test results or specs 鈥?if the input lacks a material/claim, the copy stays factual. If you need a feature mentioned, add it to the input.
- It does not translate a whole store or bulk-upload listings (that's Pro/batch roadmap).
- Character limits enforced in the prompt are the common ones; platforms change rules 鈥?verify before publishing.

## Self-host

Single static file:

```bash
git clone https://github.com/vvvvking/listinglift.git
cd listinglift
python -m http.server 8080
# open http://localhost:8080
```

Or place `index.html` on any static host. The browser calls the API directly, so the API must allow cross-origin requests (NovAI's `/v1` does).

## Pricing

| Plan | Price | What you get |
|---|---|---|
| **Open source** | **$0** forever | Full app, BYOK, self-host; pay only your API provider |
| **Pro** | **$15 / month** | Batch up to 50 SKUs from a CSV, managed mode (no key setup), brand glossary + saved presets, priority email support (24h) |
| **Self-host** | $0 + your infra | Clone, fork, embed under MIT |

To subscribe to Pro or ask a question: **support@aiapi-pro.com** (online subscription checkout is being finalized).

## Roadmap

- CSV batch mode (many SKUs 鈫?many listings)
- Brand glossary and saved marketplace presets
- A+ content / storefront copy presets
- Compare variants (two titles, pick the stronger)

## Contributing

Issues and PRs welcome. Keep it a single HTML file unless there is a strong reason not to.

## License

MIT 鈥?see [LICENSE](LICENSE). Built by [NovAI](https://aiapi-pro.com).

