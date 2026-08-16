---
name: saasie-blueprint
description: Write or fix saasie.yaml — the blueprint a Saasie (saasie.io) is deployed from — and satisfy the four things the platform requires of a repository. Use when adding or editing saasie.yaml, when `saasie validate` rejects a file, when adding a service, a Postgres or Redis database, an environment variable or a declared secret, and when a container is built but never becomes ready because of its port or health path.
---

# The blueprint, and the contract

**Read these two before you write the file.** They are the platform's own
statement of what it requires, they ship inside the CLI, and they are
versioned with it:

    saasie docs contract     what a repository has to provide — four things
    saasie docs blueprint    saasie.yaml in full, with every reference type

Then check what you wrote against the control plane's own parser, which also
confirms every Dockerfile and build context the blueprint names really
exists:

    saasie validate
    saasie price             what this blueprint costs per month

A blueprint `saasie validate` accepts is one that will deploy. Do not push
one it rejects, and do not hand-verify the schema against this file — the
CLI is right and this file is a summary.

## What those topics do not tell you

Four things that are true, cost a full build to discover, and are not in
either topic.

**The file must be named `saasie.yaml`.** `saasie validate` will happily
read `saasie.yml` or `saasie.json` if that is what it finds on disk, and a
push only ever looks for `saasie.yaml` in the repository root. Any other
name validates locally and then fails the push for having no blueprint at
all.

**The health path must answer 2xx to an *unauthenticated* request.** The
contract says the platform polls it; it does not say that an app with auth
middleware in front of every route will redirect the poller to a login page
and never be seen as ready. Exempt that one path. The symptom is a deploy
that hangs rather than fails, which is the worst of both. Add a trivial
`/health` route if there is nothing suitable — cheap, no session, no
database query.

**Three numbers must agree**: `port` in saasie.yaml, the port the process
actually binds, and `EXPOSE` in the Dockerfile. The blueprint's `env` block
is the container's whole environment, so `$PORT` is unset unless you declare
it, and a framework that falls back to its own default when `$PORT` is
missing will listen somewhere else and never become ready:

    env:
      PORT: { service: <this service>, property: port }

Bind `0.0.0.0`, not `127.0.0.1` — a loopback bind is invisible from outside
the container, and the symptom is a green build and a URL that never
answers.

**Adding a second service moves the first one's URL.** One service is at
`https://<name>.saasie.app`; with more than one, each is at
`https://<service>--<name>.saasie.app` and `https://<name>.saasie.app` is
routed to nothing and answers 404. Two services are also two origins, with
the CORS and cookie work that implies.

## The two rules that are not about syntax

**Never put a secret in it.** The file is committed and applied to every
deployment. Database passwords arrive as resolved references; third-party
credentials are declared by *name* under `batteries: secrets:` and their
values set out of band — see **saasie-batteries**. There is deliberately no
reference that resolves to a secret's value.

**It describes the repository, not one deployment.** No names, no hostnames,
no connection strings: every deployment of it — production today, a preview
branch tomorrow — gets its own databases with their own generated passwords
and its own hostnames. That is why values can be references. A blueprint
written this way needs no edit when something else deploys it.
