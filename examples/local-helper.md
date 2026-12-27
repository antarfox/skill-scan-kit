# Example: a local helper with a narrow input

This is a synthetic example, not a report about a real project.

A candidate generates a file inventory from a selected folder. Its script reads filenames, writes a report to a user-specified destination, and imports only standard-library modules.

Static inspection finds no network calls, subprocesses or credential reads in the reviewed script. It does find that the report includes all filenames, and the default traversal follows symbolic links. In some environments that could expose information outside the intended folder.

The candidate overlaps an existing inventory command. Its claimed advantage is better categorization, but no representative comparison is provided.

**Verdict: isolated pilot, not immediate installation.** First restrict enumeration to the selected folder, avoid following symlinks, and test the categorization on a temporary synthetic tree against the existing command in a separate approved execution. No user files or genuine credentials should be used as test data.

The lesson is not that local tools are dangerous by default; it is that bounded behavior and evidence matter even for apparently simple helpers.
