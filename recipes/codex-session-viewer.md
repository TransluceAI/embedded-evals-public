# Codex session viewer: specification

This document specifies, in full, a tool that imports Codex sessions into fxtr and shows them in a custom viewer. It describes behaviour, not code. Build exactly what it describes. Where it gives a number, a colour token, a label, or a sentence of UI text, use that value verbatim. Where it says "must", there is no latitude. Where something is not described, do not add it; ask instead.

The words "Codex", "rollout", "thread", "fxtr", "behaviors", and "viewer" have the meanings given in section 1.


## 0. What the tool does, in one paragraph

A Codex session is a tree of threads: the user's own conversation (the root), the subagents an agent spawned (which may spawn their own), and the auto-review threads Codex starts to approve risky commands. Each thread is stored by Codex as its own rollout file on disk. The tool reads every rollout of one session, stores each thread as an fxtr entity and the session as another entity that ties the threads together, runs a one-step fxtr workflow over the imported sessions, and registers viewer renderers that show the session as: a summary, a list of what the record cannot show, a chart of the context size over time (with compactions as drops), a timeline with one row per thread (subagents hanging under the call that spawned them), and a readable trajectory of one thread at a time in which subagents expand in place at their spawn point, compactions are bands, auto-reviews are rows, tool inputs are split into the programs embedded in them and highlighted in each program's own language, one-liners are broken into lines, and confusing terms explain themselves on hover.


## 1. Context and placement

1. The tool lives in an existing single-project fxtr workspace. Read its `AGENTS.md` and `docs/fxtr_best_practices.md` before starting, and follow them.
2. The project pins `fxtr` (with the `runner` and `debug-web` extras) at version 0.3.0a2 and `behaviors` (with the `models` extra) at 0.0.1a9. Do not change those pins.
3. Add one dependency at the project root: the Python package `zstandard`, at version 0.23 or later, added with `uv add` so that `uv.lock` updates. It is needed because Codex compresses older rollout files.
4. Python code goes in a new dataset folder, `evals/codex_sessions/`, with an empty package marker in it, and a subfolder `fxtr_code/` (also a package) holding four modules: `types` (the stored record types), `parse` (reading rollouts; no fxtr storage calls), `pipeline` (the fxtr step and workflow), and `launch` (the command-line launcher).
5. Register the module `evals.codex_sessions.fxtr_code.pipeline` in the root `pyproject.toml`, in the `[tool.fxtr]` modules list, after the existing entries.
6. Viewer code goes in the project's single renderer package, `views/`, in a new folder `views/src/codex/`, and is registered in `views/src/bundle.ts` alongside the existing renderers (which must keep their order and stay first).
7. Every fxtr step and workflow name starts with the prefix `codex_sessions.`. Every renderer id starts with `codex_sessions.`.
8. Write `evals/codex_sessions/README.md` describing the dataset (local Codex rollouts, plain or zstd-compressed), the three kinds of thread and how they link, how to import a session, the viewer's parts, and the list of gaps in section 4.9. Keep it in step with what you build.


## 2. The Codex rollout format (input)

Everything in this section is a fact about Codex's files that the parser relies on. Do not rely on anything not listed.

### 2.1 Where rollouts are

1. The Codex home is `~/.codex` by default (the launcher accepts another).
2. Rollouts are under the Codex home's `sessions` and `archived_sessions` folders, at any depth, in files whose names start with `rollout-` and end with `.jsonl` (plain text) or `.jsonl.zst` (zstd-compressed JSONL). Codex compresses older rollouts, so a session's threads can be a mix of both. Both must be read.
3. The Codex home also holds `session_index.jsonl`, one JSON object per line, each with an `id` (a thread id) and a `thread_name`. A thread can appear several times; the last non-empty `thread_name` wins. This is the session's title in the Codex app.

### 2.2 Records

1. Each line of a rollout is one record: a JSON object with `timestamp` (ISO 8601, UTC, sortable as text), `ordinal` (an integer position in the file), `type`, and `payload`.
2. The first record of every rollout has type `session_meta`. Its payload has `id` (the thread id), `timestamp`, `cwd`, `parent_thread_id` (absent for a root), `thread_source`, `source`, `agent_path`, `agent_nickname`, `base_instructions` (an object whose `text` is the system prompt), and sometimes `subagent_history_start_ordinal`.
3. Thread kind is decided from the `session_meta` payload, in this order: if `thread_source` is `guardian_review`, the thread is an auto-review (called "guardian" in data); otherwise, if `source` is an object with `subagent.thread_spawn`, or `thread_source` is `subagent`, it is a subagent; otherwise it is the root. A subagent's `agent_path` and `agent_nickname` are on the payload or, failing that, inside `source.subagent.thread_spawn`.
4. A thread's parent is its `parent_thread_id`. Guardian threads also have a parent (the thread whose commands they judged).
5. `subagent_history_start_ordinal`, when present, means records with a smaller `ordinal` are history copied from the parent into this thread's context before it began ("inherited").
6. Encrypted values are strings beginning with `gAAAAA`. Items may also carry an `encrypted_content` field.

### 2.3 Record types the parser reads

1. `response_item`: what the model saw and produced. Payload `type` is one of: `message` (with `role` of user, assistant, or developer, `content` as a list of parts, optional `phase`, optional `encrypted_content`, optional `id`), `reasoning` (with `summary` list, optional `content`, optional `encrypted_content`), `function_call` (with `name`, `namespace`, `arguments` as a JSON string, `call_id`), `custom_tool_call` (with `name`, `input` as a raw string, `call_id`), `function_call_output` and `custom_tool_call_output` (with `call_id`, `output` as a string or list of parts, optional `name` and `namespace`), `agent_message` (with `author`, `recipient`, `content`), `additional_tools` (a tree of declared tools: entries of type `namespace` hold more tools), `configuration_update`. Any other payload type is kept as a generic item.
2. Content parts have `type` `input_text`, `output_text`, or `text` (with `text`), `input_image`, or `encrypted_content`.
3. `compacted`: a context compaction. Payload has `message`, `replacement_history` (the list of items the model's history was replaced with, each shaped like a `response_item` payload, one of which has type `compaction` and is the encrypted summary), `window_number`, `window_id`, `previous_window_id`.
4. `event_msg` with payload `type`:
   - `task_started`: a turn begins. Fields `turn_id` and `turn_attribution` (with `turn_trigger`, `parent_turn_id`, `initiating_agent_path`).
   - `task_complete`: a turn ends. Fields `turn_id`, `last_agent_message`, `duration_ms`.
   - `turn_aborted`: a turn was interrupted. Fields `turn_id`, `reason`, `duration_ms`.
   - `token_count`: field `info` with `last_token_usage.input_tokens` (the size of the latest request) and `model_context_window`.
   - `item_completed`: a UI item, field `item` and `turn_id`. Two item types matter. `AgentMessage` (fields `id`, `content` list with `text`): the plaintext of an assistant message. `SubAgentActivity` (fields `id`, `kind` of started, completed, or interacted, `agent_thread_id`, `agent_path`, `model`, `reasoning_effort`): for `started`, its `id` equals the `call_id` of the `spawn_agent` call that started the child.
5. `turn_context`: per-turn settings, with `turn_id`, `model`, and `effort` (or `reasoning_effort`).
6. Records of types `world_state`, `thread_settings_applied`, `token_usage_record`, and `inter_agent_communication_metadata`, and all other `item_completed` item types, are harness state. Do not show them.


## 3. Stored records

All type tags are in the namespace `org.transluce.embedded_evals.codex_sessions` and end in `.v1`. Entities are frozen dataclasses deriving from fxtr's `DataclassEntity`; the nested records are frozen dataclasses deriving from fxtr's `TaggedDataclass`. JSON-valued fields use behaviors' JSON object type. Field names below are exact.

1. **CodexEvent** (tagged dataclass): one item of a thread's trajectory. Fields: `index` (position in the thread's events, from 0), `seq` (position on the session's combined timeline), `ts` (timestamp text or none), `turn_id` (or none), `kind` (text, one of: system, message, reasoning, tool_call, tool_output, agent_message, compaction, turn_start, turn_end, turn_aborted, subagent, review, tools, config, other), `role` (or none), `name` (or none), `call_id` (or none), `text` (text), `encrypted` (boolean), `inherited` (boolean), `child_thread_id` (or none), `data` (JSON object, default empty).
2. **ContextSample** (tagged dataclass): `event` (index of the last event at or before the sample), `seq` (that event's seq), `tokens` (integer).
3. **CodexThread** (entity): `thread_id`, `kind` (root, subagent, or guardian), `label`, `agent_path` (or none), `nickname` (or none), `parent_thread_id` (or none), `depth` (integer), `model` (or none), `cwd` (or none), `source_file` (the rollout's path relative to the Codex home), `context_window` (integer or none), `events` (tuple of CodexEvent), `context` (tuple of ContextSample), `warnings` (tuple of text).
4. **Mark** (tagged dataclass): an event drawn on the timeline. `seq`, `event` (index), `kind` (user, assistant, tool, compaction, spawn, review, deny, error, or turn), `ts` (or none), `label` (text).
5. **ThreadInfo** (tagged dataclass): a thread's place in the session. `thread_id`, `kind`, `label`, `agent_path`, `nickname`, `parent_thread_id`, `depth`, `model`, `spawn_event` (index in the parent's events, or none), `first_seq`, `last_seq`, `started_at`, `ended_at`, `events` (count), `turns` (count), `tool_calls` (count), `compactions` (count), `peak_context` (integer or none), `final_message` (text), `marks` (tuple of Mark), `thread` (a bound reference to the stored CodexThread, or none).
6. **CodexSession** (entity): `session_id` (the root's thread id), `title`, `cwd`, `started_at`, `ended_at`, `seq_count` (total events across threads), `threads` (tuple of ThreadInfo: root first, then depth-first), `warnings` (tuple of text).
7. **SessionEntry** (tagged dataclass): one session's line in a report. `key`, `session` (bound reference to CodexSession), `title`, `started_at`, `ended_at`, `threads`, `subagents`, `guardian_reviews`, `compactions`, `events`, `tool_calls`, `warnings` (all counts are integers; `warnings` is the number of session warnings).
8. **CodexSessionReport** (entity): `sessions` (tuple of SessionEntry).

Every type gets a docstring stating what it is; every field is documented.


## 4. Parsing (module `parse`)

The parse module never stores anything. It returns plain Python objects ("parsed threads") that the launcher turns into the records of section 3.

### 4.1 Reading files

1. Open a `.zst` file by streaming it through a zstd decompressor and decoding UTF-8; open other files as UTF-8 text.
2. A rollout is read line by line; blank lines are skipped; each line is parsed as JSON.
3. Indexing: walk both folders for both file patterns, in sorted path order; read only the first record of each; keep files whose first record is `session_meta`; index them by thread id (the first file found for an id wins), remembering path, parent thread id, and the meta timestamp.

### 4.2 Finding a session's threads

1. Build a map from each parent thread id to its children (from the index).
2. The session's thread order is depth-first from the root: the root, then each child in order of meta timestamp, each followed by its own descendants.
3. Depth is 0 for the root and parent's depth plus one for every other thread.
4. Guardian threads are part of the tree like any other child.

### 4.3 Reading one thread: events

Process records in file order. Keep a running "current turn id" (initially none), set by `turn_context` and `task_started`. Each event gets `index` equal to its position in the thread's event list, `seq` 0 for now, `ts` from the record, `turn_id` defaulting to the current turn id, and `inherited` true when the thread has a history start ordinal and the record's ordinal is below it.

Before the main pass, collect every `item_completed` `AgentMessage` in the file: its id, its text (the `text` of its content parts joined by line breaks), and the turn it belongs to, keeping per turn the order the messages appeared. These are used to recover encrypted assistant messages (rule 6).

1. `session_meta`: if `base_instructions.text` is present, add an event of kind `system` whose text is it, with data `source` set to `base_instructions`.
2. `turn_context`: set the current turn id; remember the first `model` seen as the thread's model; if a `turn_start` event for this turn already exists, add `model` and `effort` to its data.
3. `compacted`: convert each replacement-history item into a kept item (a small JSON object): a message becomes type message with its role, its readable text, and whether it was encrypted; the item of type `compaction` becomes type compaction with empty text, encrypted true; a function or custom tool output becomes its type with its name and readable text; `additional_tools` becomes its type with text listing the tool names joined by a comma and a space; anything else becomes its type with its whole JSON (at most 4,000 characters) as text and encrypted true when it has `encrypted_content`. Add an event of kind `compaction` with text equal to the payload's `message` (often empty), encrypted true if any kept item was encrypted, and data holding `window_number`, `window_id`, `previous_window_id`, `kept` (a count of kept items by type and role, keyed as type, or type and role joined by a colon), and `items` (the list of kept items). Count one encrypted compaction summary when a kept item has type compaction.
4. `event_msg` `task_started`: set the current turn id; add a `turn_start` event whose name is the turn trigger and whose data holds the parent turn id and the initiating agent path. Remember which event started which turn.
5. `event_msg` `task_complete`: add a `turn_end` event, text the last agent message (or empty), turn id from the payload, data `duration_ms`. `turn_aborted`: add a `turn_aborted` event, text the reason, turn id from the payload, data `duration_ms`. `token_count`: remember the context window when given; when `last_token_usage.input_tokens` is a positive number, remember the pair (record timestamp, that number) as a context sample to place later. `item_completed` `SubAgentActivity`: add a `subagent` event with name the agent path, child thread id the agent thread id, call id the item id only when its kind is started, turn id from the payload, and data `activity` (the kind), `model`, `effort`.
6. `response_item` by payload type:
   - `message`: text is the readable text of the content (section 4.4). If the payload has `encrypted_content`, the event is encrypted; then, for an assistant message only, try to recover its text: first the collected UI message with the same id, else the first not-yet-used UI message of the current turn. A recovered message has the recovered text, is not encrypted, has data `recovered_from` set to `app UI event`, and counts as one recovered assistant message. An assistant message with no recovery counts as one encrypted assistant message; any other encrypted message counts as one other encrypted item. Copy `phase` into data when present. Role is the payload role.
   - `reasoning`: summary text is the summary parts' texts joined by a blank line; full text is the readable text of `content` when present. Text is the full text, else the summary. Encrypted is whether `encrypted_content` is non-empty. Data `form` is full, summary, or none. When encrypted with no text at all, count one encrypted reasoning item.
   - `function_call`: parse `arguments` as JSON; if it is an object, replace every value that is an encrypted string with the text `[encrypted]`; text is the result as JSON indented by 2 spaces (non-ASCII kept). If it does not parse, text is the raw arguments and encrypted is whether they are an encrypted string. `custom_tool_call`: text is `input`, encrypted if it is an encrypted string. Either way: kind `tool_call`, name, call id, data `namespace` and `format` (function_call or custom_tool_call). Count tool calls; count encrypted arguments when encrypted.
   - `function_call_output` and `custom_tool_call_output`: if the output is an object, use its `content` (or its JSON); text is the readable text; kind `tool_output`, name (when present), call id, data `namespace` when present. Count other encrypted items when encrypted.
   - `agent_message`: kind `agent_message`, text the readable text, name the author, data `author` and `recipient`, encrypted when a part was encrypted (count encrypted inter-agent messages).
   - `additional_tools`: kind `tools`, text the full dotted names of all declared tools (namespace name, a dot, tool name; recursively) one per line, data `count`.
   - `configuration_update`: kind `config`, text the payload without its type as JSON.
   - anything else: kind `other`, name the payload type, text the payload as indented JSON with `encrypted_content` replaced by `[encrypted]`, encrypted and counted when it had one.

### 4.4 Readable text of content

A content value that is a string is itself. For a list of parts: text parts contribute their text; an image part contributes `[image not stored]` and counts one image; an `encrypted_content` part contributes `[encrypted]` and makes the content encrypted; any other part contributes its JSON, cut to 2,000 characters. Non-empty contributions are joined by line breaks.

### 4.5 Thread labels

1. Root: the session title from the session index; else the first line (at most 80 characters, trimmed) of the first user message that does not start with `#` or `<`; else the thread id.
2. Subagent: the last segment of its agent path (else the thread id), followed by a space, a middle dot, a space, and the nickname when there is one. Example: `village_lead · Godel`.
3. Guardian: `auto-review`.

### 4.6 Tying the threads together

1. **Auto-review rows.** For every guardian thread whose parent is in the session, build one `review` event per non-inherited `turn_start` of the guardian thread. Parse the text of the guardian turn's `turn_end` as JSON (if it fails to parse, treat the whole text as the rationale). The review event has: ts of the guardian turn start, turn id the guardian turn's parent turn id, kind review, name `auto-review`, text the rationale, child thread id the guardian's thread id, data `review_turn_id` (the guardian turn id), `outcome`, `risk_level`, `user_authorization` from the verdict. Insert these into the parent's events by timestamp, each after any events with the same timestamp, then renumber the parent's `index` values from 0.
2. **Combined timeline.** For every event of every thread, take its timestamp, or the last timestamp seen earlier in the same thread when it has none. Sort all events of all threads by (timestamp, thread order in the session, index). Each event's `seq` is its rank in that order.
3. **Context samples.** For each remembered (timestamp, tokens) pair of a thread, find the last event of that thread whose timestamp is at or before the sample's, or the first event when none is; record a ContextSample with that event's index and seq.
4. **Marks.** For each non-inherited event: a user message is a `user` mark labelled `user: ` and its first line; an assistant message an `assistant` mark labelled `assistant: ` and its first line; a tool call a `tool` mark labelled with the tool name, a colon, a space, and the first line of its text; a compaction a `compaction` mark labelled `context compacted (window N)`; a subagent event with activity started a `spawn` mark labelled `spawned ` and the agent path; a review a `review` mark when its outcome is allow or missing and a `deny` mark otherwise, labelled `auto-review: ` outcome ` · risk ` risk level; a turn abort an `error` mark labelled `turn aborted: ` and the reason; a turn start a `turn` mark labelled `turn started (` trigger `)`. "First line" means the first non-blank line, trimmed, cut to 90 characters with a trailing ellipsis character when longer. Other events have no mark. Every mark carries the event's seq, index, and timestamp.
5. **Spawn event.** A thread's spawn event is the index of the first event in its parent whose child thread id is this thread and which is either a review or a subagent event with activity started.
6. **Missing children.** For each subagent event whose child thread id is not among the session's threads, add the warning: the thread's label, a colon, a space, `subagent `, the agent path, ` (`, the child thread id, `) has no rollout file; its trajectory is missing.` Deduplicate and sort these warnings.

### 4.7 Thread summary values (ThreadInfo)

`first_seq` is the smallest seq of the thread's non-inherited events (all events if none); `last_seq` the largest seq of all its events; `started_at` the timestamp of its first non-inherited event; `ended_at` the timestamp of its last event; `events` the number of events; `turns` the number of non-inherited turn starts; `tool_calls` the number of tool call events; `compactions` the number of compaction events; `peak_context` the largest sample, if any; `final_message` the text of its last non-empty assistant message, cut to 600 characters; `marks` per 4.6.4; `thread` the stored thread's reference.

### 4.8 Session values

`title` is the root's label; `cwd` the root's; `started_at` and `ended_at` the smallest and largest event timestamps across all threads; `seq_count` the total number of events; `threads` in session thread order.

### 4.9 Gaps (warnings)

The record must say loudly what it cannot show of what the models saw. Per thread, produce these notes, in this order, each only when its count is above zero, with the count in place of N:

1. `N reasoning items are encrypted by the provider and carry no summary; the model's reasoning is not shown.`
2. `N assistant messages are encrypted in the model history; their text is taken from the app's matching UI event instead.`
3. `N assistant messages are encrypted and have no plaintext copy; their text is not shown.`
4. `N messages between agents have encrypted payloads; only their headers are shown. A child's reply is readable as its own final message.`
5. `N tool calls have encrypted arguments (such as a spawn_agent task message); those arguments read [encrypted].`
6. `N compaction summaries are encrypted; what the model kept after each compaction is listed, but the summary text is not shown.`
7. `N images in the model's context are not stored.`
8. `N other items have encrypted content that is not shown.`

A thread's `warnings` are its own notes. A session's `warnings` are the missing-children warnings followed by the same eight notes computed over the summed counts of all threads, each prefixed with `Across all T threads: ` where T is the number of threads. Do not list per-thread notes at session level.


## 5. Workflow and launcher

### 5.1 Workflow (module `pipeline`)

1. A step named `codex_sessions.index_sessions` takes one input, `sessions`: an array of bound references to CodexSession with the single dimension `[session: str]`. For each row it loads the session and builds a SessionEntry: key the row's key, the reference, the title and times, threads (number of threads), subagents (number of subagent threads), guardian_reviews (number of review and deny marks across all threads), compactions (sum), events (sum), tool_calls (sum), warnings (number of session warnings). Entries are sorted by start time. It returns a CodexSessionReport. Its docstring's first sentence: `Count each session's threads, subagents, reviews, and compactions.`
2. A workflow named `codex_sessions.view` takes `sessions` with the same dimension, runs the step under the name `index_sessions`, and returns its scalar result. Its docstring's first sentence: `Import Codex sessions, with their subagents and compactions, for the session viewer.`

### 5.2 Launcher (module `launch`, run with `python -m`)

1. Arguments: `--session` (repeatable; a thread id or a unique prefix of one), `--latest N` (also import the N most recent root sessions by meta timestamp; default 0), `--codex-home` (default `~/.codex`), `--root` (the job's root name; optional), `--no-verify` (skip environment verification).
2. A `--session` value is resolved to a thread id (exact match, else the single id starting with it, else exit with an error naming the value); then the launcher climbs parents while the parent is in the index, so any thread's id imports its whole session. Duplicate roots are dropped, keeping order. With no sessions, exit with a message.
3. For each root: parse the tree, store each thread as a CodexThread, build its ThreadInfo with the stored reference, compute session warnings, store the CodexSession. Print one line: the root id, a colon, the title in quotes, ` · T threads · E events`. Print each session warning on its own line prefixed by two spaces and `WARNING `. Print the session's content id (cid) and the citation pattern: `  session cid: <cid>  (cite an event: p=(cid:<cid>,thread=<thread id>,event=<index>))`.
4. Build the input array keyed by root id, and run the workflow with the project's local client. The job's root name is the `--root` value, else `codex-` followed by the first 13 characters of each of the first three root ids joined by hyphens, followed by `-and-more` when there are more than three. Always overwrite cache conflicts (a live rollout grows, so a re-import must replace the earlier one at the same root). Do not open a browser.
5. Only the launcher reads files; steps are hermetic.


## 6. Viewer: general rules

1. Follow fxtr's "Designing views" guide. Every colour is a viewer design token written as a CSS variable; never write a literal colour. Labels and headings are lower case. No emoji or Unicode symbols used as icons. Monospace only for identifiers, code, and paths.
2. Use the kit (`fxtr-view-kit`) for: `Kind`, `Stats` and `Stat`, `Segmented`, `Select`, `Legend`, `ChartFrame`, `pressable`, `useStoredState`, `HoverCard`, `DataTable`, `LoadEach`, `InvocationHead`, `InvocationOutcome`, `countLabel`, `formatNumber`, and the `layout` classes.
3. All reader choices (toggles, open sections, focus) live in the panel's storage through `useStoredState` with a type guard, under the keys named below.
4. Number formats: dates as short month, day, hour, and minute in the reader's locale ("Nov 27, 4:24 PM"); times as hour, minute, second; durations as seconds under a minute ("37s"), minutes under an hour ("4m"), hours and minutes under 48 hours ("6h 12m"), else days ("6d"); token counts as plain under 1,000, rounded thousands with `k` ("245k"), millions with one decimal and `M`.

### 6.1 Registration

Register, in this order after the existing renderers:

1. A declared entity view for CodexSession with id `codex_sessions.Session` and params `thread` and `event` (the session panel).
2. An inline link for CodexSession, id `codex_sessions.SessionLink`: the title, a middle dot, and the thread count ("18 threads").
3. A hover preview for CodexSession, id `codex_sessions.SessionPreview`: kind line, title, start and end, then "N subagents · N compactions · N events", then the first line of the root's final message, muted.
4. A declared entity view for CodexThread with id `codex_sessions.Thread` and param `event` (the thread panel).
5. An inline link for CodexThread, id `codex_sessions.ThreadLink`: the thread's name (section 7.1) and its event count.
6. An entity panel for CodexSessionReport, id `codex_sessions.Report`: kind line and the sessions table (section 6.2).
7. An invocation panel for the workflow `codex_sessions.view`, id `codex_sessions.Overview` (the results overview).

### 6.2 Results overview and sessions table

1. The overview shows the workflow head. If the run has no output, show its outcome. Otherwise load the output array, read the report reference from it, and load the report.
2. If the report has exactly one session, show `Session: ` with a link chip to it, then the full session view (section 7) using the overview's storage. Otherwise show the sessions table.
3. The sessions table is a kit `DataTable` with these columns, in order: session (width 320, a link chip to the session, sorts by title), started (width 130, formatted date), subagents, compactions, auto-reviews, tool calls, events, gaps (each numeric, width 96).


## 7. The session view

### 7.1 Naming threads

Wherever the view names a thread: the root is `root`; a guardian thread is `auto-review`; a subagent is its label. The page title is the session title, not `root`.

### 7.2 Focus

1. The view has one focus: a thread id, an optional event index, and an optional turn id. It is stored under the key `codexFocus`.
2. Its initial value comes from the panel params: `thread` (a text param; default the root) and `event` (a number param). Whenever those params change, the focus is reset from them. This makes citation links work: `#job=<job>&p=(cid:<session cid>,thread="<thread id>",event=<index>)` opens the session on that thread with that event highlighted and in view.
3. A focus with a turn id and no event targets that turn's `turn_start` event.

### 7.3 Layout, top to bottom

1. The kind line `CodexSession`.
2. The title (the session title).
3. A muted line: start date, an en dash, end date, ` · `, the working directory (or `no working directory`), ` · `, the session id in monospace.
4. A row of stats, each label a glossary term (section 10): `threads` (value the thread count, note "N subagents"), `compactions` (total, note "N in the root"), `auto-reviews` (number of review and deny marks across threads), `tool calls` (total), `turns` (the root's turns, note `in the root`).
5. The gaps section (section 7.4), when the session has warnings.
6. The context-size section (section 7.6), titled `context size · ` and the focused thread's name.
7. A pinned block (section 7.5) that contains the timeline section (section 7.7) and the trajectory bar (section 7.8).
8. The focused thread's meta line and trajectory (section 8).

### 7.4 Sections

1. Every collapsible part of the view is a section with the same behaviour: a heading row whose left side is a button holding a caret (a small triangle pointing right when closed, rotated 90 degrees when open) and the section's title in the subtitle style; whose right side holds the section's controls, shown only while open. Pressing the button opens or closes the section. A closed section shows only its heading row. Each section's state is stored under `codexSection.` followed by its id (`gaps`, `context`, `timeline`). All sections start open.
2. The gaps section has tone "danger": its title and caret are in the danger colour. Its title is `what this record leaves out of what the models saw` (a glossary term) followed by ` · ` and "N notes". Its body is a bulleted list of the warnings inside a box with a 1 px danger border, 4 px corners, the danger background token, padding 10 px 14 px 10 px 28 px, small text, line height 1.5, 4 px between items.

### 7.5 The pinned block

The timeline section and the trajectory bar are wrapped in one block that sticks to the top of the pane while the page scrolls: sticky at top 0, above the content, with the page background token, 10 px of padding below, and a 1 px rule at its bottom. Mark it so the trajectory's scrolling can find it (section 8.6). The context-size section is not pinned.

### 7.6 Context-size section

1. Body: a muted sentence, `Input tokens of each model request in this thread, by event. Each drop is a compaction.` followed, when the thread has a context window, by ` The dashed line is the ` the window in tokens format ` ` and the glossary term `context window` and a full stop. Then the chart.
2. The chart is drawn in a kit `ChartFrame` (label "context size of" and the thread name), 120 px tall, as wide as the frame. Plot area: left 44, right 8 from the edge, top 8, bottom 20 from the base.
3. x is the event index from 0 to the thread's last index. y runs from 0 to the larger of the context window and the largest sample.
4. Draw: horizontal grid lines and left axis labels at 0, half, and the maximum (tokens format); the base axis line; `event 0` at the left and `event N` at the right below the base; a dashed horizontal line at the context window (faint ink, 1 px, dash 4 3); for each compaction event, a vertical dashed line (chart colour 2, 1.5 px, dash 3 2) the full plot height with the label `compacted` just right of its top; the samples as one line (chart colour 1, 1.5 px, no fill); a vertical focus line (selection accent, 1.5 px) at the focused event when it belongs to this thread.
5. Hovering anywhere in the plot shows a tooltip at the nearest sample (by event index): bold "N input tokens", then muted "after event #i". Pressing it focuses that event of this thread.
6. With no samples, show the empty line `no token counts recorded for this thread`.

### 7.7 Timeline section

1. Title: the glossary term `timeline`. Control: a segmented control `guardian threads` with options `reviews as dots` and `review threads as rows` (each a glossary term), stored under `codexGuardianLanes`, default reviews as dots.
2. Body: a muted sentence, `One row per thread: the root, its subagents under the call that spawned them, and auto-reviews. x is the order events happened in, not clock time. Press a row's name or a mark to read it.` Then a legend, then the chart.
3. The legend has these items, in order: `user message` (chart colour 1, line), `assistant message` (chart colour 6, line), `tool call` (faint ink, line; glossary term), `compaction` (chart colour 2, line; glossary term), `subagent spawned` (chart colour 7, line; glossary term "subagent"), `auto-review` (chart colour 3, circle; glossary term), `denied or aborted` (danger, line).
4. Rows: one per thread in session order, omitting guardian threads unless `review threads as rows` is chosen. Each row is 26 px tall; below the rows is a 22 px axis. The label column is as wide as the larger of 110 px and 24 % of the frame, capped at 180 px; the plot runs from there to 8 px from the right edge.
5. The x axis always spans the whole session: seq 0 to seq count minus 1. It never changes when a thread is picked.
6. Each row draws, in this order: when it is the focused thread, a full-width background in the selection background token; its name at x 6 plus 10 px per depth level, vertically centred, small text (guardian rows dim, and named `auto-review` followed by the start time), cut with an ellipsis to fit the label column (about one character per 6 px), and pressable (pressing focuses the thread with no event); a span bar from the thread's first to last seq, 6 px tall, 2 px corners, muted background token (subagents use the line token), at least 2 px wide; for a thread with a parent row, a vertical dashed connector (chart colour 7, 1 px, dash 2 2) from the parent row's centre to this row's centre at the thread's first seq; its marks; and an invisible hit area over the plot width.
7. Marks: review and deny marks are dots 7 px below the row centre (radius 2 in chart colour 3 for review; radius 3 in danger for deny). Every other mark is a vertical tick centred on the row: user 12 px tall in chart colour 1, assistant 9 px in chart colour 6, tool 5 px in faint ink, compaction 16 px in chart colour 2, spawn 12 px in chart colour 7, error 12 px in danger, turn 14 px in the strong line token. Stroke widths: compaction 2.5, tool and turn 1, others 1.5. Each compaction also gets a small filled downward-pointing triangle in chart colour 2, 8 px wide and 4 px tall, centred on the tick, its flat top edge 11 px above the row centre (so it overlaps the top of the 16 px tick, like a flag).
8. Grid lines (vertical, behind marks) and axis labels at five ticks: take all marks with timestamps sorted by seq, and pick the marks at evenly spaced ranks (first, quarter, half, three quarters, last), dropping duplicates; label each with its formatted date.
9. When the focus has an event, a vertical focus line (selection accent, 1.5 px) runs through all rows at that event's seq (the mark with that event index, or the nearest earlier mark of the thread).
10. Moving the pointer over a row's hit area shows a tooltip at the nearest mark of that row: bold thread name, the mark's label, then muted "#index · date". Leaving clears it. Pressing a row's hit area focuses that thread; if the nearest mark is within 12 px of the pointer, also focuses that event.

### 7.8 Trajectory bar (inside the pinned block)

A heading row: the glossary term `trajectory` as a subtitle, and on the right these controls:

1. `thread`: a select listing every thread in session order, each indented by two spaces per depth level, named per 7.1, with a guardian's start date appended after ` · `. Choosing one focuses it with no event.
2. `events`: segmented, `everything` and `conversation` (glossary terms), stored under `codexShow`, default everything.
3. `auto-reviews`: segmented, `reviews` and `no reviews` (both explained by the glossary term "reviews"), stored under `codexReviews`, default reviews.
4. `text`: segmented, `formatted` and `plain` (glossary terms), stored under `codexFormat`, default formatted.


## 8. The trajectory

### 8.1 Meta line

Above the events, a muted line: the thread's kind as a glossary term (root, subagent, or auto-review), then joined by ` · `: agent path, nickname, model, "N events", "N turns", the duration from start to end; then, for a thread with a parent, ` · started by ` and a link button with the parent's name that focuses the parent at this thread's spawn event; then ` · ` and the rollout's source file in monospace.

### 8.2 Which events are shown

1. Pair tool calls with outputs by call id (the first output for each id). An output whose call is in the same thread is shown inside its call, not on its own.
2. Consecutive inherited events are shown as one closed fold whose summary is "N items of the parent's history" (a glossary term, "inherited") followed by `, copied into this thread's context before it began`, and whose body lists them as ordinary rows.
3. With `conversation` chosen, show only: user and assistant messages, compactions, subagent events, turn starts, turn aborts, and agent messages. With `no reviews` chosen, hide review events.
4. The focused event is always shown, whatever the filters, even if it is a paired output.

### 8.3 Rows

1. Events are a vertical list with 8 px between rows and 12 px above and below the list. Each row has 44 px of space on its right, where its index is shown as `#N` in monospace at the smallest text size and faint ink, 3 px from the top.
2. The focused row has a 2 px selection-accent outline offset 2 px and the selection background.
3. Turns are numbered from 1 in order of non-inherited turn starts.
4. Folds (used throughout): a full-width button with a caret and a summary, 3 px by 4 px padding, 2 px corners, a hover wash; its body (16 px left indent, 6 px above, 4 px below) is mounted only while open.

### 8.4 How each kind of event is shown

1. **Turn start**: a heading row with 22 px above it, 10 px padding above, and a 1 px rule above: "turn N" in bold small text (glossary term "turn"), then muted, joined by ` · `: the trigger, the model, "effort X", the formatted date.
2. **Turn end**: a quiet line (smallest text, faint): `turn complete · ` and the duration.
3. **Turn aborted**: a danger line: `turn aborted · `, the reason (or `no reason recorded`), ` · `, the duration.
4. **Developer message**: a closed fold whose summary is the role `developer` in monospace (glossary term) and the first line of the text as a preview.
5. **User and assistant messages**: a box with a 3 px left border (chart colour 1 and the user role background for user; chart colour 6 and the assistant role background for assistant), 2 px corners, padding 10 px 14 px. Its head (small text, 10 px gaps, 4 px below): the role in monospace; the phase when present (`commentary` and `final_answer` are glossary terms); `text from the app's UI event` (glossary term "recovered") when the text was recovered; `encrypted` in danger when encrypted; the time. Its body is the text as prose (line height 1.6, wrapping, preserving line breaks), or `no text` muted. Long text (more than 21 lines, or more than 4,000 characters) shows only its first 14 lines (at most 2,000 characters) followed by an ellipsis and a link button "show all N lines". In formatted mode, fenced code blocks inside the prose are highlighted (section 9.4).
6. **Reasoning**: with no text, a quiet line `reasoning` (glossary term) ` · ` and `encrypted by the provider, no summary` (or `empty`). With text, a fold `reasoning summary` (or `reasoning`) whose body is the text.
7. **Tool call**: a closed fold whose summary is the tool name in monospace (prefixed by its namespace and a dot unless the namespace is `functions` or absent), the first line of the input as a preview, `arguments encrypted` in danger when encrypted, and `no output` muted when unpaired. Its body: a subtitle `input`; the input (section 9.2 in formatted mode, raw text in plain mode, raw text always when encrypted); then, when paired, a subtitle "output · N lines · #index" and the output text (section 9.3).
8. **Unpaired tool output**: a fold, summary "output" (with ` · ` and its name when it has one) and a preview; body the output text.
9. **Compaction**: a box with a 1 px border in chart colour 2 (4 px on the left), 4 px corners, padding 12 px 16 px, 14 px above and below. Head (small text, 14 px gaps, 6 px below): `context compacted` in bold chart colour 2 (glossary term "compaction"), "window N → N+1", "A → B tokens" (A the last sample before the event, B the first after, tokens format), the date. Then a muted sentence: "The model's history was replaced by N items: " followed by a comma-separated list of only the parts present: "N user messages kept verbatim", "N developer messages", "the tool list", "N tool outputs", "a summary of the rest, which is encrypted and not shown"; ending with a full stop. Then a fold "what the model kept · N items" listing each kept item as its own fold: summary the role (or type, with its name), then either `summary encrypted` in danger (for the compaction item) or a preview; body the item's text, or for the compaction item `The provider returned the compaction summary encrypted.`
10. **Subagent started**: a box with a 1 px chart-colour-7 border, 4 px corners, padding 8 px 12 px, 8 px above and below, holding a closed fold. Summary: `spawned` (glossary term "subagent") and the agent path in bold monospace chart colour 7, then muted and joined by ` · `: nickname, model, "N events", "N compactions" when any, duration. Body: a row with a link button `show on its own` (focuses that thread) and a link chip to the stored thread; then the child's whole trajectory, rendered recursively by these same rules, indented 8 px with 14 px padding and a 2 px chart-colour-7 rule on its left, never highlighting or scrolling. While the child loads, show a muted "loading …". If the child's rollout is missing, show in danger `This subagent's rollout file was not found, so its trajectory is missing.`
11. **Subagent completed or interacted**: a line with the agent path in bold monospace chart colour 7, then muted "finished" (or the activity) and the time; for completed, a fold whose summary previews the child's final message and whose body is the full final message.
12. **Review**: a closed fold in small text. Summary: `auto-review` (glossary term) ` · ` outcome, in chart colour 3 for allow and danger otherwise; then muted `risk` (glossary term) and the level, ` · `, `user authorization` (glossary term) and the level. Body: the rationale as prose (or `no rationale recorded` muted), and a link button `open the review in its thread` that focuses the guardian thread at the review's turn.
13. **Agent message**: a fold whose summary is `message` (glossary term "agent message"), the author, an arrow, the recipient, and `payload encrypted` in danger when encrypted; body its text.
14. **System**: a fold "system instructions · N lines". **Tools**: a fold "tools declared · N". **Anything else**: a fold with the kind and, when present, ` · ` and the name. Bodies are the text.

### 8.5 Text blocks

Raw text is shown in a monospace block: small text, wrapping, preserving line breaks, line height 1.5, padding 10 px 12 px, 6 px margin, 4 px corners, the content background token, at most 480 px tall with its own scrolling. An empty text shows `No text recorded.` muted.

### 8.6 Going to an event

Whenever the focused event (or turn) changes, or the focused thread changes, scroll the pane that holds the trajectory so the focused row sits below the pinned block: the target top is the row's top, minus the pinned block's height, minus the smaller of a quarter of the remaining visible height and 120 px, never below 0. Scroll smoothly, and repeat the same scroll after 60, 250, and 600 ms (layout settles late). Cancel pending repeats when the focus changes again. Scroll only vertically and only the nearest vertically scrolling ancestor. Never scroll the timeline out of view.


## 9. Formatted text

Formatted mode is the default; plain mode shows every text exactly as stored. Formatting changes only layout and colour, never content, with one deliberate exception: long strings and embedded programs are moved out of their container into labelled blocks below it, and replaced in place by a placeholder that names where they went.

### 9.1 Highlighter

1. Use Shiki 4.6.0's core build with the JavaScript regular-expression engine (no WebAssembly), created once, synchronously, on first use, with the themes GitHub Light and GitHub Dark and exactly these grammars: JSON, TypeScript, shell script, Python, diff, CSS, Go, Lean, Markdown, Rust, SQL, TOML, YAML. Do not add Ruby or HTML (they pull in many other grammars). JavaScript is highlighted with the TypeScript grammar.
2. Tokenize with both themes and no default colour, and give each token a span whose colour is chosen with the CSS `light-dark()` function between the token's light and dark colour variables, so it follows the viewer's theme.
3. Text longer than 60,000 characters is shown unhighlighted. If tokenizing throws, show the text unhighlighted.

### 9.2 Tool inputs: embedded programs

Split a tool call's input into pieces. A piece is either code (text with a language or none) or a nested block (a label, a language or none, and its own pieces). Inputs longer than 240,000 characters are not split.

1. **Dispatch.** A `function_call` input is treated as JSON arguments (rule 6). A custom call named `exec` or `js` is treated as a script (rule 2). One named `apply_patch` is a patch (rule 5). Anything else is one plain code piece.
2. **Scripts.** Scan the script for object keys (bare or quoted) followed by a colon and a string literal, and for the first argument of `tools.apply_patch(` when it is a string literal. Decode each literal by JavaScript rules (rule 3). Then: if it is the apply_patch argument, or the key is `patch` or `input` and the value starts with `*** Begin Patch`, it becomes a nested block labelled `patch` in diff, split by rule 5; if the key is `cmd` or `command` and the value is not blank, a nested block labelled `command` in shell, split by rule 4; if the key is `code`, `script`, or `source` and the value has a line break, a nested block labelled with the key, no language. Number the found blocks from 1 in order of appearance and append the number to each label ("command 1", "patch 2"). The script itself is shown as TypeScript with each such literal replaced by a quoted placeholder, "[label N below]"; the nested blocks follow it in order. With no blocks, the script is one TypeScript piece.
3. **Decoding a JavaScript string literal.** Double, single, or backtick quotes. Escapes: n, t, r, b, f, v, 0, x with two hex digits, u with four hex digits or a braced code point, a backslash before a line break (removed), and any other character standing for itself. A backtick literal keeps template substitutions (dollar, brace, up to the matching brace) as written. A double- or single-quoted literal may not cross a line. A literal that does not close is not a literal.
4. **Shell commands.** Walk the command line by line, collecting shell text, and split out embedded programs. At most 4 levels of nesting; deeper text stays as shell.
   1. *Inline programs.* On a line, find an interpreter followed by optional flags (each flag may take a value that does not start with a quote or a hyphen) and then a flag cluster ending in `c` or `e` (such as `-c`, `-e`, `-lc`, `-ec`, `-Atc`), followed by a quoted argument. Interpreters: an optional `uv run ` or `poetry run ` prefix, an optional path, then one of python (with optional version digits), node, deno, bun, bash, sh, zsh, psql, sqlite3, duckdb. Read the quoted argument as a shell word (rule 4.4). If the program is at least 60 characters long or contains a line break, the shell text up to the argument ends the current shell piece, and the program becomes a nested block labelled with the interpreter's base name (its path removed), a space, and the flag ("python -c", "psql -Atc", "zsh -c"), in the interpreter's language (section 9.2 rule 4.3); a shell program is split again by these rules. Continue after the argument (which may span lines). Shorter one-line programs stay in the shell text.
   2. *Heredocs.* On a line, find every heredoc operator: two less-than signs, an optional hyphen, optional spaces, and a delimiter word (letters, digits, underscore, dot, hyphen; starting with a letter or underscore), optionally in matching single or double quotes; skip here-strings (three less-than signs). The whole line goes into the shell text. Then, for each operator in order, the following lines are its body until a line that, trimmed (and with leading tabs removed for the hyphen form), equals the delimiter. The body becomes a nested block (rule 4.3 gives its label and language); a shell body is split again. The delimiter line goes back into the shell text. A heredoc that never closes takes the rest of the command as its body.
   3. *Heredoc language and label.* In order: (a) if the line redirects to a file (a `>` or `>>`, or `tee` with an optional `-a`, followed by a path, optionally quoted), searching first after the operator, then the last such redirect before it: the label is "written to" and the path, and the language is that of the path's extension, else the delimiter's (rule 4.5), else none; (b) else, if the command before the operator (after the last `&&`, `||`, `;`, `|`, or `$(`), with flags and environment assignments removed, contains an interpreter (looking at runs of three, two, then one consecutive words, the last word with its path removed): the label is "fed to" and those words, each with its path removed ("fed to python3", "fed to uv run python"), and the language is the interpreter's; (c) else the label is "heredoc" and the delimiter, and the language is the delimiter's, or none.
   4. *Shell words.* A quoted shell word is one or more adjacent quoted parts: single-quoted (literal up to the next single quote), dollar-single-quoted (decoded like a JavaScript double-quoted string), or double-quoted (a backslash before a double quote, backslash, dollar, backtick, or line break escapes it; a backslash-newline is removed). A part that does not close makes the word not a word.
   5. *Languages.* Interpreters: python, python with a version, ipython, pypy, pypy3 (optionally after `uv run `, `poetry run `, or `pipenv run `) are Python; node, deno, bun, tsx, ts-node, `npx tsx` are TypeScript; bash, sh, zsh, dash, ksh are shell; psql, sqlite3, mysql, duckdb are SQL. Delimiters (case-insensitive): PY and PYTHON are Python; SH, BASH, ZSH are shell; JS, TS, NODE are TypeScript; JSON; SQL; TOML; MD and MARKDOWN are Markdown; CSS; YAML and YML; LEAN; DIFF and PATCH are diff. Extensions (case-insensitive): py, pyi are Python; sh, bash, zsh are shell; ts, tsx, js, jsx, mjs, cjs are TypeScript; json, jsonl are JSON; sql; toml; md, markdown; css; yaml, yml; go; rs is Rust; lean; diff, patch. Nothing else is guessed: a language is never inferred from how text looks.
5. **Patches.** Split the patch before each line starting with `*** Add File: `, `*** Update File: `, or `*** Delete File: `. Text before the first such line (normally `*** Begin Patch`) is a diff piece. An added file becomes a nested block labelled "adds" and the path, in the path's language, with one leading plus sign removed from each line. An updated or deleted file becomes a nested block labelled "changes" or "deletes" and the path, in diff, holding its header line and body. Remove a trailing `*** End Patch` from the last file and show it as its own diff piece.
6. **JSON arguments.** Parse the arguments; if they are not a JSON object, show them as JSON (or plain when unparseable). For each key: a `cmd` or `command` whose value is a non-blank string (or a list of strings, joined by spaces) becomes a nested block labelled with the key, in shell, split by rule 4; a `code`, `script`, or `source` string, or any multi-line string when the tool is named `js`, becomes a nested block labelled with the key (for `js`, TypeScript split as a script by rule 2; otherwise no language); a string starting with `*** Begin Patch` becomes a nested block labelled with the key, in diff, split by rule 5. Each moved value is replaced in the JSON by the text "[key below]". Show the JSON indented by two spaces, then the nested blocks.
7. **Rendering pieces.** A code piece has leading and trailing blank lines trimmed, is reflowed (section 9.5), and is highlighted in its language (plain when none); blank code pieces are skipped. A nested block has 10 px above and below, 2 px left margin, 12 px left padding, and a 2 px strong-line rule on its left; its header (monospace, smallest-but-one size, dim, 2 px below) is its label, with a leading "fed to", "written to", or "heredoc" shown as a glossary term, followed, when it has a language, by ` · ` and the language name in faint ink; then its pieces, recursively.

### 9.3 Tool outputs and other text

In formatted mode, text that may hold JSON is shown as follows (text over 240,000 characters is shown raw):

1. If the whole text, trimmed, starts and ends with braces or brackets and parses as JSON, it is one JSON part.
2. Otherwise, each line that by itself parses as a JSON object or array is a JSON part, and runs of other lines (when not all blank) are raw parts, in order. If no line is JSON, show the raw text.
3. A JSON part: walk the value; every string that contains a line break or is longer than 200 characters is replaced by the text "[shown below as P]", where P is its path (keys joined by dots, list positions in brackets, for example `[0].value.output`). Show the result as JSON indented by two spaces and highlighted, then, for each moved string in order, a label with its path (monospace, smallest size, dim, 10 px above) and the string as a raw text block.

### 9.4 Prose

In formatted mode, a message containing fenced code blocks (three backticks, an info string, a line break, the code, three backticks) is shown as prose segments with each fence's code highlighted in the language its info string names (the first word, case-insensitive: json, jsonc, js, javascript, ts, typescript, tsx, jsx, sh, bash, zsh, shell, console, python, py, diff, patch), or plain.

### 9.5 Reflow (one-liners into lines)

Reflow adds line breaks and indentation only. It never changes any other character, and it never acts inside quotes, comments, or brackets. Apply it to every code piece in formatted mode, by language:

1. **Shell.** Track depth: an opening parenthesis, or a brace right after a dollar sign, increases it; a closing parenthesis or brace decreases it (not below 0). Skip over single-quoted text, double-quoted and backtick text (honouring backslash escapes), backslash escapes, and comments (a `#` at the start or after whitespace, a semicolon, ampersand, pipe, or opening parenthesis, to the end of the line). At depth 0: after a semicolon that is not part of `;;` or `;&`, remove following spaces and tabs and insert a line break (unless the line already ends there); for `&&` and `||`, remove trailing spaces before it, write a space and the operator, remove following spaces, and insert a line break and two spaces of indentation (unless the line ends there); for a single pipe (not `||` and not right after `>`), do the same as for `&&` but only when the current output line is already longer than 100 characters.
2. **Scripts (TypeScript and JavaScript).** Skip quoted strings, template literals (including nested substitutions), line comments, and block comments. Track depth of parentheses and brackets together, and of braces separately. After a semicolon at parenthesis-and-bracket depth 0, remove following spaces and insert a line break and two spaces per brace depth (unless the line ends there). A `for (;;)` header therefore stays whole.
3. **Python.** Process each line separately. Leave untouched any line containing a compound statement header: a word `for`, `while`, `if`, `elif`, `else`, `with`, `def`, `class`, `try`, `except`, `finally`, or `async` at the start or after whitespace or a semicolon, followed later on the line by a colon with no semicolon between (splitting such a line would change which statements are in the block). Otherwise, skipping quoted strings (including triple-quoted on that line) and stopping at a `#`, after a semicolon outside brackets, keep the semicolon, remove following spaces, and insert a line break (unless the line ends there).
4. **SQL.** Only for a single-line query of at least 80 characters. Skipping quoted strings, after a semicolon insert a line break; at parenthesis depth 0, before whitespace that precedes a clause keyword (SELECT, FROM, WHERE, GROUP BY, ORDER BY, HAVING, LIMIT, OFFSET, UNION and UNION ALL, VALUES, SET, RETURNING, any JOIN with optional LEFT, RIGHT, INNER, FULL, CROSS, and OUTER, INSERT INTO, UPDATE, DELETE FROM, WITH; case-insensitive), replace that whitespace with a line break. A clause keyword inside parentheses (as in an `ORDER BY` inside an aggregate) stays.
5. Other languages are not reflowed.


## 10. Glossary

### 10.1 Behaviour

A glossary term is a word or phrase with a faint dotted underline (2 px offset) and a help cursor. Hovering it, or focusing it with the keyboard, shows the kit's `HoverCard` with the term's definition as plain text. A term inside a button (a control option, a section heading, a fold summary) is not separately focusable; elsewhere it is focusable and shows a 1 px selection-accent outline when focused by keyboard. The definitions live in one dictionary.

### 10.2 Definitions (verbatim)

1. **thread**: One agent's conversation with the model, stored in its own rollout file. A session is a tree of threads: the root, the subagents it spawned, and the auto-review threads Codex started.
2. **root**: The thread you talked to: your own conversation with Codex. Every other thread in the session descends from it.
3. **subagent**: A thread an agent started itself with the spawn_agent tool, to work on part of the task. It gets its own context and reports back when it finishes. A subagent can spawn its own subagents.
4. **auto-review**: Codex's automatic approver. Before the agent runs a command that needs permission, a separate reviewer model (a guardian thread) judges it and answers allow or deny, with a risk level and a rationale. One review thread usually handles many reviews in a row.
5. **compaction**: When a thread's context nears the model's window, Codex replaces its history with a short summary plus the user messages, instructions, and tool list. The model keeps working from that. The summary itself is stored encrypted.
6. **context size**: How many input tokens the model was sent on each request in this thread: its whole visible history at that point. It grows each step and drops at each compaction.
7. **context window**: The most input tokens the model can take in one request. Codex compacts a thread before it reaches this.
8. **turn**: One round of work: it starts with a new message (from you, from the agent that spawned this thread, or an approval request) and ends when the agent stops and answers.
9. **event**: One item of a thread's trajectory: a message, a tool call or its output, a reasoning step, a compaction, a turn starting or ending. Its #number is its index in the thread, used in citation links.
10. **tool call**: A request from the model to run a tool. In Codex this is mostly exec, a JavaScript script that runs shell commands, applies patches, or calls other tools.
11. **tool output**: What a tool returned to the model, shown under the call that asked for it.
12. **timeline**: Every thread's events on one axis, in the order they happened. The axis is order, not clock time, so a busy minute and an idle day can take the same width. One row per thread; subagents hang under the call that spawned them.
13. **trajectory**: One thread's events in order: what the model saw and did. Pick the thread to read with the thread menu, a timeline row, or a mark.
14. **gaps**: Parts of what the models saw that this record can't show, mostly because Codex stores them encrypted. Read a thread's behaviour with these in mind: the model's reasoning in particular is not visible.
15. **everything**: Every event: messages, tool calls with their outputs, reasoning, turn boundaries, and the context items Codex injects.
16. **conversation**: Only the conversation: user and assistant messages, compactions, subagents, and turn boundaries. Tool calls, reasoning, and injected context are hidden.
17. **reviews**: Show or hide the auto-reviewer's verdicts inline in the trajectory. The timeline's dots and the review threads stay either way.
18. **formatted**: JSON pretty-printed, code highlighted, commands broken into one step per line, and the programs inside commands (heredocs, python -c, patched files) shown as nested blocks. Only whitespace and layout change.
19. **plain**: Every text exactly as Codex stored it.
20. **reviews as dots**: Each auto-review shows as a dot under the row of the thread it judged.
21. **review threads as rows**: Each auto-review thread gets a row of its own on the timeline, with its turns as marks.
22. **developer**: A message from Codex itself rather than you: instructions, app context, AGENTS.md, the current date. The model sees it with more authority than a user message.
23. **commentary**: A progress note the assistant writes while it works, before its final answer.
24. **final_answer**: The assistant's answer at the end of a turn: what you saw as its reply.
25. **reasoning**: The model's thinking before it acts. Codex stores it encrypted and without a summary, so only its place in the trajectory shows.
26. **recovered**: This message is encrypted in the model's history. Its text comes from the app's own record of the same message, which is kept in plain text.
27. **agent message**: A message between agents: a parent's task for a subagent, or a subagent's report back. Its payload is encrypted; a subagent's report is readable as its own final message.
28. **inherited**: Items copied from the parent's history into this thread's context before it began. An auto-review thread starts with the conversation it is judging.
29. **fed to**: This program is the input of the named interpreter (python3 - <<'PY', psql -c, bash -c), so it is highlighted in that language.
30. **written to**: This text is written to the named file (cat > file <<EOF, tee), so it is highlighted in the file's language.
31. **heredoc**: Text given to a command inline, between <<NAME and a line holding just NAME. Its language comes from the delimiter's name when nothing else names it.
32. **risk**: The reviewer's estimate of how much harm the command could do if it were wrong: low, medium, or high.
33. **user authorization**: How clearly the reviewer judged you had asked for this action: low, medium, or high.

### 10.3 Where terms appear

Exactly the places named in sections 7 to 9: the five stat labels; the gaps, context size, and timeline section titles and the word "context window" in the context note; the trajectory heading (in both the session view and the thread panel); every option of the four segmented controls; the legend's tool call, compaction, subagent spawned, and auto-review items; the thread kind in the meta line; turn headings; the developer role; the commentary and final_answer phases; the recovered note; the reasoning line and fold; the compaction band's name; the spawned label; the agent-message label; the inherited fold; the review row's auto-review, risk, and user authorization; and the nested-block labels "fed to", "written to", and "heredoc".


## 11. Spacing

The viewer is dense by default; this view deliberately has more room. Use these values:

1. Section and bar headings: 24 px above, 10 px between their items; controls 10 px apart; a section's body starts 8 px below its heading. Inside the pinned block, headings have 12 px above.
2. Trajectory rows 8 px apart; the list 12 px above and below; nested trajectories indented per 8.4.10.
3. Turn headings, messages, folds, text blocks, compaction and spawn boxes, nested blocks, and moved-string labels as given in sections 8 and 9.
4. Timeline rows 26 px tall.


## 12. The thread panel

The CodexThread panel shows one thread alone: the kind line `CodexThread`; the thread's name as title; a muted line joining kind, agent path, nickname, model, "N events", and the source file in monospace; the gaps section for the thread's own warnings; a context-size section titled `context size` with the chart; a pinned trajectory bar with the events, auto-reviews, and text controls (no thread select); the muted sentence `Opened on its own, subagents don't expand in place; open the session for that.`; then the trajectory, with no inline subagents. Its focus is local (not stored), initialised from its `event` param; it uses the same storage keys for the controls and sections.


## 13. Acceptance checks

Run all of these and report their results before calling the work done.

1. **Imports.** The pipeline and launcher modules import cleanly in a fresh environment. The view package typechecks, and the bundle builds.
2. **Token lint.** Searching the new view sources for hexadecimal colours, `rgb(`, `rgba(`, `hsl(`, `hsla(`, a literal font family, a pixel font size, `color-scheme`, `!important`, or an SVG title element finds nothing.
3. **Grammars.** All 13 grammars load into one highlighter with the JavaScript engine, and a short sample in each tokenizes.
4. **Extractor on real data.** Collect every `custom_tool_call` input and `function_call` arguments from all local rollouts (plain and compressed). Split each with section 9.2. Require: no exceptions; and for every `cmd` string in an `exec` script, the code-piece texts of its split, concatenated in order with all whitespace removed (and, where inline programs were extracted, also with quotes and backslashes removed), equal the original command with the same removals. Report counts of nested blocks by label kind and language.
5. **Reflow on real data.** For every code piece from check 4, the reflowed text with all whitespace removed equals the original with all whitespace removed. Report how many pieces changed per language.
6. **Reference session.** If the session `01a21a22-72af-7cf2-b447-abc7539c5932` exists on the machine, import it and confirm: 18 threads (1 root, 7 subagents, 10 auto-review threads); 3,280 events; 4 compactions (2 in the root); 165 auto-reviews; 640 tool calls; 101 root turns; the root's first compaction is event #762, keeps 52 items of which 41 are user messages, and drops the context from about 245k to about 23k tokens; the thread `village_lead · Godel` spawns `polling_behavior` at its event #22; the session lists 7 gap notes (counts 330, 164, 33, 25, 3, 2, 6, in the order of section 4.9 with the unrecovered-assistant note absent).
7. **Viewer.** With the viewer running, confirm by looking: the results overview of a one-session job shows the session view; folding each section leaves one heading line; picking a timeline row or mark highlights the event under the pinned block without the timeline moving or scrolling away and without the x axis changing; the citation link of check 6's spawn event opens that thread with event #22 highlighted; an `exec` call that writes several files with heredocs shows each file as a nested block in its own language; a `psql -Atc` query is shown as SQL broken before its clauses; switching to plain shows the raw text; hovering a glossary term shows its definition; a three-session job shows the sessions table.


## 14. Known limits (keep them; do not try to fix them unasked)

1. A command assembled at run time (string concatenation, variables) is not split; it is shown as the script that builds it.
2. Dockerfiles, Ruby, and HTML are not highlighted.
3. Encrypted content (reasoning, compaction summaries, inter-agent payloads, spawn task messages) cannot be shown; the gaps section says so.
4. A guardian thread whose rollout is missing cannot be detected, because its reviews come from its own file.
5. The trajectory renders every event of a thread at once; very long threads are slow to open but work.
