# Cloudek

Practical tools and guides for people who run Microsoft 365, Entra ID, email and infrastructure.

We are a small cloud and hosting services company. This page links to the things we publish openly. It is not a product catalogue, and nothing here is a certification or an audit.

## What we publish

- **Free IT admin tools**: subnet and DNS helpers, email checks, Microsoft 365 licence tools, log and token helpers. Most run in your browser.
  https://www.cloudekhosting.com/tools.html

- **Engineer Workspace**: free browser-based certificate, DNS, email and network tools in one place. Browser-only tools need no sign-in; public DNS lookups run when requested.
  https://www.cloudekhosting.com/workspace.html

- **Email Health Check**: scores a domain for SPF, DKIM, DMARC, MX and more using public DNS only.
  https://www.cloudekhosting.com/tools/email-health-check.html

- **Conditional Access Policy Reviewer**: reviews exported Entra Conditional Access JSON for missing MFA, legacy authentication, risky exclusions and report-only policies. Runs in your browser.
  https://www.cloudekhosting.com/tools/conditional-access-policy-reviewer.html

- **Email authentication study (November 2026)**: SPF, DKIM and DMARC records for 500 well-known domains, aggregates only, with method and limits.
  https://www.cloudekhosting.com/email-authentication-report-2026.html

- **Guides**: practical walkthroughs for identity, email security and Microsoft 365 operations, with Microsoft Learn sources and licence notes.
  https://www.cloudekhosting.com/blog.html

## Open-source repositories

- **[cloudek-sysadmin-toolkit](https://github.com/cloudek-hosting-team/cloudek-sysadmin-toolkit)**: read-only PowerShell scripts for Microsoft 365, Azure, Active Directory, IIS and Windows Server, with AI-assisted troubleshooting guides and an Azure Functions starter.
- **[nemesiis-exposure-check](https://github.com/cloudek-hosting-team/nemesiis-exposure-check)**: checks IIS servers for NemesIIS (CVE-2026-142748), CVE-2026-105519 and IIS2Bleed (CVE-2026-145705), and finds signs of compromise by the NemesIIS Autohunt worm. One server or a fleet.
- **[email-auth-check](https://github.com/cloudek-hosting-team/email-auth-check)**: checks SPF (with the 10-lookup limit), DKIM, DMARC, MX, MTA-STS, TLS-RPT and BIMI from the command line. One Python file, no dependencies.
- **[dmarc-check-action](https://github.com/cloudek-hosting-team/dmarc-check-action)**: a GitHub Action that fails a workflow when a domain's SPF or DMARC breaks.
- **[cert-toolkit](https://github.com/cloudek-hosting-team/cert-toolkit)**: Bash and OpenSSL scripts for CSRs with SANs, PFX to PEM, certificate expiry and chain checks.
- **[awesome-m365-admin](https://github.com/cloudek-hosting-team/awesome-m365-admin)**: hand-picked docs, free tools and scripts for Microsoft 365, Entra ID and Exchange Online admins.

## OpsPilot

OpsPilot is our read-only Microsoft 365 review workspace. It reads and reports; it never changes a tenant.

- **Sixteen read-only reviews** with plain-English findings, the evidence behind each and an A to F grade:
  https://www.cloudekhosting.com/opspilot-reports.html

- **Interactive demo** with sample data for a fictional organisation. Nothing to install, no tenant connected:
  https://www.cloudekhosting.com/opspilot-customer-reports.html?demo=1

- **Free trial**: by invitation, 30 days, one organisation of up to 250 users, read-only. Ask by email:
  info@cloudekhosting.com

Where a check needs a licence you do not have, OpsPilot says "Not checked: needs ..." instead of showing a pass.

## Contact

Questions or corrections: info@cloudekhosting.com. Website: https://www.cloudekhosting.com/
