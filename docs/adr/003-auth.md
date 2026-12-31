# ADR-003: Authentication

Status: Accepted
Date: 2026-12-31

## Context
We need to make decisions on authentication for the app. Should login be handled myself or externally, do we use server sessions or JWTs, where do sessions live, how long do we stay logged in, and how are passwords hashed?
The PRD requires private accounts that stay logged in on your phone (US-01/02), and passwords must be hashed (Security NFR).
ADR-002 puts the UI and API on one address, and Neon sleeps.

## Decision
I decided to handle login authentication myself to best help my learning goals.
I chose using sessions over JWTs for the login state. The login state lives on the server (sessions). A session can end instantly, and extra lookup costs almost nothing with one server.
Sessions will be stored in a table in Neon, using a Postgres session store. /health is registered before session code, and empty sessions are never saved. Automatic clean-up of expired sessions is turned off, instead deleting expired sessions when the database is already awake (e.g. on login) to avoid wasting usage.
Users will stay logged in on a 30-day rolling basis, where every use of the app resets the timer.
Argon2id will be used for password hashing. It is recommended by OWASP and has Node packages. It installs cleanly on my device, so no issues there. 

## Alternatives considered
Providers for login auth: While quicker and safer, they support my learning goals less than building it myself. 
JWTs: While this prevents a lookup on every request, a token can't be easily cancelled before it expires.
In-memory sessions: In-memory sessions do not survive Render restarts and deploys.
Neon with default clean-up timer: While more convenient, it wakes up Neon unnecessarily, wasting usage.
Fixed login length: Stay logged in for seven days and then require log in again. This would be very annoying for me and other users. 
bcrypt: An older choice. Only reads first 72 bytes of a password. OWASP recommends Argon2id instead due to security.

## Consequences
- Security details will go in the design doc

Positives:
- I get to learn about building login authentication myself.
- A session can be ended instantly by deleting the row in the sessions table.
- Logins survive restarts and Neon can still sleep.
- Users only get logged out after 30 days of inactivity.

Negatives:
- Handling login authentication myself is slower and less secure than using a provider.
- Sessions need a lookup on every request.
- Each request that resets the timer also writes to the database, and can be slower after Neon is asleep.
- Expired rows build up until cleanup.
- The order of middleware must be kept in mind throughout the project.
