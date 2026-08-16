---
name: saasie-debug
description: Diagnose a Saasie (saasie.io) that is not serving what it should — a failed or timed-out build, a URL that 502s or shows "A Saasie is being built here", a build that says `live` while the old code keeps serving, a file missing at runtime, or a deployed app missing a change that is right there in the editor. Use instead of running the app locally; the deployed Saasie is the only thing that tells the truth about this.
---

# When a Saasie is not serving what it should

Read the thing that is actually failing. A green local run says nothing
here: the build runs on linux/amd64 from the Dockerfile, there is no
database at localhost, and what actually breaks is deployment-shaped — a
port nothing listens on, a health path that 404s, a file `.dockerignore`
kept out of the image. Do not install dependencies, start a dev server or
run `docker build` locally to work out what is wrong.

The two authorities, both inside the CLI and versioned with the platform:

    saasie docs deploy       the rollout model, and why a green build proves nothing
    saasie app --help        every command below, and what each one reads

## The five commands

    saasie app <name> build list            what happened, newest first
    saasie app <name> build show <number>   one build, its URL, why it failed
    saasie app <name> status                what is running right now
    saasie app <name> logs [<service>]      what it said on the way up
    saasie app <name> logs --previous       what it said before it died

`build show` is the right question **only until a build finishes**. A build
reports `live` once the deployer applied it, which stays true while the
container it started fails on boot. From there `status` and `logs` are the
ones that answer — they read the cluster rather than the control plane's
records, which is the whole point of them. `--json` works on all of them.

`build list` mixes deployments: main is production, every other branch is a
preview with its own URL, and neither supersedes the other — so more than
one build can be live and they are all correct.

## Work through it in this order

**1. Is anything deployed at all?** The URL saying *"A Saasie is being built
here"* is the placeholder the platform serves on a name that has been
claimed but never deployed. It answers 503 on every path, so it is not your
app, and `/health` returning it is not your app being healthy. Check `build
list`: either there is no build — the push did not reach the remote, or went
to a branch other than main — or the newest one is not `live`.

**2. Did the build fail?** `build show <number>` names the cause. On a first
deploy it is usually a port nothing listens on, a health path that 404s, or
a lockfile the Dockerfile copies that the repository does not have. On an
app that was already deploying it is almost always in your diff: a
dependency added to the code and not the manifest, a file the Dockerfile
does not copy, a test step that now fails. A build gets 30 minutes and the
first has no layer cache; if it genuinely times out, look for a dependency
install repeated in every stage or a build context full of `node_modules`.

**3. Green build, and the URL 502s or never answers.** Three causes, in this
order: the server is bound to `127.0.0.1` instead of `0.0.0.0`; the health
path needs a session or redirects to a login page, so the platform never
sees the container become ready; the port in the blueprint, the port the app
binds and `EXPOSE` do not all agree — and `$PORT` is unset unless the
blueprint declares it. `status` says which, and when the health path is what
is failing it prints the platform's own reason under that service: the
status code it got, that the connection was refused, or that it timed out.
**That line is the answer — read it before changing anything.** See
**saasie-blueprint**.

A container whose health path does not answer is up, unready and silent:
nothing crashes, nothing restarts, and the log stays empty. An empty log is
evidence, not a dead end.

**4. The build says `live` and the app is still the old one.** The failure
that looks most like success. A rolling update does not stop the old version
until the new one answers its health path, so if the new one never does, the
old one keeps serving indefinitely. A pod that is running, has never
restarted, and has logged nothing at all is blocked before it listens — most
often a migration waiting on a lock the old version holds, which is
**saasie-migrations**. Do not push again to find out: a second build cannot
fix a first one that is stuck, and it queues behind it.

**5. It is live, but the change is not there.** Either the work was never
committed or it is on a branch you did not push — a push carries commits on
the branch you name, not the working tree and not the stash — or you are
curling the wrong hostname, because a blueprint with more than one service
has no `https://<name>.saasie.app` and that name answers 404. Going forward,
the cheapest reliable check is to make the running code state its own
version and read it over the public URL.

**6. Runtime failures that look like bugs in the code.**

- *A file is missing that is right there in the repo* — `.dockerignore`
  excluded it, or a multi-stage Dockerfile never COPYed it out of the build
  stage.
- *The app starts, then dies on its first query* — the migrations never ran.
  Nothing runs them for you.
- *It works with docker compose* — nothing reads `docker-compose.yml`. Every
  container in it has to be a service in saasie.yaml or a declared database.
- *A battery call answers 403 on a preview* — a preview may read and may not
  destroy: no setting a secret, minting a link, deleting a file or acking a
  message. That is the preview working correctly.
- *A battery call answers 429* — a daily cap, reset at midnight UTC.
  Retrying will not help until then; `saasie docs batteries` has the numbers.

## Looking at the data

    psql "$(saasie app <name> db get-url)"
    saasie app <name> queues        what is waiting, and what is stuck
    saasie app <name> inbox         what has been sent to it
    saasie app <name> files

If none of it explains itself, say so in your final message rather than
debugging against an environment that is not the one running the app. Do not
hand over a Saasie whose latest build is not `live`.
