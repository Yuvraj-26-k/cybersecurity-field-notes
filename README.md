# Cybersecurity Field Notes

**Study notes, authorized lab writeups, and security research methodology.**

Maintained by [Yuvraj Singh](https://github.com/Yuvraj-26-k), a Computer Science
(AI & ML) student exploring penetration testing, web and network security,
Linux, and Python security automation.

This repository is a learning workspace, not a claim of professional testing
experience or published vulnerability discoveries. The initial version provides
organization, contribution rules and reusable templates. **No completed CTF
writeups, original vulnerability findings or pentest reports are published yet.**

## Explore

| Area | Contents |
| --- | --- |
| [CTFs](CTFs/README.md) | Platform-specific authorized lab writeups |
| [Writeups](Writeups/README.md) | Topic-based explanations and lab walkthroughs |
| [Vulnerability research](Vulnerability-Research/README.md) | Public-CVE lab research and authorized experiments |
| [Bug bounty](Bug-Bounty/README.md) | Scope, methodology and disclosure-eligible learning notes |
| [Core notes](Notes/README.md) | Networking, Linux, OWASP and reconnaissance |
| [Tools and scripts](Tools-and-Scripts/README.md) | Reviewed learning utilities; none imported yet |
| [Templates](Templates/README.md) | CTF, vulnerability and pentest report templates |

## Use a template

```sh
git clone https://github.com/Yuvraj-26-k/cybersecurity-field-notes.git
cd cybersecurity-field-notes
```

Copy a template into the appropriate topic/platform directory. Give the entry a
descriptive filename, replace placeholders, and add its link to that directory's
README. Templates are Markdown; no dependencies or installation are required.
Keep unapproved findings in a separate private workspace, not a public draft PR.

## What a useful entry explains

1. Authorized scope, environment and the question being investigated.
2. Enumeration and observations, with commands and relevant versions.
3. Why each next step follows from the evidence, including failed hypotheses.
4. Minimal reproducible lab evidence and supported impact.
5. Root cause, remediation, retest and limitations.
6. References, attribution and publication eligibility.

## Publication boundaries

- Test only systems you own or have explicit permission to assess.
- Check the current platform, event or program's publication rules before
  sharing a walkthrough. Private programs require separate disclosure permission.
- Never include flags, passwords, tokens, cookies, private targets, client
  information, personal data or undisclosed vulnerabilities.
- Use synthetic identities and reserved examples such as `example.com` and
  `192.0.2.10`; replace sensitive evidence with `[REDACTED]`.
- Distinguish lab reproduction of a public CVE from an original discovery.
  Templates and study notes are not certifications or proof of a finding.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a public contribution.
No existing repositories or notes have been migrated into this initial version.

## Incident triage worksheet

- Record the alert source, time in UTC, affected asset, and the reason the alert fired.
- Preserve the original event reference. Record facts, hypotheses, and unanswered questions separately.
- Build a timeline from trusted sources and document any clock offsets.
- For each containment action, record its owner, approval, expected impact, and rollback.
- Close with the outcome, evidence reviewed, and one follow-up detection or prevention improvement.
