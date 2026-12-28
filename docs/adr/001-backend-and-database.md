# ADR-001: Backend and database

Status: Accepted
Date: 2026-12-28

## Context
We need a secure backend and database that allows US-03 to be satisfied; Tasks visible only to the user to keep information private.
If the browser can talk to the DB directly, developer tools can be used to access other users data.
Working on a cost limit of $0, the database must be free to use.
The database must help me learn, rather than do everything for me.

## Decision
I landed on PostgreSQL for the database, as it is common in the industry and is offered by many free hosts.
I chose node.js as the server is in JavaScript, allowing me to reinforce my learning there.
Express is the smallest and most common Node web framework, allowing me to see how requests and responses work.

## Alternatives considered
Supabase: Supabase creates the API and login for me, which skips the learning I'm after.
Firebase: Firebase is NoSQL, but our database is relational and requires it. It also removes the SQL practice I need.
SQLite: A single file on a disk. Makes it awkward when free hosts wipe the disk on restart.

## Consequences
Positives:
- The user check occurs on my server. The browser never holds database credentials, keeping data secured and US-03 enforceable.
- Core logic is testable in node.js.
- I have design and create the API, tables, and queries myself, helping my learning.

Negatives:
- Security is my job. I need to prevent SQL injection and XSS, and validate inputs. I also need to hash passwords.
- As I have to build everything myself, it will be a slower process.
- Hosting for $0, so stuck with free tiers. Free servers often sleep when idle, causing slow loads.