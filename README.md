# Openmarket plugin

Search used and local listings on Facebook Marketplace, eBay and Vinted from
Cursor and Claude Code. Compare prices, read descriptions and browse photos without a
marketplace login or API key. Free with shared limits.

## What's included

- **MCP server:** `https://mcp.openmarket.io/mcp`. There is nothing to configure.
  Cursor reads it from `mcp.json` and Claude Code from `.mcp.json`. Keep the two
  files the same.
- **Skill:** `find-used-listings` tells the agent how to choose a marketplace,
  search and present the results.

## Install

- **Cursor:** install Openmarket from the [Cursor Marketplace](https://cursor.com/marketplace).
- **Claude Code:** `claude plugin marketplace add frens-app/openmarket-plugin`,
  then `claude plugin install openmarket@openmarket`.

## Try asking

- Find a used road bike under $400 on Facebook Marketplace near Austin.
- Search eBay in the UK for a Canon AE-1 under 200 pounds.
- Look on Vinted in France for a Patagonia fleece under 50 euros.

## Limits

Facebook Marketplace searches need a city, neighborhood, US address or
coordinates. eBay and Vinted searches cover one country. Distances are
approximate.

Openmarket is read-only. It can't message sellers, make offers or buy anything.
Every result links to the original listing. It is for personal shopping
research, not bulk collection.

[Website](https://openmarket.io/) · [Support](https://openmarket.io/about#support) ·
[Privacy](https://openmarket.io/privacy) · [Terms](https://openmarket.io/terms)

Openmarket is independent and is not affiliated with, endorsed by, or sponsored
by Meta Platforms, Inc., eBay Inc. or Vinted.
