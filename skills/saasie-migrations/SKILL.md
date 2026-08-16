---
name: saasie-migrations
description: Change the database schema of an app deployed on Saasie (saasie.io) without taking it down during its own deploy — adding, renaming or dropping a column or table, writing or editing a migration, or running migrations at startup. Use before writing the first migration for a Saasie, and when a deploy hangs with a pod that is running, has never restarted and has logged nothing at all.
---

# Migrations under a rolling update

**Read this before you write the first one:**

    saasie docs migrations

It describes a constraint this platform imposes that you will not guess, and
getting it wrong deadlocks every deploy after the first. It is inside the
CLI and versioned with the platform; treat it as the authority and this file
as the reason to go and read it.

## The shape of it, in three lines

A deploy is a rolling update. The new version starts while the old one is
still serving, and **the old one is not stopped until the new one answers
its health path** — so old and new code are live against the same database
for the length of the rollout.

1. **A migration must leave the old version working.** Add a column, do not
   rename one. Add a table, do not drop one.
2. **Removing anything is two deploys** — one that stops using it, one that
   removes it. Renaming a column is the same thing wearing a disguise: add,
   backfill, write both, switch reads, drop. If the request is "rename X to
   Y", that is the work.
3. **Never edit a migration that has already run.** Whatever records which
   migrations were applied has recorded that filename, so editing it changes
   nothing on a database that has seen it and the app starts against a
   schema that does not match the code. Add a new migration instead. This is
   the single most common way to break a second deploy.

Nothing runs migrations for you — there is no release step and no shell on
the running container. Running them at boot before the server listens is
reasonable, and never in a build stage: no database exists at build time.
`saasie docs migrations` covers what that costs you, including the advisory
lock that is released on the wrong connection and holds forever.

## Recognising it from outside

The symptom is not an error. It is a deploy that reports `live` while the
app is unchanged, with a pod that is **running, has never restarted, and has
written nothing at all** — blocked before it listens, usually on a migration
waiting for a lock the old version still holds.

    saasie app <name> status
    saasie app <name> logs
    saasie app <name> logs --previous

**Do not push again to find out.** A second build cannot fix a first one
that is stuck, and it queues behind it — the builder is one at a time per
Saasie. Look at the database instead:

    psql "$(saasie app <name> db get-url)"
    select pid, state, query from pg_stat_activity;
    select * from pg_locks where not granted;

## Before you write anything corrective

Look first. A backfill run twice is a different problem from a backfill not
run at all, and this is a running app with real data in it — never resolve a
schema question by dropping something to see what breaks. If a change has
already half-landed, fix forward with a small commit; rolling back a schema
change is worse than going on. If only the first of the two deploys is done,
say so plainly: the second one is still owed.
