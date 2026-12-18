# Awesome Kalshi Tools 🎯

> A curated list of trading bots, analytics platforms, APIs, alerts, and developer tools for [Kalshi](https://kalshi.com) — the CFTC-regulated US prediction market exchange.

Kalshi lets you trade USD-settled event contracts on politics, economics, weather, sports, and more. This list collects the growing ecosystem of third-party tools built on the Kalshi Trading API (REST, WebSocket, FIX).

Maintained with data from [Kalshi Catalog](https://kalshicatalog.com) — the most complete Kalshi tools directory (32+ tools tracked).

---

## Contents

- [Trading Bots](#trading-bots)
- [MCP Servers](#mcp-servers)
- [APIs & SDKs](#apis--sdks)
- [Analytics & Charts](#analytics--charts)
- [Alerts & Notifications](#alerts--notifications)
- [Arbitrage Tools](#arbitrage-tools)
- [Trading Terminals](#trading-terminals)
- [Dashboards & Trackers](#dashboards--trackers)
- [Tax & Reporting](#tax--reporting)
- [Learning Resources](#learning-resources)

---

## Trading Bots

Automated trading systems that execute strategies against the Kalshi Trading API.

- Browse the full list: [Kalshi Trading Bots →](https://kalshicatalog.com/kalshi-trading-bots)
- [Tickwise](https://tickwise.agiphi.com/) — no-code rule-based Kalshi automation with free paper simulation, post-only maker orders, daily loss limits, and official Kalshi OAuth 2.0 ([open-source](https://github.com/Agiphi-Inc/tickwise))
- Common strategies: market making, momentum on breaking news, weather model edges, arbitrage vs other prediction markets

**What to look for in a Kalshi bot:**
- Native Kalshi API support (REST + WebSocket for order book streaming)
- Demo environment support (Kalshi provides a sandbox at `demo-api.kalshi.co`)
- Rate limit handling — Kalshi enforces tiered rate limits per API key
- Risk controls: max position size, kill switches, drawdown limits

## MCP Servers

Model Context Protocol servers that let AI assistants (Claude, etc.) interact with Kalshi markets directly.

- [Kalshi MCP (sim.ai)](https://kalshicatalog.com/project/kalshi-mcp-sim) — Kalshi MCP integration hosted on sim.ai
- [Kalshi MCP (tsheil)](https://kalshicatalog.com/project/kalshi-mcp-tsheil) — open-source MCP server for Kalshi
- [MCP Server Kalshi (9crusher)](https://kalshicatalog.com/project/mcp-server-kalshi) — open-source MCP server implementation

MCP servers are the fastest-growing category in the Kalshi ecosystem — they let you query markets, check positions, and place orders through natural language via AI assistants.

## APIs & SDKs

Programmatic access to Kalshi markets and order management.

- Official API: REST + WebSocket + FIX — [docs.kalshi.com](https://docs.kalshi.com)
- Community SDKs in Python, TypeScript, and Go
- Full list: [Kalshi APIs & SDKs →](https://kalshicatalog.com/kalshi-apis-sdks)

**Quick start (Python):**

```python
# Kalshi API basic market fetch
import requests

BASE = "https://api.elections.kalshi.com/trade-api/v2"
markets = requests.get(f"{BASE}/markets", params={"limit": 10}).json()
for m in markets["markets"]:
    print(m["ticker"], m["title"], m["yes_bid"], m["yes_ask"])
```

## Analytics & Charts

Probability charts, volume analysis, and historical research for event contracts.

- Full list: [Kalshi Analytics Tools →](https://kalshicatalog.com/kalshi-analytics)
- Market data feeds: [Kalshi Market Data →](https://kalshicatalog.com/kalshi-market-data)

## Alerts & Notifications

Price move, large trade, and market event notifications via Telegram, Discord, email, and push.

- Full list: [Kalshi Alerts →](https://kalshicatalog.com/kalshi-alerts)

## Arbitrage Tools

Cross-market scanners for spreads between Kalshi and other prediction markets (Polymarket, betting exchanges).

- Full list: [Kalshi Arbitrage Tools →](https://kalshicatalog.com/kalshi-arbitrage)
- Related: [Polymarket Arbitrage Tools](https://www.polycatalog.io/polymarket-arbitrage-tools) for the other side of cross-market trades

## Trading Terminals

Professional execution interfaces with multi-market views and advanced order management.

- Full list: [Kalshi Trading Terminals →](https://kalshicatalog.com/kalshi-trading-terminals)

## Dashboards & Trackers

- [Dashboards →](https://kalshicatalog.com/kalshi-dashboards) — consolidated market views
- [Portfolio Trackers →](https://kalshicatalog.com/kalshi-portfolio-trackers) — PnL and position tracking
- [Trader Trackers →](https://kalshicatalog.com/kalshi-trader-trackers) — monitor top trader positioning

## Tax & Reporting

Kalshi trades are taxable events in the US. These tools turn a year of trades into filing-ready records.

- Full list: [Kalshi Tax & Reporting →](https://kalshicatalog.com/kalshi-tax-tools)

## Learning Resources

- [Kalshi Education & Guides →](https://kalshicatalog.com/kalshi-education)
- [Kalshi News & Research →](https://kalshicatalog.com/kalshi-news)
- [Top 15 Kalshi Tools →](https://kalshicatalog.com/top)

---

## Contributing

Know a Kalshi tool that's missing? [Submit it to Kalshi Catalog](https://kalshicatalog.com/submit) or open a PR on this list.

## Related Lists

- [Kalshi Catalog](https://kalshicatalog.com) — the full directory this list is based on
- [PolyCatalog](https://www.polycatalog.io) — the equivalent directory for Polymarket tools

---

*This list is not affiliated with Kalshi. Kalshi is a CFTC-regulated exchange; trading event contracts involves risk.*
