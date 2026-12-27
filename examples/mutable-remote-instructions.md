# Example: a pinned wrapper with a moving instruction source

Historical scope: the public [web-design-guidelines skill](https://github.com/vercel-labs/agent-skills/blob/063bee94c3f4df8453406c830b0a7df0f2860278/skills/web-design-guidelines/SKILL.md), at the linked revision. This is a limited static observation, not a finding about today's version.

## Observation

The reviewed wrapper directs the agent to obtain guidelines anew from a URL pointing to the main branch of a separate repository. The wrapper's commit is fixed, but the content retrieved during a future review need not be the same content observed today.

## Implication

Fresh guidelines are a reasonable product choice, but reviewing the wrapper alone does not fix the content or establish what a future execution will read. This is an adoption tradeoff, not evidence of a malicious payload or a software vulnerability.

## Scope and verdict

The wrapper's instruction was inspected as text. No install script or remote instruction was executed, no runtime behavior was tested, and no claim is made about the current upstream state.

**Reject as-is for a workflow requiring pinned instructions.** Consider a reviewed local copy of the guidelines at an exact revision, provided the licence permits it. For workflows that deliberately require the newest guidelines, document and evaluate the trust boundary instead.
