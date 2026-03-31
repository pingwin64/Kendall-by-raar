# Kendall

A personal AI agent that makes phone calls, manages email and calendar, tracks finances, and learns your preferences over time.

## What it does

- 40+ custom tool integrations: autonomous voice call delegation, email drafting and sending, calendar management, financial analysis, and location intelligence
- Real-time voice pipeline for autonomous inbound and outbound phone calls with caller identification, message delivery, note capture, and scheduled follow-ups
- Stateful agent orchestration with persistent semantic memory and background learning loops that continuously adapt to user behavior
- Vector-based semantic search, smart model routing (GPT-4o / GPT-4o-mini), Redis caching, and asynchronous background job orchestration

## Tech Stack

- **Frontend:** Next.js, React 19
- **Backend:** PostgreSQL with pgvector, Redis
- **AI:** GPT-4o / GPT-4o-mini with smart model routing
- **Jobs:** Trigger.dev for background orchestration
- **Deployment:** Serverless

## Architecture

![Kendall Architecture](architecture.svg)

Inbound call or user request → VAPI voice pipeline → agent orchestration layer → tool registry (Gmail, Google Calendar, Plaid, Spotify, geolocation, etc.) → PostgreSQL memory with pgvector semantic search → response back to user

Redis handles response caching and rate limiting. Trigger.dev manages background jobs for behavioral pattern extraction, memory consolidation, and location clustering.

## Demo

[Demo video will be added here]
