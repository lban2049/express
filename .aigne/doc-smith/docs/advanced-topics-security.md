# Security

The Express team and community take all security bugs in Express seriously. This document outlines the security procedures and general policies for the project, including how to report a vulnerability and what to expect from our disclosure process.

## Reporting a Vulnerability

We appreciate your efforts to improve the security of Express through responsible disclosure. To ensure your report is handled promptly and effectively, please follow these guidelines.

Report security bugs by emailing `express-security@lists.openjsf.org`.

To ensure a timely response, please include the entire report within the body of the email, rather than linking to an external resource or using an attachment.

The lead maintainer will acknowledge your email within 48 hours and will send a more detailed response within another 48 hours, outlining the next steps. The security team will keep you informed of the progress toward a fix and public announcement.

For security bugs found in third-party modules, please report them directly to the person or team maintaining that module.

## Disclosure Policy

When the security team receives a security bug report, it is assigned to a primary handler who coordinates the fix and release process. This process involves the following steps:

1.  **Confirmation**: Confirm the problem and determine the affected versions.
2.  **Audit**: Audit the codebase to find any potentially similar problems.
3.  **Fixes**: Prepare fixes for all releases that are still under maintenance. These fixes will be released as quickly as possible to npm.

## The Express Threat Model

We are currently working on a new version of the security model. The most updated version can be found on GitHub.

<x-card data-title="Express Threat Model" data-icon="lucide:shield-alert" data-href="https://github.com/expressjs/security-wg/blob/main/docs/ThreatModel.md" data-cta="View on GitHub">
  Access the latest threat model documentation to understand our security approach.
</x-card>

## Pre-release Versions

Alpha and Beta releases are unstable and are **not suitable for production use**. Vulnerabilities found in pre-releases should be reported according to the standard procedure outlined above. However, due to the unstable nature of development branches, it is not guaranteed that any fixes will be included in the next pre-release.

## Comments on this Policy

If you have suggestions on how this process could be improved, we welcome your input. Please submit a pull request to our repository with your proposed changes.