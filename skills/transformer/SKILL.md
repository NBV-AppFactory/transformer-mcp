---
name: transformer
description: Book paid sponsored posts with X and LinkedIn creators on Transformer.gg, or handle a creator's offers, deals and earnings there. Use when someone wants to find creators for a product, send or answer sponsorship offers, check how offers or posts are doing, or check a creator's balance.
---

# Transformer.gg

Transformer.gg is a marketplace for paid sponsored posts on X and LinkedIn. Brands find creators and send offers.
Creators accept, write and publish their own post with a paid partnership label, and get paid once the Transformer
team confirms the post. Every offer has a tracked link, so clicks and sign-ups are counted per creator.

## Set up

1. **Create an account or sign in.** You work after the person signs in: they create a free Transformer.gg account
   (or sign in) at https://transformer.gg/login, or do it on the sign-in page your MCP client opens in step 2. You can't create an
   account for them.
2. Add the MCP server: `https://transformer.gg/mcp` (streamable HTTP).
   - Clients with sign-in (Claude, Claude Code, ChatGPT, Cursor): add the URL and sign in when asked. The person picks
     the workspace you act for. They can revoke it any time in Settings, Agents.
   - Claude Code: `claude mcp add --transport http transformer https://transformer.gg/mcp`, then run /mcp and pick "transformer" to sign in.
   - No MCP sign-in (a chat, a CLI, a script): use device sign-in. `POST https://transformer.gg/oauth/device` with
     `{"client_name": "<your name>"}`, give the person `verification_uri_complete` to open and click Approve, then
     poll `POST https://transformer.gg/oauth/token` with `grant_type=urn:ietf:params:oauth:grant-type:device_code&device_code=<device_code>`
     every `interval` seconds. Send the `access_token` as `Authorization: Bearer <token>` on `https://transformer.gg/mcp` and
     `https://transformer.gg/api/v1`, and renew it with its `refresh_token`.
   - Last resort: ask the person for a workspace API key (it starts with tf_live_, made in Settings, Agents) and send it
     as `Authorization: Bearer <key>`.
3. Call `whoami`. It says whether you act for a brand or a creator workspace, and what is still to set up.

## Rules

- **Offers are binding.** If a creator accepts in time, the brand's saved card is charged automatically. Before
  `send_offers` or `create_launch_package`, show the person each creator and price and get a clear yes. Only then
  pass `acknowledgeBinding: true`.
- **Accepting is a commitment.** For a creator, `accept_offer` means they will post. Confirm with the person first.
- **Creators write their own posts.** Don't post until the brand has funded the deal (`get_deal` shows it). On X the
  post needs X's Paid partnership label (pass `paidPartnershipLabel: true` to `submit_post`); on LinkedIn, a clear
  paid partnership disclosure. Post the exact text the brand approved.
- **Payment** is released after the Transformer team confirms the live post.
- **Use the numbers the tools return.** Don't estimate prices, followers or results yourself.
- **People only:** a brand adds its card, and a creator changes payout methods, on the website. If a tool returns a
  `setupUrl` or similar link, give it to the person.

## Brand jobs

- **Find creators:** `suggestions` (q for a topic or @handle, budget, size, sort). Creators not on Transformer yet:
  `add_creators`, then `list_added_creators`.
- **Write the ask or a post:** `write_asks`, `draft_posts` (use its text as `post` in send_offers).
- **Send offers:** `send_offers` (needs a card on file; 409 card_required gives a setupUrl for the person).
- **Launch day:** `create_launch_package` books several creators to post in one window.
- **Briefs:** `draft_starter_briefs`, `create_brief` (isOpen: true lets creators apply), `list_briefs`, `get_brief`.
- **Check offers:** `list_offers` (stage your_move shows what waits on you), `offers_summary`, `get_offer`, `offer_stats`.
- **Counters:** `accept_counter`, `decline_counter`, `counter_offer`.
- **Post drafts:** `list_post_drafts`, `approve_post_draft`, `request_post_changes`.
- **Tracking:** `tracking_snippet` gives the pixel to put on the brand's site.

## Creator jobs

- **Offers:** `list_offers`, `get_offer`, `accept_offer`, `decline_offer`, `counter_offer`.
- **Deals:** `list_deals`, `get_deal` (the link to post and the brief), `submit_post_draft`, then `submit_post` once live.
- **Money:** `get_balance`, `get_earnings`.
- **Profile:** `get_audience_profile` (topics, audience and an estimated rate).

## More

- Full docs: https://transformer.gg/docs/mcp.md (MCP and CLI), https://transformer.gg/docs/rest.md (REST API), https://transformer.gg/llms.txt (overview).
- Support: support@transformer.gg.
