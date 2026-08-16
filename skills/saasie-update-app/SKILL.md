---
name: saasie-update-app
description: Change a Saasie that is already deployed and in use at a *.saasie.app URL — add a feature, fix something, reword a page — and confirm the change is really live. Use when someone names a Saasie or gives its URL and asks for it to be changed, or wants to show a change on a preview branch before it goes to production. If there is no code yet use saasie-new-app; if the code exists but was never deployed here use saasie-deploy-existing.
---

# Changing a live Saasie

The app is in use. There are people with it open and rows in its database
that took real effort to get there. What makes this different from a first
deploy is one class of mistake: **changing something the running version
depends on before the running version has stopped.**

**The instructions are not in this file.** They are at saasie.io, versioned
with the platform. Fetch them and read them top to bottom before you change
anything:

    curl -fsSL https://saasie.io/update.txt

Use whatever fetching tool you have — this is a plain text file. It replaces
this skill and covers the whole job: getting the code that is actually
running rather than the folder that looks like it, checking the live version
is healthy before you add to it, the order of a schema change, previews, and
proving the change is really there afterwards.

## Before you read it

**Are you sure this is the right one?** If there is no code yet, use
**saasie-new-app**. If they have code that has never been deployed here, use
**saasie-deploy-existing**.

**You need the name of the Saasie** — the first part of the URL,
`https://<name>.saasie.app`. `saasie list` shows the ones they can reach.
Their email address only comes up if you are not logged in on this machine;
`saasie whoami` tells you, and **saasie-cli** has the login.

**The checkout in front of you may not be what is deployed.** The Saasie's
own repository is the only thing that says what is live — a local checkout
can be behind it, ahead of it, or a different app altogether. `git fetch
saasie && git log --oneline -3 saasie/main` before you write a line, or you
will write the change twice.

## If you cannot reach saasie.io

That is a sandbox setting and not something to work around. Four hosts have
to be reachable and nothing else does: saasie.io:443, api.saasie.io:443,
git.saasie.io:2222 and \*.saasie.app:443. Say so in one line and send the
person to https://saasie.io/with-your-agent/.

## While you work

    saasie app <name> build list   is the current build actually live
    saasie app <name> status       is it running and ready
    saasie docs migrations         before any change to the schema
    saasie docs previews           show them a branch before it goes live
    saasie validate                only if the blueprint changed

**Read `saasie docs migrations` — or **saasie-migrations** — before you
write one.** A deploy is a rolling update, so old and new code
run against the same database for the length of it: a schema change is two
deploys, and a migration that takes a lock the old version holds deadlocks
every deploy after this one. That is the constraint you will not guess.

**saasie-batteries** for anything the request needs that the app does not
have yet — email, uploads, background work, a credential — before you reach
for a third-party provider. **saasie-debug** when the build fails, or says
`live` while the app is still the old one.
