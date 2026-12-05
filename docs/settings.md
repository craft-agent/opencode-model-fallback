# Settings

An option wins over its environment variable.

| Setting          | Variable                                 | Meaning                                                                                                                                                    |
| ---------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `toolsets`       | `OPENCODE_MODEL_FALLBACK_TOOLSETS`       | the toolsets that are on, or `all`; default those `src/project.ts` names                                                                                   |
| `read_only`      | `OPENCODE_MODEL_FALLBACK_READ_ONLY`      | registers no tool that writes; wins over every other setting                                                                                               |
| `unattended`     | `OPENCODE_MODEL_FALLBACK_UNATTENDED`     | no person can answer: a write runs only under a grant that covers it; off by default                                                                       |
| `grants_dir`     | `OPENCODE_MODEL_FALLBACK_GRANTS_DIR`     | where grants and their use are kept; default `$XDG_STATE_HOME/opencode-model-fallback/grants`, else `~/.local/state/opencode-model-fallback/grants`        |
| `tools`          | `OPENCODE_MODEL_FALLBACK_TOOLS`          | single tools to add by ID, whatever their toolset                                                                                                          |
| `exclude_tools`  | `OPENCODE_MODEL_FALLBACK_EXCLUDE_TOOLS`  | single tools to remove by ID; wins over `tools` and `toolsets`                                                                                             |
| `language`       | `OPENCODE_MODEL_FALLBACK_LANGUAGE`       | the approval prompt's language, such as `ja`                                                                                                               |
| `max_wait_ms`    | `OPENCODE_MODEL_FALLBACK_MAX_WAIT_MS`    | the longest wait, in milliseconds, a provider may ask of a rate limit before it counts as a limit; at least 0, default 10000                               |
| `cooldown_ms`    | `OPENCODE_MODEL_FALLBACK_COOLDOWN_MS`    | how long, in milliseconds, a model that hit a limit is passed over when neither the provider nor the retry gave a wait; at least 1, default 3600000        |
| `cooldown_scope` | `OPENCODE_MODEL_FALLBACK_COOLDOWN_SCOPE` | what a limit cools down: `model`, the default, or `provider`, every model of the provider                                                                  |
| `state_dir`      | `OPENCODE_MODEL_FALLBACK_STATE_DIR`      | where the plugin keeps its state, the cooldowns included; default `$XDG_STATE_HOME/opencode-model-fallback`, else `~/.local/state/opencode-model-fallback` |

`OPENCODE_MODEL_FALLBACK_GRANT_KEY` is a variable only, never a plugin option.
Use at least 32 characters, for example from `openssl rand -hex 32`, stored
where you keep secrets. Without it no write runs while unattended and no grant
can be created.

Lists are comma-separated in a variable and arrays in a plugin option. A
package's own settings, listed in `options` in `src/project.ts`, take a row
each here and are read the same way. A `path` is trimmed; `~` and `~/…` (also
with the platform separator) stand for the home directory (`HOME` when it is
absolute, else the account's). It must then be absolute and reaches the tool
normalized, without a filesystem check. `paths` is a list of such paths,
comma-separated in a variable and an array of strings in a plugin option. Blank
paths and lists with no items after trimming and dropping blanks count as
unset. Bounds check only a given value, not an unset option. Refused values are
`invalid_argument`, naming the variable or option and what it must be.

OpenCode takes the plugin `options` shown under
[Install](../README.md#install), with lists as arrays and `read_only` as a
boolean, and falls back to the variables. OpenCode runs plugins in its
background service, which keeps the environment it started with: a variable
set where `opencode run` starts has no effect until the service is restarted
in that environment (`opencode service restart`).

## Skills and toolsets

A skill names its toolset under `metadata`
in its frontmatter (`metadata: { toolset: <name> }`, written as a block).
OpenCode registers it only when the settings register at least one of that
toolset's tools, so a profile with the toolset off, or with all its tools
removed, does not see it; a skill without a toolset is always registered.
