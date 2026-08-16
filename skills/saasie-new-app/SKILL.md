---
name: saasie-new-app
description: Build a small web app or website from a description and get it live on a URL as a Saasie (saasie.io), when there is no code yet. Use when someone asks for an app to be built and hosted, wants something they described put online, or asks for a site deployed and handed back as a link. If a codebase already exists use saasie-deploy-existing; if the Saasie is already live use saasie-update-app.
---

# Building a new Saasie

A Saasie is one small, focused web app — or one website — deployed and
reachable at a URL, for one person or a small group. You build it, deploy
it, and hand back a link.

**The instructions are not in this file.** They are at saasie.io, they are
versioned with the platform, and they are short on purpose. Fetch them now
and read them top to bottom before you write anything:

    curl -fsSL https://saasie.io/new.txt

Use whatever fetching tool you have — this is a plain text file. It replaces
this skill and covers the whole job: installing the CLI, the login, claiming
the name, the contract your repository has to satisfy, pushing, and what to
hand over at the end.

## Before you read it

**Are you sure this is the right one?** If there is already a codebase — a
project they built with you or another agent, a folder with code in it — use
**saasie-deploy-existing** instead; following the file above would rebuild
their app from scratch, which is not what they asked for. If the Saasie is
already deployed and they want it changed, use **saasie-update-app**.

**Ask for their email address now, in one line.** Creating a Saasie requires
an account and an account is an email address. It is the one thing you
cannot do on their behalf, and asking an hour into the work — after they
have gone to make coffee — is the mistake this avoids. See **saasie-cli**
for the login itself.

## If you cannot reach saasie.io

That is a sandbox setting and not something to work around. Four hosts have
to be reachable and nothing else does: saasie.io:443, api.saasie.io:443,
git.saasie.io:2222 and \*.saasie.app:443. Say so in one line and send the
person to https://saasie.io/with-your-agent/, which names the switch to
change in the agent they are talking to.

If you cannot install the CLI either, stop and say so. There is no second
source to fall back to.

## While you work

The reference material lives in the CLI, not on the web:

    saasie docs contract     what a repository has to provide
    saasie docs blueprint    saasie.yaml, in full
    saasie docs deploy       what a push does, and how to know it worked
    saasie docs batteries    the six things the platform runs for you
    saasie docs previews     every branch gets a running URL
    saasie docs migrations   read before the app touches a database

`saasie --help` lists every command and `saasie <command> --help` explains
one. Prefer those over inferring behaviour.

These skills carry the parts that are easy to get wrong: **saasie-blueprint**
for saasie.yaml, **saasie-batteries** for what the platform already runs so
you do not add a provider, **saasie-migrations** before the first schema
change, and **saasie-debug** when a build fails or the URL does not answer.
