# opencode-model-fallback

Fall back between models in OpenCode when a primary agent or a subagent hits a limit.

An OpenCode plugin, delivered as an npm package and pinned by its version. It
needs OpenCode 2.1.2 or later. It is tested on OpenCode 2.1.2, 2.3.0 and
2.3.2, and CI loads the plugin into each.

The fallback routes launches: a subagent starts on the first usable model of
its agent's route, and a model that hit a limit is passed over for a while. It
also moves a session, a primary agent's or a subagent's, to the next usable
model of its route when its model hits a limit. With nothing configured, the
plugin changes nothing.

[`docs/fallback.md`](docs/fallback.md) describes routes, cooldowns and moves.

## Install

Install from the npm package, pinned to a version. In the commands below,
`<version>` is a release's version (`1.2.3`).

OpenCode takes the package and its options in `opencode.json`:

```json
{
  "plugins": [{ "package": "@craftsamo/opencode-model-fallback@<version>", "options": { "read_only": false } }],
  "permissions": [{ "action": "fallback_*", "resource": "*", "effect": "ask" }]
}
```

OpenCode allows any action no rule names, so the plugin's request is granted
silently unless a rule says `ask`. Read tools never ask, so the `fallback_*` glob
is safe.

## Plugging in your own judgment

Your own OpenCode plugin can answer two questions the fallback asks, over
OpenCode's plugin RPC. Register handlers against `STEPS_RPC`, which the package
exports from `@craftsamo/opencode-model-fallback/rpc` (the same schemas the
fallback asks with):

- `usable({ agent, model })` → `{ usable, reason? }`: may this agent run on this
  step now? `model` is the step, `provider/model#variant`, with the variant a
  move carries onto a step written without one. The fallback asks it
  of a step only after its own checks passed it (OpenCode lists the model, it is
  not cooling down), in the order of the route, for a launch and for a move,
  and stops at the first step you do not refuse, so it asks at most once for
  each candidate. `{ usable: false }` passes the step over, for that launch or
  move only, as `a/x is unusable: <reason>` in the notice (`a/x is unusable`
  without a reason).
- `limit({ agent, model, error, wait_ms?, retry_after_ms? })` →
  `{ limit, wait_ms?, reason? }`:
  is this error a limit? It is asked of a failed request the fallback's own
  rule does not take for a limit (see [Cooldowns](docs/fallback.md#cooldowns)); a quota or rate
  limit it found itself is never put to you. `error` is
  `{ type, status?, message, body? }` as OpenCode reported it, and `wait_ms` is
  the wait the retry carries, when it will retry after one (another plugin may
  have stretched it); `retry_after_ms` is the wait the provider asked for, when
  it named one; `agent`
  is empty when OpenCode names none for the retry. `{ limit: true }` cools the
  model down for `wait_ms` (the `cooldown_ms` setting when you give none, or
  zero) and moves a routed session on, with `a/x hit a limit: <reason>` as the
  move's reason (`a/x hit a limit` without one). One retry is asked once, even
  though both the cooldown and the move read it. A provider, or a plugin in
  front of one, that refuses in its own words (a plain error with neither a
  quota type nor a 429) is a limit only once you say so here: match its text
  and return the wait it names.

No answer means the fallback decides as it would alone: no plugin registered, a
handler that throws, an answer that does not fit the schema, a host without
RPC, or no answer within 2 seconds each count as one. Your plugin can never
break a launch or a move; the cost of a slow handler is up to 2 seconds for each
question. A reason is shown as one line of at most 200 characters.

An example plugin that passes over a step whose provider has an empty balance,
and takes an "insufficient balance" error for a limit:

```js
import { readFile } from "node:fs/promises"
import { STEPS_RPC } from "@craftsamo/opencode-model-fallback/rpc"

const HOUR_MS = 3_600_000

/** The balance left for a provider, from a file this plugin's owner keeps up to date. */
async function balanceOf(provider) {
  try {
    return Number(await readFile(`/var/lib/balances/${provider}`, "utf8"))
  } catch {
    return undefined
  }
}

export default {
  id: "balance-check",
  async setup(ctx) {
    const registration = await ctx.rpc.register(STEPS_RPC, {
      async usable({ model }) {
        const balance = await balanceOf(model.split("/")[0])
        return balance === 0 ? { usable: false, reason: "balance is empty" } : { usable: true }
      },
      async limit({ error }) {
        return /insufficient balance/i.test(error.message)
          ? { limit: true, wait_ms: HOUR_MS, reason: "balance is empty" }
          : { limit: false }
      },
    })
    return () => registration.dispose()
  },
}
```

Load it beside the fallback in `opencode.json`; for the RPC the order does not
matter, since the fallback looks for an answering plugin at each question. The
last plugin to register for the RPC wins. The subpath ships its type
declarations (`StepsHandlers`, `LimitedEvent` and the rest), so a TypeScript
plugin gets them without a schema library. (A plugin that rewrites retry waits is a
different matter: see [Beside other plugins](docs/fallback.md#beside-other-plugins).)

[`examples/`](examples/) holds plugins to copy and adapt, each with its tests:
one answers `usable` from a usage file, one takes a provider's own wording for
a limit, and one passes over the steps that share a spent window. Its README
says how to load such a plugin, with the package installed beside it.

### Remaining usage

The package reads no usage source of its own. A consumer that knows what usage
is left (a usage plugin, a file, a provider's API) answers `usable` with
`{ usable: false, reason }` for a step that is spent. To use paid credit only
after included usage, list the paid step after the included ones in the route:
a route's order is the whole policy.

### Hearing each limit

When the fallback takes an error for a limit, it tells every plugin that
listens, through the event `limited` of a second definition, `LIMITS_RPC`, also
exported from `@craftsamo/opencode-model-fallback/rpc`:

```text
{ session_id, agent, model, kind, until, wait_ms?, reason? }
```

`model` is the step that hit the limit (`provider/model#variant`), `kind` is
`quota`, `rate` or `consumer` (a limit your `limit` handler named, with its
`reason`), `until` is the end of its cooldown as an ISO time and `wait_ms` the
wait the limit carried, when it had one; `agent` is empty when OpenCode names
none. It comes once for each limit, after the model is cooled down. A
listener gets OpenCode's event envelope, with these fields under `data` (and
`type`, `rpc.opencode-model-fallback.limits.limited`, beside it).

Use it when a window is shared in a way only your setup knows, such as two
logins of one provider whose models are routed to different accounts: note the
end for the steps that share the spent window, and answer `usable` with
`{ usable: false }` for them until then.

```js
import { LIMITS_RPC, STEPS_RPC } from "@craftsamo/opencode-model-fallback/rpc"

/** The account each model runs on, as this setup knows it. */
const accountOf = (model) => (model.includes("-work") ? "work" : "home")

export default {
  id: "shared-windows",
  async setup(ctx) {
    const spentUntil = new Map()
    const unsubscribe = ctx.rpc(LIMITS_RPC).events.on("limited", ({ data }) => {
      spentUntil.set(accountOf(data.model), Date.parse(data.until))
    })
    const registration = await ctx.rpc.register(STEPS_RPC, {
      async usable({ model }) {
        const until = spentUntil.get(accountOf(model)) ?? 0
        return until > Date.now() ? { usable: false, reason: "its account's window is spent" } : { usable: true }
      },
      async limit() {
        return { limit: false }
      },
    })
    return async () => {
      unsubscribe()
      await registration.dispose()
    }
  },
}
```

The event is live only: a plugin hears the limits found after it subscribed,
so subscribe in `setup`. A handler that throws ends its subscription, so catch
inside it. An event that cannot be sent is dropped, and nothing the fallback
does waits on it. A host that cannot register the definition keeps the event
off and says so once, in the notice of the first launch.

## Tools and skills

The plugin registers no tool by default. Each toolset comes with a skill that
tells an agent how to use its tools.

| Toolset  | Covers                                                                        |
| -------- | ----------------------------------------------------------------------------- |
| `grants` | delegating bounded writes for jobs where no person can answer; off by default |

[`docs/tools.md`](docs/tools.md) lists every tool with what it does and its
write class.

## Documentation

| Document                           | What it covers                                                                |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| [The fallback](docs/fallback.md)   | routes, cooldowns, moves, and running beside other plugins                    |
| [Tools](docs/tools.md)             | every tool, by toolset, with what it does and its write class                 |
| [Settings](docs/settings.md)       | the settings, their flags and variables, and where each harness reads them    |
| [Permissions](docs/permissions.md) | which calls each harness asks about, and grants for writes no one can approve |
| [Development](docs/development.md) | adding a tool, declaring its options, and the repository's layout             |
| [Conventions](docs/conventions.md) | how the tools are named and how they behave, and the rules of the fallback    |
| [Releasing](RELEASING.md)          | how a release is made                                                         |
| [Contributing](CONTRIBUTING.md)    | how to propose a change and get it merged                                     |

## License

[AGPL-3.0 with Commons Clause](LICENSE)
