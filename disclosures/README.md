# Disclosures

Public write-ups of vulnerabilities and incidents affecting Enhanced, published once a fix is deployed and the disclosure date agreed under [SECURITY.md](../SECURITY.md#setting-dates) has passed.

## File naming

One Markdown file per disclosure in this folder, named after the date of the incident or report: `YYYY-MM-DD.md`.

After adding a disclosure, re-sign the checksums and tag a release as described under [Publishing](../README.md#publishing).

## Template

Copy this skeleton into the new file and replace each placeholder line.

```markdown
# Incident disclosure YYYY-MM-DD

## Incident Overview
What happened, when, which contracts were involved, and whether user funds were affected.

## Background
How the affected component works, enough to follow the details below.

## Vulnerability Details
Root cause, how it could be or was exploited, and links to the affected code.

## Potential Impact
Funds and users at risk, and the conditions under which the issue was exploitable.

## Fix Implemented
What changed, with links to the fix commits, transactions, or deployments.

## Response Timeline
Dated (UTC) entries from report or detection through fix and publication.

## Lessons Learned
Process, testing, or design changes adopted as a result.

## References
Reports, transactions, commits, and related write-ups.
```
