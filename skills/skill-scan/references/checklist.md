# Inspection checklist

Use the parts relevant to the candidate. Document anything that could not be inspected.

## 0. Fit and provenance

- Repository owner, original source, version/commit, licence and potential copied assets.
- Package type: agent instructions, executable helper, plugin, workflow, configuration or reference content.
- Claimed benefit and current workflow; what evidence would change the adoption decision?
- Description length and trigger breadth. Is this a tool for a specific task or a generic instruction that could activate unintentionally?

## 1. Reachable behavior

- Inventory entry points, manifests, hooks, scripts, dependencies, build/install/update steps and any binary or generated files.
- Trace network requests and destinations; identify the data being sent and whether the destination and purpose are documented. Treat credentials as sensitive.
- Track environment variables, credential files, cookies, tokens, local paths, subprocesses, shell invocation, dynamic execution, filesystem reads/writes, deletion, external sharing and permission changes. Confirm the relevant guards and defaults.
- Look for executable examples in otherwise prose-only docs. An instruction to fetch and execute code is still a potential execution path.
- Inspect instructions for hidden or encoded content such as bidirectional control characters, HTML comments, and opaque encoded strings. Decode only as inert data, never execute.
- Identify remote prompts and moving dependencies. Record which exact content is pinned and which can change independently of a reviewed revision.
- Separate declared capabilities from reachable behavior. A permission or suspicious keyword alone does not establish malicious intent.

## 2. Integration

- Would the installation replace existing files, create broad hooks, alter permissions or keep a symlink to an updating checkout?
- Compare triggers and scope with existing tools. Identify overlaps and expected routing.
- For updates, prefer pinned copies and reviewed diffs over mutable installation sources.
- Include portability issues (operating system, external CLI, paths, paid APIs and authentication requirements).

## 3. Evidence

- Review the candidate's tests and examples as text; do not run them during the inspection.
- Compare with a relevant baseline using a planned representative task. State what is measured, what would be considered an improvement, and what would invalidate the claim.
- Record review scope and the unreviewed parts.
- If using an automated report, review independently first; verify flagged paths rather than adopting confidence or severity labels unchanged.

## 4. Publication hygiene

Before sharing an audit artifact or helper publicly, inspect both the intended working tree and all history to be published. Look for credentials, account emails, private names/domains, local paths, screenshots, raw logs, hidden files, archives, copied third-party artifacts and licence requirements. Publish a clean standalone export if the private archive carries unrelated history. Do not republish raw reports unless they have been reviewed and redacted.
