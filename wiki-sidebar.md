# Wiki.js navigation

**28 December 2026 · Slide-down sidebar and article moves**

- Clicking a section expands or collapses the articles in place. Seven sections contain 27 child links. The Wiki.js guides appear under Applications. Section indexes are reachable from Home. Legacy paths with explicit forwarding pages stay out of the menu.
- All public folders inherit the English root. Leave **In this folder**, parent links, folder menu creation, automatic insertion and storage triggers off. Keep the private and asset menus separate. The laptop helper was retired.
- The [publishing guide](https://labonsky.com/applications/wikijs/github-integration#automatic-navigation) covers setup and recovery. The pre-change backup on the VPS contains navigation settings, menus, inherited IDs, modes and the publisher’s original rules. To restore the hierarchy, pause publishing, restore those settings and menus after reviewing newer changes, and revert the sidebar generation code before resuming.
- A title edit re-sorts the label and preserves the page ID and URL. A move can change the Wiki.js page ID. The article UUID stays the same.

## Article indexes

- [Index publishing](https://labonsky.com/applications/wikijs/github-integration#automatic-article-indexes) covers Home, the seven section pages and the Wiki.js guide table. Merge the article change alone. The publisher includes index edits in the same commit as generated IDs, redirects and link repairs.
- Keep the paired `index:` comments. Edit prose, custom tables and other links outside the markers. In the private repository, `.github/scripts/indexes.py` reads each published article’s title and optional description. `.github/indexes.json` retains editorial order, short labels, descriptions and homepage groupings by UUID. New articles need no entry. Keep the ID when moving an article.
- If a marker check fails, restore the original pair and rerun validation. To undo an article change, revert it with the original ID. To retire index generation, pause the publisher and revert the implementation after reviewing later changes to the nine pages. Keep the independent ID and redirect handling.
- **Verified** — Wiki PR #55 added the generator and seven missing homepage links. PRs #56–59 added a temporary Wiki.js guide, changed its title, moved it to Hardware and deleted it. Guest checks covered all nine indexes at each step. Chromium followed the generated links from Home, Applications, the guide table and Hardware. After cleanup all 27 listings, their order, descriptions, grouped links and surrounding content matched the installed baseline.

## Article moves

- Preserve `articleId` and `dateCreated` when you [move or rewrite a page](https://labonsky.com/applications/wikijs/github-integration#move-an-article). Merge moves as soon as they are ready. Each path on `main` is recoverable even if the publisher skips an intermediate revision.
- Actions assigns missing IDs to new pages. Remove the ID when copying a page. Supply a fresh UUID at creation if you need to move the page before its first publication. Read-only PR checks reject duplicate and malformed IDs. Check the original ID yourself when moving to a new path.
- In the private repository, `.github/scripts/redirects.py` matches the last Markdown file deleted at each path to the live article by UUID using first-parent history. It maintains native redirects and updates root-relative and same-site links. Check relative paths, labels, renamed headings and index placement separately.
- Only the push job has `contents: write`. It can add one generated commit per revision and retries against newer `main` if another merge lands during publication. Wiki.js retains read-only Git access. Keep full history and the generated JSON files. No extra service or schedule.
- To reverse a move, move the article back with its ID. Deleting a destination retires its redirects. To roll back the automation, pause publication and revert the implementation after reviewing generated changes. Preserve assigned IDs. Run `python3 -m unittest discover -s .github/scripts` for all 12 offline checks.
- **Migration** — Wiki PR #49 assigned 46 distinct UUIDs. The only Git changes to pages were the 46 new lines. Wiki.js trimmed one trailing newline on three pages. The guest content matched the source.
- **Live checks** — Wiki PRs #50–53 created two temporary pages with automatic IDs, replaced the whole article body and title while moving Linux → Networking, then moved it to Applications six seconds later. The previous detection method saw a deletion and addition. Both publishing jobs passed. The first generated two direct redirects and rewrote links. The second needed no generated changes. Chromium opened both old URLs at the final page. Queries, fragments, reference links and the heading jump passed. The code example stayed unchanged. Deletion removed both redirects and restored the 46-page baseline with seven sections and 27 child links.

## Actions-only publishing

- Keep Git enabled in **Pull only** mode. **Publish Wiki.js** runs Force Sync on content and publishing changes merged to `main`. If Actions fails, fix the cause and re-run the original job. Manual Force Sync recovers content only.
- Wiki.js 3.12.0 skips scheduled pulls at `0m` but the settings API rejects zero. The [site database override](https://labonsky.com/applications/wikijs/github-integration#disable-scheduled-pulls) covers all remote targets on this site. Only Git is configured. Saving `5m` restores polling. Check the Actions interval warning after upgrades or Storage changes.
- **Verified** — Wiki PRs #30–32 published the updated guides, created a temporary section with an article, then removed both. All three Actions runs reported `0m`. Guests could read both test pages, navigate to the child and return. Both IDs then returned 404. Page content and menus matched the 46-page public baseline. The next five-minute scheduler check completed without a Git fetch.

## Section deletion

- Merge the index and directory removal together. **Publish Wiki.js** forces a pull and handles the leftover index and empty folder.
- The private documentation repository holds `.github/workflows/wiki.yml`, `.github/scripts/publish.py` and `.github/scripts/sidebar.py`. A dedicated Wiki.js account manages storage and has scoped English page rules excluding private content. The additional `manage:navigation` rule applies only to the exact English Home path. Keep the password in the Actions secret. No server timer or global purge is required.
- The folder endpoint is recursive. Avoid concurrent edits to a retiring branch. If a job stops, inspect the source and remaining children, preserve any unexpected content and re-run the original job. A retry checks both the push and current main. To restore tracked files, revert the deletion and verify publication. If the workflow is disabled, use Force Sync after reverting.
- **Verified** — Wiki PRs #33–35 installed the generator, published a temporary section and article and removed both. Chromium confirmed inline expansion, collapse and article navigation. Guest checks found all 46 public pages using the same sidebar. Both test IDs returned 404 and the menu matched the pre-test version. Restoring the temporary index and empty folder reproduced a leftover section. Re-running the deletion job cleared both without another sidebar write. The private and asset menus stayed unchanged. PR #36 published the four updated guides.
