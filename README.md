# Web Batch Download Skill

A reusable agent skill for downloading user-authorized files from paginated websites, preserving meaningful filenames, organizing results, and resuming safely after interruptions.

## What it supports

- Paginated tables and result lists
- Browser-mediated downloads and native save dialogs
- Per-page progress manifests and resumable runs
- Duplicate checks and final folder reconciliation
- Spreadsheet, PDF, and other user-requested file types
- Token-efficient UI operation through batched observations and concise progress state

## Safety behavior

The skill does not bypass CAPTCHAs, MFA, rate limits, browser protections, paywalls, or access controls. It pauses for human verification and honors site cooldowns. Users must have rights to access and download the requested material. Never place passwords, cookies, account identifiers, private URLs, or private browser profiles in a public repository or manifest.

## Install

With the Skills CLI, install the `web-batch-download` skill from the published repository using its owner/repository path and `--skill web-batch-download`. Alternatively, copy this folder into the agent’s supported skills directory. The skill is self-contained; `references/operations.md` is loaded only when detailed operational guidance is needed.

## Use

Ask the agent to download specified files from a paginated site and provide the desired destination and naming/folder rule. Sign in yourself when required. If a CAPTCHA, MFA, or rate-limit challenge appears, complete it yourself or wait for the site’s stated cooldown before asking the agent to resume.

## Privacy and provenance

This project contains generic workflow guidance only. It intentionally excludes task-specific URLs, account details, downloaded datasets, local paths, screenshots, browser profiles, cookies, and private logs.

## Contributing

Improvements are welcome. Keep the skill site-neutral, minimize context and repeated UI calls, and preserve the human-verification, rate-limit, authorization, and data-privacy boundaries. Before proposing a change, describe the use case and include a sanitized example when useful.

## License

MIT. See [LICENSE](LICENSE).
