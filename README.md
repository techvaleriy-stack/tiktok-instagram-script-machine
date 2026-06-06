# TikTok / Instagram AI Script Machine

AI-powered workflow for researching competitors and writing high-converting TikTok and Instagram video scripts.

## How it works

5-step process, run inside Claude Code:

1. **Client Brief** — collect product, audience, competitors
2. **Competitor Research** — scrape top-performing videos, extract hooks and engagement data
3. **Pattern Synthesis** — identify what's working, find white space
4. **Script Generation** — write 15–20 scripts with QC scoring
5. **Delivery** — save to file, optionally push to ClickUp / Notion

Every script follows the PAPSC arc (Hook → Problem → Amplify → Proof → Solution → CTA) and includes scene plan + ElevenLabs voice direction.

## Quick start

```bash
git clone https://github.com/techvaleriy-stack/tiktok-instagram-script-machine
cd tiktok-instagram-script-machine
# Open in Claude Code, then:
/tiktok-scripts
```

Type `/tiktok-scripts` in Claude Code to start. Claude will identify the correct mode and begin Step 1.

## Required MCP servers

| Server | Purpose | Required? |
|--------|---------|-----------|
| Apify | TikTok + Instagram scraping | Yes |
| BrightData | Fallback scraper | Recommended |
| ClickUp | Script delivery to tasks | Optional |
| Notion | Script delivery to pages | Optional |

Configure these in your Claude Code MCP settings before running Step 2.

## Data storage

Client data lives in `clients/[slug]/` — this folder is **gitignored** and stays local only. Nothing client-specific is ever committed.

```
clients/
  [client-name]-[product-name]/
    tiktok/
      config/
        tiktok-competitors.json
      intake-YYYY-MM-DD.md
      research-YYYY-MM-DD.md
      scripts-YYYY-MM-DD.md
```

## Rerun modes

| Mode | When | Steps |
|------|------|-------|
| Full run | New client | 1 → 5 |
| Research refresh | Research > 10 days old | 2 → 5 |
| Scripts only | Research is fresh | 3 → 5 |
