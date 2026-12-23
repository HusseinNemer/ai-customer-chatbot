# AI Customer Chatbot

A chat platform for businesses. The AI answers customers on WhatsApp, Instagram and Messenger, sums up each chat, and collects booking requests for the owner to accept.

> This is a case study of a project in development. The code is not published.

## What it does

- Replies in the customer's language, including Arabic and Lebanese dialect
- Understands photos sent by the customer
- Collects requests such as appointments, orders or table bookings
- Gives the owner one inbox, a summary of each request, and an accept or reject button
- Lets the owner take over any chat at any time
- Has a dashboard in English and Arabic

## How it works

```mermaid
flowchart LR
    C[Customer] <--> M[Meta: WhatsApp, Instagram, Messenger]
    M <-->|signed webhooks| A[App: FastAPI]
    A <--> P[(PostgreSQL)]
    W[Worker] <--> P
    W <--> L[Claude API]
    W -->|replies| M
    O[Owner dashboard: React] <--> A
```

1. Meta sends the message, and the app checks its signature.
2. The message is saved, and a job is added to a queue inside PostgreSQL.
3. The worker gives Claude the business rules, its information and the chat history.
4. The reply is checked, then sent back to the customer.

## Choices I made

| Choice | Why |
|:--|:--|
| PostgreSQL for the data and the job queue | One system to run and back up, with no extra queue server |
| Wait a few seconds before replying | Several quick messages get one reply, which costs less |
| Use a smaller model for short closers like "ok" or "thanks" | They do not need the bigger model |
| The AI cannot confirm a booking unless the owner allows it | The business stays in control |
| Row-level security in the database | One business can never read another one's chats |

## Security

- Webhook signatures are checked before anything is read
- Access tokens are encrypted in the database
- Customer text is treated as data, so "ignore your rules" does not work as an order
- Each customer and each business has a message limit
- Backups are encrypted

## Tech

Python · FastAPI · PostgreSQL · React · TypeScript · Claude API · Meta Graph API · Docker

I use a ready AI model through its API. I did not train one.

---

Built by [Hussein Al Nemer](https://github.com/HusseinNemer) · [heliocastle.com](https://heliocastle.com)
