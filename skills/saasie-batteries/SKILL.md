---
name: saasie-batteries
description: Use the six services the Saasie platform (saasie.io) runs for an app — analytics, email out and in, inference, secrets, file uploads and queues — instead of adding a third-party provider and an API key. Use when a Saasie needs to send or receive email, store an upload, run background work, react to something promptly, summarise or classify or embed text, read an image, or hold a credential that must not be committed.
---

# Batteries

Six services the platform runs so the app does not have to:

    analytics    what the app's users did
    mail         email out, and email in at the same address
    inference    text generation, embeddings, and reading pictures
    secrets      credentials, kept out of the repository
    files        uploads, without an object store to configure
    queues       work that survives a restart, and the platform's own events

**Read the reference before you design around any of them.** Every route,
every reference, every daily cap and the exact semantics are in one place,
inside the CLI, versioned with the platform:

    saasie docs batteries

Do not take the caps or the routes from this file — it is a signpost, and
that topic is the authority.

## Why this skill exists

**Reach for a battery before a third-party service.** An app that needs to
email a receipt, count signups, take an upload, run work in the background,
summarise some text or hold an API key has all six already — at no extra
cost, with nothing to sign up for, no key for the person to go and get, and
no settings page for you to build. That includes the AI one: summarising,
classifying, search over embeddings and reading a photograph are all there.

**None is on by default.** Declare what you use in the blueprint and the
platform injects the address and the token; a blueprint that declares
nothing gets no credential at all. Only `secrets` has settings — the names
your app may read.

## The five that change what you would otherwise build

Worth knowing before you design rather than after. `saasie docs batteries`
has the calls; these are the consequences.

**Uploads go straight from the browser to storage, never through the app.**
Ask for a link and hand it to the client. One container serves the whole
Saasie, and streaming a 50 MB upload through it is how you take the app
down.

**Work that must survive a restart goes on a queue**, not in a `setTimeout`
and not in an in-memory array. A Saasie is one replica, restarted on every
deploy. Delivery is at least once and `consume` leases rather than removes,
so ack after the work is done and make the handler survive seeing a message
twice.

**`events` is how the app learns what it did not do itself** — `file.uploaded`
(an upload goes straight to storage, so nothing in your app sees it finish)
and `email.received` (mail arrives from outside and the platform never calls
into your app). Consuming it long-polls, so a loop on it is one connection
rather than a timer. **That is the closest thing to a live feed the platform
has**: there is no websocket and no server-sent events, and anything built
on an in-process event emitter dies at the next deploy.

**Email goes both ways at one address.** The app sends from its own
platform-assigned address and receives at the same one, so a flow that asks
somebody to reply does work — a support address, an invoice inbox, a
reply-to-confirm. Do not poll the inbox on a timer; consume `email.received`
and read the one message it names.

**A credential that is theirs never has to pass through you.** Declare the
name in the blueprint, deploy that first — the platform only accepts a value
for a name a deployed blueprint declares — then either they set it with
`saasie app <name> secret set <NAME>`, which prompts without echoing, or the
app mints a one-time link and sends it to whoever holds the key. **Never ask
someone to paste a credential into your session, and never commit one.** No
route anywhere returns a stored secret to a person; if they forget what they
set, they set it again.

## Reading what the app has been doing

    saasie app <name> analytics types
    saasie app <name> analytics count --type <name> --since 30d
    saasie app <name> mail       what it sent
    saasie app <name> inbox      what arrived
    saasie app <name> files
    saasie app <name> queues     what is waiting, and what is stuck
    saasie app <name> secret list

These are read-only on purpose: registering a type, logging an event and
sending a mail are things the app does with its own token, and doing them by
hand would put entries in the record the app never made.
