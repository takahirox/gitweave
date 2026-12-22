# GitWeave v0 runtime

Supports Linux and macOS. Requires Python 3.11+, Git, and the `codex` and/or `claude` executables used by executed nodes. GitWeave core does not call GitHub APIs; nodes that use GitHub bring their own tools (for example `gh`) and authentication. Install with `python -m pip install .`, or run directly with `python -m gitweave`.

```sh
gitweave run --graph examples/single.json --repo /path/to/repository --commit HEAD "Implement the requested change"
```

The trailing free-form request is optional. When supplied, nodes receive it as additional operator guidance (`request`, and as the `message` of the Run-base input). When omitted, it is `null` in node context and `run.json`, and nodes rely on their Graph instructions and `run_input`; this works for `--commit`, `--pr` and `--issue` Runs alike. The `single` and `parallel` examples are request-driven (their instructions implement or plan the supplied request), so pass one with them; the PR and Issue examples work without one.

The original checkout is not an output workspace. Each invocation receives an isolated detached worktree; inspect the returned terminal commit(s) to use its artifacts. Existing uncommitted files in the original checkout are not inputs. Local refs and notes retain Run and attempt history without a database. A successful Run means the graph executed normally, not that the task was approved.

## Graph contract

Version 1 uses JSON, with `version: 1`, a `nodes` object and a nonempty `flow` array. All node declarations have `kind`. The optional `workspace_base` selects the commit the node's worktree starts from: an upstream input index (starting at zero), or `"run"` for the Run's original commit. When omitted it defaults to `0`, the checkpoint commit of the node's first upstream input (for the first node of a Run, the Run's original commit); set it explicitly only to choose another input or the Run base. Input ordering follows graph branch/item order, never completion order. Graph files, instructions and target repositories are trusted operator inputs.

Graph structure and node configuration are validated at Run initialization. Node-specific runtime requirements are checked only when the node executes: an unselected branch may contain an unregistered agent provider or a Command whose executable does not exist. If selected, the failure is retained in Run/attempt provenance. Run inputs themselves are resolved at initialization.

There are two node kinds, Agent Nodes (`"kind": "agent"`) and Command Nodes (`"kind": "command"`, see below). Both are executed in a dedicated worktree, produce one checkpoint commit per attempt, return the same Result (`message` + optional schema-validated `data`), and accept optional per-node `retries`, `retry_delay_seconds` and `timeout` overrides. There are no built-in GitHub System Actions: publishing, reviewing, merging, commenting or closing Issues are ordinary Agent or Command Nodes chosen by the Graph author, at whatever granularity suits the task and model.

Agent nodes specify `provider`, `instruction`, optional `model` and `effort`, and optional `schema` for result data. Built-in providers are `codex` and `claude`; the Python runtime accepts additional adapters through dependency injection. Model and effort are passed to the chosen CLI; unsupported settings fail visibly rather than being silently substituted. Provider defaults apply if omitted.

Native sandbox restrictions are opt-in per node through the optional, provider-specific `sandbox` field. Codex nodes accept any string; the native CLI determines which values it supports. If omitted, GitWeave explicitly passes `--sandbox danger-full-access`; omitting the CLI flag could restore a restrictive provider default. This replaces the previous unconditional `--sandbox workspace-write`. To retain that restriction on a node:

```json
{
  "kind": "agent",
  "provider": "codex",
  "sandbox": "workspace-write",
  "instruction": "Implement the requested change"
}
```

Explicit values are passed unchanged using native `--sandbox`, without a combined approval/sandbox bypass flag or approval-policy override. Only non-string values (including `null`) fail value validation. Any `sandbox` field on Claude, custom-provider, or Command nodes is rejected. Codex sandbox and approval behavior is independent of Claude permission configuration.

Claude agent nodes accept an optional `permission_mode` field. When omitted, GitWeave omits `--permission-mode` entirely and defers to Claude's native settings and normal permission behavior. Omission does **not** force `auto`. This replaces the previous unconditional `--permission-mode acceptEdits`. To retain that explicit mode on a node:

```json
{
  "kind": "agent",
  "provider": "claude",
  "permission_mode": "acceptEdits",
  "instruction": "Implement the requested change"
}
```

Any string is accepted; Claude determines which values it supports. Explicit values pass unchanged as `--permission-mode <value>`. Non-string values (including `null`) fail validation; any `permission_mode` field on Codex, custom-provider, or Command nodes is rejected.

GitWeave does not allowlist native option values. Explicit `sandbox` and `permission_mode` strings, including empty strings, are passed without trimming, case normalization, or substitution. The native CLI accepts or rejects them.

GitWeave continues to use Claude's non-interactive `-p` invocation without changing native settings, permission prompts, or other permission controls. Mode availability and execution remain subject to the installed CLI and native configuration; GitWeave does not substitute another mode or automatically fall back if Claude rejects a mode or denies an operation. There is no shared permission policy across providers.

The dedicated worktree remains the official artifact boundary in every mode: agents must leave final files there. The common Codex/Claude prompt contains a short node-contract preamble, the node's declared instruction, and serialized execution inputs labeled as data. The preamble only explains the contract: the worktree (checked out at the selected upstream commit) is the artifact boundary checkpointed as the node's commit; `github_repository`, `base_branch`, `run_input`, `request`, `inputs[]` (upstream node ID, checkpoint commit, message and data) and `item` mean what this guide describes; and the final message/data is the Result, the only non-file output passed downstream, so it should include any state later nodes need. Its exact wording is an implementation detail. GitWeave does not add behavioral directives about publication, usage limits, provider switching, or task approval. Graph authors are responsible for task-specific instructions. Agent subprocesses inherit the parent environment unchanged. A worktree is not an OS security boundary.

The adapter receives a deliberately small, task-relevant context: `request` (optional operator guidance, `null` when omitted), `github_repository`, `base_branch` (the selected Issue branch, or `null` for PR/local Runs), `run_input`, `inputs[]` (each upstream output's `node_id`, checkpoint `commit`, `message` and `data`; the Run base input has `node_id: null`), and the fan-out `item` (or `null`). Runtime-internal details (Run ID, invocation/instance IDs, fan-out origin, the selected workspace-base commit, and schema-validation flags) are not exposed to nodes; they remain in attempt provenance and the Run record. The worktree's `HEAD` is the selected workspace base. `run_input` is the Run's lightweight source identity with a `kind` discriminator: `{"kind": "commit", "commit": SHA}`, `{"kind": "pull_request", "number": N}`, or `{"kind": "issue", "number": N}`. The repository is part of the Run and is not repeated there; nodes receive it separately as `github_repository` (`owner/repo` for `--pr`/`--issue` Runs, `null` for local Runs). GitWeave does not embed Issue or PR content in node context; nodes read it themselves when the graph needs it. The adapter must return a `Result`; provider-native events, stderr, session IDs, usage and cost fields are preserved when available. No token/cost estimates are invented. The configured model/effort and raw events retain both requested and provider-reported information.

An optional `schema` validates `data`. The supported JSON Schema subset is `type` (object, array, string, integer, number, boolean, null), `properties`, `required`, boolean `additionalProperties`, `items`, `enum`, and `description`. Unknown keywords are rejected. Provider-specific schema restrictions also apply; for portable structured outputs use fully specified objects with `required` and `additionalProperties: false`, as in the examples. Both adapters request an envelope containing a human-readable `message` plus `data`.

Flows are sequences of node IDs and control blocks. An `if` branch may be empty to pass its inputs through; other flows must be nonempty:

| Block | Behavior |
| --- | --- |
| `"node_id"` | Execute one Agent or Command Node with the current upstream inputs; replace inputs with its result. |
| `{"parallel": [["a"], ["b"]]}` | Execute independent branch flows concurrently; concatenate terminal results in branch order. |
| `{"map": {"path": "/0/data/tasks", "flow": ["worker"]}}` | Execute a declared flow per array item using the same upstream commits/results; each invocation receives its item and index. Concatenate terminal results in item order. |
| `{"if": {"condition": {"path": "/0/data/ok", "equals": true}, "then": ["a"], "else": ["b"]}}` | Execute exactly the selected branch, based on structured data. |
| `{"loop": {"flow": ["work", "review"], "while": {"path": "/0/data/retry", "equals": true}}}` | Execute the body at least once, then repeat while the condition matches, passing the previous body's terminal results into the next iteration. |

Control paths are JSON pointers into `/<input-index>/data[/...]`. Routing requires a schema-validated result; missing data/paths and non-array map results fail deterministically. Arbitrary expression evaluation and natural-language parsing are not used. Equality is type-sensitive.

The step after a parallel/map block is its explicit join: it receives all terminal commits and results. It starts only after all branches finish. An agent join has one designated workspace base and can inspect/merge the other input commits; the runtime performs no semantic merge. A map over an empty array passes its original inputs through, so a following join still runs once. Blocks may nest, including loops and maps, and a join never mixes results from different loop iterations. This structured graph grammar deliberately excludes arbitrary dynamic topology.

`concurrency` (default 4) bounds running node attempts across nested blocks. `max_steps` (default 100) is the maximum number of Agent/Command Node invocations in a Run; evaluating `if`, `loop`, `map` and `parallel` blocks does not consume it, and retry attempts of one invocation count once. The Run record's `steps` is that invocation count. Retries are separately bounded by `retries` (default 0, additional attempts per invocation). A node's own `retries` overrides the graph value for that node; choose it according to the node's idempotency and external side effects (for example `"retries": 0` for a node that merges a PR). Maps whose item flow starts with a node reject fan-out before scheduling when its new first-node invocations exceed the remaining budget. Item flows starting with control blocks check the budget as nodes are reached; items that pass through without invoking a node consume no steps, including during resume. A loop iteration that invokes no node while its `while` condition still matches fails the Run immediately (`loop`): with no node run, the condition's result cannot change, so it could never make progress.

`retry_delay_seconds` sets a fixed wait in seconds before each additional runtime retry, for both Agent and Command Nodes. It accepts finite nonnegative numbers, including fractions (for example `0.25`); booleans, strings, `null`, negative numbers and nonfinite values are invalid. Omission defaults to zero (immediate retries). A node's value overrides the graph default, including an explicit zero. The delay alone never enables retries: the failed attempt must be retryable and have an additional attempt remaining under the effective `retries`. There is no wait before the first attempt, after success, after a nonretryable failure, or after retry exhaustion.

For example, this graph permits at most four attempts of each node per execution (the first plus three retries), waiting 60 seconds between failed retryable attempts of `work` and 120 seconds for `check`. Setting `check.retry_delay_seconds` to zero would make only that node's retries immediate:

```json
{
  "version": 1,
  "retries": 3,
  "retry_delay_seconds": 60,
  "timeout": 1800,
  "nodes": {
    "work": {
      "kind": "agent",
      "provider": "codex",
      "instruction": "Implement the requested change"
    },
    "check": {
      "kind": "command",
      "argv": ["python", "scripts/check.py"],
      "retry_delay_seconds": 120
    }
  },
  "flow": ["work", "check"]
}
```

The Runtime waits asynchronously, allowing independent async work and admitted sibling nodes to progress. The waiting invocation retains its existing concurrency slot; concurrency/admission policy is unchanged. If another branch stops scheduling during the wait, no new retry starts when the wait ends. The wait is outside each attempt's `timeout` and recorded attempt duration, and consumes no additional `max_steps`. Retries retain the same invocation identity, original inputs and workspace-base commit, with separate attempt provenance. Native Resume reloads the delay from the saved graph and reuses completed checkpoints under the existing Resume retry policy. It does not persist or restore a partially elapsed wait; there is no persistent timer service. Defaults and existing ProjectWeave graph configurations are not automatically changed.

Node execution timeout is opt-in. Omit `timeout` to run each Agent or Command Node until it completes, fails, or is stopped externally, without a GitWeave-imposed wall-clock limit. To bound each attempt, set a finite positive number of seconds at the graph level, for example `"timeout": 1800`; a node-level `timeout` overrides the graph value for that node. Explicit `null`, booleans, strings, zero, negative numbers, and nonfinite values are invalid; only omission disables the timeout. This replaces the previous 600-second default.

Adapters keep the `run(node, context, workspace, timeout)` interface: `timeout` is `None` when omitted, otherwise the configured number. Built-in adapters pass it directly to the subprocess wait. Without a timeout, Codex and Claude use normal subprocess session and process-group inheritance. Only an explicit timeout creates a new session so GitWeave can kill the process group when the timeout expires. This produces a retryable Runtime Failure (`timeout`), retaining available stdout/stderr and attempt provenance in Git records. Each retry receives the same timeout and follows the configured `retries` bound. `max_steps` and retry bounds are unchanged.

Claude nodes may start work in the background (Bash `run_in_background`, Monitor, background subagents). In one-shot `claude -p` mode the process exits when the agent ends its turn and stops such tasks, so a node could finish with its work still pending. GitWeave therefore runs Claude with `--input-format stream-json`: the prompt is sent as one user message, stdin stays open, and Claude's `system`/`background_tasks_changed` events track running tasks. When a turn ends (`result`) with no task pending, GitWeave closes stdin and the session ends. When tasks are pending, the session stays open; Claude delivers each task's completion to the agent, which continues working in a new turn. Waiting is budgeted: time spent between turns while tasks are pending counts against 10 minutes, a running turn (however long or silent) does not, and the budget restarts whenever the pending set empties. When the budget runs out (for example a dev server the agent forgot to stop, even one whose Monitor keeps waking the agent), GitWeave sends the agent one message listing the pending tasks and asking it to stop unneeded ones (for example with `TaskStop`) or to wait for required ones before ending its turn. If the budget runs out again, GitWeave closes the session; Claude stops the remaining tasks, the node completes with the last turn's Result, and the stopped task IDs are recorded in `result.native.killed_background_tasks`. If Claude does not exit within 60 seconds of the session closing, GitWeave kills it; the node's outcome is still decided by the final turn. If Claude stops reading its input, GitWeave still reads all of its remaining output. The node/graph `timeout`, when set, still bounds the whole session. The node's Result, including success or failure, comes from the final `result` event; token usage is summed across turns and `cost_usd` is Claude's cumulative `total_cost_usd`.

Codex must emit `turn.completed` and exit with code 0 before GitWeave validates the Result. A `turn.failed` event always fails the node. Intermediate `error` events remain in `result.native.events` for diagnostics and do not prevent a successful completion.

Runtime-owned Git commands have no GitWeave-imposed wall-clock timeout. They run until completion, command failure, or external termination. The graph and node `timeout` apply only to Agent and Command Nodes. Git launch errors and nonzero exits remain retryable Runtime Failures (`git`) with their diagnostics.

Agent provider failures expose native diagnostics: Codex error/failed-turn messages and Claude failed-result errors (or result text) take precedence over stderr. When no error text is available, stderr, the native failure event, or the provider result text is retained; the generic completion failure is used only when none is useful. Nonzero exits with unparseable output expose stderr or stdout instead of a JSON parsing error. Raw events and logs remain in provenance. Agent failure classification and retryability are unchanged.

On an exhausted/nonretryable failure, scheduling stops. Already-running siblings finish and retain their results before the Run is finalized as failed. No later dependent steps run. Runtime retries start from the original commit and input context with a new worktree. Task outcomes must be handled explicitly in the graph. Invalid Agent structured output is a nonretryable contract failure; invalid Command output (including schema failures) is a retryable Runtime Failure, see Command Nodes. Provider execution failures follow configured retries regardless of usage/quota wording in stdout or stderr. Adapters may mark failures nonretryable using explicit provider-native signals (currently Claude’s `rate_limit_event` with `rate_limit_info.status: rejected`). Retry decisions use the failure’s retryable flag, not its kind or free-form text; the runtime never purchases allowance, resets limits, or falls back to another model/provider.

## Live execution events

`gitweave run` emits newline-delimited JSON events on stderr while executing. Stdout remains the existing final Run JSON object, so callers can collect the result and observe progress separately:

```sh
gitweave run --graph examples/single.json --repo /path/to/repo --commit HEAD \
  "Implement the request" > result.json 2> events.jsonl
```

Each attempt emits `node_started`, zero or more `node_output` events, and one terminal `node_completed` or `node_failed` event. Completion follows result validation, checkpoint/provenance recording and workspace cleanup; launch, execution, validation, storage and cleanup failures emit `node_failed`. A retry uses the same `instance_id` with an incremented, one-based `attempt`. Separate invocations of a declared node (including loops and fan-out) have distinct instance IDs. Parallel branches and Runs may interleave; attribute events by `(run_id, instance_id, attempt)` rather than by the most recently started node.

Every event includes `type`, `run_id`, `node_id`, `instance_id`, `attempt` and an ISO 8601 UTC `timestamp`. Output events additionally include `stream` (`stdout` or `stderr`) and `text`:

```json
{"type":"node_started","run_id":"abc","node_id":"implement","instance_id":"implement-2","attempt":1,"timestamp":"2026-10-01T05:00:00+00:00"}
{"type":"node_output","run_id":"abc","node_id":"implement","instance_id":"implement-2","attempt":1,"stream":"stderr","text":"running tests...\n","timestamp":"2026-10-01T05:00:01+00:00"}
{"type":"node_completed","run_id":"abc","node_id":"implement","instance_id":"implement-2","attempt":1,"timestamp":"2026-10-01T05:00:02+00:00"}
```

`text` is a decoded output chunk, which may contain partial or multiple lines. Concatenate chunks separately per attempt and stream to reconstruct the original captured text. Provider stdout carries the native provider protocol; Command stdout carries its Result JSON. Output is flushed as it is read, subject to the subprocess's own buffering. The tee preserves full `Result.raw_stdout`/`Result.raw_stderr`, normalization and attempt notes, including available output on timeout. Timeout, retry and Claude background-task policies are unchanged. Events are observations, not a persistent status service.

Existing CLI failure diagnostics also remain on stderr: an execution failure appends its existing JSON diagnostic without an event `type`, while input/persistence errors and cleanup warnings may be plain text. Event consumers should select JSON objects with a recognized event `type`; stderr is not exclusively events on error paths. Callers that ignore stderr continue to receive the same stdout result and exit status.

Python callers can opt in with `Runtime(..., event_sink=callback)`. The callback receives an event dictionary and may be invoked concurrently from worker/reader threads. `gitweave.events.JSONEventSink(stream)` serializes and flushes JSON lines under a lock. The default Python Runtime has no observer. Output observation is scoped to the attempt worker, preserving the adapter's `run(node, context, workspace, timeout)` interface and the existing node input contract; custom adapters using GitWeave's process helper participate in the tee.

## Git records

Git operations inherit the parent process environment, including `GIT_*` variables, and use normal Git configuration and hooks. GitWeave does not force `core.hooksPath` or sandbox the Git environment. It sets author and committer name/email to `GitWeave <gitweave@localhost>` for its provenance commits. Checkpoint tree construction uses a private `GIT_INDEX_FILE` to capture final files without changing the worktree's index or an inherited index; these child-process overrides do not modify the parent environment. Checkpoints use `commit-tree`, which retains Git's normal plumbing behavior rather than running porcelain commit hooks.

- `refs/gitweave/<run-id>/run` is written before scheduling the first node and updated at resume startup and finalization. Its version 2 `run.json` retains the exact graph text, digest, repository/GitHub identity, request, Run input, base, timestamps, status, provenance destination, attempt index and terminal outputs. Record commits form a parent chain so updates are ordinary fast-forwards and earlier records remain inspectable. The first record also retains the base commit as its parent. Attempt refs and notes retain progress between record updates.
- `refs/gitweave/<run-id>/attempts/<instance-id>/<attempt>` retains every completed or failed attempt. The instance ID is distinct for each invocation, including loop iterations and fan-out items; the note retains declared node ID, stable `invocation_id`, item and nested fan-out origin. Attempt refs and their notes are immutable.
- `refs/gitweave/<run-id>/started/<instance-id>/<attempt>` retains a separate same-tree start marker, written with a `running` note before executing an attempt. A start marker without a corresponding terminal attempt ref represents interrupted work. Resume preserves the marker and its original note and reports that attempt as `interrupted` in the aggregate Run index. Markers reserve invocation/attempt identities and step accounting without saving a running workspace.
- `refs/notes/gitweave/<run-id>` stores execution records on attempt commits. Notes contain original inputs, workspace base, instruction/configuration, result, raw logs, timing, usage, sessions and failure diagnostics.
  Each Run has its own notes ref rather than one shared ref. A notes ref is updated like a branch, so a shared ref would make concurrent Runs read, modify and write (and push) the same ref and conflict; per-Run refs let each Run write and push only its own notes. As a consequence, plain `git log` and `git notes show` (which use the default `refs/notes/commits`) show no GitWeave records. Select a Run's ref using the Run ID in the attempt commit subject (`GitWeave RUN_ID INSTANCE attempt N`, or `GitWeave failed RUN_ID …` for failure commits), or read all Runs at once with `--notes='refs/notes/gitweave/*'`. See [Merging checkpoint commits and auditing branch history](#merging-checkpoint-commits-and-auditing-branch-history).
- Each finished node invocation attempt, successful or failed, produces exactly one terminal commit, in addition to its start marker. The terminal commit carries its attempt ref and Git note and is its execution identity. A successful attempt's commit is the node's checkpoint: its artifact state at the node boundary. Same-tree (empty) checkpoints are intentional: a node that changes no files, or only causes external side effects, still records that it ran and completed at that graph boundary, so they must not be optimized away. Successful checkpoints make Runs inspectable and analyzable later and are the completed-node boundaries reused by resume. A failure commit (below) records the failed attempt but is not a completed-node boundary.
- Success checkpoints the final assigned worktree, including an empty commit if unchanged. The checkpoint uses the Agent's final HEAD and any pending merge heads as parents; the original workspace base need not remain an ancestor. A private index captures final files even when the Agent's index has unresolved entries, without modifying that index. Conflict markers left in files are captured as file content. The original workspace base remains recorded in attempt provenance. A failure commit has the original workspace base as parent and the same tree as that base; a retry never uses the failure commit. Agent and Command attempts use the same commit, ref and note model.

```sh
git show refs/gitweave/RUN_ID/run:run.json
git notes --ref=refs/notes/gitweave/RUN_ID show OUTPUT_COMMIT
git diff BASE_COMMIT OUTPUT_COMMIT
```

Raw logs can contain repository or prompt content; keep provenance under the same access controls as the repository. Runtime finalization publishes Run refs and notes when a provenance destination is resolved; see durable provenance below. A hard process/host crash before finalization leaves the startup Run definition and retained attempt refs/notes available for resume, and may leave a temporary worktree on disk. Git storage exhaustion can prevent record writes; those failures are surfaced rather than reported as completed execution.

After attempting to record provenance, GitWeave attempts normal temporary worktree removal even if recording failed. Cleanup failures fail the Run when there is no earlier failure; otherwise the earlier failure stays primary and cleanup diagnostics are logged. Cleanup does not rewrite attempt provenance or add a `cleanup_warning`. Failed removal may leave filesystem/worktree remnants; there is no fallback deletion or intentional retention for diagnosis.

## Resuming a Run

```sh
# From the original local checkout, or the directory containing GitHub stores:
gitweave resume --run RUN_ID
# Select a checkout, fetched repository, or bare GitWeave store explicitly:
gitweave resume --run RUN_ID --repo /path/to/repository
```

Without `--repo`, resume searches the current Git repository and the shared
`.gitweave/repos/*/*.git` stores under the current directory. Missing or ambiguous
Runs fail with an input error; use `--repo` to select the local repository path.
Resume needs the Run ref, attempt/start refs and notes in that repository; native
Git fetch can restore them using the refspecs in [durable provenance](#durable-provenance).
Python callers use `Runtime.resume(run_id, repo, adapters=..., event_sink=...).run()`.

Resume continues the same `run_id`, refs and notes namespace. It uses the exact
saved graph and verifies its SHA-256 digest; it never reads the original graph
file or refetches the Issue/PR base. The original Run input, operator request,
GitHub repository identity and provenance destination are retained. A fully
completed Run is rejected (CLI exit 2) without execution or record changes. Older
version 1 Run records lack stable invocation IDs and are also rejected.

The scheduler replays the graph from the beginning. Each node has a structural
`invocation_id`, independent of runtime scheduling order: sequence positions,
parallel branch indexes, map item indexes, selected `if` branches, and zero-based
loop iterations all form part of the path, including when nested. For example,
`flow/1/parallel/0/0/map/2/0/worker` identifies one worker in map item 2 in parallel
branch 0. Retries retain the same `invocation_id` and `instance_id`; each new
attempt uses the next unused attempt number.

A completed invocation supplies its existing checkpoint commit and saved Result
message/data downstream without running the node. Schema-validated data remains
usable for control flow. Failed attempts and start markers supply no node output.
An unfinished invocation reruns from its original upstream inputs in a fresh
worktree. Completed parallel siblings/map items and earlier loop iterations are
reused; unfinished work and later nodes run normally. A failed Run can also be
resumed explicitly. Each resumed unfinished invocation gets a fresh execution
budget of one attempt plus its configured `retries`; historical failed and
interrupted attempts retain their numbers and evidence.

`max_steps` bounds distinct logical invocations across the entire Run. Reused
invocations already count once; replay, retries and rerunning an unfinished
invocation do not add another step. Start markers charge unfinished invocations
before node execution. New paths consume the remaining budget, so repeated
resumes cannot bypass the limit. Replayed node visits count as loop progress even
when their results are reused. The final Run index includes attempts from before
and after resume, including interrupted attempts, and `steps` is the logical Run
invocation count.

A per-Run process lock rejects overlapping execution/resume in the same Git
repository; other Runs can execute concurrently. This lock stores no scheduler
state. Resume operates at node boundaries and does not recover instructions or
files inside an interrupted node. External effects performed before interruption
may happen again on rerun. Stale temporary worktrees from a crash are not reused
or automatically removed. Provenance is automatically pushed only at normal
finalization to the original saved destination, with the usual Git authentication
and transfer behavior.

## Command Nodes

A Command Node runs a deterministic process instead of an AI agent, for repeated work where AI is unnecessary: tests, publication, merges, deployment, or any external tooling.

```json
{
  "kind": "command",
  "argv": ["./scripts/some-operation", "--flag"],
  "config": {"any": "static JSON"},
  "retries": 0,
  "timeout": 300
}
```

`argv` is a nonempty list of strings executed directly (no shell). `config` is optional static JSON. `schema`, `retries`, `retry_delay_seconds` and `timeout` work as for Agent Nodes; Agent-only fields (`provider`, `instruction`, `model`, `effort`, `sandbox`, `permission_mode`) are rejected. The process contract is:

| Channel | Contract |
| --- | --- |
| cwd | The node's dedicated worktree at `workspace_base` (its `HEAD`). A relative `argv[0]` such as `./scripts/op` resolves there. |
| stdin | The node context as one JSON object (the same context an Agent sees: `request`, `github_repository`, `base_branch`, `run_input`, `inputs[]`, `item`) plus `config`. |
| stdout | Exactly one UTF-8 Result JSON object: `{"message": "...", "data": ...}`. `message` must be text; `data` may be null. `NaN`/`Infinity` are not JSON and are rejected. |
| stderr | Logs. |
| exit 0 | Normal completion. Task outcomes (for example "tests failed") are reported with exit 0 and a valid Result. |
| nonzero exit | Runtime Failure. |
| environment | Inherited unchanged from the GitWeave process; there is no separate `env` configuration. |

A nonzero exit, launch failure, timeout, non-UTF-8, empty or non-JSON stdout, an invalid Result envelope, or `data` that fails the node's `schema` is a retryable Runtime Failure, governed by the node's effective `retries`. On success GitWeave checkpoints the final worktree exactly like an Agent Node, including a same-tree checkpoint when nothing changed. The attempt note uses the same record as Agent attempts (Run/node/instance/attempt identity, node kind, input commits, output checkpoint, Result, status, timing), with `argv`, `config`, the exit code (`result.native.returncode`) and full stdout/stderr (`result.raw_stdout`, `result.raw_stderr`) as command-specific details.

## Git transport

Git transport operations (`fetch` and `push`), including Run input fetches and
provenance persistence, use normal Git configuration and authentication.
GitWeave does not inject a credential helper; configured SSH, URL rewrites, and
credential helpers apply normally, and Git failures retain their diagnostics.

## Existing Pull Request input

```sh
gitweave run --graph examples/review-fix-merge.json --repo owner/repo --pr 10
```

The input modes are deliberately small and mutually exclusive (`--commit`, `--pr`, `--issue`):

- `--repo /path/to/local/repository --commit COMMIT` preserves the existing local input flow.
- `--repo owner/repo --pr NUMBER` accepts a positive PR number on github.com. PR URLs, other hosts, and local checkout paths with `--pr` are not supported. A relative `owner/repo` string in PR mode always means a GitHub identity, even if a directory with that name exists.
- `--repo owner/repo --issue NUMBER` starts an Issue-driven Run; see below.

PR and Issue modes use one persistent bare repository per GitHub repository, `.gitweave/repos/OWNER/REPO.git` under the invoking directory, shared by all Runs of that repository. The path is lowercased because GitHub names are case-insensitive, so `Owner/Repo` and `owner/repo` share a store; the Run still records `github_repository` as passed to `--repo`. The first Run creates the store, initializing it beside the target and renaming it into place so concurrent first Runs cannot collide. Automatic `git gc` and maintenance are disabled in the store, because they could run while other Runs are writing; run `git -C .gitweave/repos/OWNER/REPO.git gc` manually when no Runs are active if you want to repack. An existing path that is not a bare repository (for example an empty directory left by manual cleanup) fails the Run instead of falling through to an enclosing checkout. Later Runs reuse it, so fetches transfer only objects that are not already present, and disk use grows with new objects rather than one full copy per Run. All per-Run state is namespaced (`refs/gitweave/<run-id>/…` and `refs/notes/gitweave/<run-id>`), so each Run's record, attempts and notes stay separately inspectable, and provenance persistence pushes only the Run's own refs. The CLI includes the store's absolute `repository` path in its output; use `git -C PATH show RUN_REF:run.json` to inspect a Run. The store is retained, including when execution fails, and is not automatically deleted. No local clone is required, and no existing checkout is modified by initialization. Stores created by earlier versions under `.gitweave/runs/<run-id>/repository.git` are left as they are and remain inspectable; there is no migration.

Initialization fetches `refs/pull/<number>/head` once with Git directly into the Run's own `refs/gitweave/<run-id>/input/base` (not `FETCH_HEAD`, which concurrent Runs in the shared store would race on) and uses it as the Run base. It never starts from GitHub's synthetic merge commit and does not call the GitHub API: PR state, title, base branch and other metadata are not read or validated by GitWeave core. Later movement of the PR does not change the Run. `run.json.run_input` and every node's `context.run_input` are `{"kind": "pull_request", "number": N}`, and `github_repository` is `owner/repo`.

`--base-branch` is rejected with `--pr`: the PR head already defines the Run base, and changing the PR's target branch is a node operation. It is also rejected with local `--commit` Runs, whose commit selection is unchanged. `base_branch` is `null` in node context and Run provenance for these modes.

Nodes decide how to inspect, update, review, merge or comment on the PR. For example, the [review-fix-merge example](../examples/review-fix-merge.json) reviews structured `{approved, findings}` output, passes concrete findings to Fix, has a Push Agent update the PR head branch, reviews again until approved, and then has a Merge Agent merge it. Its `max_steps: 20` bounds the number of node invocations and therefore the loop; exhaustion or invalid output fails without merging. Push and Merge set `retries: 0` because they have external side effects. The example's approval is a graph decision, distinct from runtime completion and GitHub policy. The [review-comment example](../examples/review-comment.json) posts an Agent's review message with a Command Node that calls `gh pr comment` (it needs `python3` and an authenticated `gh` on `PATH`).

A node's checkpoint commit and an external object's commit are different concepts. For example, a Publish Agent may push artifact commit `B` as a PR head, and GitWeave then records that node's checkpoint `P`. Carry external identities such as `{"pr": {"number": 42, "url": "...", "head_sha": "B"}}` explicitly in Result data; do not assume a checkpoint SHA is the SHA an external system uses.

Codex and Claude Agent Node subprocesses, and Command Node processes, inherit the parent process environment unchanged through normal subprocess inheritance. GitWeave does not supply an environment mapping, maintain an allowlist or denylist, or strip GitHub credentials, SSH agent variables, Git configuration overrides, credential-helper settings, native agent authentication, or ordinary development variables. The default launch environment is the same as invoking the underlying CLI directly from the same shell.

GitWeave remains a thin runtime, not a general credential or environment sandbox. The assigned worktree defines official artifact state. Task-specific behavior, including any GitHub operation, is defined by node instructions or commands. Any future environment restriction should address a concrete observed problem with the smallest necessary change. The runtime Git wrapper's environment handling is unchanged. Worktrees share a Git object store, and concurrent Runs of the same GitHub repository share one store. Attempt worktrees get unique directory names, and GitWeave serializes `git worktree add`/`remove` across processes with an exclusive lock file (`gitweave-worktrees.lock` in the repository's Git directory, including a local `--commit` checkout's `.git`), because Git does not make concurrent worktree changes in one repository safe; GitWeave does not require Docker or disable native permission checks.

## GitHub Issue input

```sh
gitweave run --graph examples/issue-to-merge.json --repo owner/repo --issue 123
```

`--issue NUMBER` accepts a positive integer and uses the same `owner/repo` rules and shared per-repository store as PR mode. GitWeave records the number verbatim as `run_input: {"kind": "issue", "number": 123}` and exposes it in every node's context. It does not verify that the Issue exists, fetch its title/body/state, or interpret it; the Graph decides how nodes read and process the Issue (for example, an Agent instructed to read it with available tools). The same graph can be reused for different Issues.

The Run base defaults to the remote default branch head. To select another branch:

```sh
gitweave run --graph examples/issue-to-merge.json --repo owner/repo --issue 123 \
   --base-branch release/1.x
```

`--base-branch BRANCH` accepts a literal branch name, including names with slashes. GitWeave validates the name and fetches exactly `refs/heads/BRANCH` from `https://github.com/OWNER/REPO.git` once at initialization, retaining the commit as `refs/gitweave/<run-id>/input/base`. Missing or invalid explicit branches fail before any node executes; there is no fallback to the default branch, a tag, or a commit SHA. When omitted, GitWeave discovers the remote default branch name using Git's symbolic HEAD advertisement and fetches that branch. No GitHub API call is required. Later movement of the branch or a change to the repository's default branch does not change the Run.

Every Agent and Command Node receives `base_branch`, the selected branch name. The Run record (`run.json.base_branch`) and attempt notes record it alongside the frozen base commit; `run_input` remains the Issue identity. Publish nodes should use this branch explicitly (for example, `gh pr create --base BRANCH`) so they target the same branch even if GitHub's default changes. Resume restores the saved branch and commit without querying or fetching the remote again. Older saved Runs without this field resume with `base_branch: null`.

The Run's checkpoint commits, notes and refs are persisted to that same repository unless `--provenance-remote` overrides it; branch selection does not change this destination.

### Empty repositories

For a newly created repository with no commits, opt in to creating its initial
remote commit before graph execution:

```sh
# Read GitHub's configured default branch outside the runtime (requires gh login).
gh api repos/owner/repo --jq .default_branch
# Supply that branch name; this example assumes the API returned "trunk".
gitweave run --graph examples/issue-to-merge.json --repo owner/repo --issue 123 \
   --initialize-empty trunk
```

`--initialize-empty BRANCH` is supported only with `--issue`. It authorizes a
startup push to that repository, using normal Git credentials; write access and
any applicable branch rules are required. `BRANCH` must be the repository's
configured GitHub default branch, not a PR/topic branch. GitWeave does not assume
`main`, infer a branch from local Git configuration, or read/change GitHub
settings. The caller supplies the default branch explicitly because an empty
remote's Git advertisement may not expose its unborn HEAD. GitHub metadata
lookup stays outside core Git operations; ProjectWeave or another caller can
provide the same option after reading the repository's `default_branch`.

If `--base-branch` is also supplied, it must match `--initialize-empty`; conflicting
names fail before remote access. This explicit initialization opt-in can create
the otherwise missing branch in an empty repository. The created branch name is
exposed as `base_branch` and retained in provenance.

Before any initialization push, startup lists all advertised remote refs using Git. Only
a successful, empty listing enables creation. Network/authentication errors,
repository-not-found errors, and repositories with existing refs (including
tags or branches with a broken default HEAD) never trigger initialization.
Repositories with commits fetch the selected branch (the default when omitted). Without the option,
empty repositories retain the existing fetch failure; local `--commit` and
PR-based Runs retain their existing behavior.

Initialization creates one root commit with an empty tree and the message
`Initialize empty repository for GitWeave`, then pushes it to
`refs/heads/BRANCH` with an explicit non-forced push and no following tags. It
adds no README, license, or product files. Because the candidate has no parents,
it cannot fast-forward a different existing commit: a concurrent branch creator
wins without being overwritten. If the push fails but a successful subsequent
query finds the branch, startup fetches and uses that remote commit. Otherwise
the push failure is reported without another push attempt. The Run freezes the
fetched remote branch as its input/base ref, rather than using a local candidate
that lost the race.

The remote root commit becomes the base for implementation/checkpoint commits
and a separately published PR branch. The ordinary graph publication, review
and merge flow therefore has a shared remote base. If startup is interrupted
after creating the branch, a subsequent invocation fetches remote HEAD normally
and keeps the existing root; initialization need not be repeated. If graph
execution has already started and saved the Run definition, use `resume` as
usual; it uses the frozen base without repeating startup initialization.

## Issue-driven development

The Graph, not the runtime, defines the workflow. With `--issue`, the [issue-to-merge example](../examples/issue-to-merge.json) expresses:

```text
Issue input → Implement → Publish PR → Review ─ approved? ─ yes → Merge → Close Issue
                               ↑                    │
                               └─ Fix ←──── no ─────┘
```

Each step is an Agent Node whose instruction states the goal (for example "create or update the PR following the repository's conventions and template") rather than exact CLI commands. Node-to-node state is explicit: Publish returns `{pr}`, Review returns `{pr, approved, findings}`, Fix returns `{pr, summary}`, and Merge returns `{pr, merged, merge_commit}`. Because sequential execution replaces the active inputs with the latest node output, each intervening node forwards the state later nodes need; schemas with field descriptions define these handoff contracts. There is no hidden PR/Issue state. Every invocation, including same-tree Publish/Review/Merge/Close checkpoints, keeps its own checkpoint commit and note for audit. The same flow can be collapsed into one strong Agent, or deterministic steps can become Command Nodes.

Nodes that change files (Implement and Fix) commit their work in the worktree with a concise, human-readable message that references the Issue, before finishing. GitWeave then checkpoints the final worktree on top of that commit, so the merged history contains both: agent commits are the human-readable change history, and `GitWeave RUN_ID …` checkpoint commits mark node boundaries and carry the notes. A checkpoint's parent is the agent's final `HEAD`, so each agent commit is directly followed by the checkpoint that records its node:

```text
GitWeave RUN_ID fix-4 attempt 1          ← checkpoint (same tree as below; carries the note)
Raise ValueError for … (#5)              ← agent commit
GitWeave RUN_ID review-3 attempt 1       ← same-tree checkpoint
GitWeave RUN_ID publish-2 attempt 1      ← same-tree checkpoint
GitWeave RUN_ID implement-1 attempt 1    ← checkpoint (same tree as below)
Add power function to calc (#5)          ← agent commit
```

If an agent does not commit, or leaves some changes uncommitted, its checkpoint still captures them (the checkpoint then differs from the agent's commit); only the human-readable message is missing for those changes. The review-fix-merge example's Fix node follows the same pattern, referencing the pull request instead of an Issue.

## Validation and live smoke

```sh
python -m unittest discover -s tests -v
python scripts/smoke.py --provider both
```

Deterministic tests use temporary Git repositories, injected adapters, real local Command processes, native event fixtures and a fake `gh` executable for the comment example. They require no agent login, network, or model allowance. CI runs them on Python 3.11 and 3.14.

The opt-in smoke creates a disposable repository, invokes both installed CLIs with their normal authentication, validates structured results, and checks that both file artifacts reach the terminal commit. It publishes nothing and prints the repository and Run ID for inspection. Use `--provider codex` or `--provider claude` to diagnose an individual adapter. Authenticate using the respective CLI before running; do not change providers, redeem reset tickets or buy allowance when a limit is encountered.

CLI interfaces were checked against [Codex non-interactive documentation](https://developers.openai.com/codex/noninteractive), [Claude programmatic execution documentation](https://code.claude.com/docs/en/headless), and installed CLI help. Smoke validation complements deterministic coverage; it does not prove general task correctness.

## Durable provenance

After recording all attempts, runtime
finalization pushes `refs/gitweave/RUN_ID/*` and `refs/notes/gitweave/RUN_ID`.
This includes the final Run record, successful and failed attempts, start markers, Run input refs,
and notes with retained logs. Only the selected Run's refs are pushed; artifact
branches, tags and other Runs are unchanged. Merging or deleting an artifact branch
does not delete these refs.

Destination selection uses `run --provenance-remote REMOTE_OR_URL` when supplied.
Otherwise, the Run's own GitHub repository (`--pr` or `--issue`) is used
(`https://github.com/OWNER/REPO.git`); a local `--commit` Run falls back to its
`origin` remote. Repositories touched by nodes' external side effects are not
considered. This keeps GitHub Runs durable
even when their storage has no origin, while allowing named remotes, SSH URLs and local bare
repositories without requiring canonical URL matching. All destinations, including
direct GitHub HTTPS URLs, use ordinary Git push configuration and credentials.
Keep credentials in Git helpers rather than URLs, since the selected destination
is recorded in the Run.

With no GitHub Run repository, origin or override, the Run remains local/offline
and records `provenance_destination: null`. Its refs can be pushed later with Git.
An unavailable configured destination is a visible failure, not an offline fallback.

```sh
# Explicit destination for a local Run
gitweave run --graph examples/single.json --repo /path/to/repo --commit HEAD \
   --provenance-remote origin "Implement the request"

# Push a local Run later, or retry a failed transfer
git push --no-follow-tags origin \
   'refs/gitweave/RUN_ID/*:refs/gitweave/RUN_ID/*' \
   refs/notes/gitweave/RUN_ID:refs/notes/gitweave/RUN_ID

# After merge and deletion of the original checkout
git clone REPOSITORY_URL recovered
git -C recovered fetch --no-tags origin \
   'refs/gitweave/RUN_ID/*:refs/gitweave/RUN_ID/*' \
   refs/notes/gitweave/RUN_ID:refs/notes/gitweave/RUN_ID
git -C recovered show refs/gitweave/RUN_ID/run:run.json
git -C recovered notes --ref=refs/notes/gitweave/RUN_ID show ATTEMPT_COMMIT
```

Ordinary clone does not fetch these namespaces. Discover Run IDs with
`git ls-remote REPOSITORY_URL 'refs/gitweave/*/run'`. Fetch also works in an empty
`git init` repository. If a Run failed before creating any attempt notes, omit
the notes refspec. Existing historical refs, including older archive markers,
remain inspectable and transferable through Git; no migration is needed.

### Merging checkpoint commits and auditing branch history

When a Graph publishes a node's artifact as a pull request, the PR's commits are
GitWeave checkpoint commits, including the same-tree checkpoints of nodes that
changed no files (for example publish and review steps). This is intentional:
once merged, every step remains reachable from the target branch, and each
commit's Git note records that step's inputs, instruction, result, logs,
model/provider, usage and timing for later auditing and analysis.

**Merge such pull requests with a merge commit.** A merge commit keeps the
original checkpoint commits, and therefore the SHAs their notes are attached to,
in the branch history. Squash and rebase merges rewrite those commits: the
branch then contains new SHAs with no notes, and the link to the execution
record is silently lost (the notes and `refs/gitweave/*` still exist, but no
branch commit points to them). GitWeave does not enforce a merge method; the
merge node or repository settings decide. The shipped examples instruct their
merge nodes to use a merge commit.

To audit a branch across Runs, fetch all GitWeave notes once and show them with
the log. Each checkpoint commit's subject starts with `GitWeave RUN_ID`, which
names the notes ref that holds its record:

```sh
git fetch --no-tags origin 'refs/notes/gitweave/*:refs/notes/gitweave/*'
git log --notes='refs/notes/gitweave/*' main           # every commit with its record
git notes --ref=refs/notes/gitweave/RUN_ID show COMMIT  # one commit's record
```

Fetch `'refs/gitweave/*:refs/gitweave/*'` as well to get each Run's `run.json`
and failed-attempt refs.

Push and fetch use normal Git semantics, with no manifest, atomic publication
requirement, completeness validation or recovery protocol. A failed push may have
transferred some refs; inspect and retry with native Git commands. Git determines
whether ref updates are accepted. GitWeave does not force updates or reconcile
conflicts automatically.

Persistence failure raises a `persistence` error (CLI exit 2), even if execution
completed. The local final Run record, refs and notes remain available for
inspection and retry. The record's `status` describes execution, not transfer
success; it is saved before the push. Transfer errors preserve the underlying Git
diagnostic alongside the persistence failure context. Final failed Runs are pushed
too. A hard crash before finalization leaves the local startup Run definition and
attempt provenance; startup and individual attempts are not automatically pushed. Successful persistence does not imply task approval.
