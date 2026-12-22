
# ContextGate for Jira — Official Support

**Verify context. Unlock confidence.**

[![Platform](https://img.shields.io/badge/Platform-Atlassian%20Forge-0052CC)](https://developer.atlassian.com/platform/forge/)
[![Jira](https://img.shields.io/badge/Jira-Cloud-0052CC)](https://www.atlassian.com/software/jira)
[![Confluence](https://img.shields.io/badge/Confluence-Cloud-1868DB)](https://www.atlassian.com/software/confluence)
[![Rovo](https://img.shields.io/badge/Rovo-Integrated-6554C0)](https://www.atlassian.com/software/rovo)

Welcome to the official support centre for **ContextGate for Jira**.

## About ContextGate

**Assigned doesn't mean ready.**

ContextGate helps software teams identify hidden access blockers in Jira work items before they disrupt execution.

Built natively on Atlassian Forge, ContextGate verifies whether an assignee can access discovered, supported Jira and Confluence resources, provides governed access-request workflows, and enables AI-assisted readiness triage through Atlassian Rovo.

### Key capabilities

- **Context readiness verification** — Identify accessible, blocked and unverified resources directly within Jira.
- **Governed access requests** — Track access blockers without automatically modifying permissions.
- **Project Access Request Hub** — Manage saved requests within the current user's authorized visibility.
- **ContextGate Triage** — Evaluate multiple Jira work items through a read-only Rovo agent.
- **Confidentiality by design** — Protect restricted resource information through viewer-aware authorization and redaction.

## Quick Links

| Resource | Description |
|---|---|
| [Application Repository](https://github.com/Naveen-Ayyavoo/contextgate-for-jira) | Source code, architecture and technical documentation |
| [Demo Video](https://youtu.be/KTshg2REUxQ) | Watch ContextGate in action |
| [Devpost Project](https://devpost.com/software/contextgate-for-jira) | Atlassian Codegeist 2026 submission |
| [Report an Issue](https://github.com/Naveen-Ayyavoo/contextgate-support/issues/new) | Report non-sensitive bugs or technical problems |
| [Privacy Policy](./PRIVACY.md) | Data handling, storage and privacy practices |
| [Terms of Service](./TERMS.md) | Conditions governing application use |

## Getting Started

### Requirements

- An Atlassian Cloud account with Jira.
- Site administrator permissions for application installation.
- Confluence Cloud provisioned on the same Atlassian site for cross-product context verification.
- Rovo availability for AI-assisted triage features.

### Installation

1. Ensure Jira is available on your Atlassian Cloud site.
2. For Confluence integration, open [Atlassian Administration](https://admin.atlassian.com/) and add Confluence to the same site before installing ContextGate.
3. Open the official ContextGate installation link provided by the developer.
4. Select your Atlassian site.
5. Connect Jira and, where applicable, Confluence.
6. Review the requested permissions and complete the installation.
7. Open a Jira work item and locate the ContextGate issue panel.

For detailed technical instructions, visit the [application repository](https://github.com/Naveen-Ayyavoo/contextgate-for-jira).

## Frequently Asked Questions

### Does ContextGate automatically grant permissions?

No. ContextGate identifies access blockers and supports governed access requests. Access must be granted by an authorized person through Atlassian's native permission controls.

### Does READY guarantee that a task is fully ready?

No. READY confirms access within discovered, supported, same-site context at the time of verification. It does not guarantee complete task readiness or future permission stability.

### Can ContextGate expose restricted documents?

ContextGate is designed to respect viewer authorization and redact restricted resource information.

### Why does installation fail with "No activation ID found"?

For Confluence integration, ensure Confluence has already been provisioned on the same Atlassian site as Jira before retrying the installation.

### Does the Rovo agent modify permissions or access requests?

No. ContextGate Triage performs read-only readiness evaluation.

## Support and Issue Reporting

We welcome bug reports, feature suggestions and constructive feedback.

**[Open a support issue](https://github.com/Naveen-Ayyavoo/contextgate-support/issues/new)**

When reporting a problem, please include:

- Application version.
- Affected feature.
- Steps to reproduce the problem.
- Expected behaviour.
- Actual behaviour.
- Redacted screenshots, if applicable.

> [!IMPORTANT]
> This repository and its issue tracker are public.
> Never include credentials, API tokens, personal information, tenant hostnames, private issue identifiers, restricted document titles, confidential logs or unredacted screenshots.

## Security and Privacy

Please report suspected security vulnerabilities, confidential incidents, personal-data requests and privacy concerns privately.

**Confidential contact:** [contextgate.privacy@gmail.com](mailto:contextgate.privacy@gmail.com)

Do not disclose potential security vulnerabilities through public GitHub issues.

For more information:

- [Privacy Policy](./PRIVACY.md)
- [Terms of Service](./TERMS.md)

## About the Developer

Developed by **Naveen A**, an independent developer, for **Atlassian Codegeist 2026 — Build with context. Ship with confidence.**

ContextGate for Jira is an independent third-party application built on Atlassian Forge. It is not an official Atlassian product.

---

<p align="center">
  <strong>ContextGate for Jira</strong><br>
  Verify context. Unlock confidence.<br><br>
  Built for teams that deserve to start work with confidence.
</p>
