# Wiki.js sidebar automation

**Pending · 28 December 2026 · Research and design only**

Make the sidebar follow published documentation automatically. Adding a section or adding, moving, renaming or deleting a page should require no separate navigation work.

## Reproduce the gap

The [homepage](https://labonsky.com/) links to [Local AI](https://labonsky.com/local-ai) and its three guides. At the last guest check, the sidebar still listed six sections and omitted Local AI. Use this example to verify the proposed design.

## Next session

- Read the [current publishing and sidebar guide](https://labonsky.com/applications/wikijs/github-integration#refresh-the-sidebar). Article updates are automatic. Navigation updates are manual.
- Research available approaches independently. Favor simplicity, reliability, security and maintainability. Routine changes must work without a laptop or manual steps.
- Preserve the existing navigation hierarchy and permissions. Verify that private, restricted, draft and unpublished pages never appear in guest navigation, even by title.
- Recommend the best approach, explain the trade-offs and provide an implementation and verification plan. Discuss the architecture with the owner before making changes.
