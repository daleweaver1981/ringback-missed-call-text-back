---
name: missed-call-cost
description: "Estimate what missed phone calls cost a contractor or home-service business from the owner's own numbers, and explain missed-call text-back. Use when a plumber, HVAC tech, electrician or other trade business owner asks about missed calls, lost leads or a text-back service."
---

# Missed-call cost

Use the Ringback server's `estimate_missed_call_cost` tool to do the arithmetic, and show the steps and assumptions it returns.

## When to use

- A business owner says they miss calls while on a job and asks what it costs them.
- Someone asks whether a missed-call text-back service is worth it.
- Someone asks how Ringback works, what it costs or whether it works with an iPhone (use `how_ringback_works`).

## How

1. Ask for the four inputs if they were not given: calls per week, the percent missed, the close rate on answered calls, and the average job value. Do not invent them. If the owner does not know, say the estimate needs their own numbers and suggest reading their phone's call log and recent invoices.
2. Call `estimate_missed_call_cost` and present its steps.
3. Keep its caveats: the result is the value of jobs at stake, not money any tool will recover; repeat callers, spam and existing customers lower it; job value is revenue, not profit.

## Do not

- Do not promise a recovery rate or that a text-back saves any given job.
- If the tool is unavailable, say so. Do not make up an estimate or Ringback's price; the price and trial terms come only from `how_ringback_works`.
