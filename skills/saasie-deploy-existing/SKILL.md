---
name: saasie-deploy-existing
description: Take a codebase that already exists — a project on disk, a repository, something built in an earlier session — and get it live on a URL as a Saasie (saasie.io), changing as little as possible. Use when someone asks to deploy, host, publish or "put online" a project that is already written. If there is no code yet use saasie-new-app; if this Saasie is already deployed use saasie-update-app.
---

# Deploying a project that already exists

Someone has a codebase and wants it running as a Saasie: live on a URL, with
a database, so they can use it. The job is **not** to rewrite their app and
not to port it onto a recommended stack — there is not one. It is to make
what they have deployable, get it live, and change as little as possible.

**The instructions are not in this file.** They are at saasie.io, versioned
with the platform. Fetch them and read them top to bottom before you change
anything in their repository:

    curl -fsSL https://saasie.io/existing.txt

Use whatever fetching tool you have — this is a plain text file. It replaces
this skill and covers the whole job: the login, what the platform can and
cannot run, the blueprint and Dockerfile you add, secrets, pushing to a
remote without disturbing theirs, and what to tell them at the end.

## Before you read it

**Are you sure this is the right one?** If there is no code yet, use
**saasie-new-app** — writing an app that fits the platform is a much shorter
road than making an existing one fit it. If this Saasie is already deployed
and in use, use **saasie-update-app**.

**Ask for their email address now, in one line.** It is the one thing you
cannot do on their behalf. See **saasie-cli** for the login itself.

**Look at their working tree now, not at the end:**

    git status --short
    git branch --show-current

Only committed work deploys, and only from the branch you push. People ask
for this in the middle of an afternoon's work, on a branch, with half of
what they want to show still unstaged — and if you do not look, the build
goes green and the URL is missing the feature they asked you to deploy. The
file above says what to do about a dirty tree; do not deal with it by
pushing and hoping, and do not resolve it with `git add -A`.

## If you cannot reach saasie.io

That is a sandbox setting and not something to work around. Four hosts have
to be reachable and nothing else does: saasie.io:443, api.saasie.io:443,
git.saasie.io:2222 and \*.saasie.app:443. Say so in one line and send the
person to https://saasie.io/with-your-agent/, which names the switch to
change in the agent they are talking to.

## While you work

The reference material lives in the CLI:

    saasie docs contract     the four things the platform requires
    saasie docs blueprint    saasie.yaml, in full
    saasie docs batteries    what the platform already runs for you
    saasie docs deploy       what a push does, and how to know it worked
    saasie docs migrations   read before the app touches a database

    saasie validate          check the blueprint before pushing
    saasie price             what it will cost, before the first deploy

These skills carry the parts that are easy to get wrong: **saasie-blueprint**
for saasie.yaml and the port and health-path mistakes that produce a green
build and a dead URL, **saasie-batteries** for the platform services an
existing codebase often has its own version of, **saasie-migrations** if it
has a schema to bring with it, and **saasie-debug** for the first build,
which usually fails.
