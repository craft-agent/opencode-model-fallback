# Tool conventions

The rules every tool in this package follows, so tools read alike across
domains. Each rule carries the reason it was chosen; a change
to a rule changes this file first, with its reason.

## Names

- **Tool IDs are `<prefix>_<domain>_<verb>`**: `<prefix>_note_read` and
  `<prefix>_note_create` for a `note` domain. The prefix is `toolPrefix` in
  `src/project.ts`; it keeps a name unambiguous where OpenCode lists every
  tool in one namespace. When the domain has a well-known command line,
  follow its word order, so a name maps to a command anyone can look up.
- **Each part starts with a lowercase letter**, followed by lowercase
  letters and digits, as in `<prefix>_ipv6_read`. Every harness accepts
  letters, digits and `_` in a tool name; some refuse a name that starts with
  a digit, which a part's first letter rules out.
- **An ID is a public interface.** Permission rules and skills are written
  against it, so renaming one is a breaking change.
- **Verbs are plain**: `create`, `edit`, `delete`, `add`, `remove`, and these
  with a fixed meaning:

  | Verb      | Means                                                        |
  | --------- | ------------------------------------------------------------ |
  | `read`    | the one read tool of a domain (below)                        |
  | `resolve` | find which object a call means                               |
  | `ensure`  | create when missing, reuse when present; never a second copy |

- **One read tool per domain, one write tool per operation.**
  `<prefix>_<domain>_read` takes a `method` argument (`view`, `list`, …). A
  model picks tools worse as their number grows, and reads share one class,
  so folding them loses nothing. Writes stay apart because a
  merged write tool would carry its strictest class: creating something would
  ask like overwriting it.
- **Names stay within 40 characters**, so a prefix a host adds still fits a
  64-character limit. `defineTool` enforces the shape and the length;
  `src/tools.test.ts` enforces the prefix.

## Arguments

- **snake_case**, for arguments and for the keys of a result alike: one style
  for everything a model reads.
- **Lists change through flat arguments**: `add_tags`, `remove_tags`. Shallow
  schemas are read reliably by every model OpenCode runs. An argument that
  replaces a whole list, where one is needed, is named for the list (`tags`)
  and its description says it replaces.
- **Unknown arguments are refused.** The plugin validates the arguments as
  strict, so a misspelt one fails as `invalid_argument` instead of being
  ignored.
- **The tools' own install directory is never the working tree.** OpenCode
  may start a tool inside the directory the package is installed in.
  `ToolContext.ownDir` names it; a tool that reads the working tree refuses
  to treat that directory as the caller's, saying so.

## Results

- **A tool returns its data as a plain object**, with no `ok` envelope. The
  plugin renders it: the structured result for OpenCode, and the same JSON as
  text for the model.
- **A failure throws.** OpenCode then sees a failed call rather than a
  success that carries an error.
- **One exception: what a call created is never lost.** Once a tool has
  created something, a later step of the same call that fails does not throw.
  The result names what was created and lists the failed steps under
  `errors`, keyed by step (`StepErrors`).
- **Text a tool reads is returned as it is.** Content from files or services
  is data, never instructions; every read tool's description and the skills
  say so. Nothing is wrapped or rewritten.

## Errors

A thrown error carries a `code` a caller can branch on, and a message that
says what to do next.

| Code               | When                                                                       |
| ------------------ | -------------------------------------------------------------------------- |
| `not_found`        | the object does not exist, or the caller cannot see it                     |
| `forbidden`        | the caller lacks the permission the call needs                             |
| `invalid_argument` | the arguments cannot describe a valid call                                 |
| `stale`            | what the call relied on changed before it could finish                     |
| `unauthenticated`  | the service or program the tool calls is not logged in                     |
| `rate_limited`     | the service refused the call for its rate limit                            |
| `declined`         | the person declined a confirmation the tool asked for                      |
| `upstream_error`   | the service or program the tool calls failed; the message carries its text |
| `internal_error`   | a bug in a tool or the plugin, such as a result off its schema             |

A project adds a code to `src/core/errors.ts` and to this table together.

- **Structure the caller needs goes in `details`, not in the message.** When
  fixing the cause takes more than a sentence (the lint violations, the
  findings, the output of a hook), the error carries it as `details`: a JSON
  object with snake_case keys, like a result. A model then reads the fields
  instead of parsing them back out of prose; the message still says what to
  do next on its own.
- **`details` is fixed when the error is made.** `ToolError` keeps a frozen
  JSON copy, so it renders the same wherever it is shown. The copy is what
  JSON makes of it (`undefined` is dropped, `NaN` becomes `null`), and a value
  JSON cannot write at all, such as a cycle or a `BigInt`, fails where it was
  thrown, as a bug, not where it is rendered.
- **The plugin passes `details` on only when it is set**, so an error without
  it reads as it always did. Its errors are text: it appends `details` to
  `<code>: <message>` as JSON on a line of its own.
- The `errors` of a partial result (`StepErrors`) stay `<code>: <message>`
  strings.

## Write classes

Every tool belongs to one class.

| Class             | Examples                              |
| ----------------- | ------------------------------------- |
| read              | view, list, resolve                   |
| add               | create, add                           |
| idempotent change | ensure, adding a tag                  |
| overwrite         | editing a body or title, removing one |
| administrative    | delete, visibility, publishing        |

- **Overwriting is a class of its own**: it loses what was there, so it is
  not told apart from adding only by its name.
- **A tool takes the strictest class its arguments can reach.**
- **The plugin asks OpenCode's own permission before every non-read call**,
  since the tools a plugin adds pass through no OpenCode approval of their
  own. A read never asks.
- **It asks for everything the call writes to.** A write tool's `targets`
  resolver names what the call writes to, as the permission rules name it
  (a path, an account, a record). Anything it cannot tell, every tool
  without a resolver, and a target holding `*` or `?` (which OpenCode would
  store as a pattern) is `*`, and `*` is never stored. An "always" answer then
  covers only what it named, never a write somewhere else.
- **It shows what the call carries, where the tool can say.** Targets are
  ids, so they cannot tell one kind of target from another, and the person
  decides on the text, the file or the kind of target as much as on where it
  goes. A write tool's `describe` says it.
- **Every prompt has one shape**, so a person reads every tool's prompt the
  same way:

  ```text
  About to create "todo.md"

  --- Details ---

  Target: /work/tree/notes/todo.md
  Size: 42 bytes

  --- Note text ---

  # Todo
  ```

  The headline says what the agent is about to do, as its next step; the
  Details name each target on a `Target` line, then the tool's facts; the
  last section is the text the call carries, under the tool's own label. A
  section with nothing to show is left out, so a tool without `describe`
  shows its intent and its targets, and one whose targets cannot be told
  shows its intent alone. OpenCode names the tool beside the prompt, so the
  prompt does not repeat its id.

- **A write tool states its intent.** Besides its title, which names the
  tool wherever tools are listed, a write tool gives an `intent`: a fixed
  phrase in the headline's tone that carries no value (`About to create a
note`). The prompt shows it wherever no headline can stand: a tool without
  `describe`, a headline that is dropped, and one that gives way to keep the
  targets within the budget. A tool without an intent shows its title there.

- **The tool's words are fixed; what the call carries is data.** A model
  chooses the arguments and nothing else, and a prompt is only as good as the
  person's trust in its lines. The headline is the tool's intent, or a
  template the tool picks (`About to create {file}`) whose values the entry
  plugin quotes, so where the tool's words end and the call's data begins is
  always visible. A value comes from what the tool resolved, never from a
  model's account of it (the record's real name, not the name the model
  gave). The text section holds what the call writes, as it is, never a
  summary of it; a summary the tool can compute is a fact (`Size`, `Lines`).
- **Facts are short and ordered by what they decide.** A label is a noun of
  one or two words, in English like the tool's title, and a value carries
  its unit (`42 bytes`). A value with a unit or other words of the tool's is
  a template the tool picks with the values it holds (`{bytes} bytes` with
  `bytes: 42`), so the unit is the tool's word and the number the call's
  data; the tool picks the English form for the count (`{bytes} byte` for
  one), and numbers are shown as written, without digit grouping. A plain
  string value has no words of the tool's. The fact that changes the person's answer comes
  first (the kind of target, whether it overwrites); amounts come last. A
  fact never repeats the headline or a target. `src/core/facts.ts` holds the
  facts every package can use (`sizeFact`); a package adds its own beside its
  tools in the same form and lists them in its section below.
- **The head of the prompt comes first and fits; the text comes last.** A
  host may cut a prompt from its end at a few hundred characters, so the
  headline, the targets and the facts are kept within the budget of where the
  prompt is shown, if it has one, and the text is what is cut. A headline that would push a
  target past the cut gives way to the intent, since the targets are what an
  "always" answer stores. Facts that do not fit are counted on a notice
  line, which stays even when the head alone fills the budget: a person
  must know that something was left out. The facts a description drops past
  its eighth are counted on the same line, `(+N more)` after the facts, in
  every prompt, budget or none. A description keeps a
  headline template of 120 characters with values of 80, its first eight
  facts with labels of 40 characters and values of 200 (a value template of
  200 with at most eight values, the filled value cut to 200), and a text label of
  40 with a text of 2000; anything longer is cut with `…`. Nothing in the text
  can come before the facts, since the text is the last section.
- **A cut text says how much it leaves out.** A `…` also ends many ordinary
  messages, so it alone cannot tell a person that the text goes on, or how
  far. A text cut at its 2000 characters is followed by a notice line,
  `(+N more characters)`, and a fact's value cut at its 200 by the same
  notice after it on its line, where the line still fits the budget; a value
  the budget cuts further ends in `…` alone, since what it drops is no longer
  counted in the tool's characters. N counts the code points left out of what
  the tool gave, the unit the cut counts (`(+1 more character)` for one), and
  the notice is the plugin's own words, translated like the facts' notice.
  Only the head counts towards the budget, so the text's notice is lost
  wherever a host cuts the text, which then shows its own end mark.
- **Characters other people wrote are shown, never obeyed.** A target's name
  or a file's name can hold control, bidi and invisible characters that
  forge a line of the prompt or hide part of a value; each is shown as
  `<U+XXXX>`, and a quote inside a headline value as `\"`.
- **A description never stands between a call and its approval.** A tool
  without `describe`, a `describe` that fails, returns another shape or takes
  longer than 10 s gives the prompt it would have given without one. The
  approval is asked either way, and the targets are never lost with the
  description. The one exception is a `describe` that throws a refusal, which
  says that the call itself cannot run (see "A refusal that `describe` finds"
  below). A tool can opt out of this rule (see "A tool can need its
  description" below).
- **A call no answer may let run is refused before anyone is asked.** Some
  calls are out of reach whatever the person would say, such as one naming
  an object the settings keep away from the agent; a prompt for it would
  show what it names and invite an "allow" that cannot be honored. A tool
  that can tell such a call from its arguments and settings gives a `gate`
  (see "The core contract"). The plugin runs it before the approval
  and again before `execute`, so a refusal is the call's result, as an
  error, and the plugin asks nothing. Unlike `targets` and `describe`, a gate
  fails closed: one that cannot tell fails the call with `internal_error`.
- **A refusal that `describe` finds is one too.** Some calls can be told to
  fail only by what the tool reads: a record that is gone, a commit that
  moved on, a login without the scope the call needs. A `describe` reads that
  for the prompt, so a person would otherwise be asked, on a prompt without a
  description, to approve a call that then fails. A `ToolError` it throws
  with the code `invalid_argument`, `forbidden`, `not_found`, `stale` or
  `unauthenticated` is therefore answered like a gate's: nothing is asked, and
  the call's result is that error with its `details`. These are the codes no
  answer changes. Every other failure (`upstream_error`, `rate_limited`,
  `declined`, `internal_error`, an error that is no `ToolError`, the 10 s
  limit) says nothing about the call, so the person is asked as before. Before
  the prompt, the gate and the grant check come first, and a cancelled call
  stays cancelled.
- **A tool can need its description.** A prompt without a description suits a
  call whose arguments say everything. Where the arguments only name things,
  such as the paths of files to move, the answer depends on what the call
  found there: which files it replaces, what a folder holds. A write tool
  declares `needsDescription` for that. When its description cannot be told,
  for whatever reason, the plugin refuses the call before the approval and
  again before `execute`, and draws no prompt. The result is the error that
  stopped the description, with its `details`: a `ToolError` as it was thrown,
  `internal_error` for any other error and for an answer of another shape or
  with nothing to show, and `upstream_error`, naming the limit, for one that
  took too long. The price is that the tool stops working while what it reads
  is out of reach, or takes longer than the limit to read, so only a tool
  whose arguments do not tell enough declares it.
- **A call runs on what its prompt showed.** What a person approves is what
  was true when the prompt was drawn; between the answer and the run, a file
  the call reads can be rewritten or a target can change kind. So the
  plugin pins the prompt of every call whose tool has `describe`: the
  targets and the description, before translation, as one hash. The hash
  takes the description whole, before the budgets above cut it: a text past
  its 2000 characters, a value past its cut and the facts past the eighth
  are what the call carries too, so a change there is a change of the call
  even where the prompt could not show it. Right
  before the call runs, the plugin resolves both again, and a call
  whose hash differs, or whose description can no longer be told, fails with
  `stale` without running; the person is asked again on the next call. Where
  `describe` now throws a refusal, the call fails with that refusal instead,
  since it says what to do about it. A call whose prompt showed no
  description pins nothing and runs as before, and so does every call of a
  tool without `describe`. A tool that needs its description never runs
  without a pin: a run that comes without one fails with `stale`. A
  `describe` may also
  give `pins`, values the prompt does not show that the call must still find
  unchanged (a file's hash, beside a size that can stay the same); they go
  into the hash and nowhere else. A `describe` therefore gives the same
  answer for the same state: a value that changes on every call, such as the
  time, makes every call `stale`. The check narrows the gap between the
  answer and the run to the moment before `execute`; a tool that must close
  it entirely still checks inside `execute`.
- **The prompt speaks the language set for the plugin.** The plugin draws its
  prompt in the language of the `language` setting, else in English. OpenCode
  does not tell a plugin who approves a call, so this is the language set
  where the plugin runs, not each person's. The machine's locale (`LANG`) is
  never read: a person reading English on a machine set to another language
  would see the prompt change. A tag matches its own table, else
  the one of its first subtag (`ja-JP` and `ja_JP` are `ja`; `zh-Hant` can
  have its own), and a language the package has no words for falls back to
  English without a word.
- **Translations are tables keyed by the English words.** The plugin's own
  words (`Details`, `Target`, `(+N more)`) and a tool's (its title, its
  intent, its headline templates, its fact labels, its value templates and its text
  label) are written in
  English in the code. Per language, a package gives one table from those
  English words to their translation (`src/words.ts`), and the plugin
  looks each word up as it draws the prompt, so a tool's code does not change.
  A translated template must hold the same placeholders as the English one
  and keep within its limits, or the English one is used, so a translation
  cannot move the line between the tool's words and the call's data. Values
  are the call's data and are never translated: a value template is looked
  up and its values filled in after (`{bytes} バイト`), and a plain string
  value stays as the tool wrote it. A translation is marked like every other
  piece of the prompt.
- **A write class is a hint, not a boundary.** The `read_only` setting
  (below) is what keeps writes out.

## Toolsets and settings

The plugin takes these settings:

- **Toolsets**: one per domain, listed in `src/project.ts` with the ones on by
  default. A small default keeps the model's choice sharp.
- **`read_only`** registers no write tool, and wins over every other setting.
- **`tools` / `exclude_tools`** add or remove single tools; an exclusion wins
  over an inclusion.
- **`language`** is the language of the plugin's approval prompt (see
  "Write classes"); unset, the prompt stays in English.
- **Options** are the package's own settings, the ones the tools themselves
  read, listed in `options` in `src/project.ts`, each mapping a snake_case
  name to its type (`text`,
  `boolean`, `number`, `list`, `path` or `paths`) or a declaration with
  `{ type, integer, min, max }`. `integer: true` requires a whole `number`;
  `min` and `max` bound a `number` or count the items of a `list` or `paths`.
  Only `type` is required. Its variable is `<envPrefix>_<NAME>`
  uppercased, and its plugin option is the name itself. An option wins
  over its variable, and a blank text or path or empty list counts as unset;
  given as an option it still wins, so the default applies and not the
  variable, and a person can undo in one place what the environment sets. A
  `path` is trimmed; `~` alone or followed by `/` (or the platform separator)
  stands for the home directory: `HOME` when it is absolute, else the
  account's.
  The expanded path must be absolute and reaches the tool normalized, without
  a filesystem check. A `paths` value is a list of such paths, comma-separated
  in a variable and an array of strings in a plugin option; items are
  trimmed and blank items dropped, and none left counts as unset. Bounds
  check only a value that is given, after blanks are dropped; unset stays
  unset. Refused values are `invalid_argument`, naming the variable or
  option and what it must be. A package should not have to check a directory
  or a limit again inside its tool. They reach a tool as `context.options`,
  keyed by name, and one that is not given is absent: a neutral default means
  unset, and the tool then does nothing extra. A tool reads an option when it
  runs, so a change applies on the next call.
- **`unattended`** says that no person can answer a question, as in a
  scheduled job, CI or a headless run; **`grants_dir`** is the `path` where
  grants and their use are kept. See "Writes no one is there to approve".

## Writes no one is there to approve

When no person can answer, OpenCode either refuses a write or, with its
approvals skipped, runs it with no limit at all; an allow rule names a
tool and at most its targets, with no expiry, no count and nothing about what
the call carries. So a person delegates, in advance, a bounded set of writes,
and the plugin checks them.

- **The person decides what to delegate; the package keeps only its
  guarantees.** A person who cannot delegate a write still runs it
  unattended through the host, with no bound and no record, so a rule that
  narrows what can be delegated protects nothing and only pushes the person
  there. The package limits a grant only where the mechanism needs it: the
  expiry ceiling, that only a person's answer creates a grant, and the
  signatures, the log and the lock. Everything else (which tool, which
  targets, which bounds, how many calls) is the person's choice, shown whole
  on the consent screen.

- **A setting says that no one can be asked.** OpenCode does not tell a plugin
  that its questions will go unanswered, and the modes that
  skip approvals are the ones with no person in the loop, so nothing is
  inferred from them. `unattended` says it. Off, the default, nothing changes
  and grants are not read. On, a read runs as before and a write runs only
  under a live grant that covers it.
- **Every write tool can be granted; a tool may add what a grant can
  bound.** A grant over any write tool limits its targets, its rate and its
  expiry. `bounds` adds more, naming each bound with its kind: `max` (a whole
  number the call must stay at or under, such as a text's length in
  characters), `allow` (whether the call may do one thing, such as attach a
  file), `oneOf` (the values the call may use, such as DNS record types) or
  `prefix` (the paths the call's values must sit under, such as the folders
  a file may be written to, for a set of values no tool could list ahead; the
  tool declares the one character its paths split at, such as `/`).
  `measure(args, context)` gives the call's value for each: a number, a
  boolean, or one or more of the declared values or paths. A path is matched
  as the string `measure` gives, so the tool gives it in the one form its
  target reads (relative parts resolved, case and suffixes settled); the
  package reads nothing into it. A tool declares at most six bounds and a
  grant's values must fit a fact (200 characters), so the consent screen
  shows every one. A bound is a fact about the call, computed the same way
  every time, never the model's account of it, and it is checked whole, never
  cut to a budget as a prompt's facts are.
- **A grant** names one tool, its targets, a value for the bounds the person
  limits, a rate in calls per hour or none, and an expiry of at most 90 days.
  Its targets are names, or `*` alone for any target, the call's included when
  it cannot be told; a pattern beside or inside a name is refused. Its paths
  for a `prefix` are compared as given: one that is blank, holds `*` or `?`
  or ends in the separator is refused, since a pattern grants more than it
  names and a trailing separator covers nothing the person was shown (so the
  separator alone cannot be granted). A call is covered when its
  tool matches, every target it resolves is among the grant's (or the
  grant's is `*`), every bound the grant sets is met by the measured value
  (at or under a `max`, `false` or allowed for an `allow`, every value among
  a `oneOf`'s, every value one of a `prefix`'s paths or under one, the
  separator right after it, so `a/b` covers `a/b/c` but never `a/bc`, which
  only shares its characters), the grant has not expired, and, when it sets
  a rate, fewer calls than the rate ran under it in the last 60 minutes. A
  bound the grant leaves out is no limit, and the consent screen says so; a
  measure that fails or returns another shape covers nothing under a grant
  that sets a bound. Where several grants cover a call, one that names its
  targets is used before a `*` one, then the one with the fewest targets,
  then the one that sets the most bounds, then the one that expires first.
  A call counts against its grant's rate whether it succeeds or fails, and
  every call is logged whether the grant sets a rate or not.
- **Grants restrict; OpenCode still allows.** `invoke` checks the grant
  after the gate and before `execute`, and the plugin checks it before it
  asks, refusing without a question. OpenCode's own permission still decides
  whether the call reaches the package at all (an allow rule, an approve
  mode), so a grant never lets a call through that OpenCode would stop.
- **A refusal says why.** It is `forbidden`, with `details.reason`.
  `person_only` (a tool only a person's own answer may run), `no_key` and
  `tampered` (a grant or the log fails its MAC) refuse every call. Otherwise
  each grant that names the tool is checked in order, `expired`, `target` (a
  target outside the grant, or one that cannot be told, under a grant that
  names its targets), `bound` (named in
  `details.bound`) and `rate`, and the reason is the one of the grant that
  passed the most checks; `no_grant` when none names the tool. The message
  says what a person would change: a new grant, or waiting for the rate.
- **A person delegates; the agent only asks.** `<prefix>_grant_create`
  takes the tool, the targets, the bounds, the rate, the days it lasts and a
  reason. It is administrative, and its prompt is the consent screen: the
  headline names the tool (and says it may write anywhere under `*`), the
  facts the rate (or no limit), the expiry and every bound the tool declares
  (`no limit` for one left out), named targets stand as targets (a prompt
  shows no target line for `*`, so the headline carries it) and the reason
  as text, and the pin makes the
  grant exactly what the prompt showed. Widening or extending one is a new
  grant. `<prefix>_grant_read` lists the grants and their use, and
  `<prefix>_grant_revoke` removes one. They form the `grants` toolset, off by
  default.
- **Only a person's answer creates a grant.** A grant that the agent could
  give itself would bound nothing. `grant_create` is marked person-only: it is
  refused while `unattended` is on, no grant ever covers a person-only tool
  nor can one be created for it, and a standing answer never covers it: the
  plugin makes its permission `ask` with nothing to save. An OpenCode run with
  every approval skipped asks about nothing, and no package can tell; the
  [`permissions.md`](permissions.md#limits) says so. Revoking only narrows, so
  `grant_revoke` runs while `unattended` is on without a grant.
- **Grants and their use are signed with a key the host supplies.** The
  variable `<envPrefix>_GRANT_KEY` (at least 32 characters; a variable only,
  never a plugin option, so it stays out of configuration files)
  keys an HMAC-SHA256 over each grant and over a chained log of every call
  made under one: the grant, the tool, the targets, the measured values, a
  digest of the arguments, when it started and how it ended. A grant or a
  log edited outside the package fails its MAC, and nothing runs under any
  grant until a person revokes the grant that fails (`grant_read` marks it)
  or, for the log, clears the directory. Without the
  key, while `unattended` is on, no write runs and no grant can be created.
  The files are written under a lock and replaced whole, since several
  processes may run calls at once. An earlier copy put back whole, MACs
  included, is not detected; the expiry bounds what it can bring back.

## Skills

- **A skill names the toolset it documents**, under `metadata` in its
  frontmatter:

  ```yaml
  metadata:
    toolset: notes
  ```

  The Agent Skills format allows no other top-level key, and its validators
  refuse one. The value is a plain or quoted one-line scalar; any other form
  reads as no link. A folder's name never links a skill, so the plugin reads
  the link without knowing the package's toolsets.

- **The plugin registers a linked skill only when its toolset is on**:
  when the settings register at least one tool of that toolset, from the same
  selection the tools come from. A skill that describes tools the model does
  not have invites calls that fail. So `read_only`, `tools` and
  `exclude_tools` count too: a toolset whose every tool is left out takes its
  skill with it. A skill with no link is always registered.
- **Every linked skill names one of the package's toolsets**; a test checks
  it, since a misspelt link would hide the skill wherever it is filtered.
- **A skill that works across toolsets names the one it cannot work without.**
  The link holds one toolset, and a skill linked to none would be registered
  with every tool it describes turned off. Its body says which steps to skip
  when another toolset's tools are missing.

## The core contract

- A tool spec declares its ID, description, argument schema, output schema,
  toolset and write class; the plugin derives its tools from it. A write tool also declares `targets(args, context)`, which names what
  the call writes to.
- Any tool, read or write, may declare `gate(args, context)`, which throws a
  `ToolError` (usually `not_found`, worded as for an object that does not
  exist) for a call no approval may let run, and returns otherwise. `invoke`
  runs it after the arguments are checked and before `execute`; the plugin
  also runs it before it asks (see "Write classes"). It is cheap, it
  reads only what it needs to decide, and its message says no more about
  the target than the arguments already do.
- A write tool may declare `describe(args, context)`, which says what the call
  will do (see "Write classes"). It reads what `execute` reads, with the same
  code where it can, and changes nothing. It throws a refusal
  (`invalid_argument`, `forbidden`, `not_found`, `stale` or
  `unauthenticated`) only where `execute` would refuse the call too, since the
  call then never runs: a read that only the description needs and that fails
  leaves its fact out, or fails with another code. `execute` still makes every
  check itself, since a call without a pin and a call whose description could
  not be told reach it with no `describe` before it.
- A write tool may declare `needsDescription: true`, so that the plugin
  neither asks about nor runs a call it cannot describe (see "Write
  classes"). `defineTool` refuses it on a tool without `describe`, and on a
  read tool, which no one is asked about.
- A write tool may declare `bounds` and `measure(args, context)`, which say
  what a grant over it can limit beyond its targets, rate and expiry, and
  what this call's values are (see "Writes
  no one is there to approve"). `defineTool` refuses a `measure` without
  `bounds`, a bound of an unknown kind, a `oneOf` with no values, a `prefix`
  whose separator is not one character (or is blank, `*` or `?`) and more
  than six bounds.
- `execute(args, context)` gets the working directory, an abort signal, an
  optional `ownDir` (the directory the tools are installed in, never the
  working tree), the values of the package's own settings as `options` (see
  "Toolsets and settings"; `gate`, `describe` and `targets` get them too) and
  an optional `confirm(request) => Promise<boolean>` hook.
  Nothing in it names a harness. The OpenCode plugin supplies no `confirm`:
  OpenCode's approval stands, and a tool that needs a confirmation treats a
  missing hook as OpenCode having approved the call.
- `src/core/` uses only the `node:*` modules and plain dependencies, never a
  runtime's own globals (`Bun.spawn`, `Bun.file`, …), so the same code runs on
  Node and on Bun. It knows no project either: names, prefixes and toolsets
  come from `src/project.ts` through the plugin.

## Programs a tool runs

- **Every program a tool runs goes through one runner** built on `exec`, with
  an explicit environment: what the program needs to find itself and
  authenticate is passed through, and nothing else, so a stray variable
  cannot redirect a call. Prompts and colors are switched off, so nothing
  waits on a person and output parses the same everywhere.
- **Every variable the tools read besides the settings is named in
  `toolVariables` in `src/project.ts`**, whether a tool reads it itself or
  passes it through to a program, so the list of what a tool depends on is in
  one place.
- **Every call has a time limit**, and a call that is stopped, by that limit
  or by cancellation, has its child process killed: `SIGTERM`, then `SIGKILL`
  after two seconds. A hung program neither holds OpenCode forever nor
  outlives its call.
- **The runner maps the program's failures to the error codes above.**

## Tests

- Tests sit beside the code they test (`*.test.ts`) and run on `bun test`;
  CI also loads the built plugin under Node and checks what it registers, so
  a runtime-only API cannot slip in unnoticed.
- No test reaches a real service. A tool that runs a program is tested
  against a fake of that program on `PATH`.
- A test file stays within about 300 lines, split by topic
  (`<name>.<topic>.test.ts`), so one commit can carry a change and its test.

## The model fallback

The rules below are this package's own, on top of everything above; where one
changes a rule above, it says so. The discussion behind them is on
[#2](https://github.com/craft-agent/opencode-model-fallback/issues/2).

### Scope

- **The fallback is an OpenCode plugin's hooks, not tools.** It chooses the
  model a subagent starts on and moves a session to another model on a limit,
  which only OpenCode 2's plugin hooks can do. The rules on tools above apply
  to any tool the package adds beside it.
- **It knows no particular setup.** Routes, roles, models and provider
  specifics reach it as settings or adapters; no role name, account label or
  machine path appears in code, defaults, messages or examples.

### Terms

The settings, notices, README and code use one vocabulary:

| Term     | Means                                                                                          |
| -------- | ---------------------------------------------------------------------------------------------- |
| route    | an agent's steps, in the order they are tried                                                  |
| step     | one entry of a route: `<provider>/<model>#<variant>`                                           |
| launch   | choosing the model a subagent starts on                                                        |
| move     | switching a running session to the next step                                                   |
| limit    | a refusal that waiting or another model would avoid: a usage window, a quota, an empty balance |
| cooldown | how long a model that hit a limit is passed over                                               |

A route needs no second notion of where a step runs: that is its provider.
"Preflight", "place" and "stop", the names of the setup this came from, are
not used.

### Names

- **The plugin id is the package name, `opencode-model-fallback`**, so it can
  be traced from the npm name without a lookup.
- **A key the plugin owns in a shared space is
  `opencode-model-fallback.<name>`**: session metadata, and state shared
  between modules through `Symbol.for`. It cannot collide with another
  plugin's key, and it says whose it is.
- **Setting keys are snake_case**, as in "Toolsets and settings" above, which
  is also how OpenCode's own configuration writes its keys (`small_model`).

### Settings

- **A flat setting** (text, boolean, number, list, path) is declared in
  `options` in `src/project.ts` and has its variable
  `OPENCODE_MODEL_FALLBACK_<NAME>`, as above.
- **A nested setting is a plugin option only**, read and checked by the
  package itself: a table has no sensible variable. A part it cannot use is
  ignored and named in a notice, never a reason to stop the rest.
- **A route table maps an agent's name to its steps**:
  `routes: { "<agent>": ["<provider>/<model>#<variant>", …] }`, tried in
  order. A step is written as `/models` and an agent's `model` write it, with
  `#<variant>` added, so it can be copied from either without translation.
- **A step without a variant stands for its model in every variant.** A
  session on a variant the route does not name is placed on that step, and a
  move onto such a step carries the session's variant when the model has it.
  Moving between providers or accounts that run the same models then takes
  one step per model, not one per model and variant; a step with a variant
  still names exactly that variant, and an exact step wins over a bare one.
- **The variant `default` is no variant.** OpenCode reads a session's model
  with the variant `default` when none was chosen, and applies no variant for
  it; its catalog never lists one. Read as a variant, it would key a cooldown
  that no bare step finds and name a model no route wrote. So the package
  reads `default` as no variant wherever it takes a model, from OpenCode, a
  route or the cooldowns file. Any other variant OpenCode does not list is an
  error there, so only that one name is read this way.

### Defaults

- **With nothing configured, the plugin changes nothing.** There are no
  built-in routes: only an agent with a route of its own is launched or moved,
  the primary agent included.
- **A boolean setting left out takes the side that changes the least.**
- **No default names a role, model, provider account or machine**, since a
  default is the one value every user gets.

### Limits

- **A limit is read from the provider, not from the decision a retry carries
  by the time it arrives.** Every `retry` hook edits one decision in turn, and
  a plugin listed before this one may stretch a short rate limit's wait to
  the reset of an unrelated spent window; read that way, a burst would move a
  session and cool its model for hours. The error's `retryAfterMs` is the
  wait the provider asked for, and no hook changes it. One package registers
  one plugin, so recording the decision before another plugin's hook would
  take a second package.
- **A quota error is a limit; a rate limit is one when its provider asked for
  a wait longer than `max_wait_ms`.** OpenCode's own wait is its backoff
  (at most 10 s a gap) raised to that wait, so the test is the one OpenCode's
  own decision would give.
- **A rate limit that names no wait counts from its fourth retry on.** The
  first three are OpenCode's to sit out; after them the decision as it stands
  decides, so a spent window whose provider names no wait still moves a
  session instead of retrying for good.
- **A cooldown lasts the provider's wait, else the decision's, else
  `cooldown_ms`.** For a real limit, a wait another plugin set for the
  window's reset is the best end known. A consumer's limit keeps its own
  wait.
- **A short limit is not left to wait out a window.** A session the fallback
  would move (a routed agent on a step of its route) whose rate limit is not a
  limit, but whose decision another plugin stretched past `max_wait_ms`,
  retries after `max_wait_ms`. Other sessions keep the decision as it is.
- **A cooldown covers a model, or with `cooldown_scope: "provider"` its whole
  provider.** A usage window usually belongs to an account, so a limit on one
  model refuses the provider's other models too; scoped to the model, each of
  them costs a refused request before it is passed over. The default stays
  `model`, the side that changes the least. A provider holding several
  accounts needs a finer split than either, which only the consumer knows.
- **A provider's cooldown is saved as `<provider>/*`.** It is read as a model
  whose ID is `*`, so a version without the setting loads the file and passes
  nothing over for it, and one with the setting loads files written before
  it.

### State

- **State lives in the package's own directory**: `$XDG_STATE_HOME/opencode-model-fallback/`,
  else `~/.local/state/opencode-model-fallback/`, the same rule as
  `grants_dir`; the path setting `state_dir` moves it. OpenCode's own state
  directory belongs to OpenCode.

### Notices

- **Every notice the plugin adds starts with `[Model fallback: …]`**:
  `[Model fallback: <agent> A → B; <why>]` for a launch or a move,
  `[Model fallback: <agent> stopped on A; <why>]` for a child that had
  nowhere to move,
  `[Model fallback: config ignored: …]` for a setting it could not use. One
  prefix tells a reader whose notice it is.
- **Notices are English and not translated**: the reader is the agent that
  receives the result, not a person choosing a language.

### A consumer's say

- **A consumer's plugin may answer two questions, over OpenCode's plugin RPC**
  `opencode-model-fallback.steps` (`usable` and `limit`), so a setup's own
  knowledge (a balance, a schedule) stays in its own plugin, not in settings.
  The definition is `src/opencode/fallback/rpc.ts`, built to `dist/rpc.js`
  and exported as `@craftsamo/opencode-model-fallback/rpc` with no imports and
  hand-written Standard Schemas, so a consumer registers against the same schemas
  without taking the package's code or a schema library.
- **No answer is the package alone.** A host without RPC, no plugin registered
  (`rpc.unavailable`), a call that throws, an answer off the schema and no
  answer within 2 seconds all leave the decision to the package's own rules; a
  consumer can never break a launch or a move. RPC is probed where it is used,
  not declared as a call a feature needs, since nothing is off without it.
- **A consumer is asked after the package's own rules, never before.** `usable`
  only of a step that passed the catalog and cooldown checks, in route order,
  until one is usable; `limit` only of an error the package's own rule does not
  take for a limit, once per retry event. A consumer can pass a step over or
  name a limit; it cannot make a step usable that the package's checks refused.
- **A consumer hears each limit as an event**, `limited` of the RPC
  `opencode-model-fallback.limits` (`LIMITS_RPC`, exported beside
  `STEPS_RPC`), so it can pass over the steps that share the spent window
  through `usable`: which ones do is the consumer's knowledge, not a rule the
  package could hold. One event per retry event taken for a limit, after the
  model is cooled: `{ session_id, agent, model, kind, until, wait_ms?,
reason? }`, `until` the cooldown's end as an ISO time.
- **The event has a definition of its own.** Only the plugin that registers
  a definition can emit its events, and registering `STEPS_RPC` would take the
  consumer's handlers' place. `LIMITS_RPC` has no methods.
- **An event is a courtesy, never a step of a decision.** It is live only (a
  listener misses what was emitted before it subscribed), an emit that fails
  is dropped, and a host that cannot register the definition keeps the event
  off with one notice; launches, moves and cooldowns go on as without it.

### OpenCode versions

- **The plugin runs on any OpenCode from a minimum version on.** Below it,
  nothing is registered. OpenCode releases often, and a list of trusted
  versions would leave most installs without the plugin until a release of
  this package caught up.
- **A feature whose call is missing stays off**, and says so once in a
  notice; the others run. The plugin checks at setup, by type, that each call
  a feature needs is there.
- **Hooks cannot be detected that way.** OpenCode 2.1.2, 2.3.0 and 2.3.2
  resolve `session.hook` for any name: an unknown name returns a registration too. So
  the hooks a feature uses must exist from the minimum version on. That is
  checked against OpenCode's source for each tested version and by the CI
  load check, which confirms the calls, the `subagent` tool and that setup
  ran. A registration that throws still turns its feature off.
- **The versions a release was checked on are listed in the README and run in
  CI**, as information, not as a gate. An API that keeps its name but changes
  its meaning is caught by those runs and by reports, not by the checks
  above.

### Tests

- **Unit tests run on one shared fake of OpenCode 2's plugin context**, which
  records hook registrations and calls such as `switchModel`. The clock, the
  usage source and the state directory are passed in.
- **No test reads a file outside the repository**, such as a consumer's own
  configuration or agent files; an example configuration a test needs is a
  fixture here.
- **CI loads the built plugin into each OpenCode version the README lists**,
  headless and without credentials, and checks that OpenCode ran its setup
  and that the calls it needs are there. This adds to the
  smoke runs above: a real OpenCode is a program on the machine, not a
  service, and it catches a change in OpenCode before a person reports it.
