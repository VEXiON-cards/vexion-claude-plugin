---
name: card-setup-check
description: "Check how the loyalty cards of a VEXiON cards business are set up and list what to fix: cards that are not active at any location, draft or paused cards, missing terms of use, cards near their issue limit, and a low wallet install rate. Use when the user asks if their cards are set up right, before a launch or a campaign, or why customers cannot find or add a card."
---

# Card setup check

Who it is for: the owner of a cafe, restaurant, shop or salon who wants to know that their loyalty cards work before customers see them. The job: one table of what is fine and what to fix.

This skill reads first. It changes a card or a location only after the user says yes to a described change.

## Before you start

- This skill needs the VEXiON cards connector (tools such as `get_account_overview`). If those tools are not available, tell the user to connect VEXiON cards (in Claude: the plugin's Connectors tab; in Claude Code: `/mcp`) and sign in with their VEXiON account. Then stop.
- If `select_organization` is the only VEXiON tool, ask the user which business to use, call it, and continue in the next message.
- If `list_businesses` is available, call it. If it shows more than one business, ask which one, and pass its `organization_id` to every call.
- `areas` in `list_businesses` says what this connection may do in the chosen business: `none`, `read`, `write` or `send`. Before you read an area (`cards`, `customers`, `transactions`, `locations`, `notifications`), check that it is not `none`. If it is, leave that part out and say which part is missing.
- Use only ids that a VEXiON tool returned in this conversation. Never guess an id.

## Steps

1. Call `get_account_overview` for the cards and locations.
2. Call `list_locations` with `limit` = 100. Each location has `enabled_card_ids`: the cards that can be issued and scanned there.
3. For each card that is not archived, call `get_card` (at most 10 cards; if there are more, ask which ones to check).
4. Call `summarize_customers` for the last 30 days with `group_by` = `["card", "status"]` to see how many new customers installed the card in a wallet.

## What to check on each card

| Check | Finding |
|---|---|
| `status` is `draft` or `paused` | Customers cannot sign up. Say so; ask if that is intended. |
| The card is in no location's `enabled_card_ids` | It cannot be issued or scanned at any store. A gift card sold only online may not need a store: ask. |
| `terms_of_use.enabled` is false, or its `text` is empty | Suggest adding terms. |
| `issue_limit` is set and `issued_count` is close to it | New sign-ups stop at the limit. |
| `image_generation.status` is `failed` | The card design needs a new image in the dashboard. |
| At least 10 new customers in 30 days, and fewer than half have status `installed` | Many customers did not add the card to Apple Wallet or Google Wallet. Suggest showing the sign-up link or QR code at the counter. |
| `languages_supported` | Note the languages. Labels in an added language may need translation in the dashboard. |

Archived cards are left out unless the user asks for them.

## Report format

One table: card name, type, status, active at which locations, findings. Then a short list of suggested fixes, most important first. Say "No problems found" for a card with no findings.

## Fixes, only when the user asks

- Check first that the tool is in your tool list and that `list_businesses` shows `cards` = `write` (for a card) or `locations` = `write` (for a location) for this business. If not, say that this connection cannot make the change, and how to change that: in VEXiON, Settings, Developer, AI assistants, Change access, then start a new chat. The user can also make the change in the VEXiON dashboard.
- Show exactly what will change and ask for a yes before any write.
- A change to a card (`update_card`) or a location (`update_location`) appears on every pass already installed. Say this before asking.
- To make a card active at a location: read the location's current `enabled_card_ids`, add the card, and send the complete list in `update_location`. A card left out of that list is removed from the location.
- Gift card and membership settings, the sign-up form and translations are changed in the VEXiON dashboard, not here. Say where: open the card, Edit Card.
- Creating a new card (`create_card`) makes it live at once. Only do it when the user asks for a new card, and confirm the details first. If the call fails or times out, call `list_cards` and check whether the card exists before you try again: a retry creates a second live card.

Do not mention VEXiON plans or prices.
