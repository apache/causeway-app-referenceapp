# Apache Causeway ReferenceApp agent guidance

Work from the application repository root.
Write Markdown prose with one sentence per source line.
Follow the [branch and commit conventions](.agents/standards/commit-messages.md).

## Verification

Run applicable checks and report failures, skips and anything left unverified.
Check `git diff --check` and `git diff --cached --check`.
For documentation and agent instructions alone, check links, examples, formatting and skill references without a Java build.

Check `mvnd --version` before application changes.
The [README](README.md) lists Java 21, but [pom.xml](pom.xml) sets `maven.compiler.release` to 25.
Use a Java 25 compiler and check that the required Causeway snapshot dependencies are available.
Run the documented `mvnd -Dwicket-jpa install` from the root.
The reactor includes [Wicket JPA](wicket/jpa/pom.xml) directly.
Check domain and [JPA test](testing/jpa/pom.xml) reports, including whether `SpinUpReferenceJpaTest` ran.
For UI changes record the running application, browser and feature exercised.

## OpenSpec

OpenSpec is optional.
Use the OpenSpec CLI and [local workflow](.agents/standards/openspec-workflow.md).
Start with `$openspec` for routing or `$openspec-oneshot` to run through archive.
Keep one active change per worktree.
By default have a second agent run `openspec-review` after implementation and before archive.
Commit the report separately and only push on request.
Run `openspec validate "<name>" --type change --strict` before archive and validate affected main specs after sync.
Keep synced specs and archived changes together in version control.

## Shared skills

The [lock](.agents/upstream.lock) records the reviewed [source revision](https://github.com/apache/causeway-agent-skills).
Propose shared fixes upstream and keep project guidance here.
To update, set `tool` to the absolute path of the reviewed source checkout's `scripts/sync.sh` and `revision` to its full commit ID.
From the application root preview with `"$tool" --revision "$revision"`, review the plan and run `"$tool" --revision "$revision" --apply`.
Repeat the preview and commit the managed files and lock together.
Use the default layout without `--harness`.
