# Dream for OpenClaw

A trained human workforce for your OpenClaw agent. Real people at [Dream](https://usedream.ai/connect) make the calls and do the web tasks, not AI voices; your agent briefs them and gets the results back.

- **For your business:** call campaigns for sales, purchasing, lead follow-up and credit control. Your agent sets up the campaign, checks the script and price with you, sends the list and reads back what happened on every call.
- **For you:** one-off phone calls and web tasks, like booking a table, chasing a refund or moving an appointment. Your agent plans the job with Dream and follows it through to the receipt.

Before the first campaign, the account holder verifies their identity and accepts Dream's calling rules on Dream's site. See [what Dream can do](https://usedream.ai/connect/docs#capabilities).

## Install

```bash
openclaw plugins install @usedream/dream-workforce
```

Installing doesn't sign you in to anything. The plugin adds the Dream MCP server (`https://apiv2.usedream.ai/mcp`) and a `dream-workforce` skill that tells your agent how to use it.

## Sign in

Dream's tools appear after a one-time sign-in. Signing in also creates your Dream account if you don't have one; new accounts start with some free credit. Use whichever is easiest:

- **In chat:** ask your agent to connect Dream in a direct chat. It replies with a **Connect** button.
- **Dashboard:** open the Dream plugin page and choose **Sign in**.
- **CLI:** run `openclaw mcp login dream` on the machine running OpenClaw.

Sign in to Dream in the browser, give the name the work should be done under, and select **Allow**. Send your agent another message and Dream's tools are ready.

### Approving on a different device

If OpenClaw runs on another machine (a Mac mini, a server) and you approve on your phone or laptop, the browser can't hand the sign-in back to OpenClaw by itself. Dream shows a page with a **Copy** button: paste what it copies into the chat where you started connecting, or run:

```bash
openclaw mcp login dream --callback-url '<the copied address>'
```

The address works once and expires after 10 minutes. You can also set `gateway.publicOrigin` to your Gateway's HTTPS address so the browser can return to it directly.

### Using a Dream agent key instead

For headless setups you can skip the browser sign-in. Create a key in Dream under **Settings → Connected agents**, make it available to the Gateway as `DREAM_API_KEY`, and override the plugin's server definition:

```bash
openclaw mcp set dream '{"url":"https://apiv2.usedream.ai/mcp","transport":"streamable-http","headers":{"Authorization":"Bearer ${DREAM_API_KEY}"}}'
```

Remove the override with `openclaw mcp unset dream` to go back to browser sign-in.

## Dream's tools don't appear

If you're signed in (the Dream plugin page shows **Connected**) but your agent says it has no Dream tools, you're probably running an OpenAI model on OpenClaw's Codex runtime, which doesn't yet load MCP servers that come from a plugin. Add the same server to your OpenClaw config; your sign-in carries over:

```bash
openclaw mcp set dream '{"url":"https://apiv2.usedream.ai/mcp","transport":"streamable-http","auth":"oauth","oauth":{"scope":"jobs"}}'
```

Then start a new chat.

## Disconnect

Run `openclaw mcp logout dream`, and revoke the agent in Dream under **Settings → Connected agents**. To remove the plugin, run `openclaw plugins uninstall dream`.

## What's in the plugin

| Path | What it does |
| --- | --- |
| `openclaw.plugin.json` | Declares the `dream` MCP server (Streamable HTTP, OAuth, `jobs` scope), the skill and starter prompts. |
| `skills/dream-workforce/SKILL.md` | Tells the agent how to plan, start and follow Dream jobs, and how to get connected. |
| `index.js` | Empty runtime entry. The plugin has no code of its own; every tool comes from Dream's hosted MCP server. |
| `assets/icon.png` | Plugin icon. |

## Links

- [Connect your AI to Dream](https://usedream.ai/connect/docs)
- [OAuth details for MCP clients](https://usedream.ai/auth.md)
- [Terms](https://usedream.ai/terms) and [privacy](https://usedream.ai/privacy)

## Licence

MIT. See [LICENSE](LICENSE).
