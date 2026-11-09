# Enhanced security process

This document describes how to report a vulnerability in Enhanced and how Enhanced handles vulnerability information.

Enhanced follows [A Standard for Responsible Disclosure in Cryptocurrency and Related Software](https://github.com/RD-Crypto-Spec/Responsible-Disclosure#the-standard), called "the standard" below. This document is Enhanced's public commitment to the standard. Where Enhanced does something different, [Deviations from the standard](#deviations-from-the-standard) says so.

Last updated: 2026-11-09.

## Report a vulnerability

Email is the only reporting channel. Enhanced email is not end-to-end encrypted, so the first message carries no vulnerability details.

1. Email [support@enhanced.finance](mailto:support@enhanced.finance) with the subject "Security report". Say that you found a security issue and which product or contract it affects. Do not include any details of the vulnerability.
2. Wait for a reply from Enhanced. If you get no reply within two working days, send the email again. The standard asks you to try three times, two working days apart.
3. After Enhanced replies, send the full report by email within two working days.

Your report should include:

* A description of the vulnerability
* The affected contracts, with addresses or a commit hash
* Steps to reproduce the issue, or a proof of concept
* Your email address and any other way to reach you
* The name you want credited, if you want credit
* A suggested fix, if you have one

## Expected behavior

By reporting to Enhanced under this process, you agree to the standard's [ethical behavior](https://github.com/RD-Crypto-Spec/Responsible-Disclosure#ethical-behavior) rules. In particular:

* Do not use the vulnerability, or the fact that it exists, for trading or any other financial gain.
* Do not attack Enhanced's systems, accounts, domains, or email.
* Do not sell the vulnerability or an exploit.
* Do not disclose the vulnerability publicly before the agreed date.
* Do not break the law, which includes phishing, physical attacks, and denial of service.

Enhanced has no bug bounty program.

## Agree on dates

After you send the full report, Enhanced and you agree on two dates: when the fix ships, and when the details become public. A small fix should go public between 30 and 60 days after the report. A fix that takes more work can take up to 90 days.

Enhanced treats any bug that can cost users their funds as the highest priority. Enhanced tells users when a fix is available.

After the public date, Enhanced publishes a write-up in [disclosures/](disclosures/). If you asked for credit, the write-up names you.

## Neighboring projects

If Enhanced finds or receives a vulnerability that may affect another project, Enhanced contacts that project through its published security contact and follows the standard.

Enhanced's core contracts reuse code from the Gamma options protocol, so a bug in that shared code can affect other projects built on Gamma. Enhanced has no formal disclosure agreements with other projects.

## Deviations from the standard

* **Plain email instead of PGP.** The standard asks for details in a PGP-encrypted email. Enhanced does not publish a PGP key. To limit the risk, the first email has no details, and you send the details only after Enhanced replies.
* **Limited details to partners.** For bugs that let someone steal funds or create value from nothing, Enhanced may leave out full technical details from advance notices to partners before a coordinated release. Enhanced does this only when it is confident those partners are not vulnerable.

## More information

Audit reports and past disclosures are in this repository. The user documentation summarizes this process at [Vulnerability Disclosure Process](https://docs.enhanced.finance/security/vulnerability-disclosure).

## Credits

This document is adapted from [Yearn's security policy](https://github.com/yearn/yearn-security/blob/master/SECURITY.md), which in turn drew on [Grin's security policy](https://github.com/mimblewimble/grin/blob/master/SECURITY.md).
