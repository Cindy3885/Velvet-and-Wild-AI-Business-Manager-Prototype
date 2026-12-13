# Velvet & Wild

**Smooth by nature. Wild by desire.**

### [View the live site](https://wispy-union-dbdf.cindy-swig26.workers.dev)

You'll see an age gate first, because this is an alcohol brand. Click "Yes, I am 18 or older" to enter. You can place a demonstration order on The Collection page. No payment is taken and nothing is shipped.

Velvet & Wild is a fictional premium South African craft-liqueur brand, built as a prototype to show how a small drinks business could be run day to day by an **AI Bu# Velvet & Wild

**Smooth by nature. Wild by desire.**

### [View the live site](https://wispy-union-dbdf.cindy-swig26.workers.dev)

You'll see an age gate first, because this is an alcohol brand. Click "Yes, I am 18 or older" to enter. You can place a demonstration order on The Collection page. No payment is taken and nothing is shipped.

Velvet & Wild is a fictional premium South African craft-liqueur brand, built as a prototype to demonstrate how a small business could operate through an integrated **AI Business Manager** that also functions as the owner's **personal executive assistant**.

The project brings together a customer-facing website, an owner-facing management dashboard, a Telegram AI assistant, Google Calendar scheduling, automated notifications, business reporting and a Google Apps Script backend.

Rather than presenting AI as a chatbot that simply answers questions, the project explores how an AI-assisted business system can connect conversations to practical business workflows, retrieve operational information, organise tasks and support decision-making while retaining human approval for important actions.

The whole system runs on free tools: no paid subscriptions, no paid APIs, no custom domain.

> **Prototype notice:** Velvet & Wild is a fictional brand. No real orders, payments, deliveries or alcohol sales take place. Nothing is emailed to customers and no money moves.

---

## The original concept

Velvet & Wild began as a brand concept for a premium South African craft-liqueur business. The idea developed into something much bigger: a demonstration of how a small business could use AI and automation to manage both customer-facing and internal operations.

The project was designed around two connected experiences:

- **The customer experience:** a branded website where visitors can explore the products, learn about the brand and submit a bottle reservation.
- **The owner's experience:** an AI-powered business management environment where the owner can interact through Telegram, manage tasks, receive notifications, review business information and access an operational dashboard.

The aim was to demonstrate how different digital tools can work together as one connected business environment.

![Original Velvet & Wild brand concept](velvet%20and%20wild%20idea%20concept.png)

---

## The customer-facing website

The public-facing website provides the brand experience and customer journey.

It includes six pages:

- Home
- Our Story
- The Collection
- The Craft
- Journal
- Contact

The website includes:

- An age-verification gate.
- Product information and brand storytelling.
- South African alcohol-responsibility messaging.
- A demonstration bottle reservation form.
- A customer contact form.
- A consistent visual identity and premium brand presentation.

![Velvet & Wild homepage](v%26v%20homepage.png)

### Demonstration bottle reservation

The Collection page allows a visitor to submit a demonstration reservation for one of the two fictional products.

The reservation workflow demonstrates how a customer-facing action can connect to the business's internal notification system.

The customer submits a reservation through the website. The system then sends a Telegram notification to the owner, making the reservation visible within the owner's existing communication channel.

This demonstrates the connection between the website and the internal business-management environment without requiring a separate customer-management application for the demonstration.

![Customer bottle reservation on the Velvet & Wild website](v%26v%20site%20reservation%20bottle.jpeg)

![Telegram bottle reservation notification](telegram%20bottle%20reservation%20notification.png)

---

## The products

| | Black Cherry No. 01 | Black Cherry No. 02 |
|---|---|---|
| Type | Craft liqueur | Alcohol-free edition |
| Strength | 20% alc/vol, 500 ml | 0% alc/vol, 500 ml |
| Recipe | Black cherry, rooibos, vanilla and botanical spice, steeped in neutral grain spirit | The same recipe, with an alcohol-free spirit alternative in place of the grain spirit |

Both products are tracked separately in stock, production and sales.

---

## The AI Business Manager and personal executive assistant

Onesiness Manager** that also works as the owner's **personal executive assistant**.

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

# Intellectual Property, Proprietary Rights & Licence Notice

**© 2026 Cindy Swigelaar. All Rights Reserved.**

VELVET & WILD is an original proprietary brand and digital commerce project conceptualised and developed by Cindy Swigelaar.

The project demonstrates an AI-operated online business model incorporating artificial intelligence, automated business operations, product management and human approval workflows.

Although VELVET & WILD may be presented as a fictional or portfolio demonstration business, its original brand identity, creative assets, product designs, software implementations and associated materials remain proprietary.

## Ownership & Copyright

All original intellectual property associated with this project belongs to Cindy Swigelaar, subject to applicable intellectual property laws.

This includes, but is not limited to:

- The VELVET & WILD name and brand identity.
- Original logos, branding elements and visual identity.
- Product concepts, designs and presentation materials.
- Product photography, promotional imagery and graphics.
- Original written content, marketing materials and website copy.
- Website designs, layouts and original interface elements.
- Original software source code and technical implementations.
- AI workflows, automation structures and proprietary configurations.
- Project documentation and associated creative materials.

Third-party software, components and assets remain the property of their respective rights holders and are subject to their applicable licences.

## Public Portfolio Access

This repository is intentionally public to allow recruiters, prospective employers, visitors and professional audiences to view, explore and evaluate the project.

Public access is provided for:

- Portfolio presentation and professional evaluation.
- Viewing project demonstrations and screenshots.
- Reviewing the technology stack and system architecture.
- Understanding the AI-operated business model and human approval framework.

**Public visibility does not constitute permission to copy, reproduce, redistribute, modify, commercially exploit or claim ownership of proprietary project materials.**

## Restricted Use

Without prior written permission from the rights holder, no individual, organisation or commercial entity is authorised to:

- Copy, reproduce, appropriate or commercially exploit the VELVET & WILD brand or identity.
- Adopt, register or use the VELVET & WILD name, logo or confusingly similar branding for another business, product or commercial venture.
- Reproduce or redistribute proprietary product designs, photography, graphics or original written content.
- Copy, modify, distribute, sublicense or commercially exploit proprietary source code and original implementations.
- Replicate proprietary project materials, workflows or technical implementations for commercial use.
- Present this project, its brand or its original materials as their own.
- Misrepresent their products or services as originating from, affiliated with or authorised by VELVET & WILD.

These restrictions apply regardless of whether the project is presented as a fictional business, portfolio demonstration or commercial concept.

## Proprietary Licence — No Usage Rights Granted

**This repository is NOT released under an open-source licence.**

No MIT, Apache, GPL or other open-source licence is granted.

No general licence or commercial usage rights are granted through public repository access.

Unless expressly authorised in writing, no permission is granted to reproduce, modify, distribute, sublicense, commercially exploit or create derivative works from proprietary materials contained in this project.

Viewing the repository for portfolio evaluation and professional reference is welcome. Reuse of protected materials is not authorised.

Third-party components remain governed by their respective licences.

## Brand Protection

The VELVET & WILD name and associated brand identity are proprietary project assets.

The fictional or demonstration status of the brand does not constitute permission for another party to adopt, appropriate, register or commercially exploit the identity.

Unauthorised use of the name, branding or confusingly similar identifiers may infringe applicable trademark or other intellectual property rights, depending on the circumstances and applicable law.

All rights relating to the brand are reserved.

## Legal Rights & Enforcement

Original creative works, software code, written materials, graphics, photography and other eligible intellectual property are protected under applicable intellectual property legislation.

Unauthorised reproduction, distribution, commercial exploitation, misrepresentation or infringement of protected materials may result in appropriate legal action where permitted by applicable law.

The rights holder reserves all available legal rights and remedies.

## Permissions & Licensing Enquiries

Any individual or organisation wishing to obtain permission to use, reproduce, adapt, distribute or commercially exploit protected VELVET & WILD materials must obtain prior written authorisation.

**Rights Holder:** Cindy Swigelaar  
**Project:** VELVET & WILD  
**Email:** cindy.swig26@gmail.com

---

**VIEWING IS WELCOME. UNAUTHORISED COPYING, BRAND APPROPRIATION, REPRODUCTION AND COMMERCIAL EXPLOITATION ARE NOT PERMITTED.**

**© 2026 Cindy Swigelaar. All Rights Reserved.**


