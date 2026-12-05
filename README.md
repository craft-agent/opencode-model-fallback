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

[`docs/fallback.md`](docs/fallback.md) describes routes, cooldowns and moves,
and [`docs/rpc.md`](docs/rpc.md) how another plugin plugs in its own judgment.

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

## Tools and skills

The plugin registers no tool by default. Each toolset comes with a skill that
tells an agent how to use its tools.

| Toolset  | Covers                                                                        |
| -------- | ----------------------------------------------------------------------------- |
| `grants` | delegating bounded writes for jobs where no person can answer; off by default |

[`docs/tools.md`](docs/tools.md) lists every tool with what it does and its
write class.

## Documentation

| Document                                     | What it covers                                                                |
| -------------------------------------------- | ----------------------------------------------------------------------------- |
| [The fallback](docs/fallback.md)             | routes, cooldowns, moves, and running beside other plugins                    |
| [Plugging in your own judgment](docs/rpc.md) | the RPC another plugin answers to choose steps and hear each limit            |
| [Tools](docs/tools.md)                       | every tool, by toolset, with what it does and its write class                 |
| [Settings](docs/settings.md)                 | the settings, their flags and variables, and where each harness reads them    |
| [Permissions](docs/permissions.md)           | which calls each harness asks about, and grants for writes no one can approve |
| [Development](docs/development.md)           | adding a tool, declaring its options, and the repository's layout             |
| [Conventions](docs/conventions.md)           | how the tools are named and how they behave, and the rules of the fallback    |
| [Releasing](RELEASING.md)                    | how a release is made                                                         |
| [Contributing](CONTRIBUTING.md)              | how to propose a change and get it merged                                     |

## License

[AGPL-3.0 with Commons Clause](LICENSE)
