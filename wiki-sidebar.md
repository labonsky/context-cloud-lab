# Wiki.js context

[Shared LAB context](README.md) · [Private wiki repository](https://github.com/labonsky/wiki) · [Publishing guide](https://labonsky.com/applications/wikijs/github-integration) · [MCP access](mcp.md)

## Wiki writing style

**Every new Wiki.js article and every update follows the [descriptive reference style](https://github.com/labonsky/wiki/blob/main/AGENTS.md#descriptive-reference-style) by default.** This covers changes in Git and in Wiki.js, including playbooks, Home, section overviews and generated indexes.

The [four assignment rules](assignments.md) apply to Astra, Codex CLI, Claude Code and Gemini Neon High. A wiki review covers only the requested material. The agents report demonstrated errors, keep missing evidence separate and offer changes only when asked. Articles and review reports use everyday English. Essential technical terms have a short explanation on first use.

Headings name topics. Openings explain the subject directly. The text describes how the system works and why it is configured that way, without directing the reader to the next task. Procedures retain their technical meaning, commands, dependencies, order, warnings, approval requirements and rollback details.

Editorial review covers the changed text, including titles, descriptions, link text, tables, diagrams, captions, navigation labels and generated summaries. Renamed headings retain [all earlier bookmarks](#heading-bookmarks).

### Publication history

[Wiki #121](https://github.com/labonsky/wiki/pull/121) applied the style across the public site on 30 December 2026. The [publication](https://github.com/labonsky/wiki/actions/runs/52760912884) passed 71 tests. Signed-out checks matched all 58 Markdown pages, 17 indexes, 17 redirect records, five attachments, 47 menu links and 281 internal links. The 80 public item identities and timestamps matched the receipt. The Git trees, VPS checkout and storage cursor agreed.

### Heading bookmarks

Wiki.js generates a heading ID from the visible title. The rewrite retained all 243 existing fragments, including 179 renamed headings. For example, [the old Models bookmark](https://labonsky.com/local-ai#choose-a-model) and [the current one](https://labonsky.com/local-ai#models) lead to the same section.

[Wiki #122](https://github.com/labonsky/wiki/pull/122) refined the wording on 20 pages and changed nine more headings. After [publication](https://github.com/labonsky/wiki/actions/runs/52762982198), a signed-out browser verified all 188 earlier heading IDs across 33 pages. On the [installation page](https://labonsky.com/applications/wikijs/installation#debian-host-configuration), nested spans preserve both `#1-prepare-debian` and `#1-debian-host` under `#debian-host-configuration`.

- A renamed heading wraps its text in an inline span carrying the old ID, as in `## <span id="choose-a-model" style="scroll-margin-top: inherit">Models</span>`. Later renames retain older aliases as well. IDs must remain unique within each page.
- Internal article links use the current fragment. The guest render, table of contents and browser landing position confirm the result. Existing redirects and the theme still handle moved page paths.
- Rollback covers the article sources, index settings, generator and its test together through a PR. Later work and any subsequently shared bookmarks need separate review.

## Documentation workflow

1. Inspect the current `main` source, the live article and recent **Publish Wiki.js** runs. Look for pending edits on either side. Use GitHub for repository work and MCP on the Hetzner VPS for the installation and timer.
2. For Git changes, branch from `main`, edit the relevant English Markdown or attachment and review the diff. The public tree is `en/`. Preserve front matter, use UTC for `date` and keep `articleId` and `dateCreated` on moves. Keep Home published. Exclude credentials, private content, operational state and drafts.
3. Run `python3 -m unittest discover -s .github/scripts` and `python3 .github/scripts/redirects.py` from the wiki checkout when testing locally. The read-only PR validation covers English content, index settings, scripts and the workflow. It runs the publisher's own checks on committed Markdown and supported attachments. Write `tags` as a single-line JSON array. Start the article body without a BOM and leave its first nonblank line unindented because Wiki.js 3.13.0 trims it. A code fence may come first. Review the checks before squash-merging.
4. Verify the merged changes and the actual publication. Changes to `systemd/` or the injected sidebar theme require separate deployment on the VPS or site. A merge alone leaves the installed version unchanged.

## Two-way synchronization

- Both Wiki.js and Git can supply changes. The publisher compares the latest `main` tree, guest-visible content and the last verified revision in `wiki-live:.wiki-sync.json`. Actions can add commits to `main` after a merge.
- [Wiki #107](https://github.com/labonsky/wiki/pull/107) records the verified Wiki.js update time for each public item by hashed identity. The publisher blocks exports of changed content with an older, equal or unreadable time for that identity. Newer timestamps alone cannot establish that restored data is correct.
- Only the publisher writes `wiki-live`. Never delete or reset it, edit its receipt manually or use the retired laptop helper. Keep both Git branches with the database backup.
- Preserve the $0 Actions overage budget with usage blocking enabled. Sync can pause when included compute runs out. Relevant pushes, the [VPS timer](#hourly-verification) and manual dispatch on `main` all reconcile both directions.
- Avoid saving during import. A last-minute save can race the pull. For [conflicts](https://labonsky.com/applications/wikijs/github-integration#resolve-a-conflict), preserve both versions and attachment bytes, compare them with the recorded base and reconcile the affected paths. Asset moves against deleted paths must agree on destination and bytes. Never publish restricted content or force a sync to clear a failure.

## Actions-only publishing

- Check the **publish** job for the intended revision. A successful PR validation only tests the source. When a run is needed, dispatch **Publish Wiki.js** on `main` after checking for an existing run. Idle runs may create no commit.
- Compare the current `en/` trees on `main` and `wiki-live`. Their branch tips differ. Verify the receipt and, when diagnosing sync, match the VPS checkout and storage cursor to `wiki-live`. Do not print authenticated remote URLs.
- Check the changed text in the signed-out rendered page, test affected file bytes, links, redirects and navigation. An HTTP 200 response for the site shell alone is insufficient. Guest API responses include `render`. Use the source or an authorized editor view for raw Markdown.
- Keep Git enabled on `wiki-live` in **Pull only** mode with native pulls at `0m`. Recheck the [scheduler override](https://labonsky.com/applications/wikijs/github-integration#disable-scheduled-pulls) after upgrades or storage changes. Follow [partial import recovery](https://labonsky.com/applications/wikijs/github-integration#recover-a-partial-import) if publication stops.

## Hourly verification

- The Hetzner VPS runs `wiki-dispatch.timer` at minute 30 UTC each hour. GitHub cron is off. Check [timer and journal records](https://labonsky.com/applications/wikijs/github-integration#check-the-hourly-schedule) against the first publish attempt for each run ID. Timer and manual events both appear as `workflow_dispatch`. Check for an accepted run before retrying a timeout.
- The timer was active and enabled on 29 December 2026. The [30 December validation](https://labonsky.com/infrastructure/cloud-lab/operational-validation-2026-12-30#wikijs-database-recovery-and-timer-catch-up) confirmed that all 24 hourly runs from 29 December 10:30 through 30 December 09:30 UTC succeeded on the first attempt.
- A test VM was off at 08:30 UTC. A copy of the timer ran once about 124 seconds after boot to make up for the missed run. Its local target published nothing. The production VPS stayed up, so catch-up after a reboot there remains untested.
- The separate one-time ChatGPT audit of those 24 slots was paused when checked. Verify its status independently.
- Rotate the host-encrypted dispatch credential before **28 December 2027 at 23:00 UTC**. [Installation, rotation and rollback](https://labonsky.com/applications/wikijs/github-integration#install-the-hourly-timer) use the three files under `systemd/`. Stopping the timer alone leaves push and manual publication active.

## Wiki.js navigation

- Keep public folders inheriting the English root. Leave the separate folder panel, parent links, folder menu creation, automatic insertion and storage triggers off. Keep private and asset menus separate.
- The publisher verifies the full guest page set and source before rebuilding the [shared menu](https://labonsky.com/applications/wikijs/github-integration#automatic-navigation). Keep the publishing account scoped to the intended English content and store its password in Actions secrets. Its navigation permission is restricted to English Home.

### Article moves

- [Move a page](https://labonsky.com/applications/wikijs/github-integration#move-an-article) with its original UUID and creation date. A Wiki.js page ID can change. Omit the original UUID on copies. Actions fills missing IDs. Assign a fresh UUID before an immediate move of a new page.
- Keep full Git history and generated JSON. The publisher maintains direct redirects and rewrites same-site links. The first pull clears an old Markdown page and the second installs its redirect. Watch the publish run through both pulls. Test old addresses in a signed-out browser, including real heading fragments. Review labels, relative links and links in other repositories separately.

### Article indexes

- The publisher reads `.github/indexes.json` from `main`. [Wiki #124](https://github.com/labonsky/wiki/pull/124) removed the unused copy from `wiki-live`. The [cleanup run](https://github.com/labonsky/wiki/actions/runs/52766463829) changed only that file and synchronized the VPS without changing `en/` or the receipt. The [next run](https://github.com/labonsky/wiki/actions/runs/52766624688) verified all 80 public items and 17 indexes without another commit.
- Edit prose outside paired `sections` and `index:` markers. Merge the source change and let [index generation](https://labonsky.com/applications/wikijs/github-integration#automatic-article-indexes) update Home and overviews. Home shows linked section headings and only their first level of links. Keep descriptions and nested lists on the overview pages. Preserve UUIDs, order, custom labels and hidden entries in `.github/indexes.json`.

### Section discovery

- [Add a section](https://labonsky.com/applications/wikijs/github-integration#add-or-rename-a-section) with its overview and at least one child. Change the overview title to rename a label. For a path change, move the overview and directory together with their IDs intact.

[Automations](https://labonsky.com/automations) is a top-level section. [Wiki #146](https://github.com/labonsky/wiki/pull/146) added the overview and nine articles covering the LAB repositories and wiki publisher. Each entry describes its trigger and effect and links to the reviewed source revision. The publisher generates the article list, Home links and sidebar.

[Playbooks](https://labonsky.com/playbooks) is a top-level section. [Wiki #114](https://github.com/labonsky/wiki/pull/114) moved the [Work Commissioning Playbook](https://labonsky.com/playbooks/work-commissioning-playbook) out of Cloud Lab. After [publication](https://github.com/labonsky/wiki/actions/runs/52749711112), signed-out desktop and mobile checks confirmed one sidebar entry. [Wiki #115](https://github.com/labonsky/wiki/pull/115) restored query strings and heading fragments on old playbook links, including the `/en/` form. Signed-out desktop and mobile checks confirmed the heading was visible and Back and Forward worked. Both `/infrastructure/cloud-lab/operations-playbook` and `/playbooks/operations-playbook` now point directly to `/playbooks/work-commissioning-playbook`. Check both with and without `/en/`, including a query and a heading.

### Nested sections

- [Nested overviews](https://labonsky.com/applications/wikijs/github-integration#nested-sections) group descendants under their nearest listed overview. A missing overview passes its articles up one level. Check Home, parent pages and the moved subtree. A truncated API tree must stop cleanup.
- Networking groups **Private Access** and **Public Access**. Infrastructure lists **Nodes**, **Unraid NAS**, **Cloud Lab** and **VPS Hosting** at the same level. Hardware groups the IEC guides under **Connectors**.
- [Nodes](https://labonsky.com/infrastructure/nodes) covers the host inventory, management connections and guest networks. The separate [Unraid NAS](https://labonsky.com/infrastructure/nas) article describes the initial transfer through Warm and per-download verification on Cold. The [model library](https://labonsky.com/local-ai/model-library#model-locations) describes LAB and Warm availability. Cold verification runs separately during managed downloads.
- Under Local AI, keep **Model library** directly accessible. Use [Inference Engines](https://labonsky.com/local-ai/inference-engines) for Basalt and [Benchmarks](https://labonsky.com/local-ai/benchmarks) for the comparison, test environment and model reports. Preserve the existing Local AI heading links.

### Recursive sidebar menus

- The shared menu comes from Actions. Wiki.js groups links using the reviewed `.github/theme/sidebar.html` block in **Body HTML Injection**. Back up the installed block before replacing it. The theme shades open buttons and nested panels by depth. The theme preserves the query string and heading on the first automatic redirect when a page moves one level deeper in its section with the same slug. It also preserves bookmarks for the [Unraid NAS](https://labonsky.com/infrastructure/nas), the [Work Commissioning Playbook](https://labonsky.com/playbooks/work-commissioning-playbook) and the [30 December 2026 Operational Validation report](https://labonsky.com/infrastructure/cloud-lab/operational-validation-2026-12-30), with or without the English `/en/` prefix on the old address. Keep `?redirect=no` available for inspection. After theme changes or upgrades, test [expansion, direct loads and navigation](https://labonsky.com/applications/wikijs/github-integration#recursive-sidebar-menus) signed out. Restore the saved block to undo a change. Removing only the marked `lab:recursive-sidebar` block restores the native menu and removes bookmark handling.

### Section deletion

- Confirm the intended scope. Deleting only the overview retains its children. Retire a complete section by removing its overview and directory together. Avoid concurrent edits. The folder endpoint is recursive. Preserve unexpected contents, keep both emptiness checks and check mixed sections deepest first against each page’s previous redirect or Markdown source.
- Wiki.js page deletions require matching recycle-bin entries. Attachment removals must disappear from both listings. More than five attachment removals in a Wiki.js batch stop for review. Review old paths and redirects after cleanup.

## Maintenance and recovery

- For [rollback](https://labonsky.com/applications/wikijs/github-integration#roll-back-a-change), review original and generated changes together. Reverse moves with the same IDs or revert the affected changes through a PR. Verify both sources and the guest result.
- For a [database restore](https://labonsky.com/applications/wikijs/backup-recovery#restore-for-real), pause editing, the timer and the workflow. Stage the dump in a clean database. Keep the prior database and matching application image. Before starting Wiki.js after a restore or reversal, verify the site ID. Disable scheduled pulls using the observed interval and confirm the result is `0m`. [Compare the restored content](https://labonsky.com/applications/wikijs/backup-recovery#compare-before-publishing) with Git before resuming. Never dispatch the publisher as a preview. An isolated PostgreSQL 18 exercise on 29 December 2026 verified the 3.12.0 → 3.13.0 migration, rollback and reversal with synthetic data.
- Before a [Wiki.js upgrade](https://labonsky.com/applications/wikijs/maintenance-troubleshooting#update-wikijs), verify the backup restores independently. [Recovery](https://labonsky.com/applications/wikijs/maintenance-troubleshooting#roll-back-wikijs) requires the matching database and image. A successful rollback ends after verification. Reverse the database swap only to abandon the rollback after the swap, and retain any later writes first. [Compose](https://labonsky.com/infrastructure/vps-hosting/docker-compose) uses SHA-256 for fresh Git checkouts.
- On 30 December 2026, [wiki #109](https://github.com/labonsky/wiki/pull/109) and [its publication](https://github.com/labonsky/wiki/actions/runs/52643763952) passed with 71 unit tests and 16 indexes. Independent checks matched 73 identities and timestamps, 54 article bodies, 14 redirect targets, five attachment files, 43 navigation entries, the theme, storage cursor, VPS checkout and verified base. Signed-out checks passed for 267 rendered links, eight updated pages in Chromium, 14 old bookmarks with query strings and fragments, keyboard controls and navigation. Database restore, reversal and interval cases were tested only with synthetic data on an isolated PostgreSQL 18 instance. No live restore was performed.
- On 29 December 2026, [synchronization](https://github.com/labonsky/wiki/actions/runs/52573156868) preserved the edited Wiki.js title before [wiki #105](https://github.com/labonsky/wiki/pull/105) updated five LAB guides. After [publication](https://github.com/labonsky/wiki/actions/runs/52575007849), all 54 article bodies, 14 redirect targets, five assets, the theme and guest menu matched Git. The five updates rendered publicly. Checked 236 internal links, the publication receipt, VPS checkout and storage cursor.
- On 29 December 2026, [wiki #104](https://github.com/labonsky/wiki/pull/104) and [its publication](https://github.com/labonsky/wiki/actions/runs/52539736264) moved 14 articles and added seven overviews on Wiki.js 3.13.0. Verified 54 Markdown pages, 14 direct redirects, five attachments, 16 indexes and the guest menu. The Git trees, receipt, VPS checkout and storage cursor agreed.
- Verified the installed theme against Git. Signed-out Chromium followed all 14 old URLs and landed on the original Basalt and virtualization headings. Checked the 22 Home links, expanded folder shading, keyboard controls, Back and Forward. Also verified the mobile drawer with touch input at a width of 390 pixels. See the [earlier verification record](https://github.com/labonsky/context-cloud-lab/blob/785c199298fac88e6a8f50800f36e68acc9f09b85db064448589f12e898f2abf/wiki-sidebar.md) for run IDs, rollback tests, navigation fixtures and known limitations.
