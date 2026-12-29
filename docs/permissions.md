# Permissions

Which calls each harness asks a person about, and how a job no one watches
runs its writes under a grant.

## Reads and writes

Every read tool is named `<prefix>_<domain>_read`. Reads never ask; the plugin
asks OpenCode's permission before every other call.

OpenCode grants any action no rule names, so a write runs unasked unless a rule
asks for it: add the `fallback_*` rule shown under
[Install](../README.md#install).

A call a tool's `gate` refuses never runs, whatever the answer. Neither does
one the tool finds it must refuse while it describes the call for the prompt,
such as a call on a record that is gone. The plugin refuses both before it
asks, so no prompt shows them.

The prompt also shows what a call carries, as far as the tool can tell. When it
cannot, because what it reads is out of reach, the prompt names only what the
tool is about to do and its targets. A tool for which that is not enough, such
as one that moves files, is refused instead, with the reason, and can be
called again once that is fixed.

## Writes no one is there to approve

A grant limits a job's writes to one tool, for at most 90 days. The person
decides the rest: the targets (named ones, or `*` for any), the bounds the
tool declares (one left out is no limit) and the calls per hour (left out,
any number). Every call made under a grant is logged. A grant never
overrides OpenCode's permissions. The
[conventions](conventions.md#writes-no-one-is-there-to-approve) give the
contract.

1. In a session where a person answers, supply the key described under
   [Settings](settings.md), turn on the `grants` toolset alongside the job's
   toolset, and ask the agent to delegate. It calls `fallback_grant_create`;
   the prompt shows the tool, targets, rate, days, every bound the tool
   declares (`no limit` for one left out) and the reason.
   Approve once.
2. Set the same key and `unattended` for the job only, for example
   `OPENCODE_MODEL_FALLBACK_UNATTENDED=true`. Otherwise grants are not checked.
3. Let OpenCode allow the write tool in that run: `opencode run` rejects every
   question unless an allow rule names the tool
   (`"permission": { "fallback_note_create": "allow" }`) or the run starts with
   `--auto`. The grant still bounds each call.
4. Revoke with `fallback_grant_revoke`, or list grants and their use with
   `fallback_grant_read`.

### Limits

- A run with every approval skipped (an always-approve mode, or an explicit
  `allow` for `fallback_grant_create`) shows no prompt. A grant created there
  is not a person's answer, and it can be as wide as any target, no bound and
  no rate for 90 days: create grants only where OpenCode asks.
- An earlier copy of the grants directory put back whole is not detected.
  Expiry, at most 90 days, bounds what it can restore.
- Anyone who can read the key can sign grants. Keep it where the agent's
  tools cannot read it.
- The plugin forces a question for `fallback_grant_create` through a hook;
  only OpenCode versions that offer that hook run it.

The OpenCode service keeps the environment it started with; see
[Settings](settings.md) before changing the job's variables.
