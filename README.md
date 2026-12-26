# Shopify App Store Reviews & GoodFirms B2B Lead Workflows (n8n + MCP)

Ready-to-import **n8n automation templates** and **Claude / Cursor MCP configs** for:

1. **Shopify App Store 1-Star Review Pain-Point Mining** (extract competitor 1-star merchant complaints + developer replies in ~6 seconds)
2. **Shopify App Developer Email Outreach** (100% verified developer emails + pricing plans + launch dates)
3. **GoodFirms B2B Agency Lead Generation** (US/Global software & app agencies with 75% verified website emails, phone numbers, and LinkedIn URLs)

Powered by two ultra-lightweight **256 MB HTTP Apify Actors** (zero browser timeouts, Pay-Per-Event billing):

- **Shopify App Store & Reviews Scraper**: https://apify.com/expedient_expert_4wi/shopify-app-store-scraper-fast
- **GoodFirms Companies Directory Scraper**: https://apify.com/expedient_expert_4wi/goodfirms-companies-scraper-fast

## Verified Cloud Benchmarks (100-Item & Reviews Stress Tests)

| Workflow / Actor | Sample Size | Peak RAM | Key Hit Rates | PPE Pricing |
| :--- | :--- | :--- | :--- | :--- |
| **Shopify App Store + Emails** | 100 apps (5 pages) | `99.7 MB / 256 MB` | **100%** developer emails (124 emails, 0 placeholders), **100%** launch dates & websites | `$1.50 / 1k` apps, `+$2.50 / 1k` enriched |
| **Shopify 1-Star Reviews Only** | 25 reviews (3 pages, 6s) | `92.5 MB / 256 MB` | **100%** star-filter accuracy, **100%** store/country/usage time, **76%** developer replies | **`$1.00 / 1k` reviews** (`$0.70` Business) |
| **GoodFirms B2B Agencies + Contacts** | 100 agencies (3 pages) | `114.8 MB / 256 MB` | **100%** core fields, **96%** websites, **75%** contact enriched (64% email, 68% LinkedIn, 60% phone) | `$2.00 / 1k` companies, `+$3.00 / 1k` enriched |

## Included n8n Templates

| File | What It Does | Ideal For |
| :--- | :--- | :--- |
| [`workflows/shopify-1star-reviews-pain-point-miner.json`](./workflows/shopify-1star-reviews-pain-point-miner.json) | Scrapes the newest 1-star reviews of any Shopify App (`reviewsOnlyMode: true`, `reviewsRatingFilter: 1`), groups complaints and developer replies, and appends clean rows to Google Sheets. | Shopify app founders, SaaS PMs, competitive research |
| [`workflows/shopify-app-developers-email-leads.json`](./workflows/shopify-app-developers-email-leads.json) | Scrapes any Shopify App Store category, extracts app metadata + 100% verified developer emails, filters out empty leads, and exports to Google Sheets / CRM. | SaaS agencies, dev-tool sales, partnership outreach |
| [`workflows/goodfirms-b2b-agencies-to-sheets.json`](./workflows/goodfirms-b2b-agencies-to-sheets.json) | Scrapes GoodFirms B2B agencies by category & country (`minRating >= 4.5`), enriches website emails/phones/LinkedIn, flattens arrays, and writes directly to Google Sheets. | B2B outbound sales, agency directories, recruiting |

## Quick Start (n8n)

1. Download any `.json` file from `workflows/`.
2. In **n8n**, open a new workflow -> top-right menu (`...`) -> **Import from File**.
3. Open the **Apify HTTP Request** node and replace `YOUR_APIFY_API_TOKEN` with your Apify token (or attach an Apify HTTP Header Auth credential).
4. Set your target `startUrls` or `categorySlug`, connect your Google Sheets / Slack credential, and click **Execute Workflow**.

## Quick Start (Claude Desktop / Cursor MCP)

Copy [`mcp/claude-cursor-mcp-config.json`](./mcp/claude-cursor-mcp-config.json) into your Claude Desktop or Cursor MCP configuration to call both Actors directly from natural-language prompts (e.g., *"Pull the latest 30 one-star reviews of Judge.me and summarize the top 5 feature gaps"*).

## License

MIT
