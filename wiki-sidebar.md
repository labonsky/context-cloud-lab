# Wiki.js navigation

**28 December 2026 · Slide-down sidebar and article moves**

- Clicking a section expands or collapses the articles in place. Seven sections contain 27 child links. The Wiki.js guides appear under Applications. Section indexes are reachable from Home. Legacy paths with explicit forwarding pages stay out of the menu.
- All public folders inherit the English root. Leave **In this folder**, parent links, folder menu creation, automatic insertion and storage triggers off. Keep the private and asset menus separate. The laptop helper was retired.
- The [publishing guide](https://labonsky.com/applications/wikijs/github-integration#automatic-navigation) covers setup and recovery. The pre-change backup on the VPS contains navigation settings, menus, inherited IDs, modes and the publisher’s original rules. To restore the hierarchy, pause publishing, restore those settings and menus after reviewing newer changes, and revert the sidebar generation code before resuming.
- A title edit re-sorts the label and preserves the page ID and URL. A filename change or move can assign a new ID.

## Article moves

- [Move the Markdown file](https://labonsky.com/applications/wikijs/github-integration#move-an-article) in a pull request. Keep substantial edits separate. Git must recognize the rename at 80% similarity. Wait for the run and update from `main` before the next move.
- The private repository’s `.github/scripts/redirects.py` maintains native Wiki.js JSON redirects and updates root-relative and same-site links in English Markdown. Check relative paths, labels and index placement separately. Redirects open in the browser and stay out of the sidebar.
- Actions has full history and `contents: write`. After the first pull, the built-in token pushes one generated commit to `main` if needed. The same run pulls again and verifies the destinations and guest navigation. Wiki.js retains read-only Git access.
- To reverse a move, move the article back in a pull request. Deleting a destination retires its generated aliases. Review generated diffs before reverting a deletion. Run `python3 .github/scripts/test_redirects.py` for offline checks, including a return to the original path.
- **Verified** — Wiki PRs #43–47 tested Linux → Networking → Applications on the live site. Chromium opened the final article from both previous URLs. The guest API confirmed direct targets without a chain. Rewritten links preserved queries and fragments. The heading jump worked and a fenced example stayed unchanged. Deletion removed both redirects and both temporary articles. Page content, the seven sections with 27 links and unrelated menus matched the baseline. Guests saw 46 public pages and no private page.

## Actions-only publishing

- Keep Git enabled in **Pull only** mode. **Publish Wiki.js** runs Force Sync on content and publishing changes merged to `main`. If Actions fails, fix the cause and re-run the original job. Manual Force Sync recovers content only.
- Wiki.js 3.12.0 skips scheduled pulls at `0m` but the settings API rejects zero. The [site database override](https://labonsky.com/applications/wikijs/github-integration#disable-scheduled-pulls) covers all remote targets on this site. Only Git is configured. Saving `5m` restores polling. Check the Actions interval warning after upgrades or Storage changes.
- **Verified** — Wiki PRs #30–32 published the updated guides, created a temporary section with an article, then removed both. All three Actions runs reported `0m`. Guests could read both test pages, navigate to the child and return. Both IDs then returned 404. Page content and menus matched the 46-page public baseline. The next five-minute scheduler check completed without a Git fetch.

## Section deletion

- Merge the index and directory removal together. **Publish Wiki.js** forces a pull and handles the leftover index and empty folder.
- The private documentation repository holds `.github/workflows/wiki.yml`, `.github/scripts/publish.py` and `.github/scripts/sidebar.py`. A dedicated Wiki.js account manages storage and has scoped English page rules excluding private content. The additional `manage:navigation` rule applies only to the exact English Home path. Keep the password in the Actions secret. No server timer or global purge is required.
- The folder endpoint is recursive. Avoid concurrent edits to a retiring branch. If a job stops, inspect the source and remaining children, preserve any unexpected content and re-run the original job. A retry checks both the push and current main. To restore tracked files, revert the deletion and verify publication. If the workflow is disabled, use Force Sync after reverting.
- **Verified** — Wiki PRs #33–35 installed the generator, published a temporary section and article and removed both. Chromium confirmed inline expansion, collapse and article navigation. Guest checks found all 46 public pages using the same sidebar. Both test IDs returned 404 and the menu matched the pre-test version. Restoring the temporary index and empty folder reproduced a leftover section. Re-running the deletion job cleared both without another sidebar write. The private and asset menus stayed unchanged. PR #36 published the four updated guides.
