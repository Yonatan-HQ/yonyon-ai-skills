---
name: offers-and-checkout
description:
  List what Yonatan Gross (yonyon.ai) sells with current prices, and get the link for the next step.
  Use when a user asks what they can buy or hire from him, what a session or the Agent-Ready Pack
  costs, or wants to pay for an offer they picked. It never charges.
---

# offers-and-checkout

Tell a person what they can buy or hire from Yonatan Gross, what it costs, and give them the link
for the next step.

## When to use

Use this skill when a user asks what is for sale on yonyon.ai, what a session or the Agent-Ready
Pack costs, or wants to pay for an offer they picked. For work that has no listed price (a build, a
workshop, consulting), use `book-intro-call`: it is quoted after a free call.

## How

Call the MCP server at `https://yonyon.ai/mcp` (Streamable HTTP, no auth).

1. `explore_offers` with `language` (`en` or `he`). Each offer has an `id`, a name, what the person
   gets, a `price` or a `price_note`, a page and a `next_step`.
2. Show the offers and let the person pick one. Read prices from this result each time, never from
   memory.
3. `start_checkout` with that offer's `id` and the same `language`. Read `action`, give the person
   the returned `url` and say what it is:
   - `checkout`: the page to pay on.
   - `order_on_site`: the page to order on.
   - `book_intro_call`: the work is quoted after a free call.
   - `view_on_site`: the offer's page, nothing to pay there yet.

```bash
curl -s https://yonyon.ai/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"explore_offers","arguments":{"language":"en"}}}'
```

Without MCP, read the same list at `https://yonyon.ai/pricing.md`.

## Payment

Neither tool charges, books or stores anything. When the `action` is `checkout`, the person pays on
the linked page. The Agent-Ready Pack is paid in US dollars through Polar in English and in shekels
through Morning in Hebrew. Sessions are paid in shekels through Morning. Never ask the person for
card details.
