# Simple Affiliate for Claude

Connect your Shopify store's [Simple Affiliate](https://simple-affiliate.com) program to Claude. Simple Affiliate is an affiliate program app for Shopify on the [Shopify App Store](https://apps.shopify.com/simple-affiliate), operated by SA Inc.

In Claude, you can check Overview, Analytics overview, and your Payouts, Link tracking, Products sold, Sales, and Sales (legacy) reports. You can look up affiliates and referrals, find out why an order was credited to an affiliate or why it wasn't, and review affiliate balances owed and payout settings. You can also check your program setup and setup checklist, and read every settings tab alongside your headless storefront, linked stores, product commissions, and affiliate groups.

Once you confirm in a Confirm card, Claude can change minimum payout, Dashboard, Email design, Email settings, Klaviyo settings, Referral, Signup, and Translations. It can also update your group automation flow, headless storefront, linked stores, product commissions, and affiliate groups, or approve, reject, suspend, and reactivate affiliates. When you want to add a new affiliate or assign a referral, Claude builds a prefilled Simple Affiliate Admin link so you can review the details and save them.

## What you need

- A Shopify store with [Simple Affiliate](https://apps.shopify.com/simple-affiliate) installed. It works on every plan, though some reports and settings need a paid or higher plan. If your plan doesn't include something, Claude tells you.
- A staff account on that store. Each connection signs in as you and links to one store.
- Claude Code, Cowork, or Claude on web, desktop, or mobile.

## What the plugin contains

- **One connector**, `simple-affiliate`, for the remote MCP server at `https://mcp.simple-affiliate.com/mcp` operated by SA Inc. Sign-in uses OAuth, so it doesn't store a password or API key.
- **Four skills**:
  - `get-started` checks your connection and suggests starter prompts.
  - `reports` reads Overview, Analytics overview, your reports, and balances owed.
  - `affiliates` looks up affiliates and referrals, explains order attribution, and prepares new affiliates or referral assignments. After you confirm, it can approve, reject, suspend, or reactivate affiliates.
  - `settings` reads settings, headless storefront, linked stores, product commissions, and affiliate groups, and updates them after you confirm.

Nothing runs on your computer. The plugin doesn't include local programs, scripts, or hooks, and data goes only to `mcp.simple-affiliate.com`.

## Connect

1. Add the plugin to Claude. In Claude Code, run:

   ```text
   /plugin marketplace add sa-incorporated/simple-affiliate-claude-plugin
   /plugin install simple-affiliate@simple-affiliate
   ```

2. Set up the Simple Affiliate connector. Open the plugin's **Connectors** tab on claude.ai or the desktop app. In Claude Code, run `/mcp`, choose `simple-affiliate`, and sign in.
3. Enter your store address, like `your-store.myshopify.com`.
4. Approve the connection in Shopify Admin, where you'll see both the assistant and your store.
5. Ask Claude: "Help me get started with Simple Affiliate."

## What you can ask

- "Is my affiliate program set up correctly?"
- "How have my affiliates performed over the last 90 days?"
- "How much do I owe affiliates, and who can't be paid?"
- "Why didn't order 1001 get credited to an affiliate?"
- "Raise the VIP group's commission to 15%."
- "Show me the Products sold report from the last 90 days."

## You confirm before settings change

Claude can't change your store settings on its own. It shows a Confirm card first, and your changes don't save until you click **Confirm**. If you don't confirm within 10 minutes, the card expires.

When you ask to add an affiliate or assign a referral, Claude gives you a prefilled link to that page in Simple Affiliate Admin. You review the details there and save them yourself.

## No money moves from Claude

Claude can't trigger payouts, edit payout methods, or pay affiliates. You can check balances and payout settings in Claude, while running payouts in Simple Affiliate Admin. Minimum payout is the only payout setting Claude can change, and only after you confirm.

## Where the Confirm card appears

You'll see the Confirm card on the web and in the Claude apps. Terminal sessions in Claude Code can't show the card, so handle those updates in Simple Affiliate Admin instead.

## Privacy and data

For the connected store, the connector only returns data that's visible in your Simple Affiliate Admin. It never returns affiliate bank or payout accounts, store-link pairing codes, or your Klaviyo key. Claude receives the affiliate program data needed to answer your requests. Read the [privacy policy](https://simple-affiliate.com/pages/privacy-policy).

## Disconnect

In Simple Affiliate, open **Settings > Integrations**, look for **AI assistant connections**, and click **Revoke**. You can also disconnect the connector in Claude. If you uninstall Simple Affiliate, every connection stops.

## Support

Reach support at <https://simple-affiliate.com/pages/contact>. You can also view the [terms of service](https://simple-affiliate.com/pages/terms-and-conditions).
