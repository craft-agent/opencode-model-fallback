# Development

How a tool is added to the package, and where everything lives.
[`conventions.md`](conventions.md) has the rules the tools follow, and
[`CONTRIBUTING.md`](../CONTRIBUTING.md) the checks to run and how a change is
proposed.

## Adding a tool

1. Write the spec in `src/core/<domain>/<verb>.ts` with `defineTool`: an ID
   `<prefix>_<domain>_<verb>`, a title and description, the Zod argument and
   output schemas, its toolset and write class, and `execute(args, context)`.
   A write tool also gives `targets(args, context)`: what the call writes to,
   as a permission rule should name it. A tool whose settings can put some
   calls out of reach whatever the person answers gives
   `gate(args, context)`, which throws for such a call; it is refused before
   anyone is asked, and before `execute`. A write tool that gives
   `describe(args, context)` for the prompt also throws there what `execute`
   refuses after the same reads, so the plugin refuses the call without a
   question; `execute` keeps the check, since a call whose description could
   not be told runs without one. When the arguments alone do not show what the
   call will do, as with files to move that are given by path, the tool also
   declares `needsDescription: true`, and the plugin refuses a call it cannot
   describe instead of asking without a description.
2. Test it beside the spec (`<verb>.test.ts`), calling it through `invoke` as
   the plugin does. A tool that runs a program is tested against a fake of
   that program on `PATH`; no test reaches a real service.
3. List it in `src/tools.ts`. A new toolset goes into `toolsets` in
   `src/project.ts` (and `defaultToolsets` when it is on by default), a
   setting of the package's own into `options`, and a variable the tool reads
   besides the settings into `toolVariables`.
4. Add or update the toolset's skill, `skills/<prefix>-<toolset>/SKILL.md`,
   whose frontmatter names the toolset under `metadata`, then describe it
   in [`tools.md`](tools.md), and a new toolset in the README's
   [Tools and skills](../README.md#tools-and-skills) list too.

[`conventions.md`](conventions.md) has the rules each step follows.

A package declares each option as `text`, `boolean`, `number`, `list`, `path`
or `paths`, or as an object with `type` and optional bounds. For example, in
`src/project.ts`:

```ts
options: {
  notes_dir: "path",
  note_limit: { type: "number", integer: true, min: 1, max: 50 },
}
```

`integer: true` requires a whole number; `min` and `max` bound a number or
count a `list` or `paths` value's items. An object with only `type` means the
same as the type alone.

## What a grant can limit

Every write tool can be granted for its targets, calls per hour and expiry.
A tool adds what a grant can also limit by declaring `bounds` and giving
`measure(args, context)` in its spec: a ceiling (`max`), a yes or no
(`allow`), values from a list (`oneOf`) or the paths a value must sit under
(`prefix`); see the
[conventions](conventions.md#writes-no-one-is-there-to-approve).

## Layout

- `src/project.ts` — the package's name, tool ID prefix, setting prefix,
  toolsets, tool options and the other variables its tools read.
- `src/core/` — the tool contract and the tools, free of any harness and of
  the project's names.
- `src/entry/` — settings, permissions, prompts and grants handling shared by
  the tools.
- `src/tools.ts` — the list of every tool, which the plugin registers.
- `src/words.ts` — the translations of the tools' words, per language, which
  the plugin uses in its approval prompts.
- `src/opencode/` — the OpenCode plugin, built to `dist/opencode.js`; its
  `fallback/rpc.ts` is the RPC consumers register against, built to
  `dist/rpc.js`.
- `skills/` — one skill per toolset, `skills/<name>/SKILL.md`, which the plugin
  registers only for the toolsets that are on.
- `docs/` — the tool conventions and the pages the README links to.

How a release is made is in [`RELEASING.md`](../RELEASING.md).
