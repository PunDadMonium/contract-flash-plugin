---
name: renewals-and-deadlines
description: Show which of the user's contracts in Contract Flash renew, end or need notice soon, with the last day to cancel each. Use when the user asks about contract renewals, notice deadlines, auto-renewals or expiring contracts.
---

# Check renewals and notice deadlines

1. Call `cf_list_deadlines` for what needs a decision, missed deadlines first. Use `cf_list_renewals` for contracts whose term ends within a set number of days.
2. Use the notice dates the tools return. Do not work them out from the end date.
3. List contracts by date, soonest first: contract, other party, renewal or end date, last day to give notice.
4. Show anything returned under `needs_review` separately and say its dates are not known.
5. Offer a reminder with `cf_create_reminder`, and confirm the contract and the email address first. If the plan does not include reminders, pass the message on.
