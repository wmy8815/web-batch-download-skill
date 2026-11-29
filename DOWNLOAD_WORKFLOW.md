# Generic batch-download workflow record

This record captures reusable lessons from a multi-session paginated-download task. Site, publication, account, filenames specific to the source, and local machine details have been deliberately omitted.

## Reusable workflow

1. Start in the user-selected, authenticated browser session and verify the target collection, year/category, and page before interacting.
2. Use the table’s direct download control when available. Native save dialogs may propose opaque/generated names; replace them with the exact visible table title plus the extension shown by the site, and choose the requested year/category folder.
3. After saving, inspect the browser download status. If a download is blocked by a browser warning, follow the user’s explicit source-specific authorization when present; never weaken global browser security. Verify completion before advancing.
4. Process pages in order with a compact manifest, marking only verified files complete. Reconcile gaps from the manifest and destination folder rather than repeating a full download run.
5. If a normal page shows a transient request error, refresh once and verify the collection, page, and row before continuing. If the error persists, stop and record it.
6. If the site presents a CAPTCHA, puzzle, MFA, or human-verification prompt, stop and hand that step to the user. If the site signals excessive requests, stop and honor its cooldown. Do not automate around either control.
7. If duplicate filenames occur, compare file content before deciding whether to keep or replace. Record the decision.
8. Finish by comparing the manifest with each destination folder; report counts, missing items, duplicates, failed downloads, and items requiring user action.

## Efficiency lessons

- A single page inventory followed by a single page reconciliation reduces repeated UI observation and token use.
- Store progress in a minimal manifest (`page`, `title`, `relative_path`, `status`, `note`) rather than narrating each click or re-reading completed pages.
- Batch deterministic UI actions, then inspect the resulting state once. Re-read the interface after navigation, modal dialogs, or changed pagination before using stale element references.
- Use direct downloads over opening each file in a separate tab when the page offers a clear download icon.
- Keep recovery bounded: one refresh for an ordinary transient page error, then stop if it remains. Never use repeated retries to work around service limits.

## Privacy and release note

This is a generic template. It contains no credentials, site names, exact source URLs, source-specific publication titles, personal account identifiers, private download paths, browser state, or downloaded data. Add task-specific details only in a private, local manifest that is not committed to a public repository.
