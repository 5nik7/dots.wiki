# Wiki maintenance

This checkout contains generated Dots documentation. Edit canonical documents in the main Dots checkout, not generated pages here. `dots wiki path --source` locates that checkout; `dots wiki edit PAGE` opens a page source. Read its AGENTS.md and use the dots-documentation-maintenance and dots-wiki-maintenance skills.

Run `dots wiki build --dry-run`, build, then `dots wiki check`. Preserve unrecognized files and edits; reconcile generated-file drift in the source rather than overwriting it. Keep the sidebar generated from the page manifest. Commit/push only when explicitly requested. `dots git wiki publish` checks the selected content against published source inputs.
