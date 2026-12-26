![alt XOOPS CMS](https://xoops.org/images/logoXoops4GithubRepository.png)
# [XOOPS](https://xoops.org) Security Policy

**[XOOPS](https://xoops.org)** takes the security of our software products and services seriously, which includes all source code repositories managed through our GitHub organizations.
This documentation provides guidelines and standard procedures regarding maintaining security with our software.

## Supported Versions

For XOOPS core, see the policies of
[XoopsCore27](https://github.com/XOOPS/XoopsCore27/security/policy) and
[XoopsCore25](https://github.com/XOOPS/XoopsCore25/security/policy), which list the
supported release lines and their support periods.

For modules, themes and libraries, only the latest release is supported. Please
upgrade to it before reporting an issue.


## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report (suspected) security vulnerabilities privately through
GitHub Security Advisories: open the affected repository's **Security** tab and
choose **Report a vulnerability**, or go to
`https://github.com/XOOPS/<repository>/security/advisories/new`. You will receive a response from
us within 48 hours. If the issue is confirmed, we will release a patch as soon
as possible depending on complexity, and you'll receive a credit in our changelog.

Please use a descriptive title for your report. After the initial
reply to your report, the security team will endeavor to keep you informed of
the progress being made towards a fix and announcement.

In addition, please include the following information along with your report:

* Your name and affiliation (if any).
* A description of the technical details of the vulnerabilities. It is very
  important to let us know how we can reproduce your findings.
* Type of issue (e.g. buffer overflow, SQL injection, cross-site scripting, etc.)
* Full paths of source file(s) related to the manifestation of the issue
* The location of the affected source code (tag/branch/commit or direct URL)
* Any special configuration required to reproduce the issue
* Step-by-step instructions to reproduce the issue
* Proof-of-concept or exploit code (if possible)
* Impact of the issue, including how an attacker might exploit the issue

This information will help us triage your report more quickly.
