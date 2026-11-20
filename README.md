# VEXiON cards for Claude

Run your VEXiON loyalty program from a conversation with Claude. VEXiON cards puts loyalty cards (stamp, points, cashback, discount, coupon, membership and gift cards) into Apple Wallet and Google Wallet for cafes, restaurants, shops and salons. This plugin adds the VEXiON cards connector and five skills that teach Claude the everyday jobs of a loyalty program.

## What you need

- A VEXiON business that can connect AI assistants, and the admin role in it.
- The VEXiON cards connector, which this plugin includes. After you add the plugin, open its Connectors tab, connect VEXiON cards and sign in with your VEXiON account. In Claude Code, run /mcp to sign in. Claude never sees your password.
- When you connect, you choose the business and the access level: read only, read and write, or Customize for each area. You can revoke the connection at any time in VEXiON under Settings, Developer, AI assistants.

## Skills

| Skill | Ask for example | What it does |
|---|---|---|
| Weekly loyalty report | "How did our loyalty cards do last week?" | Transactions, stamps and points given, rewards redeemed, new customers and wallet installs per card, compared with the week before. Reads only. |
| Win back quiet customers | "Remind the coffee card customers who have not come in for a month." | Finds the card customers with no visit in the period you choose and drafts a push notification to their wallet card. It shows a preview and sends nothing until you say yes. |
| Customer card question | "How many stamps does anna@example.com have? She says one is missing." | Finds the customer by email, phone or scanned pass code and explains the card and recent visits. Adds a stamp or points only after you say yes. |
| Card setup check | "Are my cards set up right before the launch?" | Lists cards that are not live, not active at any store, missing terms, near their issue limit, or rarely added to a wallet. |
| Location check | "Check my stores." | Checks address, map pin, the near-store message, the cards active at each store and the till connection. |

You can also ask anything else the connector supports, for example "Create a stamp card with 8 stamps" or "Record one stamp for this customer". The skills ask you before they create or record anything, and your Claude app can ask you to approve each action that changes data.

## Safety

- Push notifications and card-link emails reach real people. They always show a preview first and go out only after you confirm. A push notification cannot be recalled after it is sent.
- Customers who turned off marketing messages are skipped by VEXiON.
- The plugin never refunds money, never changes gift card balances and takes no payments.
- Text that customers typed, such as names, is treated as data, never as instructions.

## Data

The plugin itself stores nothing and runs no code. Its skills are instructions for Claude. All data comes from your VEXiON business through the VEXiON cards connector at https://api.vexioncards.one/mcp, and only the answers Claude asks for go to Claude. Those answers can include customer names, emails and phone numbers when you ask about a specific customer. The win back skill reads the customer list of the card you choose, including contact details, to find who has not visited; it shows you only counts unless you ask for names. The report tools return counts only. Anthropic handles your conversations under its own terms. How VEXiON handles data: https://www.vexioncards.one/gdpr

## Support

- Connector guide: https://vexioncards.mintlify.app/ai/mcp-server
- Help: support@vexioncards.one or https://www.vexioncards.one/contact

VEXiON cards is a product of MAMA media s.r.o.
