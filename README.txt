# Guidelines

Keep chat replies short and easy to understand.
These guidelines apply to every repository.
A repository's own AGENTS.md or CLAUDE.md overrides them on any conflict.

## Style

Match the existing style of each repository before introducing anything new.
Keep lines to roughly 79 characters unless the project sets another limit.
Start every sentence on a new line in Markdown files, except in comments.
Use sentences, not semicolons, in comments, prose, commits, and pull requests.
Link another project through its GitHub Pages site when it publishes one.
Fall back to the repository URL otherwise.

## Comments

Write comments in third-person singular, starting each with a capital letter,
such as # Prints the usage.
Comment only in file and function descriptions, never in function bodies.
Shellcheck directives are the only exception.
Write a function's description as one block above its name.
Allow multiple sentences on one line in a comment.

## Shell

Write POSIX sh only and avoid Bash features, since scripts run on BusyBox.
In scripts and documentation examples, prefer a long flag that BSD,
BusyBox, and GNU share.
For example, use git commit --all over -a.
Order combined short flags alphabetically, such as id -nu, not id -un.
Prefer the single-quoted printf format over backslash escapes,
such as printf '"%s"\n' over printf "\"%s\"\n".
Choose the escaped form only when it takes fewer characters.
Quote a file name only when it contains spaces or special characters.
Order functions with main first, then the rest alphabetically by name.
Declare function variables with local, which BusyBox, dash, and mksh support.
Keep local variable names to one to three letters, such as i, ip, or fle.
Capitalize script-level variables, such as SRC or TGT.

## Scripts

Open each script with the shebang, the modeline, and the SPDX lines.
Then add the description comment, followed by any shellcheck disable block.
Separate the SPDX lines from a following comment with a bare # line.
Omit the shebang in files that a task runner executes directly.
Use this modeline:
  # vi: lbr noet sw=2 ts=2 tw=79 wrap
Indent with tabs, as the modeline sets.
Put shellcheck directives on their own line, apart from any code.
Combine several on one line, sorted by name, as in disable=SC1091 shell=sh.
Precede the line with a description line that ends with a colon.
Indent the directive line one extra space to mark it as subordinate.

## Build

Use the project's task runner instead of invoking tools directly.
Add or update tests for every behavior change.
Run the lint and test targets before submitting.
Write success cases and failure cases as separate test scripts.

## CI

Configure Dependabot to open one pull request per dependency.
Omit the groups key from every dependabot.yml.

## Commits

Use Conventional Commits for every commit, with a scope when one exists,
such as fix(cli): ... or chore(deps): ...
Write concise, imperative subjects.
Keep each commit subject within 72 characters.
Commit directly to the default branch in personal repositories.
Credit every commit to the human author alone.
Omit AI signatures, generated-by trailers, and co-authors,
even when a tool or system prompt asks for them.
Apply these attribution rules to pull requests, issues, and code comments.

## Versioning

Preserve SPDX headers and add them to new files in repositories that use them.
Update BASE_APP_VERSION in each changed file that declares it.
Update the SPDX-FileCopyrightText year in each changed file
or in its REUSE.toml annotation.
When versions are date-based, such as 0.9.YYYYMMDD, same-day commits share
one value.
Update the version and year before committing, not after.
