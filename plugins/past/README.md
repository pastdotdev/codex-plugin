# past.dev for Codex

One memory for every teammate and every agent on a project. Your Codex sessions go in, and each prompt
gets what was decided before, with dated sources.

It runs in the Codex CLI and in local threads of the ChatGPT desktop app, on macOS and Linux.

## Install

In a terminal:

```
codex plugin marketplace add pastdotdev/codex-plugin
codex plugin add past@past
```

In the ChatGPT desktop app, with no terminal: open **Plugins**, then **Manage**, then
**Marketplace**, add a marketplace with the source `pastdotdev/codex-plugin`, and install **past.dev**
from its page.

## Trust the hooks

Codex runs no hook until you have trusted it, and says nothing about the ones it skips, so until
this step the plugin does nothing. In a terminal session, `/hooks` lists the five past.dev hooks and
trusts them. In the desktop app, the past.dev plugin's page offers **Trust all**, and so does
**Settings › Hooks**; if those pages show no hooks, run `/hooks` once in a terminal session, since
the trust is shared. Codex asks for this review again after each update of the plugin.

## After an update

Codex keeps your trust against the plugin's files, so it sets the five hooks aside each time the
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

## Connect

```
$past:connect <project-api-key> <identity> [api-url]
```

The project API key starts with `past_sk_` and comes from **Build › API keys** in the
[console](https://app.past.dev) (not the project's id, and not the organization's `past_mk_`
management key); the identity is who every memory is attributed to, and the API URL is for
self-host only. Codex asks before it runs this outside its sandbox; approve it.

To keep the key out of the conversation, set `PAST_API_KEY` and `PAST_IDENTITY` in your
environment instead. The desktop app reads them from a login shell, so put them in `~/.zprofile`.

The connection lives in `~/.past/config.json`. If this machine is already connected to past.dev, there
is nothing to do: `$past:status` shows it.

## What it does

| Hook | When | What |
|---|---|---|
| `SessionStart` | a session opens | recalls this project's history and puts it in context |
| `UserPromptSubmit` | every prompt | recalls the ten memories closest to the prompt and puts them in context |
| `Stop` | after each reply | stamps the session's activity; sends nothing itself |
| `PreCompact` | the context is about to be compacted | sends the sittings that closed since the last send; the one still open at most once an hour |
| `SessionEnd` | Codex unloads a session | makes sure the session will be sent; sends nothing itself |

**When a session is sent.** Codex says a session ended even when it only went quiet for half an
hour, so the plugin does not send on that. A session is sent within a minute after the Codex
process that ran it exits (the end of a `codex exec` run, the desktop app when you quit it), or
after 12 hours without a new turn (`idleMinutes`). Before a compaction, the sittings that closed
since the last send go too, and the one still open at most once an hour.

`SessionStart` also sends any earlier session that never reached past.dev and has gone idle, which is
what covers a crash or a machine that slept.

**A session is sent in sittings.** A new sitting starts where the session went quiet for 30
minutes (`sittingMinutes`): nobody wrote and Codex ran nothing. One also starts once the sitting
so far holds 50 KB of prose (`sittingKilobytes`), after Codex's reply, so a thread that never pauses
is cut all the same. Each sitting is dated at its own
first turn, and what past.dev remembers takes the date of the sitting it came from, so something said
on the third day of a thread that ran for three days is dated that day. A prompt and its reply stay
together while Codex works on it, however long. When a session continues, only its last sitting
and the new ones are sent again.

**Imported sessions.** Codex can import your sessions from another agent, and a fork of such a
thread repeats it. The plugin never sends the copied part of a thread: it is that agent's
conversation, and Codex dates the copy on the day it was made. What you say in the thread
afterwards is sent like any Codex session.

## What leaves this machine

The prompts, the replies, the project and branch names, and the model each sitting ran on with
its reasoning effort.

Beside them, while `modelUsage` is on: the token counts Codex recorded for each sitting (input,
cached input, cache writes and output for each model), how the model is paid for (by the token or
with a subscription) and whether Codex's own memory is on. past.dev uses them to show what it saved
on the project's Dashboard. How the model is paid for is read from whether an API key is set in the
environment, never from its value, and never from the file that holds your sign-in. Once, after the
update to 0.5.0, the token counts of the sittings already sent go too: their ids and the counts,
with no text, and nothing from a folder in `deny`. That is all.

Not sent: tool calls and their output, file contents, diffs, command output, subagent threads, and
anything Codex or a hook injected rather than a person typing it. Strings that look like keys,
tokens or private keys are replaced with `[redacted]` before anything is sent.

Run `$past:cut` to read exactly what would be sent, before you send it.

## Skills

Codex plugins carry skills rather than commands. Name one with `$`:

| Skill | Does |
|---|---|
| `$past:connect` | store the key, identity and audience in `~/.past/config.json`, mode `600` |
| `$past:status` | what it is connected to, when its hooks last ran, what it has sent |
| `$past:cut [session]` | print exactly what would be sent from this session, or from one you name |
| `$past:ingest [session]` | send one session now |
| `$past:backfill` | list and estimate, then send, the Codex sessions already on this machine |
| `$past:search` | search past.dev from the terminal, for you; Codex uses its `past_recall` tool for itself |

**And a recall tool.** The plugin also serves `past_recall`, on a small MCP server of its own
(`.mcp.json`, run by the same script). The block before a prompt is a first look, matched on the
prompt as typed. It tells Codex to call `past_recall` with a question of its own before it answers
or starts work that an earlier decision could bear on, even when the block shows nothing related.
A call returns up to a hundred dated memories, within 2,000 tokens. Each call is one recall, so a
prompt that leads to a piece of work usually spends two: the hook's and Codex's own. The server runs outside Codex's sandbox, so it reaches past.dev without asking, and it only
reads, so its tool is approved in advance. `codex mcp list` shows it as `past`.

Codex runs a command in a sandbox with no network. The skills that reach past.dev ask for the
permission, and Codex asks you. `connect`, `ingest` and `backfill` run only when you name them.

Without an audience everyone in the project sees what you send. `$past:connect --audience <slug>`
narrows it to an audience from the console; `--audience project` widens it back.

## Configuration

`~/.past/config.json`:

```json
{
  "apiKey": "past_sk_…",
  "identity": "you@example.com",
  "apiUrl": "https://api.past.dev",
  "audience": "developers",
  "recall": true,
  "ingest": true,
  "idleMinutes": 720,
  "sittingMinutes": 30,
  "sittingKilobytes": 50,
  "modelUsage": true,
  "deny": ["/Users/you/clients/acme"]
}
```

- `audience` is an audience slug from the console; leave it out and the whole project sees what
  you send.
- `recall: false` stops the reading and keeps the sending. `ingest: false` does the opposite.
- `idleMinutes` is how long a session stays quiet before it is sent (720, twelve hours, by default).
- `sittingMinutes` is how long a session stays quiet before what follows starts a new sitting (30
  by default, 5 at least). Shorter dates what past.dev remembers more closely, in more and smaller
  data points. A session keeps the length it was first sent with.
- `sittingKilobytes` is how much prose a sitting holds before the next turn starts a new one (50
  by default, 10 at least), the cut waiting for Codex's reply. A session keeps the size it was
  first sent with.
- `modelUsage: false` stops the token counts, how the model is paid for and whether Codex's own
  memory is on from being sent. past.dev then has less to work out what it saved from.
- `deny` holds path fragments. A session whose working directory matches one is ignored
  completely — nothing is read and nothing is sent.
- `PAST_API_KEY`, `PAST_IDENTITY` and `PAST_API_URL` override the file.
- Self-host: point `apiUrl` at your own deployment. Nothing else changes. Use `https`: over plain
  `http` to another machine the key travels unencrypted, and `connect` and `status` warn about it.

## If nothing is recalled

Ask for `$past:status`. It says when the hooks last ran. If they wait for a review, the plugin was
updated since: review them again ("After an update"). If they never ran, they are not trusted
yet. If they are trusted and still never run, Codex did not find `node`: it runs hooks in a login
shell, which does not read `~/.zshrc`.

## Requirements

Node 16 or later, on the path of a login shell.

## Where it keeps things

Everything lives in `~/.past/`, a folder only you can open: `config.json` (the connection),
`state.json` (what was sent, as content hashes), `activity/` (one small file per open session, for
the idle timer) and `hosts/` (when the hooks last ran, and the watcher that sends your sessions
while the hooks wait for a review).

## Removing it

`codex plugin remove past@past`, then delete `~/.past`. Revoking the key in **Build › API keys**
stops it immediately from the server side. What was already sent stays until you delete it in the
console.

## License

MIT — see [LICENSE](LICENSE).

## Credits

After `402 out-of-credits`, the plugin pauses the refused operation and keeps unsent data locally.
A write refusal does not pause recall. A recall refusal pauses recall separately.
On later calls, the plugin checks the balance at most once per five minutes for each paused operation.
The plugin resumes when the balance covers the refused call. The server checks the balance again for each request.
Run `$past:status --refresh` after you add credits to check the balance now.
A new API key or API URL starts with no pause from the previous connection.
