# Facebook Messenger AI appointment setter: what CloseBot charges per message, which plan fits your DM volume, and what to check before you connect your Page

CloseBot's entry point is a free plan with 100 messages a month, and every message past that costs $0.08. Paid Business plans are sold by message ceiling instead of by seat or by lead, and the Agency plan bills per message at a rate CloseBot's own pages have quoted as both $0.006 and $0.012. That billing model, more than any feature list, decides whether a Messenger setter is a $10 habit or a $200 line item for your Page.

Below: every plan CloseBot currently publishes, the three costs that sit outside the plan price, what the largest published dataset says about when Messenger leads actually book, and the questions to ask before you hand over your Page.

> **Quick pick:** start on the free plan, measure your real message volume for two weeks, then buy a Business ceiling sized to that number. Agencies reselling to clients skip straight to Agency.
> 👉 [Check CloseBot's current plan pricing and message ceilings](https://app.closebot.com/a?fpr=li87)

## Every CloseBot plan, side by side

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Custom agent, full builder access; some advanced job-flow actions locked | $0, then **$0.08 per message** over 100 | Monthly, 100 messages included | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500 messages included on any paid tier; raising the ceiling lowers your per-message rate; overage billed at 2x your rate from a wallet | Scales with the ceiling you choose; no single list price | Monthly, ceiling adjustable | [See Business plan pricing](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Up to 100k AI replies, white-label client portal, re-bill all costs to clients, unlimited team seats, unlimited training uploads, 50+ templates, 24/7 human support | **$0.006 to $0.012 per message** | Monthly, wallet top-up | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Prices are in US dollars. The two agency figures aren't a typo on my part: CloseBot's documentation states $0.006 per message while its plans page states a flat $0.012 that agencies re-bill. Confirm which applies to your account before you build a margin on top of it.

### The billing details that change your total

| Detail | How it actually works |
| --- | --- |
| **What counts as a message** | One message equals one segment. Switch on the Agent Node with unlimited tools and you move to token billing, where a single reply can consume several segments. |
| **Overage** | Free plan: $0.08 per message past 100. Business plans: double your plan's rate, drawn from a wallet you top up. |
| **AI provider costs** | Not included. Version 2 requires your own OpenAI or Anthropic API key, and you pay those bills directly. |
| **Knowledge storage** | Billed on the text size of what you upload. CloseBot notes that 1MB of text is roughly 1,000 pages. |
| **Seats** | Unlimited team seats on the tiers that list them, so adding a human to review conversations doesn't add a line item. |

That second row is the one most reviews skip. A CloseBot subscription buys you the orchestration layer, not the intelligence. Your token spend with OpenAI or Anthropic runs alongside it and scales with how long and how tool-heavy your conversations get.

## Do you need a setter answering Messenger at 2am?

If your leads resemble the ones in the biggest published sample, yes. Setor AI publishes dashboard figures covering 48 accounts over 90 days to 2 November 2026: 5,078 booked calls, of which **68.8% were booked outside weekday 9:00 to 17:00**. Weekends carried 31.6% of bookings, 706 calls were booked between 22:00 and 7:00, and Sunday was the strongest day at 915 bookings against 588 on Thursday. These are vendor-reported numbers from a competitor's own dashboard, not an audit, but they are the most specific public answer to the "is 24/7 just marketing" question.

The same dataset puts a number on why Messenger deserves its own setup rather than a shared inbox afterthought: 34% of Setor's booked calls came from Messenger.

So the honest framing for a small business is not whether you can afford round-the-clock coverage. It's whether your Page can absorb a Sunday night message at all, because two out of three bookings in that sample arrived when a 9-to-5 team is offline.

## What a Messenger conversation that ends in a booking looks like

Setor reports a median of **24 messages** in a conversation that books, 14 of them from the lead, with a median 4.4 hours from first message to booked time and one in four conversations landing a slot within 54 minutes. Median first response was 2 minutes 24 seconds, with 88.2% of replies inside five minutes.

Two things follow. A keyword bot that fires a Calendly link and stops cannot carry 24 messages, and any setter you buy needs memory of the thread plus the ability to answer objections in the middle of a booking flow.

This is also where CloseBot's pricing cuts both ways. CloseBot is built on Personas and Job Flows, with an Agent Node that can call tools, and reviewers on G2 single out open-API integrations as the reason it fits unusual stacks. That flexibility is what lets you build a real qualifying conversation instead of a reply tree. It also means the long conversations that book meetings are the ones you pay the most for, because every agent message is a billable segment.

## The real monthly cost at 100, 300 and 1,000 conversations

Setor's median implies roughly 10 outbound agent messages per booked conversation (24 total, 14 from the lead). Use that as a rough conversion and the free plan's overage rate gets uncomfortable fast.

| Conversations per month | Est. agent messages | Free-plan overage | Agency rate |
| --- | --- | --- | --- |
| 100 | ~1,000 | $72 | $6 to $12 |
| 300 | ~3,000 | $232 | $18 to $36 |
| 1,000 | ~10,000 | $792 | $60 to $120 |

CloseBot message fees only. Your OpenAI or Anthropic bill sits on top of every row.

The gap between columns three and four is the useful part. **$0.08 is the most expensive per-message rate CloseBot publishes**, six to thirteen times the agency rate, and it exists to push volume users onto a paid ceiling. If your Page handles more than a couple of hundred conversations a month, the free plan is a testing tier, not a budget option.

Where does that leave per-lead pricing? LeadSetter charges $39, $99 and $199 a month for 200, 500 and 2,000 leads, with overage at $0.10, $0.08 and $0.05. Per lead, that's $0.195, $0.198 and $0.0995, so the real step change is the jump to the $199 tier. At 300 conversations a month, LeadSetter's $99 plan covers you with room to spare, while CloseBot's free-plan overage alone would run $232 before token costs. At 1,000 conversations, the comparison flips toward whatever Business ceiling CloseBot quotes you, because bulk message pricing is where it competes. Ask for that quote with your actual message count, not your lead count, and compare it against $199 plus overage.

## Messenger specifics worth confirming before you pay

CloseBot's public plans and documentation pages describe the agent builder, the billing model and the agency white-label program. They don't publish a channel matrix or a calendar integration list on those pages, so three things are worth a support ticket rather than an assumption:

1. **Does the Facebook Page connect through Meta's official API, with no password sharing?** Cloziq states plainly that it is a Meta Tech Provider, connects through the official API, encrypts conversations in transit and at rest, and signs a DPA before the account goes live. That's the standard to hold any vendor to, including CloseBot. Ask for the same four answers in writing.
2. **Does the booking happen inside the Messenger thread, or does the agent hand off a link?** This is where a paid calendar plan can become a hidden second subscription. Setor, for example, only books inside the conversation through Calendly if you're on a paid Calendly plan; on the free plan it sends a link instead. If your calendar is Calendly free tier, expect the same class of limitation anywhere.
3. **Which calendars and which actions?** Botista needs Google Calendar connected before it can offer slots at all. CloseBot's Agent Node and open-API approach suggests booking is something you configure rather than switch on, which is fine if you or your integrator enjoy that, and a week of work if you don't.

👉 [Compare CloseBot's plans before you connect your Page](https://app.closebot.com/a?fpr=li87)

## Who should not buy CloseBot

Three cases where the answer is a smaller tool or no tool.

**You get a handful of DMs a week.** Botista starts at $10 a month with a free tier of 50 AI credits and does Messenger only, which is a better fit for a salon or a single clinic than a message-metered builder. Cloziq advertises itself as free for Messenger work. Either is a cheaper place to find out whether Messenger booking moves your revenue at all.

**You only need FAQ answers.** Opening hours, location, pricing, service duration. A keyword-light agent that answers from your own documents is enough, and you don't need job flows, personas or an API key.

**You don't have a clean offer and follow-up process yet.** The most useful criticism on CloseBot's G2 page comes from an agency user: tools like this are easy to overestimate when the pipeline, messaging and follow-up logic behind them are sloppy, because the AI just scales the sloppiness faster. If your qualification criteria live in someone's head, fix that first. The same reviewer notes the V2 rollout strained support and that V1 Classic support was retired, which is worth knowing if you're migrating mid-quarter.

Trustpilot reviews are few and split: praise for what CloseBot does inside GoHighLevel stacks, complaints about complexity, shifting features and slow support responses. Read them as a signal about onboarding effort, not about output quality.

## Picking a plan by volume

Under 100 conversations a month: free plan, $0, and budget $0.08 per message if you overshoot. Treat it as a two-week measurement exercise, then decide.

100 to 500 conversations a month: a Business ceiling sized to your measured message count. Get the quote for that specific ceiling and set it against LeadSetter's $99 or $199 tier before you commit, since that's the range where per-message and per-lead pricing cross.

Multiple clients under one roof: Agency, at $0.006 to $0.012 per message with white-label portals and full re-billing. Confirm the per-message rate in writing first, then set your client markup.

Two things to settle before any card gets entered: whether you can change your ceiling or cancel month to month, and what happens to your wallet balance if you downgrade. CloseBot's overage comes out of a prepaid wallet, so an unused balance is a real question, not a hypothetical one.

👉 [Pick your CloseBot plan and check the current message ceilings](https://app.closebot.com/a?fpr=li87)
