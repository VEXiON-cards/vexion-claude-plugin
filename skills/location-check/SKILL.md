---
name: location-check
description: "Check each store location of a VEXiON cards business: address and map pin, the near-store message customers get on their phone, the till connection and the team. Use when the user asks to check or fix a store location, the near-store (geo) notification, or a wrong address."
---

# Location check

Who it is for: the owner of one or more stores with VEXiON loyalty cards. The job: see per store what customers get, and fix the store details that are wrong.

This skill reads first. It changes a location only after the user says yes to a described change.

## Before you start

- This skill needs the VEXiON cards connector (tools such as `get_account_overview`). If those tools are not available, tell the user to connect VEXiON cards (in Claude: the plugin's Connectors tab; in Claude Code: `/mcp`) and sign in with their VEXiON account. Then stop.
- If `select_organization` is the only VEXiON tool, ask the user which business to use, call it, and continue in the next message.
- If `list_businesses` is available, call it. If it shows more than one business, ask which one, and pass its `organization_id` to every call.
- `areas` in `list_businesses` says what this connection may do in the chosen business: `none`, `read`, `write` or `send`. Before you read an area (`cards`, `customers`, `transactions`, `locations`, `notifications`), check that it is not `none`. If it is, leave that part out and say which part is missing.
- Use only ids that a VEXiON tool returned in this conversation. Never guess an id.

## Steps

1. Call `list_locations` with `limit` = 100. Each row has the address, map position, near-store message, active cards, till connection and team.
2. Call `get_account_overview` for the card names that go with `enabled_card_ids`.

## What to check on each location

| Check | Finding |
|---|---|
| `address` is empty | Customers and wallet apps cannot show where the store is. |
| `coordinates` is null | The near-store notification cannot work without a map position. |
| `geo_message` is empty, or `geo_message_enabled` is false | Customers near the store get no reminder. Suggest a short message. |
| `enabled_card_ids` is empty | No card can be issued or scanned at this store. |
| `is_active` is false | The location is switched off. |
| `pos_connected` | Report whether a till is connected. Information only. |
| `team_members` | Report how many people work there and their roles. Information only. |

Opening hours are not stored in VEXiON. If the user asks about them, say so.

## Report format

One table: location name, address, map pin yes or no, near-store message on or off, cards active there, till connected yes or no, findings. Then the suggested fixes, most important first.

## Fixes, only when the user asks

- Check first that `update_location` is in your tool list and that `list_businesses` shows `locations` = `write` for this business. If not, say that this connection cannot change locations, and how to change that: in VEXiON, Settings, Developer, AI assistants, Change access, then start a new chat. The user can also make the change in the VEXiON dashboard.
- Show exactly what will change and ask for a yes before calling `update_location`. Send only the fields that change.
- The change appears on the wallet passes of the cards at that location.
- Near-store message: up to 500 characters. Set `geo_message` and `geo_message_enabled: true` together, or customers do not see it.
- Address: sent without `coordinates`, VEXiON finds the map position from the address. Sent coordinates without an address move only the pin.
- Cards: `enabled_card_ids` is the complete list after the change. Read the current list first and send the full new list. A card left out is removed from the store and can no longer be scanned there. Say this before asking.

Do not mention VEXiON plans or prices.
