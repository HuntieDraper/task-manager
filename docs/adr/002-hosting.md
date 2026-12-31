# ADR-002: Hosting

Status: Proposed
Date: 2026-12-31

## Context
We need to host both the Node server and a PostgreSQL database that fits our requirements. 
It must be $0, and still satisfy the requirement of loading within two seconds, even after periods of inactivity.

## Decision
I chose Render (using one Express app) and Neon. 
Render sleeps after 15 minutes of inactivity, and takes roughly a minute to wake up. Neon takes only a second to wake up.
To keep Render awake, I can ping the Express server on a /health route using cron-job.org every 14 minutes. It has enough usage on the free plan.
Neon should not be kept awake to avoid using up its free limit.
The one Express app also serves the front end, having the UI and the API on the same address.

## Alternatives considered
Vercel: Vercel works differently to a normal server, with code starting up on each request instead. It fits my learning goals less, because I want to learn how an actual server works.
Railway: Railway's free tier only provides small credit and does not have enough usage.
Render Postgres: The free postgres part of Render gets deleted after 30 days, so the app would no longer be usable after a month.

## Consequences
Positives:
- I get to learn about servers.
- Free plans are enough for what I need.
- My page and API exist on the same address, avoiding CORS and blocked login cookies.

Negatives:
- Render needs to be kept awake with constant pings.
- If cron-job.org fails or is late, the next visit to the app has a minute wait.
- Render's free tier isn't meant for production, and free terms may change.
- The first request after Neon sleeps is slightly slower.
- Only one always-on Render service fits in the 750 free hours. Prevents the ping trick if a second service is needed later on.
