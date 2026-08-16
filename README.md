# Saasie skills

Skills that teach a code agent to build, deploy and change a Saasie — one
small, focused web app, live at a URL, for one person or a small group.

**They are signposts, not a second copy of the documentation.** The platform
already states what it requires, in two places that are versioned with it:
the instruction files at [saasie.io/agent.txt](https://saasie.io/agent.txt),
and `saasie docs` inside the CLI. A skill's job here is to fire at the right
moment, send the agent to the right one of those, and carry the handful of
things that are true, expensive, and written down in neither.

That is a deliberate trade. These skills are short and they go stale slowly,
because there is very little in them that *can* go stale.

## Install

As a plugin, which picks up new skills when you update it:

```
/plugin marketplace add Saasie/skills
/plugin install saasie@saasie
```

Or copy the ones you want into a project or your account:

```
git clone https://github.com/Saasie/skills saasie-skills
cp -r saasie-skills/skills/* ~/.claude/skills/
```

Skills in `~/.claude/skills/` are available in every project; skills in a
project's `.claude/skills/` are available in that one.

## The skills

Three describe a whole job. Each one routes to the instruction file for that
situation and fetches it — the file replaces the skill:

| | fetches |
|---|---|
| `saasie-new-app` | `new.txt` — no code yet, a description of what someone wants |
| `saasie-deploy-existing` | `existing.txt` — a codebase that exists and is not deployed here |
| `saasie-update-app` | `update.txt` — the Saasie is live and in use |

Each also carries the two or three things to do *before* reading the fetched
file, because by then it is late: ask for the email address, look at the
working tree, check the checkout is really what is deployed.

Five more load when the work reaches them, and point at `saasie docs`:

| | points at |
|---|---|
| `saasie-cli` | the installer and the one-time-password login. The only one that cannot defer to the CLI, because you do not have it yet |
| `saasie-blueprint` | `saasie docs contract`, `saasie docs blueprint`, `saasie validate` |
| `saasie-batteries` | `saasie docs batteries` — and why to look there before adding a provider |
| `saasie-migrations` | `saasie docs migrations` — read before the first schema change |
| `saasie-debug` | `saasie docs deploy` and `saasie app --help`, in the order failures happen |

## What is in a skill that is not in the docs

This is the part that needs maintaining, and it is deliberately small.
Everything below was verified against the platform source rather than
inferred, and each is a full round trip to discover:

- The file must be named `saasie.yaml`. `saasie validate` will read
  `saasie.yml` or `saasie.json`, and a push only looks for `saasie.yaml`.
- The health path has to answer an *unauthenticated* request. Auth
  middleware in front of every route makes the deploy hang rather than fail.
- A Saasie name is 3–30 characters of lowercase letters, digits and single
  dashes, starting with a letter, so a directory name is not always a legal
  one.
- How the deadlocked-migration failure looks from outside: `live`, unchanged
  app, a pod running with an empty log — and that pushing again queues
  behind it rather than fixing it.
- Which URL to hand over when a blueprint declares more than one service.

## What a person has to do

Two things, once: give their email address, and paste back the login code
that arrives in their inbox. There is no password, no browser step, no
dashboard and no card. Everything else happens through the `saasie` command
line tool.

## Keeping these current

Most of a change to the platform needs nothing here — that is the point of
the shape. What does need a look:

- a new `saasie docs` topic, or one that moves: check the skill that points
  at it still names it correctly
- a new instruction file at saasie.io, or a renamed one: check the three
  workflow skills' URLs
- anything in "What is in a skill that is not in the docs" above becoming
  documented, or ceasing to be true

Nothing here should restate a limit, a route, a cap or a schema. If a skill
starts to, that is the thing to delete rather than to update.
