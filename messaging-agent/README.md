# AI Messaging and Booking Agent for a Car Detailing Business

One assistant that answers customers on WhatsApp, Facebook Messenger, and Instagram, and books appointments in Google Calendar.

**Role:** Business co-owner, product design, AI-assisted development, deployment, and operations
**Stack:** Python, FastAPI, Claude API (tool use), Meta Graph API, Google Calendar API, SQLite, Render
**Status:** Ran in production for about two months in 2026. I have since left the business.

## Demo

[![Watch the demo](demo-preview.jpg)](demo.mp4)

Click the image to watch the video (1 min 37 s, no sound). The chats are in Spanish, with English notes. Personal data is hidden and waiting time is shortened.

## The problem

I co-owned a small car detailing shop that received inquiries on three channels. Replies were slow, and verbal bookings were sometimes lost.

## The solution

Every channel sends messages to a single webhook. The agent answers questions, quotes prices, checks real availability, and books, reschedules, or cancels appointments. When a person is needed, it pauses and hands over the conversation in a web panel.

```mermaid
flowchart LR
    A[WhatsApp / Messenger / Instagram] --> B[Signed webhook]
    B --> C[FastAPI backend]
    C --> D[(SQLite)]
    C --> E[Claude agent]
    E --> F[Google Calendar]
    E --> A
    G[Team web panel] --> C
```

## Problems I had to solve

- **The AI said "confirmed" without booking.** A code check looks for a successful booking before the message is sent. If there is none, the model must book or correct its answer.
- **One message received several replies.** A lock on each conversation prevents two processes from answering at the same time.
- **People and AI shared the same chat.** The agent pauses when a team member replies and reads that exchange before it resumes.
- **AI costs could grow without control.** The system uses prompt caching, a daily budget, and an hourly reply limit for each chat.

## Results

- Handled more than 200 conversations within a few days while ads were running
- Cut the AI cost of a typical follow-up message by about 80%, from $0.036 to $0.006
- Fixed duplicate replies that customers received during busy periods
- Passed Meta App Review after submitting screen recordings of the working app

## How I built it

I used Claude Code to write most of the code. I defined the business rules, tested real conversations, found failures, deployed the system, and used it with my team in daily operations.

## Source code

The repository is private because it contains business data. I can walk through the design and the code in an interview.
