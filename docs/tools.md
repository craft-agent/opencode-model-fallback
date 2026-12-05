# Tools and skills

Every tool the package registers, by toolset. Each toolset comes with a skill
that tells an agent how to use its tools;
[`settings.md`](settings.md#skills-and-toolsets) says which skills each harness
registers.

## Grants (`grants`)

Off by default. Delegates bounded writes for jobs where no person can answer;
see [Writes no one is there to approve](permissions.md#writes-no-one-is-there-to-approve).

| Tool                    | What it does                                             | Class          |
| ----------------------- | -------------------------------------------------------- | -------------- |
| `fallback_grant_create` | ask a person to delegate one tool's writes within limits | administrative |
| `fallback_grant_read`   | list grants and their use, or read the usage log         | read           |
| `fallback_grant_revoke` | remove a grant so no more calls run under it             | overwrite      |
