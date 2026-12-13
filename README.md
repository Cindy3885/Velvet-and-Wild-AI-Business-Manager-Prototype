# Velvet & Wild

**Smooth by nature. Wild by desire.**

### [View the live site](https://wispy-union-dbdf.cindy-swig26.workers.dev)

You'll see an age gate first, because this is an alcohol brand. Click "Yes, I am 18 or older" to enter. You can place a demonstration order on The Collection page. No payment is taken and nothing is shipped.

Velvet & Wild is a fictional premium South African craft-liqueur brand, built as a prototype to demonstrate how a small business could operate through an integrated **AI Business Manager** that also functions as the owner's **personal executive assistant**.

The project brings together a customer-facing website, an owner-facing management dashboard, a Telegram AI assistant, Google Calendar scheduling, automated notifications, business reporting and a Google Apps Script backend.

Rather than presenting AI as a chatbot that simply answers questions, the project explores how an AI-assisted business system can connect conversations to practical business workflows, retrieve operational information, organise tasks and support decision-making while retaining human approval for important actions. The AI Business Manager continuously monitors outstanding tasks, proactively alerting the owner to low stock, pending actions and anything requiring attention - keeping day-to-day operations largely automated, with human involvement mainly limited to reviewing and approving important decisions such as purchase orders and refunds.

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

One of the central ideas behind Velvet & Wild is that the business owner should not need to navigate several disconnected systems just to understand what is happening in the business.

The Telegram assistant acts as a conversational interface to the business-management system.

The owner can communicate in plain language, ask questions, request information, schedule tasks and receive operational notifications.

It is designed to combine two roles:

1. **Business Manager:** helping the owner monitor and organise business operations.
2. **Personal Executive Assistant:** helping the owner manage appointments, reminders, daily priorities and meeting-related tasks.

### Telegram assistant interface

The assistant accepts natural-language queries and task requests.

It can also respond to shortcuts such as:

- `/status`
- `/approvals`
- `/today`
- `/tasks`
- `/brief`
- `/ask`
- `/demo`

![Telegram assistant receiving queries and tasks](telegram%20bot%20assistant%20queries%20and%20tasks.png)

### Personal executive assistant functionality

The personal assistant workflow includes:

- Calendar and agenda queries.
- Scheduling meetings.
- Moving meetings after confirmation.
- Creating tasks and reminders.
- Understanding natural-language dates such as "tomorrow", "Friday" or "in 2 hours".
- Morning and evening briefings.
- Meeting preparation.
- Meeting notes and extraction of action items into tasks.

### Google Calendar integration

The assistant can schedule a meeting through Telegram and write the confirmed event to Google Calendar.

For example, a request to schedule lunch with Dad can be submitted conversationally through Telegram. The resulting calendar event is then synchronised with Google Calendar.

This demonstrates how a natural-language request can become an actual calendar entry rather than simply producing a conversational response.

![Google Calendar showing the scheduled events](google%20calender%20schedules.png)

### Automated reminders and notifications

The assistant can also deliver reminders through Telegram.

This includes scheduled reminders for practical activities such as courier-related follow-ups.

![Telegram courier reminder](telegram%20courier%20reminder.png)

---

## Business management functionality

The business-management component is designed to support the everyday operational needs of a small product-based business.

### Stock and inventory

- Finished bottle stock levels.
- Ingredient stock levels.
- Low-stock alerts.
- Separate tracking of finished products and ingredients.
- Ingredient availability checks across planned production batches.
- Avoiding duplicate ingredient calculations when checking multiple planned batches.

### Orders and financial administration

- Order records.
- Invoices.
- Customer balances and outstanding amounts.
- Supplier balances and amounts owed.
- Recording goods received.
- Recording payments.
- Dispatch records.

### Production and procurement

- Finished batch records.
- Planned production batches.
- Ingredient requirements.
- Procurement checks.
- Purchase requests prepared for owner approval.

### Customer enquiries

- Customer enquiry handling.
- Draft responses for enquiries.
- Complaint identification and escalation to the owner.

### Human approval for important actions

The system is designed around human oversight.

Purchases and refunds are only ever requested. The owner approves or rejects each request through a button in Telegram.

The assistant is not intended to make significant financial decisions independently.

---

## The owner dashboard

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
- Updates are de-duplicated and processed one at a time, so a retry never causes a double action.

**What is real and what is only bookkeeping**
Approved purchases and refunds are recorded in the books only. No supplier is contacted and no payment is made. The calendar change is the one real external action.

---

## How it was built

| Part | Technology | Cost |
|---|---|---|
| Brain and business logic | Google Apps Script (V8) | Free |
| Data | Google Sheets (19 tabs) | Free |
| Calendar | Google Calendar | Free |
| Owner interface | Telegram bot | Free |
| AI | Gemini and Groq free tiers, with a scripted fallback | Free |
| Website and dashboard | Plain HTML, CSS and JavaScript on Cloudflare static hosting | Free |
| Telegram relay and API proxy | Two small Cloudflare Workers | Free |

**Built in phases**
0. Google Sheet with seed data, Telegram bot and the AI router
1. Business Manager and executive assistant
2. Operations automation (procurement, receiving goods, payments, enquiries, daily checks)
3. Website and owner dashboard
4. Separate tracking for No. 02, batch completion, demo mode and polish

**Design choices**
- The system works by *header name* in the sheet, so a non-technical owner can add or reorder columns safely.
- The AI Business Manager was designed and written with Claude (Anthropic), and checked with several hundred automated tests against a simulated Google environment during development.
- The website is dark and editorial: black, charcoal, black cherry and burgundy with sparing champagne gold, set in Bodoni Moda and Jost.

---

## Security and safety

- No secrets in the code. Tokens and keys live in Script properties and Cloudflare secrets.
- Only the owner's Telegram chat is answered.
- The Apps Script address never reaches the browser. A Worker holds it.
- The API Worker only accepts requests from the site's own address, limits request size and passes on only known fields.
- Website forms have a hidden bot trap, strict input checks, daily caps and protection against spreadsheet-formula injection.
- The dashboard needs two secrets, and shows no email addresses or phone numbers.

---

The owner dashboard provides a separate view of business activity.

It is a read-only page protected by a private key and is intended to give the owner a quick overview without having to ask the assistant for every piece of information.

The dashboard includes:

- Sales for the last 14 days.
- Items requiring owner attention or approval.
- Cash owed to the business.
- Cash the business owes.
- Recent orders.
- Finished stock.
- Production batches.
- Today's agenda.
- Open tasks.
- Recent business activity.

The dashboard is intended to complement the Telegram assistant: Telegram provides the conversational interface, while the dashboard provides a visual overview of the business.

![Velvet & Wild owner dashboard](owner%20dashboard%20v%26v%20site.png)

---

## Business reporting and visibility

The reporting component demonstrates how business information can be presented in a more accessible format.

Rather than relying only on individual records or conversational answers, the owner can review visual reports to understand business activity and monitor different areas of the operation.

The following screenshots illustrate the reporting interface and its different report views.

![Velvet & Wild business report 1](dashboard%20site%20v%26v%20report.png)

![Velvet & Wild business report 2](dashboard%20site%20v%26v%20report%202.png)

![Velvet & Wild business report 3](dashboard%20site%20v%26v%20report%203.png)

![Velvet & Wild business report 4](dashboard%20site%20v%26v%20report%204.png)

![Velvet & Wild business report 5](dashboard%20site%20v%26v%20report%205.png)

---

## How the workflows connect

The project demonstrates several connected workflows.

### 1. Customer reservation workflow

1. A customer visits the Velvet & Wild website.
2. The customer explores the collection.
3. The customer submits a demonstration bottle reservation.
4. The reservation is passed to the business backend.
5. The owner receives a Telegram notification.

### 2. Personal assistant and calendar workflow

1. The owner sends a natural-language request to the Telegram assistant.
2. The assistant interprets the request.
3. The relevant scheduling action is processed.
4. The confirmed event is written to Google Calendar.
5. The event becomes visible in the owner's calendar.

### 3. Reminder workflow

1. The owner requests a reminder.
2. The assistant processes the task and its scheduled time.
3. The reminder is delivered through Telegram.

### 4. Business oversight workflow

1. Business information is maintained through the backend.
2. The assistant provides conversational access to relevant information.
3. The dashboard presents an overview of business activity.
4. Reports provide additional visibility into the business.

These workflows illustrate how a website, messaging interface, calendar, backend and dashboard can operate as connected parts of one business system.

---

## Technical implementation

The project combines several technologies, each serving a specific purpose.

| Technology | Role |
|---|---|
| HTML, CSS and JavaScript | Customer website and dashboard interfaces |
| Cloudflare Workers | Telegram relay and website API proxy |
| Google Apps Script | Business-management backend and workflow processing |
| Google Sheets | Business data storage |
| Google Calendar | Scheduling and calendar integration |
| Telegram Bot API | Owner communication, task requests and notifications |
| Gemini and Groq | AI response providers and fallback options |

### Google Apps Script backend

Google Apps Script provides the central business-management logic and connects the website, Telegram assistant, Google Sheets and Google Calendar.

The backend is responsible for processing requests and coordinating the relevant operations.

![Google Apps Script backend files](google%20apps%20script.png)

## Skills Demonstrated

### Concept Creation & Brand Development
- Original Business Concept Ideation & Development
- Product Concept Creation
- Brand Strategy & Development
- Brand Identity & Naming
- Creative Direction & Visual Identity
- Brand Positioning & Storytelling
- Product Design & Packaging Concepts
- Market & Business Concept Research
- Marketing Copywriting & Content Creation
- Product Descriptions & Brand Messaging

### Design & Digital Experience
- Website Design & Development
- UI/UX Design
- Visual Design & Creative Layout
- Responsive Web Design
- Customer Journey Design
- Front-End Development (HTML, CSS & JavaScript)
- Interactive Forms & Customer Order Capture

### AI & Intelligent Automation
- AI Business Assistant Development
- AI Integration & Prompt Engineering
- Business Process Automation
- Rule-Based Decision Routing
- AI Provider Integration & Fallback Handling
- Automated Notifications & Alerts
- Workflow Design & Orchestration

### Business Operations & Management Systems
- Inventory & Stock Management
- Low-Stock Monitoring & Alerts
- Production & Procurement Workflows
- Purchase Order Requests & Approval Processes
- Customer Enquiry & Order Management
- Task Management & Automated Reminders
- Financial & Operational Reporting
- Human-in-the-Loop Approval Systems

### Software Integration & Technical Architecture
- Google Apps Script Development
- Google Sheets Integration & Data Management
- Google Calendar Integration
- Telegram Bot Development & Integration
- REST API Integration
- Webhook Handling
- Cloudflare Workers
- Cloud-Based Application Architecture
- Data Flow & System Integration
- Dashboard Development & Business Intelligence

### Project Design & Problem Solving
- End-to-End Digital Solution Design
- Business Process Mapping
- System Architecture & Workflow Planning
- Automation Strategy
- Operational Problem Solving
- Designing for Minimal Human Intervention
- Human Approval Controls & Responsible Automation


# Intellectual Property, Proprietary Rights & Licence Notice

**© 2026 Cindy Swigelaar. All Rights Reserved.**

Velvet & Wild is an original proprietary brand and digital commerce project conceptualised and developed by Cindy Swigelaar.

## Ownership & Copyright

All intellectual property associated with Velvet & Wild remains the exclusive property of Cindy Swigelaar, including, but not limited to:

- Brand name, identity, visual direction and branding concepts.
- Logos, graphics, product concepts and packaging designs.
- Product names, descriptions, recipes and creative concepts.
- Photography, visual assets and promotional material.
- Original written content, copywriting and brand storytelling.
- Website design, layouts, user interface and user experience.
- Source code, application logic and custom functionality.
- AI business management concepts, workflows and automation logic.
- Business processes, system architecture and technical documentation.
- All original project materials, designs and supporting assets.

This includes all original work displayed in this public repository and associated live demonstrations.

## Public Portfolio Access

This repository is publicly accessible for portfolio presentation, demonstration, review and evaluation purposes.

Public access does not constitute permission to copy, reproduce, redistribute, modify, commercially exploit or claim ownership of any part of this project.

The project is published to demonstrate original creative, technical and development work. It is not being released as an open-source project.

## Restricted Use

Without prior written permission from Cindy Swigelaar, no individual, company or organisation may:

- Copy or reproduce the Velvet & Wild brand, identity or original creative materials.
- Reuse the website design, source code or custom-developed functionality.
- Reproduce or adapt the product concepts, branding or packaging.
- Redistribute any part of the project or its original assets.
- Use the project, its content or its materials for commercial purposes.
- Present any part of the work as their own original creation.
- Create derivative works based on the proprietary brand or its original materials.
- Remove, alter or obscure copyright notices or ownership references.

## Proprietary Licence — No Usage Rights Granted

**All Rights Reserved.**

This project is not open source and is not distributed under the MIT, Apache, GNU General Public License (GPL), or any other open-source licence.

No licence or usage rights are granted by making this repository publicly available.

Viewing the repository, accessing the live demonstration or downloading publicly visible files does not transfer ownership or grant permission to reuse the work.

Any permitted use must be agreed to in writing by the copyright owner before such use takes place.

## Brand Protection

Velvet & Wild is an original fictional premium South African craft-liqueur brand developed as part of an independent digital business management prototype.

The brand identity, product concepts, creative direction and associated digital experience are original intellectual property.

The fictional nature of the brand does not diminish or waive the intellectual property rights attached to its original creative and technical development.

## Legal Rights & Enforcement

Unauthorised copying, reproduction, distribution, commercial use or misrepresentation of this intellectual property may constitute copyright infringement or other unlawful use.

All rights and remedies available under applicable intellectual property laws are expressly reserved.

## Permissions & Licensing Enquiries

For written permission, licensing enquiries, collaboration proposals or authorised use of any part of this project, please contact:

**Copyright Owner:** Cindy Swigelaar  
**Project:** VELVET & WILD  
**Email:** cindy.swig26@gmail.com

No permission should be assumed unless expressly granted in writing by the copyright owner.

---

**© 2026 Cindy Swigelaar. All Rights Reserved.**

**VELVET & WILD — Proprietary Brand & Digital Commerce Project.**

*Publicly displayed for portfolio demonstration. All original intellectual property remains protected and reserved.*
