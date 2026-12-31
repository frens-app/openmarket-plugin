---
name: find-used-listings
description: "Search used and local listings on Facebook Marketplace, eBay or Vinted with Openmarket. Use when the user wants to find items for sale, compare asking prices or browse nearby listings on these marketplaces."
---

1. Choose the marketplace. Use Facebook Marketplace for a local search. Use eBay or Vinted when the user names one, or wants an item shipped.
2. A Facebook Marketplace search needs a city, neighborhood, US address or coordinates. Ask for the place if the user gave none. You do not need a user's exact address or location. For eBay or Vinted, ask for the country if it is unknown and never substitute a different one.
3. Call `search_listings` with the item, the place or country, and any price limits. If the user gave no radius, say which radius the search used.
4. Rank the candidates. Call `get_listings` with up to five ids and the `search_id` for descriptions, photos, distances and public seller ratings.
5. Show a short list with prices, linked titles and locations. Where the client supports it, call `show_listings` once for photo cards.

Rules:

- Show a distance only when the result has one. Distances use approximate published points, not pickup addresses.
- Say that eBay and Vinted results cover the whole country.
- Show eBay and Vinted prices apart from shipping and fees. Call a missing shipping cost unknown, not free.
- Openmarket cannot message sellers, make offers, buy or use a marketplace account. Send the user to the listing link for those.
