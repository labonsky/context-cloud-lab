# Wiki.js navigation

**28 December 2026 · Native navigation migrated**

- The root links to Home and seven sections. Folder menus list direct children. Local AI has three guides. Applications opens the nested Wiki.js menu with six guides. The old Infrastructure Wiki.js URLs still work and their menu points to current destinations.
- Ten public menu rows were backed up privately on the VPS and changed in two transactions, starting with Local AI and the root. Private and asset menus, page modes and permissions stayed unchanged. Use the original row's `items` for recovery after checking for newer changes. Clear a formerly empty menu. Reconcile later additions after rollback.
- Guest API checks covered all public page IDs, inherited menu IDs, submenu destinations and parent routes. The private page returned 404. The installed Wiki.js rule evaluator confirmed Users access to private content. No signed-in browser session was used.
- Keep folder creation, storage triggers, **Add New Pages to Direct Parent Menu** and **Smart Sort** enabled. Never run the retired laptop helper. Follow the [publishing guide](https://labonsky.com/applications/wikijs/github-integration).
- PRs #22 and #23 tested creation and deletion. The article and link disappeared automatically. The section page, empty folder and root item needed manual cleanup. Check File Manager after deleting a section. No test folder remains.
- Moves and title changes remain untested. Automatic insertion may expose a restricted title. Check guest visibility independently of page permissions.
