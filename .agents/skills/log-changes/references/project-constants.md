# Project constants

How to detect each of the seven constants `SKILL.md` requires, and what to fall back to when the first probe fails. Read this at the start of a changelog session, before Step 1 of the workflow.

1. **GitHub repository slug (`OWNER/REPO`).** Read existing comparison links at the bottom of CHANGELOG.md (preferred). Fall back to `git remote get-url origin` and parse the slug from the URL.
2. **Issue tracker.** Look for tracker references in existing CHANGELOG entries, PR templates, contributing docs, and recent commit messages:
   - **GitHub Issues** - links of the form `https://github.com/OWNER/REPO/issues/NNN`, or closing keywords `closes/fixes/resolves #NNN` in commit/PR bodies.
   - **Jira** - task keys of the form `[A-Z]+-[0-9]+` (e.g. `ABC-123`) or links to `*.atlassian.net/browse/...`.
   - **Linear** - keys like `ENG-123` or links to `https://linear.app/...`.
   - **Other trackers** - distinct ID schemes or links in commit/PR bodies.

   For non-GitHub trackers, also detect the tracker base URL and the project key prefix (e.g. `BP`, `ABC`, `ENG`).
3. **Subsystem labels.** Read existing CHANGELOG entries to learn which subsystem prefixes the project already uses (e.g. `API:`, `CLI:`, `Auth:`). If none exist, propose labels that match the project's top-level directory or package layout. The human reviewer will correct any that are wrong.
4. **Entry unit.** Default to one entry per independently meaningful user outcome, following Step 2. Use a broader grouping only when project instructions explicitly require it; multiple tracker links in old bullets are not evidence of such a policy. An explicit user instruction takes precedence.
5. **Bullet order within a category.** Keep a Changelog fixes the order of versions and categories but says nothing about bullets inside a category, so every project has its own convention. Recover it from git rather than guessing: for three or four bullets in the newest released section, run `git log --format='%h %ai %s' -S'<key unique to that bullet>' -- CHANGELOG.md | tail -1` to find the commit that *added* it. Descending timestamps down the section mean newest-first (prepend); ascending mean oldest-first (append). Default to newest-first when the file is new or the signal is mixed - it matches the reverse-chronological rule the file already applies to versions.
6. **Audience.** Identify who consumes the changed capability: application users, operators, API clients, or library developers. Use README usage examples, public documentation, and distribution setup as evidence; existing jargon-heavy entries are not authority for the audience. In mixed products, select the audience for each change. Ask once if this remains inconclusive and affects the wording.
7. **Product surface.** Detect whether the project ships an application, CLI, service, library, or framework from its install and usage documentation. Judge an identifier by its public contract, not by the implementation language or whether readers are technical. Public endpoints, configuration keys, and supported library symbols may matter; private variables, helpers, modules, database columns, and internal error taxonomies do not. Include an exact public name only when readers need it to use or respond to the change. Describe a migration's required action rather than its internal schema mechanics.
