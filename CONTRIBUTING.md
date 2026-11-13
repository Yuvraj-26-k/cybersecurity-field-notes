# Contributing

Keep entries accurate, reproducible, attributed and safe to publish. Submit
small pull requests with a clear title and a description of what was verified.

## Before writing

Choose the primary platform or topic folder and copy a relevant template.
Document authorization, environment, versions, observation dates and references.
Use relative links between files and lowercase descriptive filenames for entries.
Cross-link a writeup from other indexes instead of maintaining duplicate copies.

## Technical standard

Separate observed behavior, interpretation and uncertainty. Explain why each
step was taken, not just a list of commands. Include remediation and retesting.
Do not claim a CVE discovery, bounty, certification or impact without evidence.
Do not present public-CVE reproduction as original research. Credit original
authors and identify adaptations; AI assistance does not replace verification.

## Public-content review

Do not open a public PR with confidential material, even as a draft. Before
submission, inspect text, screenshots, logs, attachments, terminal prompts,
repository diffs and staged files for:

- CTF flags, answers restricted by platform/event rules, or active challenge details.
- Tokens, passwords, session cookies, keys and authenticated request headers.
- Client names, private endpoints, personal information or private-program details.
- Undisclosed findings and material that lacks explicit publication permission.

Replace sensitive evidence with `[REDACTED]` and synthetic examples. Do not
copy flags into commit messages or branch names. A deleted secret remains in
Git history: if an exposure occurs, stop publication and notify the maintainer
privately so the affected credential and history can be assessed.

## Submission checklist

- [ ] Publication is allowed by the environment owner and applicable platform/program.
- [ ] No secrets, flags, client data or undisclosed vulnerability information remains.
- [ ] Claims match evidence; versions, limitations and failed hypotheses are documented.
- [ ] Remediation and retest steps are included where applicable.
- [ ] Links resolve, code fences render and screenshots are relevant and redacted.
- [ ] The directory README links to the entry and references credit original sources.

This repository currently contains templates and indexes only. No scripts are
executed by the documentation and no contributor history has been imported.
