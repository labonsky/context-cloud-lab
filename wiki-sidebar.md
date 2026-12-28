# Wiki.js navigation

**28 December 2026 · Native automation enabled · One-time migration pending**

Under **Administration → Navigation → Configuration**, we enabled **Add New Pages to Direct Parent Menu** with **Smart Sort**. Folder menu creation and storage triggers were already enabled. Wiki.js updates each direct parent menu independently. It leaves existing copies of the old sidebar in place.

## Scheduled Git sync test

Private documentation repository PRs #22 and #23 were squash-merged. Both test files are absent from `main`.

- **Creation passed.** The next pull published the temporary section and article. As a guest, we opened the section from the root menu and saw the article and **Go back**. The Linux and Wiki.js article menus stayed unchanged.
- **Deletion partially passed.** Git removed both files. Wiki.js removed the article and its link but retained the section page, empty folder and root entry.
- **Cleanup verified.** After manual removal in File Manager, both page IDs returned 404, the test section disappeared and the guest listing returned to 45 pages.
- Moves, title changes and restricted-page behavior remain untested. Automatic insertion previously exposed draft titles. The owner accepts title visibility. Keep page permissions unchanged.

## One-time migration

- Back up each affected menu using **Edit → ⋮ → Export**. Keep exports local. Leave private and unrelated menus alone.
- Start with [Local AI](https://labonsky.com/local-ai). Its folder menu was empty and the root menu omitted it. Add links to Basalt, DeepSeek and Mistral in that menu. Add a **Menu** item at the root targeting the folder with its section page link enabled.
- Verify as a guest before continuing. Replace duplicated public sidebars with menus for each folder’s immediate pages and subfolders. Use **Menu** items for subfolders and **Link** items for articles. Keep Home and the seven sections at the root.
- Check every section from the homepage, nested Wiki.js guides, **Go back**, guest access and authorized access. Check for leftover folders after section deletions.
- Update the [publishing guide](https://labonsky.com/applications/wikijs/github-integration) and access-control notes after verification. The old laptop helper would overwrite the new structure.
- To roll back, import the saved JSON into each changed menu, replace its items and save. Clear any previously empty menu changed during migration.
