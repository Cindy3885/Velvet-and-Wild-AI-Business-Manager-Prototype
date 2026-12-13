# Velvet & Wild

**Smooth by nature. Wild by desire.**

### [View the live site](https://wispy-union-dbdf.cindy-swig26.workers.dev)

You'll see an age gate first, because this is an alcohol brand. Click "Yes, I am 18 or older" to enter. You can place a demonstration order on The Collection page. No payment is taken and nothing is shipped.

Velvet & Wild is a fictional premium South African craft-liqueur brand, built as a prototype to show how a small drinks business could be run day to day by an **AI Business Manager** that also works as the owner's **personal executive assistant**.

The whole system runs on free tools: no paid subscriptions, no paid APIs, no custom domain.

> **Prototype notice:** Velvet & Wild is a fictional brand. No real orders, payments, deliveries or alcohol sales take place. Nothing is emailed to customers and no money moves.

---

## The products

| | Black Cherry No. 01 | Black Cherry No. 02 |
|---|---|---|
| Type | Craft liqueur | Alcohol-free edition |
| Strength | 20% alc/vol, 500 ml | 0% alc/vol, 500 ml |
| Recipe | Black cherry, rooibos, vanilla and botanical spice, steeped in neutral grain spirit | The same recipe, with an alcohol-free spirit alternative in place of the grain spirit |

Both are tracked separately in stock, production and sales.

---

## What it can do

### For the owner (through Telegram)

Talk to it in plain language, or use shortcuts such as `/status`, `/approvals`, `/today`, `/tasks`, `/brief`, `/ask` and `/demo`.

**Personal assistant**
- Calendar: see the agenda, schedule meetings, move meetings (the one real action, which writes to Google Calendar after you confirm)
- Tasks and reminders, with natural dates such as "tomorrow", "Friday" or "in 2 hours"
- Morning and evening briefings, sent automatically
- Meeting preparation and meeting notes, with action items extracted into tasks

**Business manager**
- Stock levels and low-stock alerts, split by finished bottles and ingredients
- "Do we have enough for the next batch?" across every planned batch, without counting the same cherries twice
- Orders, invoices, who owes us money and who we owe
- Recording goods received, payments, dispatches and finished batches
- Procurement checks that prepare purchase requests for the owner to approve
- Customer enquiries: drafts replies, and flags complaints for the owner instead of answering them

**Human approval for anything that matters**
Purchases and refunds are only ever *requested*. The owner approves or rejects each one with a button in Telegram.

### For customers (the website)
Six pages: Home, Our Story, The Collection, The Craft, Journal and Contact. There is an age gate, South African alcohol-responsibility messaging, an order form for both bottles and a contact form.

### For the owner (the dashboard)
A read-only page, protected by a private key, showing sales for the last 14 days, what needs the owner's decision, cash owed and owing, recent orders, finished stock and batches, today's agenda, open tasks and recent activity.

---

## How it works

```mermaid
flowchart LR
  Owner([Owner]) <--> TG[Telegram bot]
  TG --> Relay[Cloudflare Worker<br/>Telegram relay]
  Relay --> GAS
  Customer([Customer]) --> Site[Website<br/>Cloudflare static files]
  Site --> API[Cloudflare Worker<br/>API proxy]
  API --> GAS
  Dash([Owner dashboard]) --> API
  subgraph Google
    GAS[Apps Script<br/>Business Manager] <--> Sheet[(Google Sheet<br/>19 tabs)]
    GAS <--> Cal[Google Calendar]
  end
  GAS -.fallback chain.-> LLM[Gemini, then Groq,<br/>then scripted answers]
```

**Rules first, AI second.** A set of ordered rules recognises what the owner is asking and picks a tool. The AI is only used when no rule matches, and to pull action items out of meeting notes.

**Honesty rule.** Every reply is built from what the tools actually did, never from what an AI claims to have done. If nothing was changed, the reply says so.

**Reliable by design**
- Free AI providers are unreliable, so the router tries Gemini, then Groq, then a scripted answer, with daily limits and a cooldown after failures.
- Google Apps Script answers webhooks with a redirect that Telegram treats as an error, so a small Cloudflare Worker answers Telegram immediately and passes the message on.
- Updates are de-duplicated and processed one at a time, so a retry never causes

 Copyright Cindy Swigelaar
