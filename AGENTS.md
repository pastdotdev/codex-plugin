# past.dev for Codex — working on the plugin

The past.dev plugin for Codex, and the marketplace that carries it. It runs on the developer's machine
and talks to past.dev's public Memory API. Nothing here is privileged: anyone can write the same
connector against the same endpoints with the same key. What a user reads is in `README.md`, and
in full in `plugins/past/README.md`; this file is the rules the code keeps, for whoever changes it.

## How it fits together

```
Codex
  hooks/hooks.json   five hooks          every one passes --host codex
  .mcp.json          one MCP server      past_recall, the script's mcp mode
  skills/*           six skills          every command passes --host codex
            |
  bin/past-hook.mjs <mode> --host codex
            |
  session start   brief        recall into context; sends idle sessions left behind
  every prompt    prompt       recall into context: ten memories, the block naming the tool
  on demand       mcp          past_recall, the model's own recall, on a local MCP server;
                               keeps the watcher going while the hooks wait for a review
  every turn      stop         stamps the activity file, keeps one waiter on the session
  compaction      precompact   sends the sittings that closed; the one still open at most once an hour
  session end     end          makes sure a waiter runs
  detached        idle         the waiter: sends once Codex's process is gone, or after idleMinutes
  detached        counts       once: the token counts of the sittings already sent
  detached        watch        while the hooks wait: sends each thread once it is quiet
            |
  ~/.past/config.json          the connection
  ~/.past/state.json           what was sent and what is open, under hosts.codex
  ~/.past/activity/codex/      one file per open session
  ~/.past/hosts/codex.json     when the hooks last ran, on which version, their model and how it is paid for
  ~/.past/hosts/codex-watch.json   the watcher's process, and when a server last saw it
            |
  POST /api/v1/recall · POST /api/v1/ingest/batch · GET /api/v1/audiences/{slug}
  PUT /api/v1/agent-tokens
```

```
.agents/plugins/marketplace.json  the catalog — this repository is the marketplace
plugins/past/
  .codex-plugin/plugin.json       the manifest: names the hooks file and the skills folder
  hooks/hooks.json                SessionStart, UserPromptSubmit, Stop, PreCompact, SessionEnd
  .mcp.json                       past_recall: the script's mcp mode, started by Codex
  bin/past-hook.mjs               the whole connector, one file, no dependencies
  skills/                         search, status, connect, cut, ingest, backfill
  LICENSE                         the same license: an install copies this folder and nothing else
.github/workflows/check.yml       every pull request: the script parses and runs, the manifests parse
```

Credit refusals persist per operation in this host's state book, under `creditPauses`.
Each pause stores a connection fingerprint, required credits, and the next balance check time.
Use `updateState` for every change. Keep transcript hashes and pending sessions intact on a refusal.
`status --refresh` reads `/api/v1/usage` before it clears a pause. A write pause leaves recall available.

## The script

`bin/past-hook.mjs` is the whole plugin. The rules it keeps:

1. **A hook never breaks the session.** Every mode exits 0, prints valid JSON or nothing, and
   swallows its own failures. `$past:status` is where a person learns something is wrong, so a
   failed send is kept in `state.json` (`lastError`) for it.
2. **Only prose travels.** On disk a session is mostly tool output. Tool calls and their output,
   file contents, diffs, subagent threads and injected turns are cut: sending the transcript would
   cost far more and recall worse, with the conversation buried in it.
3. **The hash gates the send.** `state.json` holds, per session, the hash of the whole session
   rendered in one piece (`hash`) and one hash per sitting (`sittings`). A session whose whole hash
   has not changed is not sent; one that changed sends only the sittings whose hash differs. The
   server charges nothing for an unchanged re-send, but the call still spends a request from the
   key's per-minute budget.
4. **A session is sent when it is over, goes idle or compacts; never from `Stop`.** `Stop` fires
   every turn: it only stamps `~/.past/activity/codex/<session>.json` and keeps one detached waiter
   (`idle` mode) per session. The waiter sleeps in one-minute slices measured on the wall clock,
   since a timer does not count the time the machine is asleep, and sends once Codex's process is
   gone or the last turn is `idleMinutes` old (720 by default). `ensureWaiters` (`Stop`,
   `SessionStart`, `$past:status`) replaces a waiter that died or that an older `WAITER_VERSION`
   started (bump it whenever the waiter changes), and a replacement past its deadline sends at
   once. `PreCompact` sends the sittings that closed since the last send, once each, and the one
   still open only when the session's last send is an hour old (`COMPACTION_RESEND_MS`): a session
   that never goes quiet compacts every few minutes, and sent whole at each one it was a new paid
   revision every time, while the transcript on disk loses nothing. The held sitting keeps its old
   hash in `state.json`, so it goes with the waiter's send. `SessionStart` sends the idle
   sessions that never reached past.dev, and `tidyPending` drops an open session that is gone, empty,
   or in past.dev unchanged and idle. Why `SessionEnd` sends nothing is under "Codex" below.
5. **A recall query is redacted like the content it would send.** It crosses the network exactly
   as ingested content does, and both go through `redact()`.
6. **Backfill estimates before it sends, and never sends the session it runs in.** `backfill`
   lists; `backfill --confirm` sends them all, leaving out the current thread: the hooks send it,
   and a second send would pay for it twice. One session is `ingest`, which sends at once (running
   it is the consent). `cut` defaults to the current thread, then to the most recently written
   transcript.
7. **`state.json` changes only through `updateState`.** Hooks and waiters are separate processes
   running at once. `updateState` takes a lock (`~/.past/state.lock`, a directory, taken over after
   5 s, skipped after 3 s so a hook never hangs), re-reads the file, applies the change and renames
   the new file into place. Never save a copy read earlier: two waiters that sent together would
   erase each other's "sent". A file that does not parse is read again a few times and, if it still
   does not, left as it is: written over, it would lose every session, and the next backfill would
   send them all again.
8. **No dependencies.** Node 16 or later, standard library only, so installing is a clone. `fetch`
   is used where Node has it and the `http` modules where it does not: Codex runs hooks in a login
   shell, whose `node` is often an old one. On Node 16 a stalled `http` call is destroyed when its
   time is up, so it never holds a prompt or a waiter's send. Nothing in the script is newer than
   Node 14 can parse (no `||=`), so on an older Node the hooks stay silent rather than fail.
9. **What is sent for a session does not change by a byte.** The heading and the speaker names
   that `renderTranscript` prints are part of the content hash, and so are `SOURCE`, `AGENT` and
   `SPEAKER` at the top of the script: a changed byte makes `backfill` send every session already
   in past.dev again, as a paid revision. `sittingId` and the cut (`sittingsOf`, `silenceMeter`, the size
   measured on the turns' own text) are fixed too: changed, they move the boundaries of every session that grows afterwards, and the old
   sittings stay in past.dev beside the new ones.
10. **`~/.past` is the person's alone.** The folder is `700` and every file in it is created
    `600`, never written open and narrowed afterwards. A plain-http `apiUrl` on another machine
    sends the key unencrypted: `connect` warns, and `status` says so on its first line.
11. **A session is sent in sittings.** past.dev dates every memory at the time of its data point, and
    decides which of two statements is the later from those times. A sitting starts at the first
    turn after the thread was silent for `sittingMinutes` (30 by default, 5 at least), whoever
    speaks; tool calls and their output count as activity, so a prompt stays with its reply while
    Codex works. One also starts once the sitting so far holds `sittingKilobytes` of prose (50 by
    default, 10 at least), measured on the turns' own text and only once Codex has answered, so a
    thread that never goes quiet is cut all the same and a prompt is never parted from its first
    answer. Each sitting is one data point timed at its first turn, and every changed sitting
    goes in one `/api/v1/ingest/batch` call. `state.json` pins `sittingMinutes` and
    `sittingKilobytes` per session at its first send, so a changed value never moves the boundaries
    of a session already in past.dev; one sent in sittings before the size existed is pinned to no
    size (`0`).

12. **The product is written past.dev.** Every sentence a person reads says past.dev: the READMEs,
    the manifest's display names, the skills' text, what a mode prints. Identifiers keep `past`:
    the plugin and marketplace names (`past@past`, which every hook's trust is keyed on), the skills
    (`$past:status`), `~/.past`, the key prefix `past_sk_` and the data point ids. So does the recall
    block's header, `=== past · recalled from memory ===`: the script drops a block by that exact
    text from the sessions it sends, so a changed header would change how old sessions render and
    send them all again (rule 9). The hooks file keeps its status message, "Recalling from past", for
    the reason it is written once (see "The hooks file is written once").
13. **The recall tool speaks JSON-RPC alone on stdout.** `mcp` mode is a stdio MCP server, started by
    Codex from `.mcp.json` and alive as long as the session. Nothing else may print there: like
    every mode it swallows its own failures, and a failed recall is a tool result that says so
    (`isError`), never a crash. A call is one recall, redacted as every query is (rule 5), and reads
    the same `~/.past/config.json`. Its page (up to a hundred memories within 2,000 tokens, each with
    its moment, a "replaced" mark and the source excerpts) and the prompt hook's ten memories were
    set by measurement: change them with a measurement. The block at the start of a session and the
    block before a prompt both tell the model to call the tool with its own question before it
    answers or starts work, even when the block shows nothing related, and they say so when past.dev
    answered with nothing too. The tool's description and the server's instructions say the same.
    Nothing is printed when past.dev could not be asked. Change this wording with a measurement,
    on prompts that need no recall beside the ones that do. The lines ride inside a block the script already drops from what it sends
    (rule 12), so they change nothing that travels.
14. **A sitting is sent with the connection it was typed under.** `state.json` keeps, per session,
    the connections its prompts were typed under (`connections`, under `hosts.codex`: a fingerprint of the key and the
    address, empty while the machine has no key, each with the time it began; the first covers the
    session from its start). Every hook of a session records a change (`noteConnection`), and
    `connect` does for the sessions still open. A prompt typed under another connection than its
    sitting's starts a new sitting, and a sitting is sent only while its connection is the one in
    force, whichever way the send starts (a hook, the waiter, `ingest`, `backfill`); `cut` does not
    print the others. So what a person typed before connecting, or under another project's key,
    stays on the machine. A session the hooks kept no record of, one from before the plugin was
    installed or before 0.4.1, names no connection: it is cut and sent as it was, so nothing
    already in past.dev moves, and `backfill` still sends the history. A sitting kept back holds its
    last hash in `sittings`, or `null`, and the session's whole hash is written only once every
    sitting is in past.dev. The folder's path is never sent: `metadata.project` is the folder's
    name. `WAITER_VERSION` went to 7 with it.
15. **What a session cost travels beside it, never in it.** While `modelUsage` is on (the default),
    a send carries each sitting's token counts in its item's `agent` object, and a send or a recall
    carries three headers: `X-Past-Model`, `X-Past-Model-Billing` and `X-Past-Agent-Memory`.
    past.dev works out from them what it saved. None of it is rendered, so no hash moves (rule 9),
    and a sitting whose text has not changed is not sent again for its counts.
    - The counts come from the `token_count` lines Codex writes after each request: the thread's
      running total, so a stretch of the thread cost the difference between two readings
      (`tokenMeter`), and a total written twice adds nothing. Cached input and cache writes are
      taken out of the input figure, which holds them. A reading with none before it, or whose
      total went down, takes the last request's own figures, since a thread that continues another
      starts from that one's total. A reading in the copy that opens an imported or forked thread
      sets where the thread's own counting starts and counts for nobody. A reading belongs to the
      sitting that was open when it was written, under the model of the `turn_context` before it.
      A subagent's thread is a rollout of its own, which is never read, so its counts are not sent.
    - The model on a recall is the one Codex names in the hook's input. The tool and `search` run
      outside a hook, so they say the model the last hook named, kept in the hook stamp.
    - How the model is paid for is read from whether an API key variable is set, never from its
      value, and never from the file that holds Codex's sign-in. A hook reads its own environment
      and stamps the answer; the tool, a skill's command and the detached processes say what the
      last hook saw, because Codex hands them a shorter environment.
    - Codex's own memory is on where `config.toml` sets `memories = true` under `[features]` and
      does not set `use_memories = false` under `[memories]`; a file that cannot be read says off,
      which is Codex's default. A profile's own tables are not read.
    - `counts` mode sends, once, the counts of the sittings already in past.dev whose transcript is
      still here: ids and counts through `PUT /api/v1/agent-tokens`, with no content. It never goes
      through ingest. A re-send carries the audience in force now, so it would move a sitting sent
      under another one, and under another project's key it would be a new paid data point; the
      route keeps counts for the data points the project holds and ignores every other id.
      `SessionStart` detaches it while the state's `counts` holds no `doneAt`. It asks with no items
      first, and where the deployment has no such route it tries again a day later. A thread
      started in a folder `deny` names is left out, one sent before the folder was added included
      (0.5.3; 0.5.0 to 0.5.2 sent its ids and counts).
    - `cut` and `status` say what travels beside the text, since that is where a person reads what
      leaves. `WAITER_VERSION` went to 8 with it.

16. **While the hooks wait for a review, the server keeps the plugin going.** Every release sets
    the hooks aside until the person reviews them again (see "Codex" below), and Codex starts the
    recall tool's server all the same. So:
    - `hookState` reads the hook stamp: `never` with no stamp, `waiting` where the last hook ran on
      an older version than `VERSION`, `running` otherwise. A stamp from a newer version is a newer
      copy of the plugin at work beside this one, and counts as running.
    - The tool's answer opens with one line for the model to pass on (`hooksNotice`), read at the
      call: a prompt's hook runs before the model can call the tool, so the stamp is current by
      then. The server's instructions are read when it starts, which can be before the review, so
      they speak of a conversation that holds no recall block. `status` says it on its Hooks line.
    - The server looks three seconds after it starts, then every minute (`tendWatcher`), and while
      the hooks wait it keeps one watcher on the machine (`watch` mode, detached, its pid and the
      server's last look in `hosts/codex-watch.json`). Nothing in this may print: rule 13.
    - The watcher takes up the threads written since the hooks last ran (`unwatched`) and sends one
      once its file has not been written for its sitting length, through `ingestSession`, so what
      travels is what a hook sends (rule 9). Every sitting is closed by then, since the next turn
      starts a new one: the watcher never sends a sitting twice. `watched` in the state book holds
      the file time each thread was last dealt with at; a failed send is tried again later and
      leaves no mark.
    - It keeps the hooks' rules without them: an ignored folder and a subagent's thread are left
      alone, the thread goes on the open list, and the connection it is typed under is recorded at
      every look (rule 14). `connect` records the old and the new connection for those threads
      itself, since the watcher looks once a minute.
    - Hooks that never ran were never trusted: no watcher is started and nothing is sent in their
      place. Keep it so.
    - It leaves when the hooks run again or no server has looked for three minutes, once the
      threads it took up are sent. Bump `WATCH_VERSION` whenever its logic changes, as
      `WAITER_VERSION` for the waiter: a server replaces a watcher of an older one.

## Beside other past.dev plugins

`~/.past` can be shared with another past.dev plugin on the same machine. `config.json` is then one
connection for both. This plugin keeps its sessions under `hosts.codex` in `state.json`, its
activity files in `activity/codex/` and its hook stamp in `hosts/codex.json`. The rest of
`state.json` is never read here, and every write puts it back as it was (rule 7).

## Codex

- **Every release sets the hooks aside.** Codex runs no hook that a person has not trusted, and
  keeps the trust under a key made of the plugin's id, the hooks file's path in the package, the
  event and the hook's position (`past@past:hooks/hooks.json:stop:0:0`), as two hashes: one of the
  hook's definition, and, since Codex 0.164.0 (openai/codex#54619), one of every file under
  `plugins/past/`. The version in the manifest is one of those files, so a release changes the
  second hash whatever else it holds, and all five hooks stop until the person reviews them again.
  Codex installs a release by itself within a minute of starting, asks for the review where it has
  a screen, and says nothing in a run that has none. A release therefore costs every person on the
  plugin one review: put what is ready into one release, and say in its notes that Codex will ask.
  Rule 16 is what the plugin does meanwhile.
- **`VERSION` in the script is the manifest's version, in every release.** Rule 16 knows the hooks
  wait by comparing it with the version they last ran under. 0.5.1 changed words alone and left
  the script at 0.5.0, so a person who had reviewed 0.5.0 got neither the notice nor the watcher
  while 0.5.1 waited for its review; 0.5.2 names itself. The `User-Agent` and the recall tool's
  server name it too.
- **The hooks file is written once.** An edited definition changes that hook's first hash, and a
  renamed plugin or marketplace, a moved hooks file and a reordered entry change the key: each asks
  for a review where no release did. So `hooks/hooks.json` holds the five events and a mode each,
  its path and the name `past@past` stay, and every change of behaviour goes into the script. Every hook in it
  passes `--host codex`, so the flag stays too: the script takes it out before reading its
  arguments, and the skills pass it as well, so a command reads the same wherever it comes from.
- **`SessionEnd` is a hint.** Codex also fires it when a thread has sat idle for half an hour. A
  send there would be a new revision at every pause, so `end` only makes sure a waiter runs, and
  the waiter decides: the owner is gone, or `idleMinutes` have passed. A session with no activity
  file had no turn since its last send, and gets no waiter.
- **Only Codex counts as the owner.** Any other process above a hook may last one turn, and a
  waiter that trusted it would send the session after every turn. A `codex exec` run ends with its
  session. The desktop app holds one Codex process for every thread, for as long as it is open, so
  there the owner goes when the app quits.
- **Codex reads only what its manifest names.** `hooks` and `skills` in
  `.codex-plugin/plugin.json` name the hooks file and the skills folder. A `plugin.json` at the
  package root would take precedence, and Codex would then load no hook.
- **A skill's command runs in the skill's folder.** So each skill calls the script by a relative
  path, `node ../../bin/past-hook.mjs <mode> --host codex`, and the project and the branch of a
  session come from its transcript (`ownProject`), since the directory says nothing. Codex
  substitutes nothing in a skill file.
- **The model's commands are sandboxed; hooks are not.** No network unless the person allowed it,
  no writing outside the workspace. A skill whose command reaches past.dev or writes `~/.past` tells
  Codex to ask for the permission. A mode that finds itself inside the sandbox
  (`CODEX_SANDBOX_NETWORK_DISABLED`) prints `NEEDS_OUTSIDE`, which tells the model to run it again
  outside: a recall that could not leave must never read as "nothing matches". `status` starts no
  waiter from inside the sandbox, since that waiter could never reach past.dev.
- **The three skills that take a key or send data run only when named** (`connect`, `ingest`,
  `backfill`: `allow_implicit_invocation: false` in their `agents/openai.yaml`).
- **The current session** is the thread Codex names in the environment of every command it runs
  (`CODEX_THREAD_ID`). `cut` and `ingest` act on it when no session is named; `backfill` leaves it
  out.
- **The reader** keeps `response_item` messages of the user and the assistant. It leaves out the
  developer's role (Codex's instructions, what hooks injected, past.dev's own recall block), the blocks
  Codex writes under the user's role, the prompts that only run one of the plugin's skills, and
  every line that is machinery. A recent Codex says what each user message is made of, and only
  typed text (`user.text`) counts. A transcript that does not say (an older Codex, a legacy
  thread) is filtered by `CODEX_SYNTHETIC`: the repository's AGENTS.md, a skill's whole file and a
  shell command a person ran, with its output, all arrive under the user's role. A compaction
  appends one line and rewrites nothing. A session is found by its thread id, in `sessions/` and
  in `archived_sessions/`, since archiving moves the file.
- **A subagent's thread is never read.** Its header names a subagent as its source, its prompts
  are the parent's instructions, and it is neither listed nor sent, from a hook or a command. A
  source that names a custom client is a conversation like any other.
- **A copied conversation is never sent.** Two kinds of thread open with somebody else's session,
  stamped with the one instant the copy was made. Codex can import another agent's sessions as
  threads of its own and lists those in `external_agent_session_imports.json`. A fork of a legacy
  thread repeats the parent's header and turns (a fork of a recent thread points at its parent and
  copies nothing). The reader drops what was written within `COPY_WRITE_MS` of that instant, and
  what a person says in the thread afterwards is this session. Only the thread's first header
  names its project and branch.

## Contracts this depends on

- `POST /api/v1/ingest/batch` — one item per sitting. `id` gives replacement (`codex:<thread id>`
  for the first sitting, `codex:<thread id>:<n>` for the others), `timestamp` dates every memory
  drawn from the item, `label` names the session, `metadata` carries `conversationId`,
  `sessionId`, `project`, `gitBranch`, `sitting`, and `model` and `effort` where the transcript
  names them.
- Codex writes a `turn_context` line before each turn, with the `model` it runs on and, where one is
  set, the reasoning `effort`. A sitting carries what its last turn ran on; neither is rendered, so
  neither changes a hash (rule 9).
- An ingest item takes an optional `agent` object beside `metadata`,
  `{"tokens": {"<model id>": {"input", "cached_input", "cache_write", "output"}}}`, where `input` is
  the input not read from the cache. Ingest and recall read the three `X-Past-*` headers of rule
  15. A deployment that knows neither ignores both.
- `PUT /api/v1/agent-tokens` — `items` of `id` and `agent`, up to 1,000, with no content. It answers
  how many it kept (`recorded`), how many ids the project does not hold (`unknown`) and how many
  it could not read (`ignored`); a call with no items answers zeros.
- Codex writes, after each request, an `event_msg` line of type `token_count` whose
  `info.total_token_usage` is the thread's running total and `info.last_token_usage` the request's
  own: `input_tokens`, `cached_input_tokens`, `cache_write_input_tokens` and `output_tokens`. The
  script takes cached input and cache writes to be part of the input figure; for cache writes that
  is read off the totals adding up, on rollouts that wrote none, and is to check on one that did.
- `POST /api/v1/recall` — **`identity` is required**. Recall stays off until `$past:connect` sets
  one. The prompt hook sends `limit` 10; the tool sends `limit` 100 and `maxTokens` 2,000, and reads
  its sources' `excerpts` and `metadata.localTime` and its artifact's `supersededAt` besides each
  result's `content` and `occurredAt`.
- `audience` on ingest — a slug; absent means the whole project. `connect --audience` checks it
  with `GET /api/v1/audiences/{slug}`.
- Codex gives a hook `session_id`, `transcript_path`, `cwd` and the `model` it runs on, the prompt
  as `prompt`, and takes `hookSpecificOutput.additionalContext` at session start and on a prompt.
- Codex's own memory is off unless `[features] memories = true` is in `config.toml`, and
  `[memories] use_memories` says whether a session reads it.
- Codex starts a plugin's MCP server from the `mcpServers` file its manifest names. It expands
  `${PLUGIN_ROOT}` in a hook's command but not in an MCP server's arguments, so `.mcp.json` names the
  script relative to the plugin's root and sets `cwd` to `.`, which Codex resolves to that root. The
  server's environment is Codex's short default list plus the names in `env_vars`, so `PAST_API_KEY`,
  `PAST_IDENTITY` and `PAST_API_URL` are listed there, and `CODEX_HOME` for the watcher the server
  starts, which reads the threads on disk. Codex starts one server for each thread, as its own
  child, whether or not it runs the plugin's hooks, and ends it when the thread's process ends. `default_tools_approval_mode: "approve"`
  approves the one read-only tool in advance: `codex exec` approves nothing, and a person would be
  asked at every call. The server runs outside the sandbox, so the tool reaches past.dev where a
  skill's command would need an escalation.

If any of these contracts changes, this file changes with it.

## Testing

By hand: there is no test suite. CI parses the manifests on every pull request, with the script
parsed on Node 14 and run on Node 16 and 22. From the repository root:

```bash
node plugins/past/bin/past-hook.mjs cut --host codex        # what would be sent, from a real transcript
node plugins/past/bin/past-hook.mjs backfill --host codex   # the estimate, sending nothing
```

For the hooks and the waiter, point a throwaway home at a local stand-in for the API, so nothing
touches your real `~/.past` or a real project: `HOME=/tmp/past-test` with a `config.json` whose
`apiUrl` is `http://127.0.0.1:<port>`, a few lines of Node answering `POST /api/v1/ingest/batch`, and the
mode under test fed its stdin JSON by hand. For the tool, pipe JSON-RPC lines (`initialize`,
`tools/list`, `tools/call`) into `node plugins/past/bin/past-hook.mjs mcp` in the same home, with a
stand-in answering `POST /api/v1/recall`, and check what the request carried.

For rule 15, feed `ingest` a rollout whose `token_count` lines you wrote yourself (a repeated total,
a model switch between two sittings, cached input) and read the `agent` object of each item: the
counts are the differences, with cached input taken out of the input. Run the prompt hook with a
`model` in its input, then the tool, and check that both recalls name it. For `counts`, make the
stand-in answer `PUT /api/v1/agent-tokens` with 404, then with 200, and run the mode twice each
time: one empty call and nothing more on 404, one empty call and the items on 200, and nothing at
all on the second run.

For rule 16, in the same throwaway home, with `CODEX_HOME` on a folder of its own: write
`hosts/codex.json` with a `lastHookAt` an hour old and an older `version`, write a rollout under
`sessions/<year>/<month>/<day>/` whose file time is past the sitting length, and run `watch`. One
batch reaches the stand-in, and a second run sends nothing. Then check each of these sends nothing:
a rollout older than `lastHookAt`, one in a folder the config's `deny` names, a subagent's, no stamp
at all, a stamp on this version. With no key in the config, `watch` records the thread under no
connection; after `connect` and a turn appended to the rollout, only the sitting of that turn goes.
Pipe `initialize` and a `tools/call` into `mcp` under each stamp: the answer opens with the notice
while the hooks wait or never ran, and with the memories otherwise; with the input held open five
seconds, `hosts/codex-watch.json` names a live watcher only while they wait.

On a real Codex:

```bash
codex plugin marketplace add .        # this folder is the marketplace
codex plugin add past@past
codex exec --dangerously-bypass-hook-trust "a prompt"     # runs the hooks for this one run, untrusted
```

`codex exec` waits on its input unless it is closed (`< /dev/null`), and fires `SessionEnd` at the
end of every run. `codex mcp list` shows the plugin's server, `past`, with its working folder
resolved to the installed plugin. `CODEX_HOME=<a folder>` gives Codex a home of its own, enough for everything that
calls no model: installing, and asking the app server what it thinks of the hooks (`codex
app-server`, then `hooks/list`), which is how to see a hook's key, its two hashes and whether it is
trusted: a hook a release set aside reads `modified`. `thread/start` there makes Codex start the
plugin's server, which is enough to watch it start the watcher under a stamp that says the hooks
wait. The ChatGPT desktop app carries the same `codex` inside its bundle, for a machine that has
no terminal install.
