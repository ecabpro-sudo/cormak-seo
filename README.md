# Cormak SEO for Claude

**Which SEO fix should you ship first?** Ask Claude to check a single page or crawl up to 500 URLs. Cormak SEO pairs each priority with a page, evidence and a way to verify the fix. Developers get a concrete task. Store owners and marketers get a clear explanation of why it matters.

Official plugin by [Cormak](https://cormak.app). [Русское описание](README.ru.md)

## Why use Cormak SEO for an online store?

**One fix can help hundreds of product pages.** If the same indexing barrier appears across a category, ask Claude to group the affected URLs by template. You can hand your developer one ticket with examples and a verification step, then reopen the report for free.

### Why might Google miss my product pages?

Start with a technical SEO audit. Ask which pages crawlers can reach and which show indexing restrictions. Check the affected URLs in Google Search Console to confirm their actual indexing status.

### How do I find content gaps without rewriting every page?

Compare your landing page with a competitor’s for the same search query. Ask which buying question the competitor answers more clearly. Then use the on-page SEO check to draft a sharper title and meta description for that specific search intent.

### How can I make my content easier for AI search to understand?

Run a GEO check and ask Claude to turn a vague paragraph into a direct answer backed by facts on your page. You get a draft you can review before publishing. Cormak SEO leaves your site unchanged.

## Install in Claude Code

```
/plugin marketplace add ecabpro-sudo/cormak-seo
/plugin install cormak-seo@cormak
/reload-plugins
/mcp
```

Choose the Cormak connection and sign in with OAuth. Grant SEO read access for reports and SEO use for new checks. Review permissions carefully because the shared Cormak MCP server can expose other tools. You need a Cormak account and sufficient credits for new checks.

## What can I ask Claude?

| Question | Example command | Cormak credits |
|---|---|---:|
| Could a crawl or indexability issue affect my entire store? | `/cormak-seo:audit https://example.com` | 10 |
| How could I improve my title and meta description for a local search? | `/cormak-seo:page https://example.com coffee delivery Bristol` | 1 |
| What does a competitor explain better on their landing page? | `/cormak-seo:compare https://example.com https://example.org` | 2 |
| Can AI search engines easily extract an answer from my page? | `/cormak-seo:geo https://example.com` | 1 |
| Can I reopen an SEO report without paying for another crawl? | `/cormak-seo:reports` or `/cormak-seo:reports <audit-id>` | 0 |

Replace example URLs with public pages. Only crawl sites you have permission to audit.

### How do I turn a technical SEO audit into a developer ticket?

Ask “Group errors by page template. Show one affected URL per group, the proposed fix and a test.” A single template change may resolve the same problem across many product pages. Reports include the score breakdown and Core Web Vitals when available.

### Is a full site audit necessary for a new landing page?

Start with the one-credit on-page SEO check. Ask for a rewritten search snippet and a reason for each change. Use competitor analysis to test a specific content gap before rewriting the whole page.

### Does generative engine optimization (GEO) guarantee AI citations?

No. The AI visibility review helps clarify answers and supporting evidence. It cannot confirm inclusion in ChatGPT, Claude or Google AI Overviews. Crawlability alone cannot prove Google indexing or keyword rankings.

## Data and billing

The plugin connects to https://mcp.cormak.app/mcp over HTTPS. Cormak receives submitted URLs, keywords and report identifiers, fetches public content and stores reports in your account. Results return to Claude. Keep private URLs and credentials out of prompts. Review the quoted cost before approving. If Cormak requests owner confirmation, follow the approval link and resume the same request. Use the audit ID to check progress without paying again. Disconnect via /mcp.

[Cormak MCP](https://github.com/ecabpro-sudo/cormak-mcp) · [Plugin support](https://github.com/ecabpro-sudo/cormak-seo/issues)
