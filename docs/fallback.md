# The fallback

## Routes

A route is an agent's models, in the order they are tried. Each step is written
`provider/model#variant`, as `/models` and an agent's `model` write it; the
`#variant` is optional. `routes` is a plugin option only, with no environment
variable or flag:

```json
{
  "plugins": [
    {
      "package": "@craftsamo/opencode-model-fallback@<version>",
      "options": { "routes": { "reviewer": ["provider-a/model-x", "provider-b/model-y#high"] } }
    }
  ]
}
```

A new subagent launch of a listed agent takes the first step whose model
OpenCode lists as usable: enabled, active, able to call tools and, for a step
with a variant, having that variant. OpenCode lists only the providers it can
use, so a provider without a login is skipped. The route wins over the model
the agent's own definition names. The agent keeps its prompt and permissions.

Some launches are left as they are:

- a continuation of an existing child;
- a launch that names a model;
- an agent with no route.

When no step is usable, the launch goes ahead as OpenCode would have made it.

### Notices

The result of a launch starts with one `[Model fallback: …]` line, but only
when the model changed or no step was usable. When the model changed:

```text
[Model fallback: reviewer provider-a/model-x → provider-b/model-y#high; provider-a/model-x is not in OpenCode's models]
```

The reason is the steps passed over, or `the route replaces the agent's model`
(`the inherited model`, when the agent names none) when the first step was
taken. When no step was usable:

```text
[Model fallback: reviewer: no step of its route is usable; launched on provider-c/model-z]
```

It reads `launched on OpenCode's choice` when no model is known. The same facts
are in the result's metadata under `opencode-model-fallback.launch`: `agent`,
`from`, `to` (`null` when no step was usable), `reason` and `skipped` (a list
of `{ model, reason }`).

Route entries that cannot be read, and fallback features that stayed off, are
told once, on the first launch:

```text
[Model fallback: config ignored: routes.reviewer[1]: "provider-b" is not provider/model#variant]
```

## Cooldowns

Once `routes` is configured, the plugin watches OpenCode's retries. A model
hits a limit when a request to it fails with:

- a quota error (`provider.quota`), or
- a rate limit (`provider.rate-limit`, or status 429) whose provider asked for a
  wait longer than `max_wait_ms`.

The wait is the one the provider asked for (the error's `retryAfterMs`), not
the wait the retry carries by the time this plugin sees it: another plugin may
have stretched that one (see [Beside other plugins](#beside-other-plugins)). A
rate limit whose provider names no wait is left to OpenCode for its first three
retries; from the fourth on it is a limit when OpenCode, or a plugin before this
one, will retry it only after more than `max_wait_ms`, so a spent window whose
provider names no wait still moves a session.

Any other error, authentication failures included, is not a limit, and a rate
limit within `max_wait_ms` is left to OpenCode.

A model that hit a limit cools down: launches pass over a step with that model
(`a/x is cooling down until 2026-11-17T09:30:00.000Z` in the notice) until the
wait the provider asked for, else the wait of the retry, else `cooldown_ms`. A
model listed without a variant
cools down in every variant; one listed with a variant, in that variant only.
OpenCode names a session's model with the variant `default` when none was
chosen; the plugin reads that as no variant, here and wherever it reads a
model, so a limit on a model run without a variant cools it in every variant.
A model that hits a limit again keeps the later end.

A usage window usually belongs to an account rather than a model, so a limit
on one model of a provider refuses its other models too. With
`cooldown_scope: "provider"`, a limit cools down the whole provider: launches
and moves pass over every step of it until the end, instead of meeting one
refusal per model. The default, `model`, cools only the model. A provider that
holds several accounts needs a finer split, which your own plugin can make (see
[Plugging in your own judgment](../README.md#plugging-in-your-own-judgment)). A cooldown never changes
OpenCode's own decision to retry; a [move](#moves) may.

Cooldowns are saved in `cooldowns.json` in the state directory, so they survive
a restart. Ends already past are dropped when the file is read and written.
Processes that share a state directory (the background service and a
standalone run) merge on every save: per model the later end wins. A process
sees another's cooldown once it next saves. A file that cannot be read, when
loading or saving, is renamed to `cooldowns.json.unreadable`, counts as empty
and is told once in a notice; a file that cannot be written is told once too,
and the cooldowns stay in memory. A provider's cooldown is saved as
`<provider>/*`, which a version without `cooldown_scope` loads and ignores. The
settings are in the [table](settings.md): `max_wait_ms`, `cooldown_ms`,
`cooldown_scope` and `state_dir`.

## Moves

A session moves when its model hits a limit (see [Cooldowns](#cooldowns)) and
both of these hold: its agent has a route, and its model is a step of it. The
agent is the one OpenCode names for the retry, else the session's own. The model
is the step it equals, provider, ID and variant. A step without a variant stands
for its model in every variant, so a model with a variant that equals no step is
taken for the first step of its provider and ID that has no variant; a model
with no variant that equals no step is taken for the first step with its
provider and ID. A model off the route, or an agent with no route, is left to
OpenCode, which decides as it would have. This holds for primary agents and
subagents alike.

The session moves to the first usable step after its own. A step without a
variant takes the session's variant along when OpenCode lists its model with
that variant, and is taken without one otherwise; a step with a variant keeps
its own. So a route such as `["provider-a/model-x", "provider-b/model-x"]` moves
a session on `provider-a/model-x#high` to `provider-b/model-x#high`, and one on
`#low` to `#low`. A step is usable as it is for a launch: OpenCode lists its model for the session's directory as
enabled, active and able to call tools (and, for a step with a variant, with
that variant), and the model is not cooling down. The model that hit the limit
is cooled down first, so it stays passed over. The plugin then switches the
session to the step, variant included, and tells OpenCode to retry at once,
replacing its own decision.

When no step is left, the last step of the route being the common case, a
subagent with a route stops retrying, so its parent gets the failure instead of
waiting on a model that cannot answer. A primary agent is left to OpenCode, so
a person still sees its retry or its error.

A move or a stop is recorded in the session's metadata, under
`opencode-model-fallback.moves`, as a list of `{ from, to, reason, at }` that
keeps the session's other keys: `from` and `to` are steps (`to` is `null` for a
stop), `reason` says why (`a/x hit a quota limit`, `a/x hit a rate limit`; a
stop adds `; no usable step left`) and `at` is an ISO time. A record that cannot
be written is dropped, and the move stands.

When a subagent moves or stops while its call waits for it, its parent is told.
The result of the subagent call starts with one line for each move or stop made
during that call (after any launch line), and the same records are in the
result's metadata under `opencode-model-fallback.moves`. For a move:

```text
[Model fallback: reviewer provider-a/model-x → provider-b/model-y#high; provider-a/model-x hit a quota limit]
```

For a stop:

```text
[Model fallback: reviewer stopped on provider-b/model-y#high; provider-b/model-y#high hit a rate limit; no usable step left]
```

A call that continues a child tells only the moves made since the call began,
and is otherwise left as it is. A child that cannot be read tells nothing.

A call that returns before its child is done tells only the moves made by then,
which is usually none: from OpenCode 2.3.0 every subagent runs in the
background, and before it one runs there when the call asks for it or outlasts
its wait. OpenCode reports such a child to its parent when it finishes, with
the child's own answer, and a plugin cannot add to that report. Its moves and
stop are still recorded in the child session's metadata, as above.

The moves need `session.switchModel`, `session.update` and `model.list` of
OpenCode. A host without one keeps moves off, says so once, and still records
cooldowns.

## Beside other plugins

OpenCode runs every `retry` hook on the same event in the order the hooks were
registered, which is the order the plugins are listed, and each may replace
`event.decision`. List this plugin after any plugin that rewrites retry waits:

```json
{
  "plugins": [
    { "package": "@slkiser/opencode-quota" },
    { "package": "@craftsamo/opencode-model-fallback@<version>", "options": { "routes": {} } }
  ]
}
```

A plugin such as opencode-quota, whose `waitForQuotaReset` (on by default)
replaces a rate limit's decision with a wait for the reset of a spent window of
the provider, up to five hours, must run first. Listed after this plugin, it
would turn a move's immediate retry, or a child's stop, into that wait. Listed
before it, this plugin has the last word.

Such a wait is not read as a limit: the window it waits for may be another
model's (a weekly window of one model, say) while the request only hit a short
burst. This plugin reads the wait the provider asked for instead, which no
plugin changes. For a real limit, the stretched wait is the cooldown when the
provider named none. A session this plugin would move (a routed agent on a step
of its route) whose short rate limit got a stretched wait retries after
`max_wait_ms` instead; other sessions keep the stretched wait.
