---
name: weekly-loyalty-report
description: "Build a weekly loyalty report for a VEXiON cards business: transactions, stamps and points given, rewards redeemed, new customers and wallet installs, and push notifications sent, compared with the week before. Use when the user asks how the loyalty program did this week or last week, wants a weekly summary for the owner, or asks to compare two weeks."
---

# Weekly loyalty report

Who it is for: the owner or manager of a cafe, restaurant, shop or salon that runs its loyalty cards on VEXiON. The job: one short, correct report of the last week, compared with the week before.

This skill only reads. It never changes data and never sends anything.

## Before you start

- This skill needs the VEXiON cards connector (tools such as `get_account_overview`). If those tools are not available, tell the user to connect VEXiON cards (in Claude: the plugin's Connectors tab; in Claude Code: `/mcp`) and sign in with their VEXiON account. Then stop.
- If `select_organization` is the only VEXiON tool, ask the user which business to use, call it, and continue in the next message.
- If `list_businesses` is available, call it. If it shows more than one business, ask which one, and pass its `organization_id` to every call.
- `areas` in `list_businesses` says what this connection may do in the chosen business: `none`, `read`, `write` or `send`. Before you read an area (`cards`, `customers`, `transactions`, `locations`, `notifications`), check that it is not `none`. If it is, leave that part out and say which part is missing.
- Use only ids that a VEXiON tool returned in this conversation. Never guess an id.

## Steps

1. Call `get_account_overview`. Note the business name, the cards (id, name, type) and the locations. For each card of type `reward`, call `get_card` once: `mechanics.redemption_mode` `cashback` is a cashback card, `product` is a points card.
2. Pick the period. Default: the last full week, Monday to Sunday, and the week before it. If the user names other dates, use those. Write the dates in the report.
3. Pick the timezone. The report tools use Europe/Bratislava when `timezone` is not given. If the user or the business is in another timezone, pass it as `timezone`. Name the timezone in the report.
4. Transactions: call `summarize_transactions` once for both weeks: `from` = first day of the earlier week, `to` = last day of the later week, `group_by` = `["week", "card"]`. If the business has more than one location and the user asks about stores, use `["week", "location"]` instead. The `week` group always starts on a Monday. If the user names periods that do not run Monday to Sunday, call `summarize_transactions` once per period with `group_by` = `["card"]` instead.
5. New customers: call `summarize_customers` once per week (two calls), each with `group_by` = `["card", "status"]`. New customers of a card = the sum of its groups. Installed in a wallet = its group with status `installed`. The status is today's status of the customers who signed up that week.
6. Notifications: call `list_notifications` with `limit` = 100. Keep the ones whose time falls in the two weeks, with their status and delivery counters. If the oldest row is still inside the two weeks and `has_more` is true, read the next page.
7. Write the report (format below).

## Read the numbers correctly

- Given = `by_action.award.value_sum_by_unit` of each card: stamps on a stamp card, points on a points card. On a cashback card, label the number "cashback points" and do not convert it to money. Never add stamps and points together, and never add cashback points to other points, also not in a total row.
- Redeemed = `by_action.redeem.transactions` (how many redemptions). Add the stamps or points used from `by_action.redeem.value_sum_by_unit` only when it has `stamps` or `points`. A coupon or a reward redemption has no stamps or points. On a cashback card, label points used as cashback points too.
- Gift card loads and uses are money: read them from `value_minor_sum_by_currency` and divide by 100.
- Money is in minor units (cents) in `amount_minor_sum_by_currency`, kept per currency. Divide by 100 and show the currency code from the result. Never assume a currency. This sum is the bill total on the rows and can include gift card loads.
- A reversal row subtracts from the sums on the day it was recorded.
- `unique_customers` of the groups do not add up to the total. Use the total from `totals`.
- If a result says `truncated`, the numbers are incomplete. Call again with the same arguments and `continue_after` set to `next_cursor`, then add the counts. If `truncated_reason` is `rate_limited`, or a call is refused because of the rate limit, do not call again now: report what you have, mark it as partial, and tell the user to ask again in a minute.
- Report only numbers that a tool returned. Never estimate or fill a gap.

## Report format

Start with one line: business name, the two date ranges, the timezone.

Then a table, one row per card:

| Card | Transactions (this week / last week) | Given (stamps or points) | Redeemed | New customers | Installed in a wallet |

Then up to three short observations, facts only. Do not explain why a number is what it is unless a tool said so. Example: "Coffee card transactions up 18 % on the week before". Add the notifications sent in the week with their delivery result. End with one optional next step the user can ask for, for example "Find customers who did not come back this month".

Rules for the text:
- Write in the user's language.
- The report tools return counts only. Do not look up or show customer names in this report.
- Call the people "customers" (people who added the card). Do not call them members.
- Do not mention VEXiON plans or prices.
