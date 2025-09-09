# Security Policies

This document outlines the security procedures and general policies for the Express project. The Express team and community take all security bugs in Express seriously, and we appreciate your efforts to improve its security through responsible disclosure.

## Reporting a Vulnerability

If you discover a security vulnerability, please report it by emailing `express-security@lists.openjsf.org`. 

To ensure a timely response, please include the entire report within the body of the email, rather than as a link or attachment.

The lead maintainer will acknowledge your email within 48 hours and will send a more detailed response within another 48 hours, outlining the next steps. The security team will keep you informed of the progress toward a fix and a full announcement.

**Note:** For security bugs in third-party modules, please report them directly to the person or team maintaining that module.

### Pre-release Versions

Alpha and Beta releases are unstable and **not suitable for production use**. While vulnerabilities found in pre-releases should be reported following the same procedure, due to the unstable nature of the branch, it is not guaranteed that any fixes will be released in the next pre-release.

## Disclosure Policy

When the security team receives a security bug report, a primary handler is assigned to coordinate the fix and release process. This process involves the following steps:

1.  **Confirmation**: Confirm the problem and determine the affected versions.
2.  **Audit**: Audit the codebase to find any potential similar problems.
3.  **Fixes**: Prepare fixes for all releases that are still under maintenance. These fixes will be released to npm as quickly as possible.

## The Express Threat Model

We are currently working on a new version of the security model. The most up-to-date version can be found in the [Express Security WG repository on GitHub](https://github.com/expressjs/security-wg/blob/main/docs/ThreatModel.md).

## Comments on this Policy

If you have suggestions on how this process could be improved, please feel free to submit a pull request with your proposed changes.