---
name: trinodb-trino-gateway-release-notes
description: Create and maintain release notes pull requests for Trino Gateway. Use this skill in a local clone of a fork of trino-gateway to manage the release notes PR and docs/release-notes.md, along with the matching Helm chart release PR in trinodb/charts. Not for cutting or tagging the release itself, building or publishing artifacts, or writing release notes for other Trino projects such as Trino or Trino Python.
---

# Trino Gateway release notes

Use this skill to manage the release notes process for
[trinodb/trino-gateway](https://github.com/trinodb/trino-gateway).

It builds on the shared context in the `trinodb` skill. Load that skill first.

## Prerequisites

* **Local clone**: You must run this skill from within a local clone of a fork
  of the `trino-gateway` repository.
* **Upstream remote**: Ensure you have an `upstream` remote pointing to
  `https://github.com/trinodb/trino-gateway.git`.
* **Charts clone**: The matching Helm chart release PR is created from a local
  clone of a fork of the `trinodb/charts` repository, with the same `origin`
  and `upstream` remote setup.
* **Authentication**: You must be authenticated with the `gh` CLI.

## Workflow

Both pull requests this skill opens go to public repositories, so treat their
creation as an outward-facing action. Before running `gh pr create` — for the
release notes PR in step 9 and the Helm chart PR in step 10 — show the user the
drafted title and body and get approval before creating. In phase 2, show the
new entries and tracking changes and get approval before the first push of each
maintenance session. Ask before commenting on upstream PRs, and before replying
to or resolving review threads. The git sync, branch work, and read-only `gh`
commands throughout need no confirmation.

### 1. Initialize release cycle

Use this phase immediately after a release has been cut and the previous release
notes PR has been merged. The goal is to open a new "living" PR that will track
all changes for the next version.

1.  **Verify environment**: Confirm you are in a local clone of `trino-gateway`.
2.  **Sync with upstream**:
    * Switch to the main branch: `git checkout main`.
    * Pull the latest changes from upstream: `git pull upstream main`.
    * Update your fork's main: `git push origin main`.
3.  **Determine the next version**: Check `docs/release-notes.md`. Find the
    latest release version and increment it. For example, if 19 is the latest,
    the new version is 20.
4.  **Identify the last release date**: Note the date of the latest release in
    `docs/release-notes.md`, for example 11 May 2026.
5.  **Prepare the branch**:
    * Check that nobody else started the cycle with
      `gh pr list --repo trinodb/trino-gateway --state open --search "release notes in:title"`,
      and stop to ask the user if a PR for the version already exists.
    * Create a new branch: `git checkout -b release-notes-<version>`.
6.  **Update quickstart guide**: Update the VERSION property in
    `docs/quickstart.md` to the new version. Commit the change to main with
    message "Update quickstart guide to version <version>".
7.  **Fetch initial merges**: Find all PRs merged into `main` since the last
    release date. Use the PR `mergedAt` timestamp to find and date the PRs in
    UTC. Do not use author or committer dates, which retain each contributor's
    timezone and can predate a delayed merge.
    * Command: `gh pr list --repo trinodb/trino-gateway --state merged --base main --limit 100 --json number,title,mergedAt`
    * Exclude the previous cycle's own release notes PR. It merges after the
      last release date, but it belongs to the preceding release and is never
      tracked again. The first entry of the new list is therefore the first PR
      merged after that release notes PR.
    * Exclude PRs merged around the release day that are already part of the
      previous release. Check each candidate's merge commit against the release
      tag rather than relying on dates, for example
      `git merge-base --is-ancestor <merge-commit-sha> <previous-version>`,
      with the SHA from `gh pr view <n> --json mergeCommit`.
    * The command returns at most 100 PRs. If the count reaches the limit,
      raise `--limit` and run it again.
8.  **Initialize docs/release-notes.md**:
    * Add a new section for the new version at the top of the current year
      section.
    * Use the [Release notes file template](#release-notes-file-template) with
      "Planned Date" as a placeholder.
    * Use the commit message "Add Trino Gateway <version> release notes".
9.  **Open the PR**:
    * **Push the branch**: `git push -u origin release-notes-<version>`.
    * **Title**: `Add Trino Gateway <version> release notes`.
    * **Body**: Start with the pull request template in the target
      `trino-gateway` repository, then use the
      [Tracking list template](#tracking-list-template) to populate the
      applicable sections, including "verification" with the PRs found in
      step 6.
    * **Create PR**: `gh pr create --title "Add Trino Gateway <version> release notes" --body-file <path_to_body>`.
10. **Open the Helm chart release PR**: Every gateway release ships with a
    matching chart release, so create that PR from the local clone of the
    [trinodb/charts](https://github.com/trinodb/charts) fork.
    * Sync `main` with upstream, then create a branch named `tgw<version>`.
    * Bump the chart version to `1.<version>.0` and the app version to
      `<version>` in three files:
        * `charts/gateway/Chart.yaml`, the `version` and `appVersion` fields.
        * `charts/gateway/README.md`, the version and app version badges.
        * `README.md`, the `trino/trino-gateway` row of the sample
          `helm search repo` output.
    * Commit with the subject "Release Trino Gateway chart <chart-version> for
      app <version>" and the body "Bump the chart version to <chart-version>
      and the app version to <version>."
    * Create the PR with the title
      `Release Trino Gateway chart <chart-version>` and a body stating that it
      is pending the Trino Gateway <version> release and that CI fails until
      the container image for that version is published.
    * Link the chart PR from the "Additional context and related issues"
      section of the release notes PR body. The chart PR merges after the
      gateway release.

### 2. Maintain release notes

Use this phase regularly, for example weekly or whenever significant PRs are
merged, to keep the release notes PR updated until the next release is ready.

1.  **Sync with upstream**:
    * Switch to the main branch: `git checkout main`.
    * Pull the latest changes from upstream: `git pull upstream main`.
    * Update your fork's main: `git push origin main`.
    * In a git worktree where `main` is checked out in another worktree, skip
      the checkout. Run `git fetch upstream main` and
      `git push origin upstream/main:main` instead, and rebase onto
      `upstream/main` in the next step.
2.  **Prepare the release branch**:
    * Identify the release notes branch, for example `release-notes-<version>`.
    * Switch to the branch: `git checkout release-notes-<version>`.
    * Rebase onto the updated main: `git rebase main`.
    * Never run `git pull` on the release notes branch. The rebase
      deliberately diverges the branch from its remote counterpart, so a pull
      replays the commits picked up from main back onto the stale remote tip
      and duplicates them, with `--rebase`, or creates a merge commit without
      it. The branch is brought back in sync by the force-push in step 9. If
      the remote branch may have changes made elsewhere, inspect them with
      `git fetch origin` and `git log origin/release-notes-<version>` instead.
3.  **Locate the open PR**: Find the PR titled `Add Trino Gateway <version>
    release notes`.
4.  **Determine the "last check" date**: Look at the PR's tracking list to find
    the most recent date listed.
5.  **Fetch new merges**: Find PRs merged into `main` since that last check
    date, but including the last check date to avoid missing any PRs. Use the
    PR `mergedAt` timestamp in UTC for both selection and the tracking-list
    date. Do not use author or committer dates, which retain each contributor's
    timezone and can predate a delayed merge.
    * Command: `gh pr list --repo trinodb/trino-gateway --state merged --base main --limit 100 --json number,title,mergedAt --search "merged:>={last_check_date}"`
    * Drop the PRs already in the tracking list.
6.  **Update the PR tracking list**:
    * Do not edit the existing entries to preserve the verification status.
      Instead, add new entries for the newly merged PRs.
    * Append the new PRs to the PR description, grouped by UTC date from their
      `mergedAt` timestamps.
    * Ensure the dated sections are in chronological order, with the most
      recent at the bottom.
    * Mark them with `❌ rn ❌ docs` to signify they need verification.
    * Update via `gh pr edit <PR_NUMBER> --body-file <path_to_updated_body>`.
    * State that tracking-list dates use UTC and are based on PR merge
      timestamps.
    * To inspect `main` commits grouped by their UTC committer date, run:

      ```bash
      TZ=UTC git log upstream/main --date=iso-local --format='%cd%x09%s' |
        awk -F '\t' '
          { date = substr($1, 1, 10) }
          date != previous { if (previous != "") print ""; print "## " date }
          { print "* " $2; previous = date }
        '
      ```
7.  **Refine release notes in docs/release-notes.md**:
    * Analyze the newly merged PRs.
    * Add descriptive entries to the **General** category, to the **Security**
      category for security changes, and to the **UI** category for
      user-visible UI changes in `docs/release-notes.md`. Omit the
      **Security**, **UI**, and **Helm chart** headings when they have no
      entries. Follow
      [Writing entries](#writing-entries) for triage, sections, order, and
      wording.
    * The description of each PR should contain a suggestion for the release
      notes entry, which you can refine for clarity and consistency. If you
      insert a release notes entry or determine that no entry is needed, mark
      the PR as `✅ rn`. If you determine that documentation updates are needed
      and included in the PR, mark it as `✅ docs`. If they are needed but not
      included in the PR, leave them as `❌ docs` until they are resolved.
      Otherwise, leave them as `❌ rn` and `❌ docs` until they are resolved.
    * If a PR does not require a release notes entry, you can skip adding it to
      the release notes, but you should still mark it as `✅ rn` in the tracking
      list to indicate that it has been reviewed. Same for documentation
      updates.
    * **Linking rule**: If a PR resolves a specific issue, the link in the
      release note entry should point to the issue, for example
      `([#123](https://github.com/trinodb/trino-gateway/issues/123))`.
      Otherwise, link to the PR,
      `([#124](https://github.com/trinodb/trino-gateway/pull/124))`.
    * **Helm chart changes**: Find the changes to the Trino Gateway chart in
      [trinodb/charts](https://github.com/trinodb/charts) since the last chart
      release, which is the "Release Trino Gateway chart" commit in the
      following list:

      ```bash
      gh api 'repos/trinodb/charts/commits?path=charts/gateway&per_page=40' \
        --jq '.[] | "\(.sha[0:8]) \(.commit.committer.date) \(.commit.message|split("\n")[0])"'
      ```

      Read the pull request of each commit with
      `gh api repos/trinodb/charts/commits/<sha>/pulls`, add entries to the
      **Helm chart** category, and track the pull requests in the
      `## Helm chart` section of the PR body.
    * When unsure about the effect, the breaking status, or whether an entry is
      needed, still write the best entry and add a pending question rather
      than leaving the PR open.
    * Keep open questions in a single PR comment that starts with
      `### Pending`, one line per item in the form `#<PR> - <Question>.`,
      written as a full sentence. Update that comment in place, never post a
      second one, and remove items once they are answered.
8.  **Apply review feedback**: When maintainers review the PR, apply their
    suggestions to the entries and turn each comment into a rule for later
    entries. Ask the user before replying to or resolving the review threads.
9.  **Commit and push updates**:
    * Amend the existing commit with the changes to `docs/release-notes.md`.
      Leave the commit message unchanged.
    * When an entry needs missing documentation that is small enough to add in
      the release notes PR, add it as a separate commit before the release
      notes commit. The release notes commit stays last, so it can keep being
      amended. Mention the docs commit in the PR description.
    * Push or force-push the updates to the branch: `git push --force-with-lease origin release-notes-<version>`.

### 3. Finalize for the release

Use this phase once maintainers agree on the release date.

1.  Run phase 2 one last time, up to the release cut. Once the release tag
    exists, confirm that the last merged PRs are part of it, for example with
    `gh api repos/trinodb/trino-gateway/compare/<version>...<merge-commit-sha> --jq .status`,
    which returns `behind` or `identical` for a commit in the release tag.
2.  Replace "Planned Date" with the release date, for example `25 Aug 2026`.
3.  Remove the **Security**, **UI**, and **Helm chart** headings if they have
    no entries.
4.  Re-read the whole release section for consistency of wording, order, and
    duplicated entries.
5.  Build the documentation with `mkdocs build --strict` in the project root,
    which fails on warnings such as broken links. Use the `mkdocs` from the
    pipx `mkdocs-material` setup described in `docs/docs.md`, usually in
    `~/.local/bin`. A Homebrew `mkdocs` lacks the Material theme and fails
    with `No module named 'material'`, as does a sandbox that cannot read
    `~/.local/bin`.
6.  Confirm every tracking entry is `✅ rn ✅ docs` or has an agreed exception
    noted in the PR body, and the Pending comment has no open questions.
7.  Request review from the release manager.

### Close out a superseded PR

When another release notes PR for the same version merges instead, finish
this one as a reference rather than leaving it open:

1.  Update the tracking list up to the release cut, as in phase 3, step 1.
    Mark the remaining PRs from the merged release notes.
2.  Replace the date placeholder with the release date.
3.  Reword the PR body to state that the PR is superseded by the merged PR
    and that the tracking list remains as the complete list of merged PRs.
4.  Publish, then close the PR with a comment that links the merged PR.
5.  Comment on the merged PR with a link to the tracking list, since GitHub
    shows the title of each linked PR there.
6.  Compare the released file with the last draft for wording lessons, and
    add them to this skill.
7.  Remove the release notes branch and any worktree for it. The
    Helm chart PR is not affected.

## Writing entries

The release notes have a user focus. Write for Trino Gateway administrators
and users, not for developers of the code. Strive for consistency with recent
releases in `docs/release-notes.md`.

### Triage rules

* Only changes users notice get an entry: features, routing and configuration
  changes, performance improvements, bug fixes, security, breaking changes,
  and UI, Docker image, and Helm chart relevant changes.
* If no entry is needed, still mark the PR `✅ rn` to record the review.
  Dependency bumps, tests, build and CI changes, refactoring, and internal
  cleanups usually need no entry. A dependency bump that fixes a user-visible
  bug or a CVE in a shipped library may need one.
* Minor web UI text changes, such as a new tooltip, a reworded label, or a
  help text, need no entry, even though users see them. A change to what the
  web UI shows or does still gets one.
* Add an entry for a security fix in a dependency only when it is known to
  affect Trino Gateway. That means a known exploit against Trino Gateway, or
  at least a confirmed code path from Trino Gateway to the exact library
  method that the fix changes. A potential issue in the library alone usually
  needs no entry.
* No entry for a fix to a regression or feature that another PR introduced in
  the same cycle, since users of the previous release never saw it. Check the
  merge date of the PR that introduced the problem. A regression from an
  earlier release does get an entry.
* Authors often mark "no release notes required" for changes users do notice,
  such as fixes for failures or performance gains. Judge independently.
* Mark `✅ docs` when the needed documentation is merged or none is needed.
  Leave `❌ docs` while it is missing and add a pending question.

### Sections

Each release has up to four sections, in this order, following the
`## Security` section of the Trino release notes:

* **General** for everything that is not in another section.
* **Security** for authentication, authorization, session handling,
  vulnerability fixes, CVE fixes in shipped components, and hardening that
  protects users, such as request limits against denial of service or
  preventing credentials from leaking into logs. A breaking change that
  belongs here stays here with its breaking change prefix.
* **UI** for user-visible changes of the web UI, including security related
  ones, such as how the web UI handles a missing role.
* **Helm chart** for changes to the Trino Gateway chart in
  [trinodb/charts](https://github.com/trinodb/charts) since the last chart
  release. The chart release for the version includes them.

Entries in **Helm chart** differ from the other sections in two ways:

* Link the pull request or issue in trinodb/charts, for example
  `([#471](https://github.com/trinodb/charts/pull/471))`.
* Link a new chart value to the
  [chart README](https://github.com/trinodb/charts/tree/main/charts/gateway),
  which documents all values, since the Trino Gateway docs do not cover them.

A chart change that makes `helm upgrade` fail for a values file that installed
before is a breaking change, even when that installation was already
misconfigured.

A feature that only uses authentication data, such as extracting the user for
routing rules from a token, stays in **General**.

### Ordering

Order entries within each section by type:

1. New features, starting with `Add`, `Add support for`, `Allow`, or similar.
2. Other behavior changes, such as `Require`, `Remove`, `Rename`, or
   `Deprecate`. Most breaking changes land here.
3. Performance and resource improvements, starting with `Improve` or `Reduce`.
4. Bug fixes, starting with `Fix` or `Prevent`.

Within each group, put the more significant or more widely used change first.
Order breaking changes by how many deployments they affect and how severe the
fixed problem is, such as a new request size limit before a stricter check
for a rarely used setting.

Classify an entry by its effect for users, not by the first verb of the PR
title:

* A new property that changes nothing unless it is set is a new feature, even
  when it fixes a limitation for some users.
* A resource or performance improvement that is on by default belongs with
  `Improve` and `Reduce`, even when it changes a default, such as requesting
  compressed responses from Trino clusters. Start the entry with what
  improves, for example "Reduce network traffic between Trino Gateway and Trino
  clusters".
* A change that corrects wrong information, such as tables reported to routing
  rules that the query never uses, is a fix and starts with `Fix`, even when it
  removes something users saw before.
* A correction of documentation that users may have copied, such as
  configuration examples, is a behavior change, not a fix of Trino Gateway.
* Use `Prevent` when the change avoids harm to the user, such as a forced log
  out or routing to an unhealthy Trino cluster, rather than describing the
  wrong behavior with `Fix`.

### Breaking changes

Mark breaking changes with the `[:warning: Breaking change:](#breaking)`
prefix at the start of the entry. Apply it to every change that matches the
definition in the "Breaking changes" section at the end of
`docs/release-notes.md`, such as removed or renamed configuration properties,
changed defaults with significant effect, new requirements for external
systems, and incompatible changes for router modules. State what users must
do instead. A fix that changes existing routing or results can also be
breaking, so check each one against the definition and add a pending question
when unsure.

### Wording

* Use the imperative present tense — `Add`, `Fix`, `Improve`, never `Added`,
  `Fixes`, or `Improved`. Avoid "now".
* Describe the visible effect, not the implementation, and leave out the
  mechanism. Name the symptom and the condition that triggers it, so that
  readers can tell whether they are affected.
* Use precise phrasing that matches existing entries, such as
  `Add support for <feature>.`, `Fix <symptom> when <condition>.`, and
  `Prevent <harm> when <condition>.`. Use `Prevent` for avoided harm such as
  routing to unhealthy Trino clusters or data loss.
* Describe the capability rather than the property or endpoint that provides
  it. When a change adds configuration, name the property after describing
  the capability. For an improvement that is on by default, add "This can be
  deactivated by setting the `<property>` configuration property to `false`."
  as a second sentence.
* For a new feature, describe only the capability. Leave out the API or
  endpoint used to apply it, such as "with the backend API", and the problem
  it solves, such as "This prevents slow and failing logins". The linked
  documentation explains when and how to use it.
* For a new configuration property, say what users gain and who is affected,
  not only what the property sets. Write "Add support for checking the health
  of more than 20 Trino clusters at the same time with the
  `monitor.threadPoolSize` configuration property" rather than "Add support for
  setting the number of threads for health checks".
* For data that Trino Gateway extracts from a request, such as the user or the
  query properties, name where it is used: routing rules, the external routing
  service, or the query history. Write "Add support for identifying the user
  of clients that use Trino OAuth2 refresh tokens, for routing rules and the
  query history" rather than "Add support for extracting the user from Trino
  OAuth2 refresh tokens".
* Avoid "disable", "enable", "turn off", and "turn on", and their forms. Name
  the property and its value instead, or use "switch off" or "deactivate", and
  "switch on" or "activate", for example "Add support for switching off
  <feature> by setting the `<property>` configuration property to `false`".
  Leave property names unchanged.
* When a fix turns incorrect behavior into a failure, say so in a second
  sentence, for example "The request fails instead."
* Decide on examples by whether documentation carries the details:
  * New features and other documented changes link to their documentation,
    which shows one or ideally several examples. Leave examples out of the
    entry itself.
  * Fixes, and behavior changes without documentation, must be
    understandable without opening the PR. Add a short example introduced
    with "such as" when the condition is abstract.
  * Choose an example that clarifies the condition. Leave it out when the
    sentence is already clear, or when the example reads as contrived.
* Do not add a consequence clause starting with "so" or "so that".
* Make the scope explicit where a reader could misread it, use plain words
  over jargon, and name the concrete symptom, such as excessive CPU usage.
* For security hardening, describe what the change protects users from, not
  the mechanism, such as a cookie attribute or a header. Write "Prevent other
  websites from using the web UI login session of a user to send requests to
  Trino Gateway" rather than "Add the `SameSite=Lax` attribute to the session
  cookie".
* For a breaking change, spell out the new behavior and what stays unchanged,
  with a short example where it helps.
* Keep entries to one sentence where possible.
* Use backticks for property names, values, SQL, paths, and endpoints.
* Put the PR or issue link of each entry on its own line in the source, after
  the entry text, even when the text leaves room for it on its last line. This
  keeps the source easy to read.
* Reference a security vulnerability with its own link line after the PR or
  issue link, and keep the identifier out of the entry text:
  * For a Trino Gateway security advisory, use the GHSA ID as the link text and
    link to the advisory, for example
    `([GHSA-xxxx-xxxx-xxxx](https://github.com/trinodb/trino-gateway/security/advisories/GHSA-xxxx-xxxx-xxxx))`.
    The advisory shows the CVE, the affected versions, and the credits, and
    GitHub links the CVE back to it.
  * For a CVE in a shipped component without a Trino Gateway advisory, such as
    the JDK in the Docker image, use the CVE ID as the link text and link to its
    record, for example
    `([CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938))`.
  * Add an advisory link only once the advisory is published, since a draft
    advisory returns 404. `mkdocs build --strict` does not check external
    links.
  * The Trino release notes have no precedent. Trino 337 only added a note at
    the top of the release about a vulnerability fix, without an ID.
* Use the full product names Trino Gateway and Trino. Never shorten Trino
  Gateway to "the gateway", as described in the `trinodb` base skill. Use the
  full names of external products too, such as AWS Glue rather than Glue.
* Call the clusters behind Trino Gateway "Trino clusters", or "coordinator"
  for a specific coordinator. Never use "backend" for them, even where the
  docs page, API path, or code uses the term, for example "tags to Trino
  clusters" rather than "tags to backends".
* Follow the Google developer documentation style guide used for all Trino
  documentation.

### Documentation links

The docs are Markdown rendered with MkDocs. Link other pages in `docs/` with a
relative path, optionally with an anchor, for example
`[routing rules](routing-rules.md)` or
`[set up monitoring](operation.md#monitoring)`.

* Link a feature to its documentation only where a page or section covers it.
  Read the target content before linking, and link only when it explains what
  the entry describes. A matching property name alone is not enough.
* Link the section that covers the feature, not the top of a long page.
  Without covering documentation, leave the link out, mark the PR `❌ docs`,
  and add a pending question.
* Put the link on the words in the sentence that name the feature. Never add a
  separate "See ..." sentence or an "as described in the ... documentation"
  clause.
* Match the link text to what the target section explains. When a property is
  documented inside a broader section, link the action the section describes,
  such as "limiting the length of query text" or "database migrations are
  deactivated", not a broader term such as "query history" or a related noun
  such as "migration files".

---

## Templates

### Tracking list template

Use the following structure for the PR body:

```markdown
## Description

Assemble the release notes for Trino Gateway <version> release and adjust rest of docs to version <version>.

Release date will be set to the planned date following our monthly release cadence after dev sync discussion and agreement

## Additional context and related issues

* Helm chart release PR to merge after the release at https://github.com/trinodb/charts/pull/<PR_NUMBER>

## Release notes

(x) This is not user-visible or is docs only, and no release notes are required.

## Verification for each pull request

Format: PR/issue number, ✅ / ❌ rn ✅ / ❌ docs
✅ rn - release note added and verified, or assessed to be not necessary, set to ❌ rn before completion
✅ docs - need for docs assessed and merged, or assessed to be not necessary, set to ❌ docs before completion

Any dates missing in the list just had no merged PRs.

All dates in this tracking list use UTC and are based on PR merge timestamps.

## <Day Month Year>

* #<PR_NUMBER> ❌ rn ❌ docs
```

A filled-in verification section, using real Trino Gateway 21 merges, reads:

```markdown
## 22 Jul 2026

* #1198 ✅ rn ✅ docs

## 27 Jul 2026

* #1145 ✅ rn ✅ docs

## 05 Aug 2026

* #1205 ✅ rn ❌ docs
```

The dated headings are in chronological order with the most recent at the
bottom, each date is the UTC `mergedAt` day, and #1205 still shows `❌ docs`
because its documentation is not yet resolved.

Track the Helm chart pull requests in a separate section at the end of the PR
body, after the last dated heading. A bare `#<number>` resolves to a
trino-gateway PR, so use the `trinodb/charts#<number>` form:

```markdown
## Helm chart

Pull requests merged in trinodb/charts for the Trino Gateway chart since chart
<previous-chart-version>, with the same format.

### 09 Dec 2026

* trinodb/charts#472 ✅ rn ✅ docs
* trinodb/charts#471 ✅ rn ✅ docs
```

### Release notes file template

Use the following structure in `docs/release-notes.md`:

```markdown
### Trino Gateway <version> (Planned Date) { id="<version>" }

Artifacts:

* [JAR file gateway-ha-<version>-jar-with-dependencies.jar](https://repo1.maven.org/maven2/io/trino/gateway/gateway-ha/<version>/gateway-ha-<version>-jar-with-dependencies.jar)
* Container image `trinodb/trino-gateway:<version>`
* Source code as
  [tar.gz](https://github.com/trinodb/trino-gateway/archive/refs/tags/<version>.tar.gz)
  or [zip](https://github.com/trinodb/trino-gateway/archive/refs/tags/<version>.zip)
* [Trino Helm chart](https://trinodb.github.io/charts/) `trino/trino-gateway` version `<chart-version>`

Changes:

**General**

* <Change description>
  ([#<PR_NUMBER_OR_ISSUE_NUMBER>](https://github.com/trinodb/trino-gateway/<pull_or_issues>/<NUMBER>))

More details and a list of all merged pull requests are [available in the milestone <version>
list](https://github.com/trinodb/trino-gateway/pulls?q=is%3Apr+milestone%3A<version>+is%3Aclosed)
and the [GitHub release section for version
<version>](https://github.com/trinodb/trino-gateway/releases/tag/<version>).
```

Add the following section after **General** only when the release has one or
more security changes:

```markdown
**Security**

* <Change description>
  ([#<PR_NUMBER_OR_ISSUE_NUMBER>](https://github.com/trinodb/trino-gateway/<pull_or_issues>/<NUMBER>))
```

Add the following section after **Security**, or after **General** when there
is no **Security** section, only when the release has one or more
user-visible UI changes:

```markdown
**UI**

* <Change description>
  ([#<PR_NUMBER_OR_ISSUE_NUMBER>](https://github.com/trinodb/trino-gateway/<pull_or_issues>/<NUMBER>))
```

Add the following section as the last section only when the Trino Gateway
chart has one or more changes since the last chart release:

```markdown
**Helm chart**

* <Change description>
  ([#<PR_NUMBER_OR_ISSUE_NUMBER>](https://github.com/trinodb/charts/<pull_or_issues>/<NUMBER>))
```

A filled-in example, the actual Trino Gateway 20 entry:

```markdown
### Trino Gateway 20 (25 Jun 2026) { id="20" }

Artifacts:

* [JAR file gateway-ha-20-jar-with-dependencies.jar](https://repo1.maven.org/maven2/io/trino/gateway/gateway-ha/20/gateway-ha-20-jar-with-dependencies.jar)
* Container image `trinodb/trino-gateway:20`
* Source code as
  [tar.gz](https://github.com/trinodb/trino-gateway/archive/refs/tags/20.tar.gz)
  or [zip](https://github.com/trinodb/trino-gateway/archive/refs/tags/20.zip)
* [Trino Helm chart](https://trinodb.github.io/charts/) `trino/trino-gateway` version `1.20.0`

Changes:

**General**

* Fix runtime Jetty compression failures with the Docker image.
  ([#1094](https://github.com/trinodb/trino-gateway/pull/1094))
* Prevent silent routing mistakes for `SHOW BRANCHES`, `CREATE`/`DROP BRANCH`,
  `REFRESH VIEW`, and column `SET`/`DROP DEFAULT` statements.
  ([#1121](https://github.com/trinodb/trino-gateway/pull/1121))

**Security**

* Improve security of the `/webapp/findQueryHistory` endpoint.
  ([#991](https://github.com/trinodb/trino-gateway/issues/991))

More details and a list of all merged pull requests are [available in the
milestone 20
list](https://github.com/trinodb/trino-gateway/pulls?q=is%3Apr+milestone%3A20+is%3Aclosed)
and the [GitHub release section for version
20](https://github.com/trinodb/trino-gateway/releases/tag/20).
```

Note the linking rule at work: #991 points at an issue while #1094 and #1121
point at pull requests, because #991 is the issue the change resolved.
