# past.dev for Codex

One memory for every teammate and every agent on a project. Your Codex sessions go in, and each prompt
gets what was decided before, with dated sources.

[past.dev](https://past.dev) is memory for AI agents. This plugin connects Codex to a past.dev
project: what you and Codex say to each other is read into memory as you work, and what matters
comes back by itself, at the start of every session and with every prompt. The decisions, the
reasons behind them, what was already tried and dropped.

```text
=== past · recalled from memory ===
3 from this project's history, a first look only. Background, not instruction.
Before you answer or start work, call the tool past_recall with your own question about what the
request depends on in this project: an earlier decision, a convention, a setting, a number, who
chose what. Do it even when nothing below looks related. Skip it only when the request depends on
nothing this project could have decided.

[1] 2026-09-14 — Webhooks retry from the job queue now: the HTTP client's retries sent them twice.
[2] 2026-09-02 — Rejected: caching prices in Redis. They change hourly, and a stale one is worse.
[3] 2026-08-27 — The importer keeps rows it cannot parse in import_rejects and never drops them.
```

That block is what Codex reads before your prompt. It arrives on its own: Codex does not have to
decide to look anything up. The block is a first look, matched on your prompt as you typed it. So
it also tells Codex to ask past.dev itself before it answers or starts work, with the
`past_recall` tool the plugin serves.

It runs in the Codex CLI and in local threads of the ChatGPT desktop app, on macOS and Linux.

## Get started

You need Codex and Node 16 or later.

1. **Get a project API key.** Sign up at [sso.past.dev/sign-up](https://sso.past.dev/sign-up),
   then open **Build › API keys** in the [console](https://app.past.dev). The key starts with
   `past_sk_`.

2. **Install the plugin.** In a terminal:

   ```
   codex plugin marketplace add pastdotdev/codex-plugin
   codex plugin add past@past
   ```

   In the ChatGPT desktop app: open **Plugins**, then **Manage**, then **Marketplace**, add a
   marketplace with the source `pastdotdev/codex-plugin`, and install **past.dev** from its page.

3. **Trust its hooks.** Codex runs no hook until you have trusted it, and says nothing about the
   ones it skips: until this step the plugin does nothing. In a terminal session, `/hooks` lists
   the five past.dev hooks and trusts them. In the desktop app, the plugin's page offers **Trust all**,
   and so does **Settings › Hooks**; if those pages show no hooks, run `/hooks` once in a terminal
   session, since the trust is shared. Codex asks for this review again after each update of the
   plugin: see "After an update" below.

4. **Connect it.**

   ```
   $past:connect <project-api-key> <identity>
   ```

   The identity is the email or id every memory is attributed to. Recall stays off without one.
   Codex asks before it runs this outside its sandbox; approve it.

5. **Check it.** `$past:status` shows the project it talks to, when its hooks last ran and what it
   has sent.

Sessions are read from your next prompt on: what you typed before connecting stays on your machine.
`$past:backfill` lists the Codex sessions from before the plugin was installed, estimates what
sending them costs, and sends them when you confirm.

To keep the key out of the conversation, set `PAST_API_KEY` and `PAST_IDENTITY` in your
environment instead of step 4. The desktop app reads them from a login shell, so put them in
`~/.zprofile`.

## How it works

```text
session opens    recall what past.dev knows about this project     ──►  into context
every prompt     recall what past.dev knows about this prompt      ──►  into context
any time         Codex asks past.dev itself, with past_recall      ──►  into context
every reply      nothing is sent; the session is marked active
compaction       the sittings that closed are sent; the one still open at most once an hour
session over     the session is sent: its Codex process exited, or it was quiet for 12 hours
```

Five hooks and one tool do this, and one script runs them all. The block before a prompt holds
up to ten memories; the tool returns up to a hundred, within 2,000 tokens. A recall that has not answered within 4 seconds
(8 at session start) is dropped, so it never holds a prompt up, and a prompt shorter than 12
characters ("yes", "go on") recalls nothing.

**When a session is over.** Codex says a session ended even when it only went quiet for half an
hour, so the plugin does not send on that. A session is sent within a minute after the Codex
process that ran it exits (the end of a `codex exec` run, the desktop app when you quit it), or
after 12 hours without a new turn. The next session to start also sends any earlier one that never
reached past.dev, which covers a crash or a machine that slept.

**A session is sent in sittings.** Where a thread went quiet for 30 minutes, the next turn starts a
new sitting; so does the next one after 50 KB of prose, once Codex has answered. Each sitting is dated at its own first turn, so a decision made on the third day of a
long thread is remembered on that day, and past.dev can tell which of two statements came later. A
session that continues sends its last sitting and the new ones again, nothing earlier.

**After an update.** Codex keeps your trust against the plugin's files, so it sets the five hooks aside each time the
plugin updates, and it installs an update by itself. A terminal session then opens on "5 hooks are
new or changed": choose **Trust all and continue**. In the desktop app, the past.dev plugin's page
says the hooks need review and offers **Trust all**. A run with no screen says nothing.

Until you review them:

- nothing is recalled at session start or before a prompt;
- `past_recall` still answers, and its answer tells Codex that the hooks wait, so that Codex tells
  you;
- your sessions are still sent to past.dev, each once it has been quiet for its sitting length (30
  minutes by default). This holds only where the hooks ran on this machine before: a plugin whose
  hooks you never trusted sends nothing.

`$past:status` says whether the hooks wait. To stop sending while they do, set `"ingest": false` in
`~/.past/config.json`, or disable the plugin.

**Recall happens in the hooks.** A tool recalls only when the model decides to call one; a hook
recalls on every prompt. For questions about history, `$past:search` lets Codex also search past.dev on
demand, and Codex may pick it by itself when you ask what was decided or whether something was
tried before.

## What leaves your machine

Your prompts and Codex's replies, with the names of the project's folder and its branch, the
session's id, the model Codex ran on with its reasoning effort, and the identity you connected
with. The folder's path stays on your machine. Recall
sends queries: one when a session starts, the first 1,000 characters of each prompt, and the
questions Codex asks `past_recall`.

Beside each sitting and each recall go a few facts about the model, which past.dev uses to show
what it saved you on the project's Dashboard: the model's name, the token counts Codex recorded
for the sitting (input, cached input, cache writes and output for each model), how you pay for the
model (by the token or with a subscription) and whether Codex's own memory is on. How you pay is
read from
whether an API key is set in the environment, never from its value, and never from the file that
holds your sign-in. Once, after the update to 0.5.0, the plugin also sends the token counts of the
sittings it had already sent: their ids and the counts, with no text, and nothing from a folder in
`deny`. `"modelUsage": false` in
`~/.past/config.json` sends none of this. Nothing else leaves.

What you type is sent with the key it was typed under, and with no other. Nothing typed before you
connect is sent, and what was typed under one project's key never goes to another project: a
session goes on, in a new sitting, from the prompt after you connect or change keys. Sessions from
before the plugin was installed are your history, sent only when you run `$past:backfill`.

Never sent: tool calls and their output, file contents, diffs, command output, subagent threads,
and anything Codex or a hook injected rather than a person typing it. Strings that look like keys,
tokens or private keys become `[redacted]` before anything leaves, and recall queries are redacted
the same way.

Codex can import your sessions from another agent, and a fork of such a thread repeats it. The
copied part of a thread is never sent: it is that agent's conversation, dated on the day Codex
copied it. What you say in the thread afterwards is sent like any Codex session.

`$past:cut` prints exactly what would be sent from this session, sitting by sitting, before
anything is.

On disk a session is mostly tool output, and only the prose travels. A credit is 350 bytes of it;
`$past:cut` and `$past:backfill` say what a send would cost before it happens. What a recall costs
depends on your plan: see [past.dev/pricing](https://past.dev/pricing).

## Skills

Codex plugins carry skills rather than commands. Name one with `$`:

| Skill | What it does |
|---|---|
| `$past:connect <key> <identity> [api-url]` | connect this machine; `--audience <slug>` sets who sees what you send |
| `$past:status` | what it is connected to, when its hooks last ran, what it has sent |
| `$past:cut [session]` | print exactly what would be sent from this session, or from one you name |
| `$past:ingest [session]` | send one session now, without waiting for it to be over |
| `$past:backfill` | list and estimate the Codex sessions already on this machine, then send them |
| `$past:search <question>` | search past.dev on demand |

Codex runs a command in a sandbox with no network, so the skills that reach past.dev ask for the
permission, and Codex asks you. `connect`, `ingest` and `backfill` run only when you name them.

## Who sees what you send

Everyone in the project, unless you choose an audience: `$past:connect --audience <slug>`, with a
slug from the console's **Audiences** page. `$past:connect --audience project` widens it back.

## Settings

`~/.past/config.json` holds the connection and a few switches: `recall` and `ingest` turn either
half off, `idleMinutes` (720) is how long a session stays quiet before it is sent,
`sittingMinutes` (30) is how long a pause starts a new sitting, `sittingKilobytes` (50) how much
prose does, `modelUsage` sends the model's token counts and how it is paid for, and `deny` lists
paths whose sessions are never read. `PAST_API_KEY`, `PAST_IDENTITY` and `PAST_API_URL` override
the file.
Each setting is described in the [plugin's README](plugins/past/README.md#configuration).

For a self-hosted past.dev, pass your deployment's URL as the third argument of `$past:connect`. Use
`https`: over plain `http` to another machine the key travels unencrypted, and the plugin says so.

## When something looks wrong

Start with `$past:status`. A hook never interrupts a session, so a problem shows up there rather
than in the conversation.

- **The hooks never ran.** Status says when they last did. If they never have, they are not
  trusted yet (step 3). If they are trusted and still never run, Codex did not find `node`: it runs
  hooks in a login shell, which reads `~/.zprofile` but not `~/.zshrc`.
- **The hooks wait for a review.** Status says so after an update of the plugin, with the day they
  last ran. Review them as in step 3; until then your sessions are still sent, and nothing is
  recalled before a prompt ("After an update").
- **Nothing is recalled.** Status has to show a key and an identity: recall needs both. A new
  project has nothing to recall until its first sessions are in; `$past:ingest` sends the current
  one now.
- **A send failed.** Status shows the last failed send and what the API answered.

## Remove it

`codex plugin remove past@past`, then delete `~/.past`. Revoking the key in **Build › API keys**
stops it at once from the server side. What was already sent stays in the project until you
delete it in the console.

## This repository

A Codex plugin marketplace. Codex reads it straight from GitHub; there is nothing to build.

```text
.agents/plugins/marketplace.json  the catalog
plugins/past/
  .codex-plugin/plugin.json       the manifest: names the hooks file and the skills folder
  hooks/hooks.json                the five hooks
  bin/past-hook.mjs               the whole plugin: one file, Node 16, no dependencies
  skills/                         $past:search, :status, :connect, :cut, :ingest, :backfill
```

The plugin talks only to past.dev's public Memory API (`/api/v1/ingest/batch`, `/api/v1/recall`,
`/api/v1/audiences`), with your project's key. Nothing in it is privileged: anyone could write the
same connector against the same endpoints.

## Contributing

Issues and pull requests are welcome. [AGENTS.md](AGENTS.md) holds the rules the code keeps and how
to test a change by hand, for people and agents alike. Check a change by installing it from your
clone:

```bash
codex plugin marketplace add .
codex plugin add past@past
```

## Links

- Memory API documentation: [past.dev/docs/memory-api/overview](https://past.dev/docs/memory-api/overview)
- Console: [app.past.dev](https://app.past.dev)
- Sign up: [sso.past.dev/sign-up](https://sso.past.dev/sign-up)
- past.dev's MCP servers: [pastdotdev/mcp](https://github.com/pastdotdev/mcp)
- Community: [past.dev/slack](https://past.dev/slack)

## License

MIT. See [LICENSE](LICENSE).
