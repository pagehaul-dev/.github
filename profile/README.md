<p align="center">
  <a href="https://github.com/pagehaul-dev/pagehaul">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pagehaul-dev/pagehaul/main/assets/cover/pagehaul-cover-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pagehaul-dev/pagehaul/main/assets/cover/pagehaul-cover-light.svg" />
      <img src="https://raw.githubusercontent.com/pagehaul-dev/pagehaul/main/assets/cover/pagehaul-cover-light.svg" alt="PageHaul: self-hosted web scraper CLI and MCP server. Blocks private IPs, tries plain HTTP first, escalates to a TLS profile or headless browser only when needed." width="760" />
    </picture>
  </a>
</p>

<h1 align="center">Self-hosted web scraping for developers and AI agents.</h1>

<p align="center">
  Plain HTTP first, headless browser only when a page demands it. Outputs Markdown, HTML, and JSON locally under MIT with no cloud accounts or API keys.
</p>

<p align="center">
  <a href="https://github.com/pagehaul-dev/pagehaul"><strong>GitHub</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.npmjs.com/package/pagehaul"><strong>npm</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/pagehaul-dev/pagehaul/blob/main/docs/MCP.md"><strong>MCP Server</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/pagehaul-dev/pagehaul/blob/main/SECURITY.md"><strong>Security</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/pagehaul-dev/pagehaul/discussions"><strong>Discussions</strong></a>
</p>

<p align="center">Try it on Node.js 24+ without installing:</p>

```sh
npx -y pagehaul scrape https://example.com
```
```sh
npx -y pagehaul crawl https://example.com --crawl-depth=2 --crawl-max-pages=10
```

<p align="center">
  <img src="https://raw.githubusercontent.com/pagehaul-dev/.github/main/profile/assets/christmas-banner.svg" alt="" width="760" />
</p>

<p align="center">
  Merry Christmas from PageHaul. If you give the tool a try over the break, feel free to say hello in <a href="https://github.com/pagehaul-dev/pagehaul/discussions">Discussions</a>.
</p>

## What lives here

**[pagehaul](https://github.com/pagehaul-dev/pagehaul)** is a lightweight Node.js (`>= 24`) web scraper, resumable crawler (depth/page limits, streaming JSONL), HTTP server, and stdio MCP server (`pagehaul-mcp`) with 4-tier auto-escalation. It ships with 8 runtime dependencies as a pure npm package and runs on a $5 VPS, a laptop, or Android/Termux.

Defaults stay conservative: defense-in-depth SSRF checks across DNS, private IPs, and redirect hops; nonce-framed untrusted output for MCP agents; default-on `robots.txt` and `ai.txt` respect; and clear handling that stops when a page returns an access challenge. Releases ship from GitHub Actions with OIDC Trusted Publishing and Sigstore provenance.

## Trust & links

- **Security:** Report vulnerabilities privately via [GitHub Security Advisories](https://github.com/pagehaul-dev/pagehaul/security/advisories/new) (details and known limitations in [SECURITY.md](https://github.com/pagehaul-dev/pagehaul/blob/main/SECURITY.md); active time-boxed ignores tracked in [src/osv-scanner.toml](https://github.com/pagehaul-dev/pagehaul/blob/main/src/osv-scanner.toml) and [.trivyignore.yaml](https://github.com/pagehaul-dev/pagehaul/blob/main/.trivyignore.yaml)).
- **Issues & PRs:** Open an issue to discuss bugs or changes before sending a pull request ([CONTRIBUTING.md](https://github.com/pagehaul-dev/pagehaul/blob/main/CONTRIBUTING.md)). Follow releases in [CHANGELOG.md](https://github.com/pagehaul-dev/pagehaul/blob/main/CHANGELOG.md) or join [Discussions](https://github.com/pagehaul-dev/pagehaul/discussions).
- **License & Brand:** Code is MIT-licensed (provided as is, with no warranty). You are responsible for following target-site terms and applicable law. Logos and wordmarks are covered separately in [TRADEMARKS.md](https://github.com/pagehaul-dev/pagehaul/blob/main/TRADEMARKS.md). Official org for `pagehaul-dev/pagehaul`; not affiliated with `pagehaul.app`.
- **Community & Support:** [Code of Conduct](https://github.com/pagehaul-dev/pagehaul/blob/main/CODE_OF_CONDUCT.md) &nbsp;&middot;&nbsp; [Sponsor](https://github.com/sponsors/pandabuild)
