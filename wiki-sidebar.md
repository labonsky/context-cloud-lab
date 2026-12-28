# Wiki.js navigation

**28 December 2026 · Native navigation and automatic cleanup verified**

- The root links to Home and seven sections. Folder menus list direct children. Local AI has three guides. Applications opens the nested Wiki.js menu with six guides. The old Infrastructure Wiki.js URLs still work and their menu points to current destinations.
- Ten public menu rows were backed up privately on the VPS and changed in two transactions, starting with Local AI and the root. Private and asset menus, page modes and permissions stayed unchanged. Use the original row's `items` for recovery after checking for newer changes. Clear a formerly empty menu. Reconcile later additions after rollback.
- Guest API checks covered all public page IDs, inherited menu IDs, submenu destinations and parent routes. The private page returned 404. The installed Wiki.js rule evaluator confirmed Users access to private content. No signed-in browser session was used.
- Keep folder creation, storage triggers, **Add New Pages to Direct Parent Menu** and **Smart Sort** enabled. Never run the retired laptop helper. Follow the [publishing guide](https://labonsky.com/applications/wikijs/github-integration).
- Moves and title changes remain untested. Automatic insertion may expose a restricted title. Check guest visibility independently of page permissions.

## Actions-only publishing

- Keep Git enabled in **Pull only** mode. **Publish Wiki.js** runs Force Sync on content and publishing changes merged to `main`. If Actions fails, fix the cause and re-run the original job. Manual Force Sync recovers content only.
- Wiki.js 3.12.0 skips scheduled pulls at `0m` but the settings API rejects zero. The [site database override](https://labonsky.com/applications/wikijs/github-integration#disable-scheduled-pulls) covers all remote targets on this site. Only Git is configured. Saving `5m` restores polling. Check the Actions interval warning after upgrades or Storage changes.
- **Verified** — Wiki PRs #30–32 published the updated guides, created a temporary section with an article, then removed both. All three Actions runs reported `0m`. Guests could read both test pages, navigate to the child and return. Both IDs then returned 404. Page content and menus matched the 46-page public baseline. The next five-minute scheduler check completed without a Git fetch.

## Section deletion

- Merge the index and directory removal together. **Publish Wiki.js** forces a pull and handles the leftover index and empty folder.
- The private documentation repository holds `.github/workflows/wiki.yml` and `.github/scripts/publish.py`. A dedicated Wiki.js account manages storage and has scoped English page rules excluding private content. Keep its password in the Actions secret. No server timer or global purge is required.
- The folder endpoint is recursive. Avoid concurrent edits to a retiring branch. If a job stops, inspect the source and remaining children, preserve any unexpected content and re-run the original job. A retry checks both the push and current main. To restore tracked files, revert the deletion and verify publication. If the workflow is disabled, use Force Sync after reverting.
- **Verified** — PRs #25–29 installed the workflow, created a disposable section and article, removed them and updated the guides. Native sync removed both pages in the first run. Restoring just the temporary index and empty folder reproduced the old failure. The Actions retry removed both and verified the parent menu. A repeat with nothing left made no deletions. The final guest checks found 46 public pages and both deleted IDs returned 404. Other menus and unrelated page content were unchanged.
