# Ringback MCP server and Claude plugin

Ringback is missed-call text-back for contractors and home-service businesses (HVAC, plumbing, electrical and other trades). When a call to the business is missed, Ringback texts the caller from the business's own number, usually within seconds, so the job is not lost to the next contractor on the list.

This repository connects AI assistants to Ringback's remote MCP server and adds a skill for estimating what missed calls cost.

## MCP server

Remote, streamable HTTP, read-only: `https://ringback.0xpi.com/mcp`

Public tools (no sign-in):

- `estimate_missed_call_cost` does the arithmetic on your own numbers: calls per week x missed % x close rate x average job value, per week, month and year, with every step and assumption shown. It is an estimate of the value of jobs at stake from missed calls, not a prediction of what any tool will recover.
- `how_ringback_works` returns the facts about Ringback: how the text is sent, phone requirements (Android; iPhone options), what the owner sees, the price and the trial terms, and what Ringback does not do.

Account tools (need a personal Ringback access token, created by the business owner in Ringback under Settings, AI assistants, and sent as `Authorization: Bearer <token>`; they read only that business's own call and text log):

- `my_missed_calls` lists missed calls in a time range: when, the caller's number, whether a text-back went out (and its delivery status) or why not, and the lead's status.
- `my_texts_sent` lists texts the line sent in a time range, with delivery status, the median time from call to text-back and the wording of up to 50 recent texts.

## Install

Claude Code:

```
/plugin install ringback-missed-call-text-back --marketplace daleweaver1981/ringback-missed-call-text-back
```

On older Claude Code versions, run `/plugin marketplace add daleweaver1981/ringback-missed-call-text-back` first, then `/plugin install ringback-missed-call-text-back@ringback`.

Or add the server to any MCP client:

```json
{
  "mcpServers": {
    "ringback": { "type": "http", "url": "https://ringback.0xpi.com/mcp" }
  }
}
```

## Example prompts

- "I get about 40 calls a week and miss a quarter of them. My average job is $350 and I close 40%. What are missed calls costing me?"
- "How does Ringback text back from my own number? Does it work with an iPhone?"
- "With my Ringback token: which missed calls this week didn't get a text back, and why?"

## Facts and limits

- Texts are sent by an Android app on the phone the business line rings on, from that phone's SIM. No number port and no new number. The phone has to be on and have signal, and the mobile plan's terms and carrier spam filtering still apply.
- iPhone users can use the Ringback Mac helper (beta) or relay mode to a spare Android phone.
- Ringback does not answer calls, is not a phone system or call center, and does not connect to Jobber, Housecall Pro or ServiceTitan (it can send their booking link).
- Price: $17/month per business line or $170/year. Free trial: 7 days, with PayPal on file to start; nothing is charged during the trial, and cancelling before it ends costs nothing.

## Promotion in results

`how_ringback_works` and `estimate_missed_call_cost` link to Ringback pages (signup, setup guide, free calculator) on the site that sells Ringback, and the estimate shows how Ringback's price compares with one saved job. Links carry UTM tags (`utm_source=mcp`) so Ringback can count visits from MCP clients. There are no third-party affiliate links.

[Ringback](https://ringback.0xpi.com/?utm_source=github&utm_medium=referral&utm_campaign=ringback-202612-plugin-repo&utm_content=readme) is made by 0xpi (Dale Weaver, sole proprietor). Support and setup: [ringback.0xpi.com/help](https://ringback.0xpi.com/help?utm_source=github&utm_medium=referral&utm_campaign=ringback-202612-plugin-repo&utm_content=readme-help) · Privacy: https://ringback.0xpi.com/privacy

## License

MIT
