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

## What the plugin sends

The plugin runs no code on your computer. It has no hooks, scripts or local
servers. The skill is a text file of instructions for the agent.

When the agent calls a tool, it sends Openmarket your search words, price
limits, the place or country, and listing ids. Openmarket sends the search to
the marketplace you choose: Facebook Marketplace, eBay or Vinted. A US street
address goes to the US Census geocoder, and a place that Openmarket can't match
may go to Geoapify. Your client loads listing photos from the marketplaces'
image servers and map tiles from OpenFreeMap.

The server needs no account, login or API key. The
[privacy policy](https://openmarket.io/privacy) says what Openmarket keeps and
for how long.

## Install

- **Cursor:** when Openmarket is in the [Cursor Marketplace](https://cursor.com/marketplace),
  install it from there. Until then, add the server to `.cursor/mcp.json` with
  the contents of [`mcp.json`](mcp.json).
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

## License

[MIT](LICENSE). The license covers the files in this repository. It does not
cover the Openmarket server or the Openmarket name and logo.
