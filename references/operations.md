# Operations guide

## Compact manifest

Use CSV or JSONL with fields: `page, title, relative_path, status, bytes, note`. Statuses: `pending`, `saved`, `verified`, `skipped-identical`, `blocked-user-action`, `failed`. Keep notes short. Never record credentials, cookies, session IDs, tokenized URLs, personal data, or unrelated page text. Keep enough state to resume without recounting completed items.

## Resume and verification

Read the manifest and inspect the destination before opening or clicking the next item. Treat a browser completion state as verified when the filename and nonzero file size are confirmed. For structured files, compare sheet names, dimensions, and values before deciding same-name files are identical. Preserve an equivalent existing file; replace only when requested and the new version is verified. Save progress after each page or interruption.

## Efficient page loop

Read the page number and result count once. Capture titles and download controls in one pass. Skip rows already verified in the manifest or destination. Download a small predictable batch, verify each result, then update the manifest. Move to the next page only after reconciling the current one. Prefer stable DOM or accessibility labels; use screenshots and coordinates only when needed for native dialogs or inaccessible controls. Reacquire UI state after navigation, page changes, or modals.

## Recovery

For a transient page error, refresh once and verify the collection, page, and intended row before continuing. If it persists, stop and report it. Follow the browser’s download-warning flow; never disable browser-wide protections. If authentication expires, verification is required, or a rate limit appears, stop for the user or honor the stated cooldown. Do not automate around these controls. Ask before guessing an unspecified save location or overwrite decision. Investigate unexpected extensions, zero-byte files, and title mismatches before retrying.

## Final report

Summarize requested scope, verified file count and extensions, destination folders, skipped duplicates, failures, and any required user action. Link the manifest. Claim completion only when every requested row has been reconciled.
