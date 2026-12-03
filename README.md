# Resell AI Agents: What It Really Costs, What You Can Charge, and Where CloseBot's Agency Plan Fits (Plan Comparison + Markup Math)

Agents sell for $300 to $5,000 a month per client, and the platform underneath them can cost $799 a year for ten client licenses or $0.012 per message. Both figures come from vendors selling the same category of product, and the gap between them decides whether your first year of reselling AI agents makes money or barely covers the subscription.

This walks through the money first, then the platform choice, then the delivery work that only appears after someone has signed. CloseBot supplies most of the concrete numbers here because its billing model, a plan fee plus a per-message rate you re-bill plus your own model costs, is the part most reseller guides leave out.

> **Short version.** If your clients run on a CRM and what they'll pay for is booked appointments, CloseBot's Agency plan is built for that shape of work: white-label client portal, your markup on every message, $0.012 per message on your side. If you'd rather have one fixed annual bill and ten seats to fill, an annual license such as Robofy's $799/year is easier to forecast. 👉 [Check the current CloseBot plans and rates](https://closebot.com/plans?fpr=li87) before you read the rest.

## CloseBot's three plans and what each one costs you

CloseBot sells a free tier, a Business tier for companies running agents on themselves, and an Agency tier for people who build for clients and re-bill them. Only the Agency tier exposes re-billing and the white-label portal.

| Plan | Who it's for | What you pay CloseBot | Message billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing an agent, or running one for your own small business | $0, no commitment | 100 messages a month included, then $0.08 per message | [Open a free CloseBot account](https://app.closebot.com/a?fpr=li87) |
| **Business** | You use agents inside your own company, not for clients | Paid plan fee, which unlocks everything the free plan locks | No extra per-message charge | [See the Business plan](https://closebot.com/plans?fpr=li87) |
| **Agency** | You build for clients and want margin on every conversation | Paid plan fee plus **$0.012 per message**, which you re-bill at your own markup | Client wallets top up and pay into your Stripe account; your wallet pays CloseBot | [See the Agency plan](https://closebot.com/plans?fpr=li87) |

Three things that table can't carry. The monthly plan fee for Business and Agency is published on the plans page, so read it there rather than trusting a figure in a blog post, this one included. Every paid plan comes with a **7-day trial**, and CloseBot states plainly that **there are no refunds**, which makes the trial your only risk-free window. And the Agency tier is the only one where a client's wallet pays you directly, with the marked-up amount as your profit.

CloseBot's help documentation has quoted a different per-message figure at other times, so confirm the current rate on the plans page before you build a markup into a signed contract.

## Reseller or white label? The words change meaning depending on who wrote the page

In one common framing, a reseller sells under the platform's brand and earns a commission, while a white label partner sells under their own brand, sets their own price and carries a higher upfront commitment. BotPenguin draws the line exactly there, and its illustration is a 30% cut of a $200/month plan, or $60 per client per month for as long as that client stays.

Robofy and Lety use the same vocabulary differently. Both call their own-brand, self-priced offering a reseller plan. Robofy's reseller plans start at $799 a year with 10 client licenses, your logo, your custom domain and a separate workspace per client. So "reseller" on one site means commission and on another means full white label.

Two questions cut through it: who sets the price the client pays, and whose name sits on the login screen. If the platform sets the price, you're a commission partner. If you set it, you own the margin and the churn risk that comes with it.

CloseBot's Agency plan answers both in the same direction. You white-label the client portal and you set the markup, so the commission-versus-white-label choice collapses into a single decision about how you bill.

## The cost stack: three bills, not one

On CloseBot you pay three separate things, and only one of them appears on the plan card.

**The plan fee.** A recurring charge for the tier you're on, published on the plans page.

**The per-message fee.** $0.012 per message on Agency, re-billable. One message equals one segment, with an exception that matters for heavy agents: if you use the Agent Node and unlock its unlimited mode (many tools, unlimited instruction size), you're billed token costs instead, which can work out to more than one segment per message.

**Your own model costs.** CloseBot V2 requires your own API keys from providers such as OpenAI, Anthropic or Gemini, and the platform doesn't cover those provider charges. Knowledge library storage is billed separately by text size, with 1MB of text roughly equivalent to 1,000 pages.

That third line is the one that surprises people. Compare how the market bills:

| Billing model | Published example | What it does to year one |
| --- | --- | --- |
| Annual license per client block | Robofy, from $799/year with 10 client licenses and a 14-day free trial | Fixed and predictable, but paid before the clients exist |
| Per-message plus your own model keys | CloseBot, $0.012/message on Agency | Tiny at low volume, grows as adoption grows |
| Flat platform fee plus usage markup | Lety, a flat monthly platform fee with LLM and MCP calls marked up 3×, 5× or 10×, Stripe Connect payouts | You carry usage risk between the client's invoice and your payout |
| Quote only | SPIRITT, terms set in conversation | Unknown until you talk to sales |
| Hourly | openclawlaunch, advertised at $0.007–$0.011 per hour with no monthly fee (vendor claim, not independently verified) | Cheap for spiky workloads, awkward to forecast |

## What a first year actually looks like

Take five clients, 2,500 messages each per month. That's 12,500 messages, $150 a month at $0.012, or **$1,800 a year** in CloseBot message fees.

Model tokens are the second bill. Lety's own worked example assumes about $45 in LLM tokens and $25 in MCP calls per client per month. Use the token half only: five clients at $45 is $225 a month, or **$2,700 a year**. Your real number depends on prompt size and how much context each agent drags in, which is why you measure it on one client before quoting the other four.

Add twelve months of the Agency plan fee, then compare against revenue. At $400 per client per month, five clients bill **$24,000 a year**. Before the plan fee and before your own hours, you're holding $24,000 minus $1,800 minus $2,700, or **$19,500**.

The sensitivity is worth running. Double the conversation volume to 5,000 messages per client and the message bill doubles to $3,600 while revenue stays flat unless you reprice. Put a client on an Agent Node running in unlimited mode and the per-message rate stops being the right unit of cost at all. This is why the trial matters more than the brochure.

👉 [Start on the free plan and watch what 100 messages actually cost you](https://app.closebot.com/a?fpr=li87) before you commit to a per-message markup in a client contract.

## The first week, and the parts that break

A week is a realistic build window per client. SPIRITT publishes a five-day onboarding: day one creates an isolated workspace and invites you in to manage it remotely, day two sets approval rules and a monthly budget, days three and four run the agents on real work with the client's staff reviewing output, day five records the baseline hours and hands over. It costs about 2.5 hours of the client's time and is followed by 30 days of daily output checks.

The technical gates arrive around the same time. Robofy's function tools need a public HTTPS endpoint, so a client system listening only on a private network needs an authenticated public entry point in front of it first, and a tool can't be saved until a live test passes. MCP servers run over STDIO or HTTP/SSE with the platform acting as client, and webhooks for lead capture, human handoff and session end can be signed with HMAC-SHA256.

CloseBot adds its own prerequisites. You need a model provider account and a key before the first agent can answer anything, and you need a view on who tops up each client's wallet, since that wallet is the mechanism that pays you.

Plan for a week of setup and a month of checking per client. Anyone promising same-day delivery is skipping the approval rules, which is the part clients ask about later.

## Pricing the thing you just built

Published ranges are wide because the work is wide. Lety puts typical agent pricing at **$300 to $5,000 per month per client** across subscription and markup. CloseBot's own page says some agencies charge as little as $100 a month while others make $10,000+ monthly from a single client.

A usable starting heuristic is the 30% rule: price the agent at roughly 30% of the labour cost it replaces. It's a rule of thumb, not a formula, and it fails for clients who can't put a number on the hours.

Four revenue streams stack on top of each other. Recurring subscription, a one-time setup fee, customisation and integration work, and a monthly management retainer. A $500 setup fee, a $150 monthly management fee and a marked-up subscription on the same client is a normal shape, not an aggressive one. Channel expansion adds more: web chat first, then messaging, then phone, each with its own price.

Margin discipline matters more than the pricing model. Give every client a separate cost tag, set a monthly AI budget per package, alert at 70% and 90% of that budget, and produce a per-client margin report every month. SPIRITT builds those into its partner tooling; the practice is worth copying whichever platform you land on.

One caution about the sources. Nearly every guide on this topic, including the ones with the best numbers, is published by a vendor selling a platform. Capability claims are marketing. Prices and per-unit rates are checkable, so check them.

## Who shouldn't resell AI agents

You'll do badly at this if you sell one-off builds. A custom project pays once, then you're hunting the next one, and the whole economics of the model depend on the subscription renewing.

You'll also struggle without an existing client base. Every credible guide says the same thing for the same reason: warm clients convert faster and churn less. If you're starting from zero relationships, you're doing cold sales into a category where the buyer has already been pitched by three other agencies.

Skip it if you can't run an approval process. Regulated clients will ask what the agent is allowed to touch. The workable split is that sorting, summaries and CRM records run automatically; anything sent outside the company, invoice reminders and refunds wait for approval; moving money, deleting data and changing contracts never happen. If you can't hold that line with a client, the agent becomes a liability.

And skip it if the plan is to resell without touching a model provider account. On CloseBot, provider costs are yours.

## FAQ

**Do I need to write code?**
Not to build the agent. These platforms are no-code or setup-assisted, and CloseBot's model is connecting a persona to a workflow. You will handle an API key, and if you connect a client's own systems you'll need a publicly reachable HTTPS endpoint with authentication in front of it.

**Can I sell under my own brand?**
On CloseBot, yes, on the Agency plan, which includes a white-label client portal. Whether your own domain is part of that is worth confirming on the plans page before you promise it to anyone. Robofy states custom domains explicitly on every paid reseller plan, so the details vary by vendor.

**Do I need my own OpenAI or Anthropic key?**
Yes with CloseBot V2. Provider charges aren't included in the plan fee or the per-message rate, so they belong in your margin calculation from day one.

**How fast can the first client go live?**
A week is realistic. SPIRITT's published onboarding runs five days from workspace to handover with about 2.5 hours of client time. CloseBot's paid trial runs 7 days, enough to take one real conversation flow end to end.

**Is there a refund?**
No. CloseBot states there are no refunds. The free plan and the 7-day trial on paid plans are the risk-free window, and the trial is where you should be measuring message volume rather than admiring the dashboard.

**Does CloseBot handle voice and WhatsApp?**
CloseBot's published positioning is CRM lead qualification and appointment booking, with re-billing and white labelling as the agency features. If voice or WhatsApp is a hard requirement, confirm the channel list on the plans page first. Robofy, for comparison, includes WhatsApp integration and voice agents on every reseller plan.

## Picking one

Selling into CRMs where the win is a booked appointment → CloseBot Agency, because the re-billing and white-label portal are on the same tier.

Need one fixed annual cost and ten client seats for a small book → an annual license such as Robofy's $799/year.

Want to mark up model and MCP calls line by line with payouts in 40+ countries → Lety, which publishes a flat platform fee and Stripe Connect settlement in 135 currencies.

Enterprise or regulated clients needing their own cloud or an air-gapped deployment → SPIRITT, on a quoted contract.

Testing a single agent before you sell anything → CloseBot's free plan, at 100 messages a month.

Two things to confirm before you pay: the current Business and Agency monthly fee plus the current agency per-message rate, since both have moved; and your own measured token cost per client per month, taken from one real client during the trial rather than from an estimate.

👉 [Compare the CloseBot plans and confirm the current rates](https://closebot.com/plans?fpr=li87)
