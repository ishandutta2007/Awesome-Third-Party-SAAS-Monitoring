# Awesome-Third-Party-SAAS-Monitoring

# Top Third-Party SaaS Monitoring Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on SaaS Availability & Synthetic Monitoring, SaaS Management Platforms (SMP), Shadow IT Discovery, License Usage & OAuth/API Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Third-Party SaaS Monitoring**. These tools span two critical pillars: monitoring external SaaS uptime, API latency, and synthetic user journeys, as well as discovering Shadow IT, tracking SaaS license utilization, auditing third-party OAuth app grants, and managing vendor compliance.

**Examples** include Datadog SaaS Monitoring, ThousandEyes, Catchpoint, Zluri, Torii, BetterCloud, Josys, Productiv, Trelica, and Lumos (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for synthetic uptime and API monitoring, status page aggregation, SaaS license & IT asset inventory, OAuth/SSO discovery, and SaaS security posture management (SSPM) — ideal for IT Ops teams, SREs, procurement managers, and security engineers monitoring third-party SaaS dependencies.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog SaaS Monitoring (Synthetic & Third-Party Monitoring)](https://datadoghq.com)**  
  Cloud observability suite offering synthetic browser/API tests, status page tracking, and real-time latency monitoring for critical third-party SaaS providers.

- **[Cisco ThousandEyes](https://thousandeyes.com)**  
  Network and digital experience intelligence platform providing end-to-end visibility into internet routing, ISP paths, and third-party SaaS performance.

- **[Catchpoint](https://catchpoint.com)**  
  Internet Performance Monitoring (IPM) platform tracking SaaS availability, DNS, BGP, and synthetic user experiences from global vantage points.

- **[Zluri](https://zluri.com)**  
  Enterprise SaaS Management Platform (SMP) offering Shadow IT discovery, license optimization, automated onboarding/offboarding, and spend analytics.

- **[Torii](https://toriihq.com)**  
  Automated SaaS management and Shadow IT discovery platform providing real-time app inventory, renewal tracking, and no-code lifecycle workflows.

- **[BetterCloud](https://bettercloud.com)**  
  SaaS management and zero-touch IT automation platform specializing in user lifecycle management, file security, and SaaS spend optimization.

- **[Josys](https://josys.com)**  
  Unified SaaS and IT device management platform enabling IT teams to track app subscriptions, shadow accounts, and employee access across global offices.

- **[Productiv](https://productiv.com)**  
  SaaS Intelligence platform combining deep feature-level engagement analytics, vendor contract management, and AI-driven license rationalization.

- **[Trelica (by 1Password)](https://trelica.com)**  
  SaaS management and access governance solution helping IT and security teams discover apps, automate access reviews, and optimize renewals.

- **[Lumos](https://lumos.com)**  
  Autonomous identity and SaaS governance platform uniting an internal AppStore, automated access reviews, and license reclamation.


## Open-Source GitHub Projects

- **[Uptime Kuma](https://github.com)**  
  Self-hosted, easy-to-use monitoring tool for tracking third-party SaaS endpoints, HTTP/S APIs, DNS, and status pages with 90+ notification integrations.

- **[Gatus](https://github.com)**  
  Developer-oriented open-source health dashboard that monitors external SaaS APIs and endpoints using HTTP, ICMP, TCP, and DNS assertions with alerting.

- **[Checkly / Playwright Synthetic Monitoring](https://github.com)**  
  Open-source browser automation framework widely deployed to run scheduled synthetic end-to-end health checks against critical third-party SaaS logins and workflows.

- **[Prometheus Blackbox Exporter](https://github.com)**  
  Official Prometheus exporter enabling continuous probing of third-party SaaS endpoints over HTTP, HTTPS, DNS, TCP, and ICMP for latency and TLS expiry metrics.

- **[ChangeDetection.io](https://github.com)**  
  Self-hosted open-source web monitoring tool ideal for tracking third-party SaaS status pages, pricing updates, terms-of-service changes, and API changelogs.

- **[Statping-ng](https://github.com)**  
  Open-source status page and external service monitoring server designed to track third-party API response times and broadcast internal SaaS outage alerts.

- **[Snipe-IT](https://github.com)**  
  Leading open-source IT asset and software license management system for tracking SaaS seats, renewal dates, vendor contracts, and user assignments.

- **[GLPI](https://github.com)**  
  Comprehensive open-source IT asset management (ITAM) and CMDB platform supporting software license tracking, vendor contracts, and financial cost centers.

- **[OCS Inventory NG](https://github.com)**  
  Open-source IT asset discovery and inventory solution that scans endpoints for installed desktop SaaS clients, browser plugins, and unauthorized software.

- **[Fleet (FleetDM)](https://github.com)**  
  Open-source osquery-powered device and software inventory platform used by IT and security teams to detect unapproved desktop apps and browser extensions across fleets.

- **[authentik](https://github.com)**  
  Open-source Identity Provider (IdP) acting as a centralized SSO/OAuth catalog to govern, audit, and revoke employee access across connected third-party SaaS apps.

- **[Keycloak](https://github.com)**  
  CNCF open-source identity and access management platform enabling centralized OIDC/SAML SaaS login auditing, session visibility, and role enforcement.

- **[Pomerium](https://github.com)**  
  Open-source identity-aware access proxy that logs and enforces context-aware access policies for internal web apps and third-party SaaS portals.

- **[Steampipe](https://github.com)**  
  Open-source SQL query engine with plugins for GitHub, Slack, Google Workspace, Okta, AWS, and Stripe—enabling SQL audits of SaaS users, licenses, and OAuth apps.

- **[CloudQuery](https://github.com)**  
  High-performance open-source ELT framework syncing SaaS APIs (Okta, Google Workspace, HubSpot, GitHub, Cloudflare) into SQL tables for license and posture reporting.

- **[Prowler](https://github.com)**  
  Open-source security posture management tool supporting SaaS security checks (Microsoft 365, Google Workspace, GitHub) for misconfigurations and risky permissions.

- **[Cartography](https://github.com)**  
  CNCF open-source graph tool built on Neo4j that maps relationships across cloud infrastructure, identities, and third-party SaaS access permissions.

- **[CISO Assistant](https://github.com)**  
  All-in-one open-source GRC platform featuring third-party vendor risk assessments, compliance tracking, and SaaS supplier security reviews.

- **[Eramba](https://github.com)**  
  Established open-source enterprise GRC application for managing third-party vendor inventories, data processing agreements (DPAs), and supplier audits.

- **[n8n](https://github.com)**  
  Fair-code/open-source workflow automation engine used to query SaaS admin APIs for inactive seats, post third-party outage alerts, and automate license reclamation.

### Additional Strong Open-Source Options

- **[Wallos](https://github.com)** for a lightweight, self-hosted subscription and recurring SaaS contract tracker with renewal reminders and currency conversion.
- **[Grafana Synthetic Monitoring / k6](https://github.com)** for open-source load and synthetic API reliability testing against external SaaS dependencies.
- **[OpenMetadata](https://github.com)** for cataloging third-party SaaS data connectors, API ingestion lineage, and PII flows.
- **[Metabase](https://github.com)** for building self-hosted SaaS spend, seat utilization, and vendor renewal dashboards over synced SaaS data.
- **[nTopng](https://github.com)** for open-source network traffic visibility and deep packet inspection (nDPI) to detect Shadow IT SaaS usage on corporate networks.

**Frameworks for building custom systems**: Combine **Uptime Kuma + Prometheus Blackbox Exporter** (third-party SaaS uptime & latency monitoring), **Snipe-IT + Wallos** (license & renewal tracking), **CloudQuery + Steampipe** (SaaS user & Shadow IT discovery), and **authentik + n8n** (SSO governance & automated seat reclamation) for a complete open-source Third-Party SaaS Monitoring platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Third-party SaaS monitoring and Shadow IT discovery tools access employee directory data, OAuth tokens, and network telemetry; deployments must comply with GDPR, SOC 2, CCPA, and workplace privacy policies.
