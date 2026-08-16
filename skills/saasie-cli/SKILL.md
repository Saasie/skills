---
name: saasie-cli
description: Install the `saasie` command line tool and log in to saasie.io. The login is a one-time code emailed to the person you are working with, so it needs them at the keyboard — do it before any long stretch of work. Use this when a saasie command reports it needs a token, when `saasie whoami` fails, when the shell cannot find `saasie`, or when an install or a push is refused by a sandbox egress allowlist.
---

# The saasie CLI, and logging in

Everything on this platform happens through one command line tool. There is
no web console to fall back to, so prefer the tool's own account of itself
over anything written here: `saasie --help` lists every command, `saasie
<command> --help` explains one, and `--json` on any of them gives you output
you can parse.

This is the one thing that cannot defer to the CLI, because you do not have
it yet. Everything after this step does.

## Install

    curl -fsSL https://saasie.io/install.sh -o install.sh
    less install.sh
    sh install.sh

Read it first if you like — it is short, and it is the authority on what it
does: it picks a build from `uname`, checks it against
https://saasie.io/dl/SHA256SUMS, and copies it into the first writable of
`/usr/local/bin` and `~/.local/bin`. Be clear-eyed about what that buys,
though. The checksums come from the same host as the binary, so they catch a
truncated download rather than a compromised saasie.io.

If you would rather not run a script, take the file directly — every build
is listed at https://saasie.io/download/:

    curl -fsSL --compressed https://saasie.io/dl/saasie-linux-x64 -o saasie
    chmod +x saasie

Then check it, and do not continue until it prints a version:

    saasie --version

`saasie: command not found` means the installer wrote to `~/.local/bin` and
that is not on your PATH:

    export PATH="$HOME/.local/bin:$PATH"

To install somewhere else, note that the variable goes on `sh`, not on
`curl` — in a pipeline a prefix assignment applies to the left-hand command
only:

    curl -fsSL https://saasie.io/install.sh | SAASIE_INSTALL_DIR=./bin sh

The tool keeps itself current: a few times a day it installs a newer build
before the command runs. `SAASIE_NO_UPDATE=1` turns that off for a run.

## Log in — the one step you cannot do alone

    saasie whoami

If that answers, you are logged in and there is nothing to do; the token is
stored on the machine, so anyone who has deployed from here before is
already through.

If it does not, an account **is** an email address. There is no password, no
browser step and no card.

    saasie otp their@email.example --for "<what they asked you for>"

Pass `--for`, in their words. It goes in the email, so what lands in their
inbox says which conversation it belongs to rather than being six
unexplained digits from a platform they may not have heard of:

    saasie otp them@example.com --for "building the recipe box you asked for"

Then stop and ask them for the code, in one short message:

> I have sent a login code to their@email.example — it arrives from
> saasie.io within a minute. Paste it here and I will carry on.

    saasie token <the-code>
    saasie whoami

The code expires in ten minutes. If they take a while, send another with
`saasie otp` rather than trying the old one.

**Ask for the address at the start of a job, not when you hit the wall.** It
is the one thing you cannot do on their behalf, and nothing can be created
without it. An hour of work followed by "now I need you" is the failure this
avoids.

## Sandboxes and egress allowlists

Four hosts have to be reachable, and nothing else does:

    saasie.io            the installer, the instructions, the downloads   443
    api.saasie.io        the control plane — every saasie command         443
    git.saasie.io        the Git remote you push to                      2222
    *.saasie.app         the deployed Saasie, so you can check it         443

If the environment blocks them, that is a setting for the person to change
— say so in one line and send them to https://saasie.io/with-your-agent/,
which names the switch per agent. Do not try to route around it.

If 2222 is the one they cannot open — it usually is — you do not need it.
Git also runs on 443, authenticated with your API token instead of a key:

    git config --global credential.helper '!saasie git-credential'
    git remote add saasie "$(saasie app <name> git get-url --protocol https)"

Then the whole flow is 443 to three hosts and you can skip `key add`
entirely. On someone else's machine, say that you set a global git config —
it is theirs, not yours.

If saasie.io itself is blocked there is no second source to install from.
Say so plainly and stop.
