# ADR-001: Backend and database

Status: Proposed
Date: 2026-12-31

## Context
We need a server host that fits our requirements. 
It must be free, and still satisfy the requirement of loading within two seconds, even after periods of inactivity.

## Decision
I chose Render (using one Express app) and Neon. 
Render sleeps after 15 minutes of inactivity, and takes roughly a minute to wake up. Neon takes only a second to wake up.
To keep Render awake, I can ping the database using cron-job.org every 14 minutes. It has enough usage on the free plan.
Neon should not be kept awake to avoid using up its free limit.

## Alternatives considered
Vercel: Vercel works differently to a normal server, with code starting up on each request instead. It does not support my learning goals.
Railway: Railway's free tier only provides small credit and does not have enough usage.
Render Postgres: The free postgres part of Render gets deleted after 30 days, so the app would no longer be usable after a month.

## Consequences
Positives:
- I get to learn about servers.
- Free plans are enough for what I need.
- My page and API exist on the same address, avoiding CORS and blocked login cookies.

Negatives:
- Render needs to be kept awake with constant pings.
