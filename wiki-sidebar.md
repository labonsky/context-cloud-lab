# Wiki.js context

[Shared LAB context](README.md) · [Private wiki repository](https://github.com/labonsky/wiki) · [Publishing guide](https://labonsky.com/applications/wikijs/github-integration) · [MCP access](mcp.md)

## Wiki writing style

**Every new Wiki.js article and every update follows the [descriptive reference style](https://github.com/labonsky/wiki/blob/main/AGENTS.md#descriptive-reference-style) by default.** This covers changes in Git and in Wiki.js, including playbooks, Home, section overviews and generated indexes.

The [four assignment rules](assignments.md) apply to Astra, Codex CLI, Claude Code and Gemini Neon High. A wiki review covers only the requested material. The agents report demonstrated errors, keep missing evidence separate and offer changes only when asked. Articles and review reports use everyday English. Essential technical terms have a short explanation on first use.

Headings name topics. Openings explain the subject directly. The text describes how the system works and why it is configured that way, without directing the reader to the next task. Procedures retain their technical meaning, commands, dependencies, order, warnings, approval requirements and rollback details.

Editorial review covers the changed text, including titles, descriptions, link text, tables, diagrams, captions, navigation labels and generated summaries. Renamed headings retain [all earlier bookmarks](#heading-bookmarks).

### Publication history

[Wiki #121](https://github.com/labonsky/wiki/pull/121) and [#122](https://github.com/labonsky/wiki/pull/122) record the original style and bookmark changes.

### Heading bookmarks

Wiki.js generates the heading ID from the visible title. The [installation page](https://labonsky.com/applications/wikijs/installation#debian-host-configuration) shows how nested spans retain earlier IDs.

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
- The timer is persistent. [Past validation](https://labonsky.com/infrastructure/cloud-lab/operational-validation-2026-12-30#wikijs-database-recovery-and-timer-catch-up) checked catch-up on a test VM only.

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

[Automations](https://labonsky.com/automations) groups related steps by the event or script that starts them. Each entry gives the trigger, effect and source. Manual maintenance, exercises and recovery commands belong in their existing guides. Link there when needed. The publisher generates the article list, Home links and sidebar.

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

- For [publication rollback](https://labonsky.com/applications/wikijs/github-integration#publication-rollback), preserve IDs and review generated and original changes together.
- The [upgrade guide](https://labonsky.com/applications/wikijs/maintenance-troubleshooting#wikijs-upgrades) and [manual backup guide](https://labonsky.com/applications/wikijs/backup-recovery) cover the matching image and database. Preserve later writes and pause editing, the timer and the workflow before restoration. Confirm the site ID and `0m` interval before startup. [Compare with Git](https://labonsky.com/applications/wikijs/backup-recovery#prepublication-comparison) before publication. A dispatch can change both copies.
- The [earlier record](https://github.com/labonsky/context-cloud-lab/blob/98d1207d03cb9a8927d067d93da913d2376707e8b932c3bf05a519d45f011a73/wiki-sidebar.md#maintenance-and-recovery) contains the detailed publication and isolated recovery results.
