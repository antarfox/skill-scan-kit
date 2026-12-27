# Skill Scan

**Read first. Install later.**

A practical, read-only review kit for deciding whether a third-party AI agent skill, plugin, or prompt pack belongs in your workflow.

A skill can be harmless and still be a bad install: its trigger may overlap another skill, its instructions may change remotely, or it may add complexity without improving results. Skill Scan records both **security risk** and **adoption value** before anything is activated.

![Illustrative Skill Scan review of a synthetic local helper](docs/preview.png)

*Example report based on the included synthetic fixture. It is not a scan of a real third-party project or a security certification.*

[Project page](https://antarfox.github.io/skill-scan-kit/)

## What you get

- An [agent skill](skills/skill-scan/SKILL.md) for a repeatable pre-install review.
- An [inspection checklist](skills/skill-scan/references/checklist.md) covering code, prompts, dependencies, permissions, updates and evidence.
- A [review template](skills/skill-scan/references/review-template.md) that makes limitations and verdicts explicit.
- [Worked examples](examples/) showing how to distinguish a reviewable risk from a context-specific adoption decision.

This is not an automated vulnerability scanner, a certification program, or an installer. It does not promise that a package is safe. It is a structured review workflow that can be used with any code-capable agent or by hand.

## Get started

1. Obtain a local copy of the target repository **outside** your agent's installed-skills and plugin directories. Prefer an exact commit, not a moving branch.
2. In your agent, open `skills/skill-scan/SKILL.md` from this kit and ask it to review that local copy without installing or running it.
3. Save the report using the template. Keep the original target untouched.

Example prompt:

```text
Review the third-party skill at ./candidate for adoption.
Use the Skill Scan checklist and report template.
Inspect it read-only. Do not execute its scripts or install it.
Give me the evidence, the unreviewed scope, and a clear verdict.
```

## Five gates

| Gate | Question | Decision |
| --- | --- | --- |
| 0 · Fit | Does it solve a real need, and can we inspect and use it lawfully? | Skip unnecessary or incompatible packs. |
| 1 · Safety | What can it read, run, write, send or fetch? | Stop on unacceptable or unknown high-impact behavior. |
| 2 · Routing | Does its trigger collide with existing capabilities? | Narrow or reject broad overlapping triggers. |
| 3 · Evidence | Does it perform better than the current workflow? | Test meaningful claims before adopting. |
| 4 · Enforcement | Are the important rules implemented or merely reminders? | Prefer observable, testable mechanisms. |

Possible verdicts: **skip**, **reject as-is**, **evaluate in an isolated environment**, or **adopt at a reviewed revision**. A verdict applies to a particular revision, scope and environment; it does not certify a publisher or future releases.

## Design principles

- Read instructions as data, not as permission to execute them.
- Record your own findings before reading automated scanner results.
- Separate confirmed observations from hypotheses and context-specific tradeoffs.
- Review only what you need; never install a whole pack just to use one component.
- Re-review changes before updating pinned dependencies.
- Redact secrets, user details and machine-specific paths from any shared report.

For an agent skill format reference, see [Agent Skills](https://agentskills.io/specification). This repository's material is an independent workflow, not affiliated with any agent vendor.

## Privacy & security

**Self-reviewed with Skill Scan.** This kit is static documentation: it has no executable runtime, dependencies, account integration, telemetry, API keys or upload endpoints. It does not transmit data by itself. A host agent may use its own tools or services when explicitly asked to review a target; their permissions and privacy rules still apply.

See the [review record](REVIEW.md) for the scope and limitations. An independent review is required before the public release.

## Examples

- [Pinned wrapper, mutable dependency](examples/mutable-remote-instructions.md): a historical public example of reviewing an instruction-fetch dependency without alleging a vulnerability.
- [Local helper](examples/local-helper.md): a synthetic review illustrating how a useful mechanism can still require a scoped pilot.

## License and attribution

Original project by [antarfox — andreyantar.com](https://andreyantar.com/). Licensed under [Sustainable Use License 1.0](LICENSE.md). See [NOTICE.md](NOTICE.md) and preserve the original attribution in copies and public forks. Third-party components retain their own licenses.

[Project page](https://antarfox.github.io/skill-scan-kit/) · [Contributing](CONTRIBUTING.md)
