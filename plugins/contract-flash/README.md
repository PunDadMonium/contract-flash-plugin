# Contract Flash

AI contract management for small businesses, run from Claude.

This plugin connects Claude to your Contract Flash workspace and adds three skills:

- **contract-questions**: answers questions about your contracts and quotes the clause.
- **renewals-and-deadlines**: shows what renews or ends soon and the last day to give notice.
- **draft-and-sign**: adds a contract, drafts a new one from an agreement you already have, and sends it for e-signature after you confirm.

## Setup

1. Install the plugin, then connect Contract Flash when Claude asks.
2. Sign in, or create a free account on the same screen. There are no API keys to copy.
3. Ask "Show me the Contract Flash sample contract", or add one of your own.

## Try asking

- "Show me the Contract Flash sample contract." Works before you add anything.
- "Which of my contracts renew in the next 90 days, and what is the last day to cancel each one?"
- "What does our agreement with Acme say about ending it early? Quote the clause."
- "Draft a new services agreement from the one we already have, then show me who will sign before you send it."

## What it can reach

The plugin runs no code on your computer. It talks only to `https://contractflash.com/api/mcp/v1`, with the permissions of your Contract Flash role. Privacy policy: https://contractflash.com/privacy. Support: support@contractflash.com.

Contract Flash organizes contracts. It does not give legal advice.
