<p align="center">
  <a href="https://github.com/pagehaul-dev/pagehaul">
    <img src="https://raw.githubusercontent.com/pagehaul-dev/pagehaul/main/assets/og-card.png" alt="pagehaul — self-hosted web scraper CLI and MCP server for AI agents" width="760">
  </a>
</p>

<h3 align="center">Self-hosted web scraping for developers and AI agents.</h3>

<p align="center">
  Plain HTTP first. Headless browser only when a page demands it. No cloud, no API keys, MIT.
</p>

<p align="center">
  <a href="https://github.com/pagehaul-dev/pagehaul"><strong>GitHub</strong></a> ·
  <a href="https://www.npmjs.com/package/pagehaul"><strong>npm</strong></a> ·
  <a href="https://github.com/pagehaul-dev/pagehaul/blob/main/docs/MCP.md"><strong>MCP Server</strong></a> ·
  <a href="https://github.com/pagehaul-dev/pagehaul/blob/main/SECURITY.md"><strong>Security</strong></a> ·
  <a href="https://github.com/sponsors/pandabuild"><strong>Sponsor</strong></a>
</p>

```bash
npx -y pagehaul scrape [https://example.com](https://example.com)
```

### What lives here

**[pagehaul](https://github.com/pagehaul-dev/pagehaul)** is a lightweight Node.js (`>= 24`) web scraper, crawler, HTTP server, and stdio MCP server (`pagehaul-mcp`) with 4-tier auto-escalation. It packs 8 runtime dependencies as a pure npm package and runs comfortably on a $5 VPS, a laptop, or Android/Termux.

Built with conservative defaults: SSRF protection on every request and redirect hop, nonce-framed untrusted output for MCP agents, default-on `robots.txt` and `ai.txt` compliance, and honest CAPTCHA/WAF detection without bypasses. Releases ship from GitHub Actions with OIDC Trusted Publishing and Sigstore provenance.

### Trust & links

- **Security:** Report vulnerabilities privately via [GitHub Security Advisories](https://github.com/pagehaul-dev/pagehaul/security/advisories/new) (details in [SECURITY.md](https://github.com/pagehaul-dev/pagehaul/blob/main/SECURITY.md)).
- **Issues & PRs:** Open an issue to discuss bugs or changes before sending a pull request ([CONTRIBUTING.md](https://github.com/pagehaul-dev/pagehaul/blob/main/CONTRIBUTING.md)).
- **License & Brand:** Code is MIT-licensed; logos and wordmarks are covered separately in [TRADEMARKS.md](https://github.com/pagehaul-dev/pagehaul/blob/main/TRADEMARKS.md).
