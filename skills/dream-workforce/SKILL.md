---
name: dream-workforce
description: "Hand phone calls and web tasks to Dream's trained human workforce: call campaigns for a business (sales, purchasing, lead follow-up, credit control) and one-off calls or web tasks for a person (bookings, refunds, appointments). Use when the user wants people rung or something done on a website on their behalf."
---

# Dream Workforce

Dream is a trained human workforce: real people, not AI voices, who make phone calls and do web tasks on the user's behalf. A business can run call campaigns (sales, purchasing, lead follow-up, credit control); a person can hand off a one-off call or web task (book a table, chase a refund, move an appointment). You bring the request; Dream briefs its people, they do the work and Dream reports back. Work takes minutes to hours because real people do it.

## If Dream isn't connected yet

Dream's tools (`plan_job`, `start_job`, `get_job` and the rest) only appear once the user has signed in to Dream. If they aren't available, don't try to do the task another way: tell the user Dream needs a one-time sign-in and offer to connect it.

- In a direct chat, start the connection for the `dream` MCP server so the user gets a **Connect** button.
- Or the owner can choose **Sign in** on the Dream plugin page in the OpenClaw dashboard, or run `openclaw mcp login dream` on the machine running OpenClaw.

Signing in also creates their Dream account if they don't have one, and new accounts start with some free credit. Dream asks for the name the work should be done under, then the user selects **Allow**.

If the user approves on a different device from the one running OpenClaw (for example on their phone), their browser can't hand the sign-in back automatically. Dream then shows a page with a **Copy** button: ask them to paste what it copies into this chat to finish connecting. If they see a "can't be reached" page instead, ask them to copy the full address from that page and paste it here.

After they've connected, ask them to send another message; Dream's tools are available from the next turn.

If the user has already signed in (the Dream plugin page shows **Connected**) and Dream's tools still aren't available, OpenClaw is probably running on its Codex runtime, which doesn't yet load MCP servers from plugins. Ask the owner to run this once on the machine running OpenClaw, then start a new chat:

```bash
openclaw mcp set dream '{"url":"https://apiv2.usedream.ai/mcp","transport":"streamable-http","auth":"oauth","oauth":{"scope":"jobs"}}'
```

## Plan and submit a job

Use `plan_job` to check that Dream can handle the request, estimate the cost and identify missing information. Confirm the requested outcome, relevant details and any limits with the user before calling `start_job`. Only pass details the user actually gave you. If the job may involve a merchant payment, get the user's spend limit and pass it as `spendUpTo`. Follow any approval link Dream returns rather than entering payment or sign-in details in chat.

## Run a call campaign for a business

When a business wants many people rung for one purpose, use Dream's campaign tools rather than one job per person: `set_up_campaign`, then `answer_campaign` until it is ready, check the script and price with the user, then `submit_batch` with the list. Before the first campaign, the account holder verifies their identity and accepts Dream's calling rules on Dream's site; Dream returns the link. Dream's tool instructions set out the calling rules, for example cold sales only to business contacts and invoice chasing only for limited companies, LLPs and plcs.

## Follow the job

Keep the returned job ID and use `get_job` to check the status. Respect its suggested check-back time. If Dream needs an answer, get it from the user and send it with `answer_job`. Report the final outcome and any evidence from the receipt; don't promise completion while the job is still in progress.

## Dream balance and refunds

Use `get_account_link` and give its link to the user. At their Dream account they sign in to view their balance, top up, manage automatic top-ups or request a refund of unspent paid balance to the original card. Promotional, referral and welcome credits are not refundable. Do not take a payment or request a refund on their behalf.
